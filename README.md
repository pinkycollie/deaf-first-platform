# MBTQ Deaf-First Platform

[![CodeQL](https://github.com/pinkycollie/deaf-first-platform/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/pinkycollie/deaf-first-platform/actions/workflows/codeql.yml)
[![Semgrep](https://github.com/pinkycollie/deaf-first-platform/actions/workflows/semgrep.yml/badge.svg?branch=main)](https://github.com/pinkycollie/deaf-first-platform/actions/workflows/semgrep.yml)

The Deaf-First Platform is a modular ecosystem for accessible identity, communication, trust, automation, and governance. It is designed with Deaf users as the primary audience, not an accommodation layer added later.

## Platform Components

| Component           | Purpose                                                  | Location                                                         |
| ------------------- | -------------------------------------------------------- | ---------------------------------------------------------------- |
| Frontend            | Accessible React interface                               | [`frontend/`](frontend/)                                         |
| Backend             | Express API and webhook gateway                          | [`backend/`](backend/)                                           |
| DeafAUTH            | Identity, authentication, and authorization              | [`Services/deafauth/`](Services/deafauth/)                       |
| PinkSync            | Accessibility preferences and real-time synchronization  | [`Services/pinksync/`](Services/pinksync/)                       |
| FibonRose           | Trust and optimization services                          | [`Services/fibonrose/`](Services/fibonrose/)                     |
| Accessibility Nodes | Sign language, contrast, and simplification capabilities | [`Services/accessibility-nodes/`](Services/accessibility-nodes/) |
| 360Magicians        | AI agent and workflow services                           | [`ai/`](ai/)                                                     |
| DAO                 | Governance and community management specifications       | [`Services/dao/`](Services/dao/)                                 |

## OPA Policy Governance

Open Policy Agent (OPA) with Rego is the proposed policy decision layer for the ecosystem. It will evaluate operations across these domains:

| Domain        | Policy responsibility                           |
| ------------- | ----------------------------------------------- |
| Identity      | Resource access and delegated permissions       |
| Privacy       | Protected-data access and third-party transfers |
| Accessibility | Preservation of required accommodations         |
| Governance    | Lifecycle transitions and approval rules        |
| Engineering   | Security and infrastructure policy checks       |

MBTQ remains the authoritative system of record for governance, ownership, and lifecycle state. OPA evaluates requests and returns a decision; it does not replace the application or gateway that enforces the decision.

The recommended implementation order is:

1. DeafAUTH identity and authorization.
2. PinkSync privacy, accommodation delivery, consent, and data transfer.
3. MBTQ governance, approvals, and lifecycle transitions.
4. PinkFlow workflow execution permissions.
5. Pmaster-dev engineering and CI/CD policy checks.

### Example decision contract

```rego
package mbtq.pinksync

import rego.v1

default allow := false

allow if {
    input.actor.authenticated
    input.actor.user_id == input.resource.owner_id
    input.action == "read"
}

deny contains "Unauthorized protected data transfer" if {
    input.action == "transfer"
    input.resource.sensitivity == "protected"
    not input.destination.approved
}

require_approval if {
    input.action == "share"
    input.resource.contains_accommodation_data
}
```

Policy decisions should include the result, matching reason, and relevant policy metadata for audit review. Applications must enforce `allow`, `deny`, `require_approval`, and `monitor` outcomes in their own request paths.

### Proposed policy layout

```text
policies/
├── governance/
├── deafauth/
├── pinksync/
├── pinkflow/
├── pmaster/
├── data/
└── tests/
```

## Quick Start

Requirements:

- Node.js 20 or newer
- npm 10 or newer
- PostgreSQL for database-backed services
- Redis for synchronization features

```bash
npm install
cp .env.example .env
npm run build
npm run dev
```

Run individual workspaces:

```bash
npm run dev:frontend
npm run dev:backend
npm run dev:deafauth
npm run dev:pinksync
npm run dev:fibonrose
npm run dev:a11y
```

Docker Compose is available for the local deployment stack:

```bash
npm run docker:up
npm run docker:logs
npm run docker:down
```

## Repository Guides

- [`QUICKSTART.md`](QUICKSTART.md) - local development and MCP setup
- [`ARCHITECTURE.md`](ARCHITECTURE.md) - system design
- [`MCP-SERVERS.md`](MCP-SERVERS.md) - MCP tools and configuration
- [`DEPLOYMENT-RUNBOOK.md`](DEPLOYMENT-RUNBOOK.md) - deployment operations
- [`CONTRIBUTING.md`](CONTRIBUTING.md) - contribution workflow
- [`SECURITY.md`](SECURITY.md) - security policy
- [`.env.example`](.env.example) - environment variables

## Validation

```bash
npm test
npm run test:coverage
npm run lint
npm run type-check
npm run format:check
```

OpenAPI specifications are stored alongside their services. Use `npm run validate:openapi` and `npm run generate:sdk` when working on API contracts or generated clients.

## Contributing

Use an issue or pull request for proposed changes, keep policy rules in Rego with focused test cases, and preserve auditability across identity and accessibility decisions.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for repository guidelines.

## License

MIT. See [`LICENSE`](LICENSE).
