# Verification and recovery

Use for nontrivial acceptance, dependencies, repair or recovery. Prefer existing tests, task systems and execution capabilities. The mechanisms below are patterns, not a required graph engine, fixed stages or new state files.

## Recipe: executable completion contract

Before expensive implementation, identify the requested outcomes, consequential constraints, observable acceptance conditions, required environments and available evidence. Resolve consequential ambiguities or state justified assumptions; do not silently substitute easier objectives. Prefer existing executable acceptance checks, or create targeted checks where their value justifies the cost. Include actual delivered behavior and relevant integration, failure paths and quality constraints rather than only local test success. If a necessary environment, credential, tool or external dependency is missing, resolve it early or explicitly identify the verification gap.

Use an existing tracker/specification or minimal in-context mapping from requirement to check/evidence and status when needed. Record what was actually observed, under which relevant revision/environment, and what remains unverified. Separate a failed check from an unavailable or inconclusive check. Distinguish implemented code, component-verified behavior, verified integration and accepted outcomes in existing status/evidence; these are meanings, not mandatory workflow states. For a requested operational workflow, actually exercise it end to end in the intended or acceptance-appropriate environment, including relevant dependency interactions. A wired route, successful compile, passing unit tests or inspection cannot establish that the workflow works. If execution is unavailable, state the gap; never report it as verified. For non-runtime deliverables, use the evidence appropriate to their acceptance conditions. For consequential changes, seek disconfirming evidence and use independent verification when its expected benefit justifies the cost; give reviewers the authoritative requirements and artifacts without unnecessary prior conclusions.

Protect the acceptance contract from implementation bias. Fix invalid checks against the original requirements and verify the correction; do not delete, skip or weaken valid checks to obtain a pass. A changed requirement needs appropriate authority. Completion requires sufficient evidence for the requested outcome, including integration where applicable; report material unverified requirements rather than claim success.

## Recipe: delivery sequence and quality-gate timing

Prefer early working integrated slices when they reduce uncertainty, reveal interface problems or accelerate useful feedback. Identify the earliest meaningful integrated capability that tests consequential assumptions and advances the requested outcome. A slice should exercise meaningful requested behavior, not a placeholder presented as completion. Run it early in an appropriate environment, then expand based on evidence. Do not fan out more feature implementation than integration and verification can economically absorb; prioritize resolving the first consequential integration gap and limit work in progress when unverified work accumulates. Avoid blocking independent work that genuinely accelerates delivery. Foundations, scientific invariants, security properties and tightly coupled algorithms may need deeper validation before dependent work; choose the sequence by dependency risk and feedback economics rather than mandate vertical slices.

Separate final acceptance from intermediate readiness. Where applicable policy permits, use fast discriminating checks during development and consolidate expensive coverage, integration, scientific validation and independent reviews at meaningful stable boundaries. Verify critical assumptions, correctness and prerequisites before relying on them; do not postpone safety, irreversible-operation checks or verification whose delay creates unacceptable downstream risk. Required per-change gates and explicit review cadence remain binding unless appropriately changed. Do not treat final-only coverage or batched review as universally valid.

Keep deferred checks and their applicable scope, dependency and due boundary visible in existing acceptance or task state; do not mark unverified work accepted. Allow for their cost and close all applicable gates before claiming the requested outcome. If accumulated debt threatens integration or final acceptance, advance verification instead of postponing it again. Component success is not system success; report the level actually established, even if a large fraction of components are implemented.

## Recipe: fair incremental quality gates

For concurrent incremental work, distinguish introduced regressions from existing debt. If the applicable acceptance policy permits a ratchet, compare against an identified, trusted baseline using stable violation identities (rule, affected entity and relevant scope), not aggregate counts or shifting line numbers; preserve multiplicity when several violations share an identity. Reject new or worsened violations attributable to the change, including effects outside edited files. A fix elsewhere must not offset a new violation. Pin or reconcile baseline revisions and check configurations; re-evaluate after integration when concurrent changes affect attribution. Test that the gate rejects a new violation, permits an unrelated change with unchanged debt, and cannot be bypassed by moving or renaming code. Record existing debt with an owner when needed; never silently rebaseline to hide failures.

An incremental gate is not final acceptance. Existing defects that violate the goal, mandatory global gates, security constraints or shared contracts remain blockers at the appropriate scope. Escalate an unfair or unusable gate; do not bypass it. Keep the final integrated verification required by the user.

## Recipe: dependency-aware execution and evidence

For complex work, identify cohesive units, prerequisites, shared assumptions, integration boundaries and expected evidence. For expensive or failure-prone transitions, define what permits the next action, what failure means and the appropriate repair or recovery path. Represent dependencies only as explicitly as needed, using the existing plan or tracker. Launch independent ready work in parallel when capacity and overhead justify it. Pipeline checks and reviews on stable interfaces while other work proceeds. Assign integration ownership and resolve cross-branch incompatibilities before final completion.

When a change or failure occurs, identify the earliest affected dependency and its downstream impact. Retain unaffected work and evidence; invalidate evidence when relevant code, configuration, contract, inputs, environment or assumptions changed. Reverify affected units and their integration, not the entire history by default. If impact is uncertain or the user requires a full suite, broaden verification accordingly. Do not mistake isolated passes for an integrated outcome.

## Recipe: meaningful reviews and evidence maintenance

Define the review's outcome, scope, authoritative criteria and stopping condition. Consolidate reviews of stable related work when this saves repeated context loading without delaying material feedback or compromising required independence. Prefer independent review for consequential claims where justified or required; do not substitute self-review for mandated independent validation or claim independence when unavailable. A reviewer should identify defects, risks and unmet requirements, not invent new process gates. Separate optional suggestions from blockers.

On a review finding, repair and reverify the affected claim and dependencies; reuse valid prior findings. A mechanical evidence defect (e.g. stale checksum) can be corrected and mechanically checked without restarting independent review only if trusted evidence independently establishes that the reviewed artifact, assumptions and attested claim are unchanged and applicable policy permits. Merely recomputing a checksum does not establish that fact. If provenance, integrity, reviewed content or independence is uncertain, revalidate the claim and obtain appropriate review. Never regenerate evidence as a substitute for actually performing a required check. Close the loop when applicable criteria are satisfied and material findings resolved; avoid recursive reviews of unchanged administrative artifacts. Do not treat reviewer silence, exhaustion or an unavailable reviewer as approval. Escalate conflicting or repeatedly unproductive review requirements rather than waive them.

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
