# Sample Execution Output & Payloads

This document illustrates sanitized list bloat evaluation output, HubSpot archival queue payloads, Slack governance notifications, and weekly run summaries for `n8n-hubspot-list-membership-bloat-cleanup-auditor`.

---

## 1. Evaluated Archival Queue Candidate (`Evaluate List Bloat & Build Archival Queue`)

```json
{
  "list_id": "5012",
  "list_name": "zzz_TEST_q1_csv_import_old",
  "processing_type": "MANUAL",
  "member_count": 0,
  "age_days": 215,
  "active_workflow_ref_count": 0,
  "active_email_ref_count": 0,
  "reasons": [
    "ZERO_MEMBERS",
    "STALE_STATIC_IMPORT_GT_180D",
    "NO_ACTIVE_WORKFLOW_OR_EMAIL_REFS"
  ],
  "should_queue_for_archival": true,
  "queue_fingerprint": "9d4c71a08e2f63b5",
  "audited_at": "2026-11-30T07:00:05.000Z"
}