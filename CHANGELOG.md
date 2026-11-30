# Changelog

All notable changes to `n8n-hubspot-list-membership-bloat-cleanup-auditor` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-30

### Added
- **Weekly HubSpot List Bloat Evaluator:** Added scanning across static and active lists for zero-member lists, stale static imports older than `STALE_IMPORT_DAYS` (default `180`), and lists with no active workflow or email references.
- **Protected Prefix & Dry-Run Guardrails:** Added `PROTECTED_LIST_PREFIXES`, `LIST_AUDIT_DRY_RUN=true` default mode, `LIST_AUDIT_TEST_PREFIX` filtering, and 16-char SHA-256 `queue_fingerprint` generation.
- **Safe Archival Queue & Slack Reporting:** Added queue item recording, Slack Block Kit alerts, batched throttling, weekly summary generation, and complete repository documentation (`README.md`, `DISCLAIMER.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).