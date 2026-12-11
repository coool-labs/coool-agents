# Coool Agents

**Portable skills and tooling for modern coding agents.**

Coool Agents is a collection of focused, reusable Agent Skills for improving real-world coding-agent workflows.

Designed to work across:

- Codex
- Claude Code
- OpenCode
- GitHub Copilot
- other Agent Skills-compatible tools

## Install

The commands in this section are for users who choose to install skills. Installation and updates are user-managed setup operations, not part of skill execution. Review the source and security findings before installing, and choose the agents and installation scope you need.

Install skills directly from this repository:

```bash
npx skills add coool-labs/coool-agents
```

Install a specific skill:

```bash
npx skills add coool-labs/coool-agents --skill continuity
```

```bash
npx skills add coool-labs/coool-agents --skill adaptive-execution
```

By default, the Skills CLI installs at project scope unless configured otherwise. To make a skill available across projects, explicitly choose global installation:

```bash
npx skills add coool-labs/coool-agents --skill adaptive-execution --global
```

To install a skill for selected agents:

```bash
npx skills add coool-labs/coool-agents \
  --skill continuity \
  -a codex \
  -a claude-code \
  -a opencode \
  -a github-copilot
```

Use the same options with either skill.

## Update

Update a specific installed skill:

```bash
npx skills update continuity
```

```bash
npx skills update adaptive-execution
```

Or update all installed skills:

```bash
npx skills update
```

## Skills

### continuity

**Live cross-agent continuity for long-running coding tasks.**

`continuity` maintains a small repository-local checkpoint while an agent works, allowing another session or coding agent to recover after:

- quota limits;
- context loss;
- crashes;
- intentional agent switching.

> Handoff assumes you know you're about to stop.
> Continuity assumes you don't.

Documentation: [`skills/continuity`](./skills/continuity)

### adaptive-execution

**Better software. Less wasted intelligence.**

`adaptive-execution` helps coding agents choose how to work: when to reason, act, delegate, parallelize, reuse context, communicate, recover and verify. It draws on knowledge already present in capable models rather than prescribing a fixed workflow, aiming to reduce unnecessary work and coordination without compromising correctness.

Documentation: [`skills/adaptive-execution`](./skills/adaptive-execution)

## Compatibility

Skills in this repository target the open Agent Skills format and are designed to remain agent-agnostic wherever practical.

Individual capabilities may depend on the features available in each coding-agent harness.

Compatibility and any agent-specific limitations are documented with each skill.

## Repository structure

```text
coool-agents/
├── skills/
│   ├── adaptive-execution/
│   │   ├── README.md
│   │   └── SKILL.md
│   ├── continuity/
│   │   ├── README.md
│   │   └── SKILL.md
│   └── ...
├── packages/
│   └── ...
├── AGENTS.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

### `skills/`

Portable Agent Skills.

Each skill has its own directory containing at least:

```text
skills/<skill-name>/
├── README.md
└── SKILL.md
```

### `packages/`

Optional executable tooling or libraries used by skills.

Packages intended for npm publication use the `@coool` namespace.

Instruction-only skills do not require npm packages.

## Contributing

Contributions, ideas, and bug reports are welcome.

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for development guidelines.

## Coool Labs

Built by **Coool Labs**.

GitHub: `coool-labs`

npm: `@coool`

## License

See [`LICENSE`](./LICENSE).
