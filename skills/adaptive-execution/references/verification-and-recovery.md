# Verification and recovery

Use for nontrivial acceptance, dependencies, repair or recovery. Prefer existing tests, task systems and execution capabilities. The mechanisms below are patterns, not a required graph engine, fixed stages or new state files.

## Recipe: executable completion contract

Before expensive implementation, identify the requested outcomes, consequential constraints, observable acceptance conditions, required environments and available evidence. Resolve consequential ambiguities or state justified assumptions; do not silently substitute easier objectives. Prefer existing executable acceptance checks, or create targeted checks where their value justifies the cost. Include actual delivered behavior and relevant integration, failure paths and quality constraints rather than only local test success. If a necessary environment, credential, tool or external dependency is missing, resolve it early or explicitly identify the verification gap.

Use an existing tracker/specification or minimal in-context mapping from requirement to check/evidence and status when needed. Record what was actually observed, under which relevant revision/environment, and what remains unverified. Separate a failed check from an unavailable or inconclusive check. For consequential changes, seek disconfirming evidence and use independent verification when its expected benefit justifies the cost; give reviewers the authoritative requirements and artifacts without unnecessary prior conclusions.

Protect the acceptance contract from implementation bias. Fix invalid checks against the original requirements and verify the correction; do not delete, skip or weaken valid checks to obtain a pass. A changed requirement needs appropriate authority. Completion requires sufficient evidence for the requested outcome, including integration where applicable; report material unverified requirements rather than claim success.

## Recipe: fair incremental quality gates

For concurrent incremental work, distinguish introduced regressions from existing debt. If the applicable acceptance policy permits a ratchet, compare against an identified, trusted baseline using stable violation identities (rule, affected entity and relevant scope), not aggregate counts or shifting line numbers; preserve multiplicity when several violations share an identity. Reject new or worsened violations attributable to the change, including effects outside edited files. A fix elsewhere must not offset a new violation. Pin or reconcile baseline revisions and check configurations; re-evaluate after integration when concurrent changes affect attribution. Test that the gate rejects a new violation, permits an unrelated change with unchanged debt, and cannot be bypassed by moving or renaming code. Record existing debt with an owner when needed; never silently rebaseline to hide failures.

An incremental gate is not final acceptance. Existing defects that violate the goal, mandatory global gates, security constraints or shared contracts remain blockers at the appropriate scope. Escalate an unfair or unusable gate; do not bypass it. Keep the final integrated verification required by the user.

## Recipe: dependency-aware execution and evidence

For complex work, identify cohesive units, prerequisites, shared assumptions, integration boundaries and expected evidence. For expensive or failure-prone transitions, define what permits the next action, what failure means and the appropriate repair or recovery path. Represent dependencies only as explicitly as needed, using the existing plan or tracker. Launch independent ready work in parallel when capacity and overhead justify it. Pipeline checks and reviews on stable interfaces while other work proceeds. Assign integration ownership and resolve cross-branch incompatibilities before final completion.

When a change or failure occurs, identify the earliest affected dependency and its downstream impact. Retain unaffected work and evidence; invalidate evidence when relevant code, configuration, contract, inputs, environment or assumptions changed. Reverify affected units and their integration, not the entire history by default. If impact is uncertain or the user requires a full suite, broaden verification accordingly. Do not mistake isolated passes for an integrated outcome.

## Recipe: evidence-driven repair loop

Use the smallest reliable feedback loop that can discriminate causes. Capture the failed condition, expected versus observed behavior and relevant artifact or diagnostic. Select the next action by failure class rather than repeating the same prompt or operation:

| Failure class | Preferred response |
| --- | --- |
| Transient external failure | Bounded retry/backoff when safe, or wait/fallback within policy |
| Missing prerequisite or invalid environment | Resolve dependency/environment before repeating |
| Incorrect implementation | Targeted repair and affected verification |
| Incorrect check | Correct against the original contract and validate the check |
| Flawed assumption or design | Revisit the affected decision and dependent work |
| Insufficient agent capability or context | Change tools, context, perspective, model or ownership as justified |
| Ambiguous requirement or missing authority | Resolve or escalate consequential uncertainty |
| Repeated failure with no meaningful progress | Change strategy or surface the blocker; do not spin |

Use the new evidence to update the next action. Bound retries by progress, reversibility, budgets and consequence; transient retries need not generate new information if recovery is reasonably expected. Preserve useful partial results. After repair, rerun the discriminating check and affected downstream checks; preserve valid evidence. If a repeatable defect is consequential, add a regression check or preventive control when feasible and proportionate; avoid accumulating irrelevant instructions.

## Recipe: interruption and uncertain side effects

Before retrying a non-idempotent or consequential operation, determine whether it already executed, partially succeeded or left active work behind. Use native idempotency keys, transactions, status queries, checkpoints or reconciliation when applicable. Persist intent/outcome identifiers for risky operations when necessary; do not store secrets in operational records. Reconcile ownership and actual state before repeating. If prior effects cannot be established, stop conflicting or irreversible actions and escalate rather than risk duplication. Preserve user changes and require appropriate authority for rollback or destructive cleanup. Recovery is not complete until relevant effects and evidence are reconciled.
