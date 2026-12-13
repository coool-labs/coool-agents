# Verification and recovery

For nontrivial acceptance, integration, dependencies, reviews or failures, reuse existing tests, trackers and execution capabilities. These are patterns, not mandatory stages, graph engines or new ledgers.

## Executable completion contract

Before expensive implementation, identify requested outcomes, constraints, observable acceptance conditions, necessary environments and evidence. Resolve consequential ambiguity or state justified assumptions; do not substitute easier objectives. Prefer existing executable checks, add targeted ones where justified, covering delivered behavior, relevant integration, failure paths and quality. Resolve missing environments/tools/dependencies early or disclose gaps.

Map requirements to evidence/status in existing state where useful. Record actual observation, relevant artifact revision/environment and unverified scope. Distinguish implemented, component-verified, integrated behavior and accepted outcomes; these are meanings, not mandatory status states. Exercise requested operational workflows end to end in the intended or acceptance-appropriate environment. Wiring, compilation, inspection and isolated tests do not establish this. Use suitable evidence for non-runtime deliverables. Seek disconfirming evidence and independent judgment proportionate to risk or required by policy. Protect acceptance from implementation bias: correct invalid checks against the original contract and validate the correction; never delete, skip or weaken valid checks for a pass. Requirement changes need authority. Disclose missing evidence rather than claim completion.

## Delivery sequence, breadth probes and gate timing

Choose early meaningful integrated capabilities that test consequential assumptions and advance the goal; expand from observed behavior, not placeholders. Limit fan-out if integration/verification cannot absorb it, prioritize consequential gaps, and keep independent ready work moving. Foundational algorithms, scientific invariants and security may require deeper checks before dependent work; choose sequence by dependency risk and feedback economics, not mandatory vertical slices.

Complement deep proofs with an inexpensive acceptance-surface sweep early and at meaningful boundaries. Inventory requested capabilities and actual entry points; cheaply exercise all relevant routes, screens, commands, public interfaces or simulation domains when economical, otherwise prioritize representative coverage and disclose omissions. Look for crashes, placeholders, unreachable or missing behavior. Prefer reusable automated probes, with safe representative data and permissions. Cover broad scope economically; record what was not exercised. A rendered screen or successful response is only a probe, not proof of full workflow correctness, authorization or acceptance. Use findings to direct deep checks and reprioritize integration. Label progress by the evidence actually obtained; do not conflate API/component evidence with user-facing operation, or infer untested coverage from sampled passes.

Separate intermediate readiness from final acceptance. Where policy permits, use fast discriminating checks during development and consolidate expensive coverage, integration, scientific validation and independent reviews at stable boundaries. Verify critical assumptions, safety, irreversible actions and prerequisites before reliance; required per-change gates/cadence remain binding. Keep deferred checks and due scope/boundary visible in existing state; include their cost, advance verification when debt threatens delivery, close all applicable gates before acceptance.

## Pathfinder-driven parallelization

When uncertain contracts/runtime behavior make broad parallel work risky, a capable agent (or direct execution) exercises the thinnest meaningful end-to-end path. Set a bounded discovery milestone, not necessarily a completed slice. Surface ordered observed breaks, evidence, confirmed versus suspected dependencies, separable ownership, ready work and next critical-path action in existing coordination state. Fan out cohesive work once prerequisites, ownership and capacity justify it. Do not hold unrelated ready work behind the milestone. Retain the pathfinder for adjacent work when its context pays off; coordinate writes and communicate changed assumptions. Reconcile results, re-exercise the path and expand from evidence. Narrow or switch if discovery stalls/costs outweigh gains. Pathfinder evidence is neither final acceptance nor independent review of its own work.

## Fair incremental gates and shared integrity

If policy permits incremental ratcheting, compare against an identified trusted baseline with stable violation identities (rule, affected entity/scope), retaining multiplicity, not aggregate counts or shifting lines. Reject new/worsened violations including outside edited files; fixes elsewhere cannot offset them. Pin/reconcile baseline and check config after integration; validate that the gate rejects new violations, permits unchanged unrelated debt and cannot be bypassed by moves/renames. Record debt ownership as needed; never silently rebaseline. Final acceptance and mandatory global/security/shared-contract gates still apply.

A required shared integrity gate is not an incremental debt allowance. Never force a sync, merge, publish or dependent transition past its failed or inconclusive result just because the failure is elsewhere. Escalate promptly; orchestrator coordinates one baseline repair owner and prioritizes restoring shared integrity by critical-path impact (see coordination-safety). Diagnose environmental failures too; retain independent safe work while affected integration waits. Repair or obtain an authorized equivalent gate if defective. Allow a coordinated repair candidate to restore a red baseline only through the applicable gate; verify the integrated candidate and resulting shared revision, not merely a local fix. Do not weaken the gate or retroactively declare the failing revision accepted.

## Artifact fidelity and dependency-aware evidence

Verify the artifact others will consume: integrated revision, package, image or deployment, not just the worker's working copy. At integration boundaries check required inputs are actually included or reproducibly generated/provisioned, including ignored/untracked source, migrations, generated artifacts, dependency declarations, configuration and local-only paths. Use inexpensive manifest/diff/input checks when sufficient; use clean checkout/build/install or equivalent reconstruction for consequential integration/release or suspected drift, with declared prerequisites and authorized credentials where needed; never embed secrets in evidence. Avoid destructive cleanup of user files; a clean build alone is not full acceptance. Bind evidence to the exact relevant artifact and environment; distinguish local checks from shared reproducibility.

Identify cohesive work, prerequisites, assumptions, integration ownership and expected evidence using existing state. For expensive/risky transitions define readiness and failure responses; pipeline stable checks on ready independent work. On change/failure find earliest affected dependency; retain unaffected work/evidence. Invalidate evidence when relevant code, configuration, contract, inputs, environment or assumptions changed. Reverify affected units and integration; broaden when impact uncertain or full suite required. An unchanged local file does not establish unchanged integrated behavior.

## Security-triggered verification

Changes affecting identity, effective privilege, authentication, authorization, tenant/data isolation, secret handling, sandboxing or execution paths through protection require focused independent review even with passing tests or deferred general reviews. Workers surface actual/suspected changes promptly and in existing handoffs (see knowledge-and-communication); inspect risk-relevant changes independently rather than rely solely on disclosure. Review principal, effective permissions, data scope, trust boundaries and required defense-in-depth; application checks do not replace required database/underlying enforcement. Approved architectural changes still need proof against approved guarantees.

Test relevant allowed and denied cases with representative principals, cross-user/tenant access, direct/alternate paths and failure behavior where applicable. Verify required lower-layer enforcement directly; inspect secret exposure/access without disclosing secrets. Use authorized isolated environments/data, not real protected data or broad privileges for convenience. Supply independent reviewer authoritative requirements, affected artifacts and relevant evidence without anchoring conclusions. Resolve material findings and reverify before acceptance or dependent use relying on unverified protections/exposing resources. Contained authorized testing to establish guarantees may proceed. If independent review/essential checks are unavailable, disclose gap, leave claim unaccepted and restrict unsafe dependent use; continue independent safe work. Self-review/green component tests are not independent acceptance.

## Meaningful reviews and evidence maintenance

Define outcome, scope, authoritative criteria and stopping condition. Consolidate stable related reviews only if economical without delaying important feedback or compromising independence; security-triggered gates override batching. Reviewers identify defects, risks and unmet requirements, not invent process gates; separate optional suggestions from blockers. Repair and reverify affected claims/dependencies, reuse valid findings.

Mechanical evidence defects (e.g. stale checksum) can be corrected without new independent review only if trusted evidence independently establishes unchanged reviewed artifact, assumptions and attested claim, and policy permits. Recomputing a checksum alone does not establish this. If provenance, integrity, reviewed content or independence is uncertain, revalidate and obtain appropriate review. Never regenerate evidence instead of performing required checks. Stop when criteria met and material findings resolved; reviewer silence, exhaustion or absence is not approval. Escalate conflicting/unproductive review requirements, do not waive them.

## Evidence-driven repair

Capture expected/observed condition, artifact, actual diagnostics and execution outcome. Classify before changing implementation: a failed assertion differs from an interrupted, unavailable or inconclusive check. Correlate exit status/signals, OOM/heap diagnostics, timeouts, resource pressure and watchdog records; a code such as 134 or 143 alone is not proof of cause. Reassess authorized resource ceilings as workloads grow (see resource-governance); never bypass host safety. Rerun inconclusive required checks under valid conditions.

| Cause | Response |
| --- | --- |
| Transient external failure | Bounded safe retry/backoff or authorized fallback |
| Inference availability/quota/billing/credentials | Scope blocker; use eligible authorized capacity or wait for recovery conditions (see resource-governance) |
| Correlated independent failures | Shared control/dependency/environment diagnosis first; coordinate retries |
| Missing prerequisite/invalid environment/resource ceiling | Resolve prerequisite or safely adapt workload/allowance |
| Incorrect implementation | Targeted repair and affected verification |
| Incorrect check | Correct against original contract; validate check |
| Flawed assumption/design | Revisit decision and affected dependencies |
| Insufficient capability/context | Change tools, context, perspective, model or ownership |
| Ambiguity/missing authority | Resolve or escalate consequential uncertainty |
| Repeated failure without progress | Change strategy if justified or retain stable blocker |

Choose next action from evidence. Bound cumulative attempts, time and cost by risk, reversibility and progress across resumes, fallbacks and redispatch, including automatic attempts where observable; a model change or duplicate event does not reset budgets. Transient retries may follow backoff; persistent unavailability needs plausible recovery or eligible alternative. Coalesce blockers (see knowledge-and-communication). Preserve partial results, rerun discriminating/affected checks and add proportionate preventive controls for consequential repeatable defects.

## Delegated-run reconciliation

A failed attempt is not terminal failure; automatic resumes or surviving descendants may still write (see coordination-safety). On terminal failure promptly salvage, absorb locally, reassign or deliberately defer based on critical path, authority, capability, remaining inference and recovery cost. Advance safe independent work pending reconciliation or justified recovery; do not redispatch on duplicate events. If retries cannot be controlled, stop initiating futile work, use supported cancellation/pause or escalate; never assume termination.

A child terminating without a reliable report leaves an unverified candidate. After safe ownership reconciliation, establish changes, provenance, outstanding criteria and effects; preserve useful work and attributable valid evidence. Run outstanding canonical repository gates cheap-first where dependencies/policy permit (e.g. formatting, lint, build, tests; some linting requires compilation). Passing selected tests is not gate compliance. Repair and reverify affected scope, including the integrated artifact. Parent takeover does not waive independent review. Disclose unavailable required gates/review; leave affected claims unaccepted.

## Interruption and uncertain effects

Before repeating consequential/non-idempotent operations, determine actual prior effects, partial success and active work. Use native idempotency keys, transactions, status queries, checkpoints and reconciliation where appropriate. Persist necessary intent/outcome IDs without secrets. Reconcile ownership before retry; if uncertain, stop conflicting/irreversible actions and escalate. Preserve user changes and require authority for rollback/destructive cleanup. Recovery requires reconciled effects and evidence.
