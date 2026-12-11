# adaptive-execution

**Better software. Less wasted intelligence.**

`adaptive-execution` is a lightweight meta-skill that helps coding agents choose how to work: when to reason, act, delegate, parallelize, reuse context, communicate, recover and verify. It draws on knowledge already present in capable models rather than prescribing a fixed workflow, with the aim of reducing unnecessary work, token consumption and coordination without compromising correctness.

## Why?

Coding agents often know how to solve a problem but execute it inefficiently. They may overplan simple changes, delegate tightly coupled tasks, repeatedly explore the same code, lose valuable context or continue reviewing work that is already sufficiently verified.

Adaptive Execution provides concise decision principles that help agents recognize these situations and adjust their approach. It works with both single-agent and multi-agent workflows.

## Install

```bash
npx skills add coool-labs/coool-agents --skill adaptive-execution
```

To make it available across projects:

```bash
npx skills add coool-labs/coool-agents --skill adaptive-execution --global
```

To install it for selected coding agents:

```bash
npx skills add coool-labs/coool-agents \
  --skill adaptive-execution \
  -a codex \
  -a claude-code \
  -a opencode \
  -a github-copilot
```

## Update

```bash
npx skills update adaptive-execution
```

## Usage

Activate the skill in any task:

```text
Use adaptive-execution. Implement the feature described in docs/spec.md.
```

For agents with native goal support:

```text
/goal Use adaptive-execution. Implement docs/spec.md and satisfy its acceptance criteria.
```

For regular use, add this instruction to your global `AGENTS.md`, `CLAUDE.md` or equivalent agent instructions:

```text
Use adaptive-execution.
```

Simple tasks should remain simple. The skill does not require planning, delegation or additional artifacts when they would not help.

## Principles

- **Outcome first.** Optimize verified results, not activity or process.
- **Proportional reasoning.** Think deeply when it matters; otherwise act directly.
- **Delegation economics.** Delegate when the benefits outweigh the total overhead. Prioritize cohesive ownership and the critical path.
- **Context and perspectives.** Reuse valuable knowledge, isolate independent judgment and renew context when beneficial.
- **Efficient communication.** Share actionable information with affected agents and reference existing artifacts.
- **Recoverability.** Preserve costly progress and reconcile actual state before resuming.
- **Evidence over confidence.** Use reliable feedback, reuse valid evidence and stop when the required outcome is verified.
- **Adaptive execution.** Adjust to changing circumstances, available capabilities and resource constraints without unnecessary bureaucracy.
- **Compounding efficiency.** Turn recurring work into reusable tools, skills and shared knowledge when the investment pays off.

## Compatibility

Adaptive Execution targets the Agent Skills format. It is designed to work across compatible coding agents, including OpenCode, Codex, Claude Code and GitHub Copilot.

It complements existing skills and native features, including [Continuity](../continuity), model routing, compaction, task management and goals. It does not replace them.

Delegation, model selection, messaging, context renewal and budget enforcement depend on the capabilities of the underlying harness. Unsupported capabilities are not required. Skill activation also depends on the harness.

## License

See the [repository license](../../LICENSE).
