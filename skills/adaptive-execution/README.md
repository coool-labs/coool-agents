# Adaptive Execution

**Better software. Less wasted intelligence.**

A lightweight, harness-independent skill that helps AI coding agents work more effectively, from simple tasks to autonomous, multi-agent projects lasting days or weeks.

Rather than prescribing a workflow, Adaptive Execution helps agents make better execution decisions, reuse established solutions, protect resources, recover from failures and continuously improve.

## Why?

Coding agents are capable of solving complex problems, but they don't always choose the most effective way to work.

They delegate unnecessarily, miss opportunities for parallelism, repeat discoveries, waste context, overwhelm hardware, get stuck in unproductive loops and sometimes declare completion without sufficient evidence.

Adaptive Execution addresses these problems by activating the intelligence already present in models and providing reusable guidance for recurring execution challenges.

## What it does

- **Intelligent orchestration.** Choose when to reason, act, delegate, parallelize or reorganize work.
- **Context and token efficiency.** Preserve valuable knowledge, reduce redundant reasoning and minimize unnecessary communication.
- **Adaptive resource management.** Discover sustainable concurrency, monitor resource pressure and coordinate expensive workloads without overwhelming the host.
- **Sustained autonomous execution.** Maintain visibility, recoverable progress and continuous improvement throughout long-running goals.
- **Reliable completion.** Establish observable acceptance criteria, verify actual outcomes and repair failures without repeating unaffected work.
- **Compounding efficiency.** Turn recurring operations, discoveries and failures into reusable tools, knowledge and preventive checks.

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

## Design principles

- Optimize verified outcomes, not activity.
- Use the simplest effective execution strategy.
- Maximize sustainable throughput, not agent count.
- Prefer deterministic tooling over repeated inference.
- Reuse existing capabilities before creating new ones.
- Preserve progress and valid evidence.
- Improve continuously without unnecessary bureaucracy.

Adaptive Execution complements existing skills, task management, model routing, context compaction and continuity mechanisms rather than replacing them.

## Compatibility

Designed for coding agents supporting the Agent Skills standard, including single-agent and multi-agent harnesses.

The skill adapts to available capabilities. Resource enforcement, background supervision, scheduled reporting and automatic recovery depend on the underlying harness and execution environment.

## License

See the repository [LICENSE](../../LICENSE).