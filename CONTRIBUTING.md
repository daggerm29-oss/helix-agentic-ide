# Contributing to Helix

Thank you for your interest in improving Helix. The project is experimental and follows an evidence-driven development roadmap.

## Before you start

1. Read [README.md](README.md), [progress.md](progress.md), and [AGENTS.md](AGENTS.md).
2. Check [docs/roadmap.md](docs/roadmap.md) for the relevant task and its acceptance criteria.
3. Read the relevant requirements in [plan.md](plan.md) and design sections in [architecture.md](architecture.md). The plan defines scope; the architecture defines the target design.

For substantial new features or scope changes, discuss the proposal with the maintainer before implementing it. Do not change or waive acceptance criteria without explicit maintainer approval.

## Development setup

Use Node.js 24 and the pnpm version declared in the root package metadata.

```bash
pnpm install --frozen-lockfile
npx tsc -p tsconfig.helix.json
```

Follow the documented host requirements for sandbox, browser and desktop tests. Keep credentials in local environment configuration, never in Git.

## Pull requests

- Work in a focused branch; preserve any existing milestone/session workflow described in AGENTS.md.
- Keep changes small and clearly explain the motivation, implementation and any limitations.
- Include the roadmap task or requirement IDs when relevant.
- Add or update tests for changed behavior; run the applicable focused tests and typecheck.
- Provide exact commands and observed results, including failures, skipped tests and unavailable environments.
- Do not claim a task, requirement or milestone is complete until its actual acceptance criteria are met.
- Do not merge your own PR; maintainers review and merge.

Documentation-only contributions should keep links and commands accurate and should not change roadmap status or acceptance evidence.

## Review checklist

- [ ] Scope is clearly described.
- [ ] Tests and typecheck results are reported honestly.
- [ ] Security and privacy implications are considered.
- [ ] No credentials, private data or proprietary code are included.
- [ ] Third-party code and assets have compatible terms and required attribution.
- [ ] Documentation reflects implemented behavior separately from planned work.

## Reporting issues

Include the operating system, Node/pnpm versions, relevant commit, minimal reproduction, expected and actual behavior, and sanitized logs. For vulnerabilities, follow [SECURITY.md](SECURITY.md) instead of posting exploit details publicly.

## Conduct and licensing

Treat participants respectfully and review ideas on their merits. By submitting a contribution intended for inclusion, you agree to license your original contribution under the project's MIT license and confirm that you have the rights to submit it. Identify any third-party material and its license in the pull request.
