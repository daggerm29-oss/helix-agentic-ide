# Helix — Agentic IDE

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Status: Experimental](https://img.shields.io/badge/status-experimental-orange.svg)
![Node.js 24](https://img.shields.io/badge/Node.js-24-339933)

**A local-first, agentic software development environment built around a shared coding engine.**

Helix explores how AI coding agents can work with real repositories, development tools, and verification workflows while keeping execution policies and user control explicit. Its TypeScript monorepo brings together a headless engine, command-line interface, browser workbench, Electron shell, and model-provider adapters.

> **Development status:** Experimental, pre-release software. The design documents describe the complete target architecture, not a claim that every feature is shipped. See [progress.md](progress.md) for the latest recorded evidence and outstanding gates.

## What's available today

The following components are present in the repository. Their presence does not establish complete acceptance, production readiness, or support on every operating system.

| Component | Current implementation or evidence |
| --- | --- |
| Agent engine | Runtime, context assembly, tool dispatch, event logging and replay modules |
| Model gateway | OpenAI and Gemini adapters with provider-conformance tests; live access depends on credentials and outstanding verification |
| Codebase intelligence | Indexing, graph, retrieval and Tree-sitter-related code and tests |
| Developer interfaces | CLI, engine-served browser workbench and Electron desktop shell |
| Execution controls | Policy, sandbox, approval-related and fail-closed regression coverage; isolation depends on host capabilities |
| Integrations | MCP client code, workspace and Git-related workflows, preview and developer-tool modules |
| Verification | Engine, CLI, desktop, provider and evaluation suites; GitHub Actions workflow definitions |

The repository's progress log records a previous local run of 166/166 engine tests and a 51/51 focused sandbox/conformance run. These are historical results, not a fresh verification of the current default branch. The M0 CI acceptance gate R0.8 remains open according to that log.

## Planned and incomplete work

- Finish foundation acceptance, including the outstanding manual CI gate and required runner/provider configuration.
- Complete the grounded single-agent MVP and remaining workbench and developer workflow requirements.
- Improve precision, efficiency, model routing and verification with the remaining M2 acceptance tests.
- Extend the platform toward parallel and background agents, team integrations, cloud workers and collaboration.

For authoritative task status and acceptance criteria, use the [roadmap](docs/roadmap.md), [plan](plan.md), [architecture](architecture.md) and [progress log](progress.md). Partial implementation is not the same as a completed requirement.

## Architecture

The following simplified diagram represents the engine-centered design and the principal modules in the codebase. Some capabilities within these boundaries are still being developed.

```mermaid
flowchart TB
    subgraph Interfaces
        CLI["CLI"]
        WB["Browser workbench"]
        Desktop["Electron shell"]
    end
    CLI --> RPC["Engine transport: stdio / WebSocket"]
    WB --> RPC
    Desktop --> RPC
    subgraph Engine["Helix Engine — trusted host"]
        RPC --> Agent["Agent runtime"]
        Agent --> Context["Context & codebase index"]
        Agent --> Models["Model gateway"]
        Agent --> Policy["Policy & tool dispatch"]
        Agent --> State["Workspace, events & verification"]
        Policy --> MCP["MCP integrations"]
        Policy --> Sandbox["Sandbox manager"]
    end
    Models --> Providers["OpenAI / Gemini adapters"]
    Sandbox --> Execution["Isolated workspace execution"]
```

The intended trust model separates host-side orchestration from untrusted workspace execution. Do not treat this diagram or the existence of sandbox tests as an independent security guarantee.

## Getting started

### Requirements

- Node.js 24 (the version used by the CI configuration)
- pnpm 12.3.4 (as declared in the root package metadata)
- Git
- A supported local environment; Linux containment tests additionally require the relevant sandbox tools and host capabilities
- Authorized model-provider credentials for live model use

### Install

Clone this repository using GitHub's **Code** menu, enter the checkout directory, then run:

```bash
pnpm install --frozen-lockfile
npx tsc -p tsconfig.helix.json
```

### Run the browser workbench

From the repository root:

```bash
node --disable-warning=ExperimentalWarning packages/engine/src/main.ts --ws 4100 --ui
```

Open the workbench URL printed by the engine. Keep authentication enabled and the service bound to the local machine. Follow the engine's token instructions. Never expose an unauthenticated engine to the public internet.

### CLI and desktop

On a compatible Unix-like host, the CLI entry point is `apps/cli/bin/helix`. Inspect the available commands in its source before running agent tasks.

To prepare and launch the desktop shell:

```bash
pnpm --filter @helix/desktop setup
pnpm --filter @helix/desktop start
```

Electron and sandbox prerequisites vary by platform. The browser workbench and desktop shell are under active development. These commands are derived from the repository's scripts and entry points; they have not been executed as part of this documentation update.

## Development and verification

| Command | Purpose |
| --- | --- |
| `npx tsc -p tsconfig.helix.json` | Helix TypeScript checks |
| `pnpm --filter @helix/engine test` | Engine test suite |
| `pnpm --filter @helix/cli test` | CLI tests |
| `pnpm --filter @helix/provider-conformance test` | Provider contract tests |
| `pnpm --filter @helix/desktop test` | Desktop tests (Electron prerequisites apply) |
| `node scripts/check-scope.mjs` | Scope consistency checks |
| `node scripts/progress.mjs` | Regenerate the progress dashboard |

The full engine suite requires suitable host containment tools for all sandbox backends. Refer to [CI configuration](.github/workflows/ci.yml) and the [progress log](progress.md) for environment requirements, known blockers and evidence. Do not substitute a smaller test for a required acceptance gate.

## Repository layout

```text
apps/cli/               Command-line client
packages/engine/        Core engine, workbench UI and tests
packages/desktop/       Electron shell and desktop tests
packages/protocol/      Shared transport and message contracts
packages/providers/     Model adapters and conformance checks
app/                    Next.js application
docs/                   Roadmap and engineering decisions
evals/                  Evaluation harnesses and recorded evidence
fixtures/               Development and test fixtures
scripts/                Verification and development utilities
```

## Contributing and security

Contributions are welcome, especially reproducible bug reports, focused tests, documentation and improvements tied to existing roadmap requirements.

- Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
- Follow [AGENTS.md](AGENTS.md) for AI-assisted engineering work.
- Read [SECURITY.md](SECURITY.md) before reporting security-sensitive issues.
- Keep API keys, tokens, private code and sensitive test data out of commits and issue reports.

## License

Original project code and documentation owned by the project are available under the [MIT License](LICENSE). Third-party dependencies, fixtures, assets, model outputs, trademarks and other material remain subject to their own terms. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the scope of this grant.

Helix is an independent project, not an official OpenAI or Google product.
