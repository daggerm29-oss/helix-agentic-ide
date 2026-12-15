# Security Policy

Helix is an experimental agentic development environment that can interact with repositories, tools, model providers and execution environments. It is not independently security-certified or ready for unrestricted production use.

## Supported versions

There are no declared long-term supported releases at present. Reports against the current default branch are most useful. A fix or response timeline is not guaranteed.

## Reporting a vulnerability

Prefer GitHub's **Security → Report a vulnerability** option if private vulnerability reporting has been enabled for the repository. If it is not available, open a public issue containing only a request for a private contact channel, without sensitive technical details or exploit material. Wait for the maintainer to provide a suitable private channel.

Include a concise description, affected commit or component, impact, safe reproduction steps, and suggested mitigation if known. Remove secrets, private source code, personal data and live tokens. Coordinate disclosure with the maintainer before publishing technical exploit details.

Do not test against systems, accounts or repositories you do not own or lack permission to assess.

## Security-sensitive areas

- Sandbox escape, isolation failure and unexpected host execution.
- Authorization or policy bypass, including unintended tool execution.
- MCP and external tool trust boundaries and prompt injection.
- Credential storage, logging, redaction and accidental disclosure.
- WebSocket/workbench authentication and network exposure.
- Untrusted dependencies, artifacts and code generation.

## Safe development and operation

Keep authentication enabled, bind development services locally and use least-privilege credentials. Do not use unauthenticated or wildcard-host development configurations outside an isolated test environment. Review commands, file changes and tool permissions before granting an agent access. Use a disposable workspace and avoid putting production credentials or sensitive data into experimental sessions.

Sandbox behavior depends on the platform and runtime; an unavailable isolation backend should not be treated as permission to run untrusted code on the host. Follow the project's security requirements and tests, including fail-closed behavior, and report any discrepancy.

## Disclosure

The maintainer should triage reproducible reports, coordinate fixes, and publish appropriately scoped advisories when warranted. This policy does not promise a particular response time or imply an active bug bounty.
