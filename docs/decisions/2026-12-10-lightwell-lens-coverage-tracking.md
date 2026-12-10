# Proposed coverage report tracking implementation

Status: **proposed for review** — defaults selected for the first
implementation of coverage tracking.

## TL;DR

Users opt a completed report into re-analysis. Re-analysis reuses previously
parsed packages from the DB — never the original manifest (anonymous by
design). A new report is created only when a tracked metric changes
(per-package match status). Improvement-trigger events are delivered
as daily digests per tracked session, sent only when the improvement meets 
the configured threshold.

| #                          | Decision                                                                                                                                                                                                                                                                                                                                            |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Data model**             |                                                                                                                                                                                                                                                                                                                                                     |
| D1                         | New parent entity `coverage_report_sessions`; reports optionally belong to one session (`session_uuid`, nullable FK). Packages schema unchanged. Session owns `org_id`, `created_by` (uploader), `tracking_enabled`, lifecycle timestamps, `last_analyzed_at`.                                                                                      |
| **Analysis & persistence** |                                                                                                                                                                                                                                                                                                                                                     |
| D2                         | Recurring analysis reuses stored package identities from the last successful report; never the manifest, never S3.                                                                                                                                                                                                                                  |
| D3                         | Shared analyzer; separate tracking task creates zero or one reports. Persist only when a tracked metric changes.                                                                                                                                                                                                                                    |
| **Scheduling**             |                                                                                                                                                                                                                                                                                                                                                     |
| D4                         | Daily job enqueues one tracking task per eligible session; one run per session at a time; fresh comparison each run against the current catalog.                                                                                                                                                                                                    |
| **Notifications**          |                                                                                                                                                                                                                                                                                                                                                     |
| D5                         | Emit an event only when the improvement meets the configured threshold (see [Open questions](#open-questions)) — computed over **no-match → partial** and **no-match → exact** transitions only. Events carry full metrics and an explicit `event_type`.                                                                         |
| D6                         | Daily digest per tracked session, per change-day.                                                                                                                                                                                                                                                                                                   |
| **API**                    |                                                                                                                                                                                                                                                                                                                                                     |
| D7                         | Existing `/coverage_reports/*` outward shape unchanged except additive tracking state; new enable/disable operation; tracking surface is additive and session-backed.                                                                                                                                                                               |
| **Lifecycle**              |                                                                                                                                                                                                                                                                                                                                                     |
| D8                         | Tracking persists until disabled (no expiry); **disable = unsubscribe = untracking**. Disabling stops scheduling; an in-flight task re-checks `tracking_enabled` before persisting/emitting and discards results if disabled mid-run. |
| D9                         | No retention policy; latest successful report of an actively tracked session is never deletable. Whether user-facing deletion also erases the manifest from S3 is an open question — see [Open questions](#open-questions). |

The sections below provide the detailed rules and implementation decisions for
these proposed defaults.

---

## Data model (D1)

### `coverage_report_sessions` (new)

| Column | Description                                                                                             |
|---|---------------------------------------------------------------------------------------------------------|
| `uuid` | PK                                                                                                      |
| `org_id` | Org ID of the original uploader                                                                         |
| `created_by` | Username of the original uploader (aligns with `coverage_reports.created_by` for org-scoping semantics) |
| `tracking_enabled` | Recurring analysis on/off; **the unsubscribe mechanism**                                                 |
| `last_run_status` | Status of the most recent tracking run: `completed` / `failed` (NULL until first run)                     |
| `last_run_error` | Error detail from the most recent failed run (NULL otherwise)                                              |
| `created_at` / `updated_at` | Lifecycle                                                                                                  |
| `last_analyzed_at` | Most recent successful recurring analysis (successful runs only)                                          |

### `coverage_reports` (additive)

Nullable `session_uuid` FK → `coverage_report_sessions.uuid`. Everything else
unchanged. No columns are dropped or migrated.

### `coverage_report_packages`

No changes. Identities duplicated across change-reports by design (D3 keeps
volume low).

```text
coverage_report_sessions 1 ─── N coverage_reports 0..1 ─── 1 task
                                        │ 1
                                        N
                              coverage_report_packages
```

## Analysis and persistence (D2, D3)

Package identities (ecosystem, namespace, name, version) come from the
session's most recent successful report. Re-analysis never touches the
original upload — no S3, no manifest.

### Report persistence (example)

1000 packages tracked daily:

| Date | Coverage | Result |
|---|---:|---|
| Dec 10 | 52% | Original report |
| Dec 11 | 52% | No change |
| Dec 12 | 56% | Report + improvement event |
| Dec 13 | 56% | No change |
| Dec 14 | 54% | Report (regression), no event |
| Dec 15 | 54% | No change |
| Dec 16 | 62% | Report + improvement event |

→ 4 reports / 4,000 package rows.

### Task architecture

Existing analysis task unchanged. Tracking task: session UUID in; stored
packages → shared analyzer → conditional persist. Analyzer extracted and shared
(packages + config → results).

| Responsibility | Analysis task | Tracking task |
|---|---|---|
| Retrieve/parse manifest | Yes | No |
| Retrieve stored packages | No | Yes |
| Catalog / matching / summary / CVE enrichment | Shared | Shared |
| Compare vs. previous (tracked metrics) | No | Yes |
| Persist report | Always | On tracked-metric change |
| Improvement event (D5) | Never | On D5 trigger |

**Failure visibility differs from the initial analysis:** a tracking task
never persists a `failed` report; failure is recorded on the session
(`last_run_status = 'failed'`, `last_run_error`) alongside task-infra
records (task row, worker logs). The initial upload flow is unchanged 
(failure stays on the report row, user sees an error state).

## Scheduling (D4)

Each run computes matches fresh against the current catalog; prior match
statuses are never carried forward or used as inputs.

1. Load session; abort if `tracking_enabled = false`.
2. Fetch most recent successful report + packages.
3. Match stored identities vs. current catalog.
4. Per-package comparison vs. previous report: match status (complete identity).
5. On change detection → persist report + full package set + summaries
   atomically with `last_analyzed_at` and `last_run_status = 'completed'`
   (+ `last_run_error = NULL`). Improvement event emitted post-persist.
6. No change → `last_analyzed_at` and `last_run_status = 'completed'`
   (+ `last_run_error = NULL`) only; no report written.
7. Failure: no report/packages/event; session row updated with
   `last_run_status = 'failed'` and `last_run_error`; `last_analyzed_at`
   untouched; observable via the session row and task infra. No overlapping
   runs.

## Notifications (D5, D6)

- Daily digest per tracked session sent only once the improvement meets the 
  configured threshold. Threshold set to a default of >=25% until confirmed
  (see [Open questions](#open-questions)).
- **Event schema (extensible):** `event_type`, `org_id`, `session_uuid`,
  `previous_report_uuid`, `new_report_uuid`, `session_name` (filename today; 
  user-facing name later), `metrics` (exact/partial/no-match now vs. then).
- `coverage_match_improvement` is the only emitted type this increment.
- Email template includes Lightwell branding, updated totals, a link to the 
  analysis that reflects updated coverage, and a link to manage email 
  preferences.
- Notification settings must be modeled as typed preferences (per event
  type), not a single boolean.

## API (D7)

- New field on `CoverageReportResponse`: `tracking_enabled: true|false`.
  Always present, default `false`.
- Enable/disable tracking on an existing report via `PATCH /coverage_reports/:uuid`
  with `tracking_enabled`.
- Only completed reports can be tracked.
- Org-scoped to the report owner (or org admin, same as report access).

## Lifecycle (D8, D9)

- Enable only for **completed** reports, org-scoped.
- Enable: no session → create + attach; already in session → `tracking_enabled
  = true`.
- Disable = unsubscribe; retains session + history; stops
  scheduling. Re-enable resumes the session.
- Tracking is a session property; toggling via any report affects the whole
  session.
- Once enabled, tracking continues until explicitly disabled.
- Reports and history are kept indefinitely; latest successful report of an 
  actively tracked session is never deletable.
- User-facing deletion = untrack only for now (see [Open questions](#open-questions)).

## Authorization

- Existing identity/RBAC/org-scoping everywhere (`org_id` + `created_by`,
  admin override).
- Sessions inherit the report's ownership model: a user can see/track only
  sessions for reports they own within their org; admins can act on behalf of
  the uploader, and notifications go to the uploader.
- Cross-org session↔report association impossible.

## Open questions

1. **How much of an improvement justifies a notification?**

   Until confirmed: threshold set to a default of 25%.

2. **Does user-facing "delete" require removing the manifest from S3?**

   No per-report manifest delete is possible today without adding
   `coverage_reports.coverage_upload_uuid` (breaks anonymity) + delete
   orchestration.

   Alternatives:
   a. Report-row delete only; manifest becomes permanent anonymous orphan
      → future bucket-lifecycle/retention purge
   b. Add the link and honor erasure
   c. No delete in UI, untrack only

   Until confirmed: no delete in the UI; backend
   `DELETE /coverage_reports/:uuid` stays unused.

## References

- Coverage analysis task: [pkg/tasks/coverage_analysis.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/tasks/coverage_analysis.go)
- Coverage analysis task payload: [pkg/tasks/payloads/coverage_analysis.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/tasks/payloads/coverage_analysis.go)
- Coverage reports HTTP surface: [pkg/handler/coverage_reports.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/handler/coverage_reports.go)
- Coverage reports DAO: [pkg/dao/coverage_reports.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/dao/coverage_reports.go)
- Models: [coverage_report.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/models/coverage_report.go) · [coverage_report_package.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/models/coverage_report_package.go) · [coverage_upload.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/models/coverage_upload.go)
- Package matching: [pkg/coverage/matcher/matcher.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/coverage/matcher/matcher.go)
- Catalog retrieval: [pkg/coverage/catalog/catalog.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/coverage/catalog/catalog.go)
- Notification eventing: [pkg/event/lightwell_notification.go](https://github.com/content-services/content-sources-backend/blob/main/pkg/event/lightwell_notification.go)
