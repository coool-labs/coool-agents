# Adaptive Execution

**Better software. Less wasted intelligence.**

A lightweight, harness-independent skill that helps AI coding agents work more effectively, from simple tasks to autonomous, multi-agent projects lasting days or weeks.

Rather than prescribing a workflow, Adaptive Execution helps agents make better execution decisions, reuse established solutions, protect resources, recover from failures and continuously improve.

## Why?

Coding agents are capable of solving complex problems, but they don't always choose the most effective way to work.

They delegate unnecessarily, miss opportunities for parallelism, repeat discoveries, waste context, overwhelm hardware, get stuck in unproductive loops and sometimes declare completion without sufficient evidence.

Adaptive Execution addresses these problems by activating the intelligence already present in models and providing reusable guidance for recurring execution challenges.

## What it does

- **Intelligent orchestration.** Dynamically decide when to reason, act, delegate, parallelize or reorganize work.
- **Execution economics.** Eliminate unnecessary work, challenge inefficient methodologies and prevent governance from becoming a delivery bottleneck.
- **Context and token efficiency.** Optimize context retention, reduce redundant reasoning and minimize coordination overhead.
- **Resource-aware execution.** Discover sustainable concurrency, coordinate expensive workloads and protect host and inference capacity.
- **Sustained autonomy.** Maintain recoverable progress, provide periodic status reports and continuously improve execution throughout long-running goals.
- **Resilient delegation.** Recover interrupted work, contain failures, avoid futile retries and adapt to available models, quotas and resources.
- **Reliable completion.** Prioritize working integrated capabilities, verify actual deliverables and preserve valid evidence during recovery.
- **Compounding efficiency.** Turn recurring operations, discoveries and failures into reusable capabilities and preventive checks.

## Installation and updates

See the [installation](../../README.md#install) and [update](../../README.md#update) instructions in the repository README.

No additional services, plugins or dependencies are required.

## Usage

Ask your agent to use the skill:

```text
Use adaptive-execution. Implement the feature described in docs/spec.md.
```

For harnesses supporting persistent goals:

```text
/goal Use adaptive-execution. Implement docs/spec.md and satisfy its acceptance criteria.
```

To use it by default, add the following to your global agent instructions:

```text
Use adaptive-execution.
```

The skill adapts its guidance to the complexity, duration and resource requirements of the task.

## How it works

Adaptive Execution combines lightweight decision principles with selectively loaded recipes.

| Recipe | Purpose |
|---|---|
| [Resource governance](references/resource-governance.md) | Hardware monitoring, adaptive concurrency, workload scheduling and watchdogs |
| [Coordination safety](references/coordination-safety.md) | Ownership, resource reservations and deadlock prevention |
| [Sustained execution](references/sustained-execution.md) | Progress reporting, telemetry and continuous improvement |
| [Verification and recovery](references/verification-and-recovery.md) | Acceptance criteria, targeted repair, dependency-aware verification and regression prevention |
| [Knowledge and communication](references/knowledge-and-communication.md) | Efficient collaboration, context management and reusable capabilities |

Agents consult relevant recipes before reinventing equivalent mechanisms. Simple tasks remain lightweight; complex goals receive deeper guidance when needed.

The principles and recipes are continuously refined using lessons from real autonomous, multi-agent development projects lasting days or weeks. New guidance is consolidated wherever possible to keep context overhead low.

## Design philosophy

- Optimize verified outcomes, not activity.
- Use the simplest effective strategy.
- Deliver meaningful working capabilities early.
- Maximize sustainable throughput, not agent count.
- Eliminate unnecessary work before automating it.
- Prefer deterministic tooling over repeated inference.
- Reuse established solutions before inventing new ones.
- Contain failures without losing valuable progress.
- Preserve quality, security and required verification.
- Improve continuously without unnecessary bureaucracy.

Adaptive Execution complements existing skills, task management, model routing, context compaction and continuity mechanisms rather than replacing them.

## Compatibility

Designed for coding agents supporting the Agent Skills standard, including single-agent and multi-agent harnesses.

Adaptive Execution is harness, model, provider and plugin independent. It discovers and leverages existing capabilities rather than replacing or competing with them.

It complements native and plugin-based orchestration, model routing, quota management, task management, context compaction and continuity mechanisms.

Resource enforcement, independent supervision, scheduled reporting and automatic recovery depend on the capabilities of the underlying environment.

No additional services, plugins or dependencies are required.

## License

See the repository [LICENSE](../../LICENSE).