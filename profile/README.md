# allura

<p align="center">
  <img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-wordmark.png" alt="Allura wordmark" width="360">
</p>

<p align="center"><strong>Memory that shows its work.</strong></p>

Your support team changed its return window from 14 days to 30. Which answer will its AI assistant give? Allura Memory keeps the source, records the wording a second teammate approves, and lets assistants authorized to search that workspace find the current policy.

**[Follow the return-policy review](https://github.com/Allura-Ecosystem/Allura_Memory#why-choose-allura)**

Allura Memory is a self-hosted local beta. Developers can [set up a source checkout](https://github.com/Allura-Ecosystem/Allura_Memory#for-developers) or [check what is ready to run](https://github.com/Allura-Ecosystem/Allura_Memory#project-status).

<p align="center">
  <img src="https://raw.githubusercontent.com/Allura-Ecosystem/Allura_Memory/main/public/readme/allura-memory-flow.png" alt="A teammate saves the source. Another person reviews the change. Only after approval can an assistant with search permission retrieve that version as approved knowledge. Earlier versions stay in the history." width="480">
</p>

[View the detailed governance diagram](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-governance-flow-diagram-v1.png)

---

## How the ecosystem works

[![Cowork coordinates handoffs, Durham develops brands and RAM builds software. The runtime supplies tools and permissions. Memory access is optional.](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-workflows.svg)](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-workflows.svg)

Choose [Allura Cowork](https://github.com/Allura-Ecosystem/allura-plugins#catalog) to coordinate a handoff, Team RAM for software or Team Durham for brand work. Each can use Allura Memory with an authorized project connection.

### Team RAM — AI engineering workforce

[![Agree on a test, implement the change with one owner, then review and test it. Report failures and untested areas alongside passing results.](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/team-ram-workflow.svg)](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/team-ram-workflow.svg)

[Team RAM](https://github.com/Allura-Ecosystem/allura-team-ram) helps you define what a change should do, build it and see which checks ran. The handoff includes open risks.

### Team Durham — AI design & brand workforce

[![Agree on the audience and positioning, create copy and visuals, then review the kit independently. Creators fix issues before a person authorizes sharing.](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/team-durham-workflow.svg)](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/team-durham-workflow.svg)

[Team Durham](https://github.com/Allura-Ecosystem/team-durham) turns an approved brief into copy, visual direction and a brand kit. An independent reviewer identifies problems and the creators make corrections.

### One task across the Allura workforce

[![Example of a 14-day return window changing to 30 days. Durham updates the notice, RAM tests the new deadline and a person reviews both before release.](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/returns-page-example.svg)](https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/returns-page-example.svg)

Suppose your team approves a 30-day return window. Durham makes the new deadline clear to shoppers. RAM checks that the page accepts a return on day 30 and rejects one on day 31. A person reviews the wording and behavior before release.

---

## Start with the source of truth

[Allura Memory](https://github.com/Allura-Ecosystem/Allura_Memory) is the public product repository. Its [developer guide](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/DEVELOPMENT.md#follow-a-change-through-the-code) links the dashboard, service, tests, and database migrations to their source files. The [60-second dashboard walkthrough](https://github.com/Allura-Ecosystem/Allura-ecosystem/blob/main/docs/return-policy-walkthrough.md) shows an independent review, the approved search result, and the earlier policy in the version history.

## How Allura handles memory

| Stage | What happens to the return policy |
| --- | --- |
| Capture | A teammate saves the updated handbook wording as evidence. |
| Review | A second person checks the proposal against that source and can approve it or ask for changes. |
| Retrieve | An assistant authorized to search the workspace can look up the approved 30-day rule. |
| Inspect history | A reviewer can trace the change back to the earlier 14-day rule. |

<sub>The evidence model in six plain-language visuals — conceptual patterns the ecosystem implements, not a live system.</sub>

|  |  |
| --- | --- |
| <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-every-action-leaves-proof-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-every-action-leaves-proof-v1.png" alt="Source, review, and result stay connected to a durable evidence record." width="300" /></a><br/><sub><strong>Every action leaves proof</strong></sub> | <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-access-has-boundaries-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-access-has-boundaries-v1.png" alt="Two labeled workspaces on either side of a policy boundary; private work stays in its own workspace." width="300" /></a><br/><sub><strong>Access has boundaries</strong></sub> |
| <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-people-review-important-changes-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-people-review-important-changes-v1.png" alt="A proposal passes a policy check, then a person reviews it before it is approved or queued." width="300" /></a><br/><sub><strong>People review important changes</strong></sub> | <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-memory-keeps-its-history-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-memory-keeps-its-history-v1.png" alt="New versions supersede old ones while append-only evidence and traceable change stay in place." width="300" /></a><br/><sub><strong>Memory keeps its history</strong></sub> |
| <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-test-before-release-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-test-before-release-v1.png" alt="Scenario, run, evidence, and review loop into a confident release." width="300" /></a><br/><sub><strong>Test before release</strong></sub> | <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-an-answer-can-show-its-work-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-an-answer-can-show-its-work-v1.png" alt="An answer stays attached to its source, approved memory, and decision record." width="300" /></a><br/><sub><strong>An answer can show its work</strong></sub> |

## Product surfaces

| Surface | Role |
| --- | --- |
| **Allura Memory** | Stores source evidence, review decisions, and version history. |
| **Web dashboard** | Lets people inspect sources, review proposals, and trace changes. |
| **TypeScript SDK, CLI, and MCP** | Let authorized applications and assistants work with memory in their workspace. |

[Explore the dashboard and client features](https://github.com/Allura-Ecosystem/Allura_Memory#what-you-can-do).

## Sakura Marginalia and the Bumblebee integration

[Sakura Marginalia](https://github.com/Allura-Ecosystem/bumblebee) is the report-review plugin installed as `bumblebee`. Give it an existing scan or audit and it explains the findings and their evidence. The diagrams below describe the separate, optional server integration in Allura Memory.

|  |  |
| --- | --- |
| <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-scan-to-trusted-exposure-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-scan-to-trusted-exposure-v1.png" alt="From scan to trusted exposure: a developer endpoint is scanned by the pinned Bumblebee scanner, results pass lease issuance, secure ingest, validation, and promotion or hold, and exposure recomputation feeds a governed response back to the developer endpoint." width="300" /></a><br/><sub><strong>From scan to trusted exposure</strong></sub> | <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-zero-trust-by-design-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-zero-trust-by-design-v1.png" alt="Zero trust by design: pinned scanner, least-privilege credentials, source-bound lease, HTTPS-only ingest, schema and scope checks, and fail-closed processing. The scanner reports. The server verifies." width="300" /></a><br/><sub><strong>Zero trust by design</strong></sub> |
| <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-role-based-access-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-role-based-access-v1.png" alt="Role-based access and scoped authority: a principal with role and permission, source binding, and a scan lease with a short-lived ingest token reaches an allowed action inside a tenant and workspace scope, or access is blocked." width="300" /></a><br/><sub><strong>Role-based access and scoped authority</strong></sub> | <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-vulnerability-proves-itself-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-vulnerability-proves-itself-v1.png" alt="A vulnerability has to prove itself: a scanner finding becomes a trusted exposure only after the installed package, matching version, and bound advisory catalog are all verified." width="300" /></a><br/><sub><strong>A vulnerability has to prove itself</strong></sub> |
| <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-trusted-inventory-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-trusted-inventory-v1.png" alt="Bad scans never replace good inventory: complete, bound, consistent scans promote into the trusted inventory; partial or conflicting scans are held as evidence only." width="300" /></a><br/><sub><strong>Bad scans never replace good inventory</strong></sub> | <a href="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-governance-layer-v1.png"><img src="https://raw.githubusercontent.com/Allura-Ecosystem/.github/main/assets/allura-bumblebee-governance-layer-v1.png" alt="Bumblebee runs on the Allura governance layer: identity, RBAC, and tenant isolation on one side; audit evidence, telemetry, and policy gates on the other." width="300" /></a><br/><sub><strong>Bumblebee runs on the governance layer</strong></sub> |

[Read the server integration reference](https://github.com/Allura-Ecosystem/bumblebee#server-integration-reference) for the scanner, ingestion checks, and deployment prerequisites.

## Principles we build around

- Evidence before completion claims.
- Human approval before governed promotion.
- Provenance before reuse.
- Tenant boundaries before retrieval.
- Explicit degraded or unknown states.
- Reproducible verification for public claims.

## The ecosystem

GitHub may display other public repositories owned by this organization. Some are supporting experiments, delivery harnesses, or reserved namespaces; visibility does not make them equal parts of the Allura product.

| Repository | Role |
| --- | --- |
| [`Allura_Memory`](https://github.com/Allura-Ecosystem/Allura_Memory) | Self-hosted memory engine, dashboard, and clients |
| [`allura-team-ram`](https://github.com/Allura-Ecosystem/allura-team-ram) | Canonical governed multi-agent software-delivery harness for OpenCode, Claude Code, and Codex |
| [`team-durham`](https://github.com/Allura-Ecosystem/team-durham) | Canonical governed multi-agent brand-production harness for strategy, design, accessibility, evidence, and QA |
| [`bumblebee`](https://github.com/Allura-Ecosystem/bumblebee) | Sakura Marginalia, the plugin for reviewing scan and audit reports |
| [`allura-plugins`](https://github.com/Allura-Ecosystem/allura-plugins) | Installation catalog and pinned generated exports from the standalone canonical repositories |
| [`Allura-ecosystem`](https://github.com/Allura-Ecosystem/Allura-ecosystem) | Ecosystem map, governance policies, enforcement plugin, and architecture index |

---

Allura is memory that shows its work. Its public claims should do the same.
