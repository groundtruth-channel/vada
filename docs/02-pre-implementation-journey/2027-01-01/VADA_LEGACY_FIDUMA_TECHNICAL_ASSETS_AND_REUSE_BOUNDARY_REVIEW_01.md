# VADA — Legacy Fiduma Technical Assets and Reuse Boundary Review 01

**Date:** 2027-01-01  
**Status:** Read-only provenance and static review of historical Library assets.  
**Critical boundary:** These assets are not, by themselves, the current VADA implementation, a current production snapshot, or an approved technical architecture. No legacy code, database, APK, or migration was modified.

## 1. Why this review exists

The user's Library contains older Fiduma vision documents, starter ZIPs, an authentication-phase starter, a debug APK, a SQL migration, a database/repository parity report, a document-upload test PDF, and the current VADA V4.6 requirements DOCX plus a Gemini review guide.

These materials are relevant historical evidence, but they have different dates, purposes, and authority. They must not be merged into one supposed current state.

## 2. Source inventory and classification

| Asset | Library metadata | What it is | Current treatment |
|---|---|---|---|
| `fiduma-vision.pdf` | PDF, 352,376 bytes, created 2026-12-19 | Earlier product-vision version | Historical; preserve, compare only where needed |
| `fiduma-vision-v2.pdf` | PDF, 394,033 bytes, created 2026-12-19 | Revised Fiduma vision and implementation-state report | Historical evidence; not the current VADA product baseline |
| `fiduciaire_ai_maroc_starter.zip` | ZIP, 9,484 bytes, created 2026-12-14 | 15-file Flutter/NestJS/PostgreSQL starter | Legacy scaffold, not a complete application |
| `fiduciaire_ai_maroc_auth_phase1.zip` | ZIP, 22,942 bytes, created 2026-12-14 | 41-file starter plus authentication/security phase | Legacy scaffold; incomplete for production and V4.6 requirements |
| `Fiduma-debug.apk` | APK, 156,535,665 bytes, created 2026-12-15 | Historical debug APK | Not unpacked or verified; not a current VADA release or test result |
| `fiduma_document_test.pdf` | PDF, 27,380 bytes, created 2026-12-16 | Explicitly fictitious upload test, 0.00 MAD, no personal/bank/confidential data | Upload-test artifact only; not evidence of OCR or accounting extraction |
| `1_4985942605243091558.sql` | SQL, 11,713 bytes, created 2026-12-19 | Legacy dynamic-department manual-edit protection migration | Static-reviewed as a candidate; not applied or copied |
| `what-runs-ar-4bd1b425.docx` | DOCX, 41,381 bytes, created/modified 2026-12-21 | Legacy repo/database parity and drift report | Historical snapshot with a material date inconsistency; not current state |
| `vada.docx` | DOCX, 40,315 bytes, created 2026-12-30 | VADA V4.6 comprehensive requirements document | Current product-requirements source for the V4.6 baseline; explicitly not architecture/database/technology/programming |
| `VADA_APPENDIX_B_GEMINI_REVIEW_REFERENCE_GUIDE.docx` | DOCX, 39,941 bytes, created 2026-12-31 | Instructions for a source-based review of V4.6 and V5.10-B | Review guide only; not a review result or owner approval |

## 3. V4.6 authority and historical vision relationship

The VADA V4.6 DOCX explicitly describes itself as a cumulative product-requirements document, preserving prior decisions, and states that it does **not** begin architecture design, database design, technology selection, or programming.

It records seven fixed owner constraints:
1. No direct bank-account connection.
2. No government filing or sending declarations on the owner's behalf.
3. No audio/voice input.
4. VADA is not a software-engineering or IT-security service.
5. Arabic and French interface.
6. Comprehensive company management with owner approval and permissions.
7. Preserve original documents/records and use dated subsequent corrections.

It also records OPEN-01..04 as product questions in the V4.6 source. Their current product-level decisions are now recorded in the master specification Section 45; the older source wording remains historical evidence.

The 19 December vision PDFs predate V4.6. Any older interface or feature wording that conflicts with later owner decisions or V4.6 must not silently override the current baseline. Preserve the older documents and use them for historical traceability only.

The 31 December Appendix B is explicitly a review guide. It requires the actual V4.6 and V5.10-B source files to be available, demands source-based traceability, and says not to invent missing TST-26 content. It is not evidence that a separate reviewer completed the review.

## 4. Legacy starter ZIP contents

### 4.1 Starter ZIP

The 15-file archive contains:
- Flutter mobile starter (`apps/mobile/lib/main.dart`);
- NestJS API skeleton and health endpoint;
- one PostgreSQL initial schema migration;
- local Docker Compose;
- README and a short decision record.

Its decision record lists Flutter, NestJS, PostgreSQL, a future separate Next.js admin application, Morocco-only initial release, MAD-only subscription catalogue, demo-only payment, and versioned tax/accounting rules with professional review.

### 4.2 Auth phase 1 ZIP

The 41-file archive adds:
- Argon2id password hashing;
- email/password registration and login;
- JWT access and rotating refresh tokens;
- refresh-token hashes stored in PostgreSQL;
- global admin/support roles and guards;
- bootstrap-super-admin script;
- Helmet, validation, CORS allow-list and process-local request throttling;
- a second migration for authentication sessions.

The README explicitly calls this a development/security foundation, not a production-ready accounting/tax system. It states that email verification, password reset, MFA, breached-password screening, device/session management UI and persistent account lockout are not implemented; registration activates accounts immediately; the throttler is process-local; and RLS, TLS, backups, secret management and database least privilege still require production work.

## 5. Static findings in the legacy starter

These are static code/schema observations, not proof of deployed behavior:

1. **Tenant isolation:** the initial schema contains no `ENABLE ROW LEVEL SECURITY` or `CREATE POLICY` statements. The README itself says RLS must be enabled before exposing tenant data.
2. **Company-level roles:** `company_members` stores per-company roles, while `AuthService.rolesFor()` reads only global `admin_roles` and defaults to `client`. The shown guards therefore do not demonstrate complete per-company authorization.
3. **Account activation:** the users table includes `email_verified_at` and defaults to pending, but registration explicitly inserts status `active`; email verification is not implemented.
4. **Refresh rotation atomicity:** `refresh()` revokes the old session and commits, then issues/inserts the new refresh token outside that transaction. If issuance or insertion fails after commit, the old token is revoked and no replacement exists. Rotation is therefore not atomic end-to-end.
5. **Access-token revocation:** access tokens are checked against user status but not against a session/revocation record; a token remains usable until expiry or account deactivation, as the README acknowledges.
6. **Destructive cascades:** the starter schema uses cascading deletion from companies to documents, invoices, tasks and other records, and from journal entries to journal lines. This conflicts with VADA's append-only source-evidence and correction principles unless production deletion is blocked/controlled and retention is enforced.
7. **No immutable issued-document snapshot:** the initial invoice table stores mutable fields and a source-document reference but no immutable issued snapshot/hash.
8. **No commitment core:** the starter schema contains tasks, invoices, journals and AI actions, but no dedicated commitment/obligation object that owns who must do what, by when, with which evidence and state. This matches the historical `what-runs` report's stated missing commitment layer.
9. **Journal balance:** journal-line constraints enforce nonnegative debit/credit and prevent both sides being positive on one line, but the schema shown does not enforce balanced totals per journal entry.
10. **Audit immutability:** the starter `audit_logs` table has before/after fields but the migration shown does not enforce append-only behavior or prevent update/delete.
11. **AI action approvals:** `ai_actions` has proposed payload and status/approved/executed fields, but the starter does not demonstrate a separate immutable approval event, idempotency key, action-specific authority policy or reliable external-effect receipt.
12. **Payments:** seeded plans and payment orders are demo-oriented; README says no live gateway or real collection is enabled. This is not authorization to add payment execution to VADA.
13. **No production AI/OCR proof:** the starter includes data structures for conversations/messages/actions and a document table, but does not demonstrate a production extraction/AI pipeline, evidence provenance, source-version handling or model evaluation.
14. **Commercial seed values:** subscription prices and limits are explicitly proposed demo values and not approved commercial terms.

## 6. Static finding in the legacy department-protection SQL

The SQL migration adds:
- `manually_edited_at` and `protected_legacy_at`;
- a trigger that marks writes outside the regeneration path as manual edits;
- a regeneration function that validates department structures and skips protected/manual-edited rows;
- explicit release and restore functions for the protection lock;
- history snapshots for replaceable rows.

This is a useful historical pattern for preserving human-edited organizational units, but it is not automatically adopted into VADA.

**Potential audit-scope defect:** in `fiduma_release_department_manual_lock()`, the update clearing protection is scoped by both `business_profile_id = p_business_profile_id` and selected IDs. The subsequent insert into `audit_events`, however, selects rows only by `d.id = any(p_department_ids)` and omits the same business-profile predicate. Depending on the applicable RLS policy and rows visible to the caller, a caller with access to more than one company could cause audit events to be inserted for selected department IDs outside the function's target business, even though the lock update itself is scoped. This is a potential cross-company audit-record integrity issue, not a confirmed exploit. It must be checked against the actual table RLS policies before any reuse.

No migration was applied and no live database was modified.

## 7. Historical what-runs report — important findings and temporal limitation

The 3-page `what-runs` report states that a legacy Fiduma repository/database snapshot had:
- 124 tables, 1,642 columns, 985 constraints, 381 indexes, 333 policies, 81 triggers and 345 functions;
- 448 migration files in the repository versus 455 recorded in the database migration history;
- seven migrations applied to the database but missing as files in the repository;
- eight database function definitions differing from the repository versions;
- 41/41 tables with RLS and 113 policies, while leaked-password protection was disabled;
- 31 unused indexes and TRUNCATE removed from 34 tables;
- no commitment table/field/function, no immutable issued-invoice snapshot, and no complete evidence/contradiction state model;
- no end-to-end live business cycle demonstrated in the sampled production data.

These are report claims about the legacy environment at its reported snapshot, not verified current facts about VADA.

**Material temporal inconsistency:** the report header and metadata date it to 21 December 2026, but its body says migrations `20270103000400` and `20270103000300` were executed and discusses their effects. Those migration identifiers are dated 3 January 2027, after the report date and after the current date of this review (1 January 2027). The report therefore cannot be treated as a coherent point-in-time snapshot without reconciling its actual revision/date and the referenced database history. Do not present its numeric state or claimed later corrections as current or verified.

## 8. Relationship to the current VADA repository

The current `groundtruth-channel/vada` repository tree inspected for this review contains the VADA documentation and preserved historical documents, but no Flutter app, NestJS API, database migration tree, or current application source code. The legacy ZIPs and SQL file are in the user's Library, not in the current VADA repository.

Therefore:
- the old starter is not the current VADA codebase;
- the old database report is not evidence of a current VADA production database;
- the debug APK is not a current VADA release;
- none of these assets is approved for direct reuse;
- V4.6 remains a product-requirements baseline, not a technical architecture.

## 9. Product and technical consequence

Before architecture or programming, the project must make an evidence-based choice between:
1. rebuilding the VADA application from the approved V4.6 requirements; or
2. selectively reusing legacy Fiduma code/database components after a full source-to-live parity, security, data-model, legal and product-fit audit.

Neither option is selected by this review. A reuse decision cannot be based on the mere existence of a ZIP/APK or on the historical what-runs report. Any reused component must first be mapped to current VADA requirements and owner constraints, tested, secured and versioned in the current repository.

The following must be treated as high-priority legacy gates if reuse is considered:
- recover/verify the seven migration files and reconcile all eight function definitions;
- establish a current read-only database snapshot and compare it to source;
- inspect all tenant RLS policies and role checks;
- verify document/invoice immutability, commitment lifecycle, audit evidence and correction semantics;
- inspect payment, tax, knowledge-source and AI paths;
- verify account activation, refresh-token rotation, MFA/recovery and rate-limiting;
- verify backup/restore and security operations;
- reconcile all legacy legal/accounting sources and rule versions with the current VADA product model.

## 10. Status

- Historical assets inventoried and the two starter ZIPs structurally inspected.
- Legacy starter README, decisions, schema and authentication code statically reviewed.
- One potential cross-company audit-event scoping defect identified in the department-protection migration.
- The what-runs report's date conflict recorded.
- No APK unpacking, live database inspection, source migration, code merge, schema modification, or deployment was performed.
- No legacy component is approved for reuse.
- Current VADA implementation status remains **0 implemented / 0 passed / 0 failed**.

## 11. Sources and provenance

The original assets remain in the user's Library under their original names:
- `fiduma-vision.pdf`
- `fiduma-vision-v2.pdf`
- `fiduciaire_ai_maroc_starter.zip`
- `fiduciaire_ai_maroc_auth_phase1.zip`
- `Fiduma-debug.apk`
- `fiduma_document_test.pdf`
- `1_4985942605243091558.sql`
- `what-runs-ar-4bd1b425.docx`
- `vada.docx`
- `VADA_APPENDIX_B_GEMINI_REVIEW_REFERENCE_GUIDE.docx`

The binary originals were not modified. The ZIPs and SQL were materialized into the temporary working container for read-only inspection; no changes were uploaded back to the Library.

## 12. Change log

- 2027-01-01: Inventoried and classified legacy Fiduma/VADA assets; inspected both starter ZIPs and the standalone department-protection SQL; statically reviewed the auth/schema foundation; recorded the what-runs temporal inconsistency and reuse boundary.


---

## 13. Additional traceability and OPEN-01 review assets found during revalidation

Two additional review/extraction assets were examined and must be retained in the source history:

### 13.1 `Document sans titre.pdf` — Library, created 2027-01-01

- 35-page derived extraction, approximately 2,216 extracted text lines.
- Contains TST→REQ→AC→DOM linkage, 37 AC inventory, reverse 103-REQ matrix and H/W/P/R reference categories.
- It is a secondary extraction from V4.6/R1/V5.10-B material, not an original source specification and not an owner decision.
- Its traceability counts corroborate the current audits: 37 AC IDs, 32 TST identifiers, 103 REQ IDs, with a 104-link forward matrix because REQ-05-03 appears under two ACs.
- It records H=8, W=21, P=3, R=0, while explicitly warning that H/W/P/R are undefined reference categories and do not mean implementation status, completeness or pass/fail.

### 13.2 OPEN-01 comprehensive review PDF and extracted text

Repository assets:
- Root PDF: `مراجعة شاملة لمسألة OPEN-01.pdf` (filename includes a leading space in the repository path).
- Extracted text: `docs/reference-recovery/2027-01-01/extracted/VADA_OPEN_01_COMPREHENSIVE_REVIEW_EXTRACTED.md`.

The review contains:
- cross-version history and source inventory;
- four related test cards TST-01, TST-17, TST-16 and TST-23;
- the two literal OPEN-01 source tags REQ-01-06 and REQ-17-02;
- TST-16 and TST-23 as conditional/adjacent authority dependencies, not literal OPEN-01 tags;
- 19 additional cross-domain REQs;
- a 15-dimension operating analysis;
- four alternative control models and an analytical recommendation;
- a list of owner decisions and external-validation questions.

The report itself states that its recommendations await owner decision. The user's later explicit delegation to resolve OPEN-01 is reflected in the current master Section 45 and the subsequent scope reconciliation:
`VADA_OPEN_01_SCOPE_AND_DEPENDENCY_RECONCILIATION_02.md`.
The original review and its historical request for owner decision remain preserved; they are not rewritten as if the user had made those choices in the original source.

