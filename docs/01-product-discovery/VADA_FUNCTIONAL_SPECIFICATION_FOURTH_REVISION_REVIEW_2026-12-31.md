# VADA — Fourth Functional Specification Revision Review
Date: 2026-12-31

## Status
**Not ready for owner approval.** The fourth revision materially improves the prior draft, but the six-point correction gate is not fully satisfied. This review is limited to the fourth revision and the six corrections assigned for it. It does not reopen V4.6, the 103-record classification, the historical 32 tests, the 41 proposed records, or the bounded open issues.

Execution status remains as declared by the draft: 0 implemented / 0 passed / 0 failed. This is a specification review, not implementation evidence.

## What improved
1. REQ-13-05 now states two possible closure routes: confirmed permission withdrawal or an explicit owner-approved, risk-labelled exception.
2. Dependency types are distinguished as operational/data, reference, and authority.
3. DOM-20 is explicitly kept outside the baseline, with a stated read-only minimum for custody and vehicle references.
4. The AP-OWN evidence rule now names decision text/reference, date, scope, and the specific operation.
5. REQ-05-02 names the three evidence groups and four outcome classes, and preserves freeze/no-auto-reversal/original preservation for suspected fraud.
6. The draft presents an individual trace row for each of the 55 baseline identifiers.

## Remaining blockers

### 1. Dependency cleanup is internally contradictory
The draft says it removed the relationship REQ-01-01 → DOM-01.F1, but the REQ-01-01 trace row still contains that exact relationship, merely relabelled as reference-only. That does not satisfy the stated deletion rule for same-domain/same-branch relationships without functional effect.

Other apparent self-domain relationships remain, including:
- REQ-17-01 → DOM-17
- REQ-30-02 → DOM-30
- REQ-13-04 → DOM-13

For each, either remove the relationship if it adds no cross-process effect, or state the distinct source/target and concrete operational effect that makes it meaningful. Do not retain a self-reference merely by changing its dependency label. Also remove duplicated representations of the same relationship where they add no information.

### 2. REQ-05-02 has a trigger/state contradiction
The trigger includes running the three-way match, and the successful full-match outcome permits accounting posting. However, the condition says an accounting entry already exists, while the overall operating cycle says the match occurs before posting. The state transition also starts from an already active record.

Reconcile the lifecycle explicitly: identify whether the match is pre-posting validation, post-entry review, or supports both as distinct paths. Align the condition, input, transition, success/failure outcomes, and evidence with that lifecycle. Do not invent a new accounting process or alter the approved core controls.

The suspected-fraud trigger also needs a precise boundary: preserve immediate freeze when a suspicion report is received or an already-defined source indicator is present, but explicitly mark any unprovided definition of a “material conflict” or suspicion indicator as unspecified / unresolved under OPEN-02. Do not invent thresholds or investigation rules.

### 3. REQ-13-05 does not make the custody settlement condition verifiable
The row lists “التسوية” as an input, but it is absent from the closure conditions, validation, success/failure outcomes, and evidence. The custody reference only records an identifier and a state (open / handed over), without stating what state is required for ordinary closure.

Specify whether ordinary closure requires the custody state to be handed over/settled, and what happens when it remains open. If the source does not specify the rule, mark it explicitly as unresolved rather than silently allowing closure. Keep any owner-approved exception distinct, operation-specific, evidenced, and risk-labelled.

Also clarify that a REQ-29-02 state of “مستثنى” is not equivalent to confirmation that permissions were withdrawn. It can satisfy the exit gate only through the explicit owner-exception route and its required evidence; it must never be treated as a successful withdrawal confirmation.

### 4. REQ-22-01 must make the non-overridable insurance boundary explicit
The row allows an owner-approved assignment path when insurance is expired, while the general AP-OWN rule says approval cannot override a legal or mandatory safety prohibition. Make the outcome explicit: where valid insurance is legally or safety-mandatory, expired/invalid insurance blocks assignment and AP-OWN cannot authorize an override. Any approval path may apply only where the source establishes that no mandatory prohibition is being overridden. If the applicable local rule is unknown, mark the decision as blocked pending OPEN-04 rather than implying approval can cure it.

### 5. AP-OWN evidence rule is not consistently operationalized in the trace rows
The general rule is sound, but rows sometimes refer only generically to “قرار AP-OWN” or “سجل الموافقة”. Ensure the evidence field for every AP-OWN decision route points to a record that actually captures all four required elements: decision text/reference, date, scope, and the exact operation. Where the source does not prescribe a separate evidence artifact, identify the existing record that carries those fields; do not create an unsupported new approval power or process.

### 6. Individual traceability still contains generic or underspecified behavior
Although 55 rows are present, several rows retain generic phrases such as “فحص اكتمال الدراسة”, “فحص حداثة الكشف”, “رصد فجوة زمنية”, “فحص اكتمال المسودة”, and “فحص وجود الإثبات”, without identifying the source-defined fields or explicitly declaring that the source does not specify them.

For each such case, either state the concrete behavior/fields actually supported by the baseline source, or label the missing detail “غير محدد في المصدر / يحتاج حسمًا” and identify the already-existing bounded issue if applicable. Do not invent thresholds, time windows, mandatory fields, new authority, or new acceptance criteria.

## Required next revision
Prepare one consolidated fifth revision addressing only the six blockers above. Keep the 55 identifiers and their existing BASE/COND classifications unchanged. Do not add any of the 41 proposed records, expand OPEN-01..04 or REQ-05-05, reopen the V4.6 audit/classification/32 historical tests, or begin architecture, database, technology selection, or implementation.

After correction, include a compact change map and recheck all 55 identifiers for traceability and consistency. Retain the declared execution status of 0 implemented / 0 passed / 0 failed unless actual implementation/test evidence exists.

**Decision:** Fourth revision is improved but not accepted as the functional baseline.