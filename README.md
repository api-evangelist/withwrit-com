# Writ

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Writ is permissions infrastructure for AI agents. Its scanner (pywrit on PyPI, writ-scan on npm, or a standalone binary) inspects Python, TypeScript, JavaScript and Go agent code, finds the writes an agent can make - refunds, permission changes, emails, deletes - and puts a gate in front of each one that returns ALLOW or DENY before the action runs, with every decision recorded in a tamper-evident audit log. Writ offers a hosted API, an MCP server, a GitHub App and an embeddable approval product for platforms.

**Areas:** Company · AI Agents · Authorization · Permissions · Audit Log · MCP · Developer Tools · Security

## Writ on APIs.io

Everything profiled for Writ is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/withwrit-com/](https://apis.io/providers/withwrit-com/)** — or go straight to one of the APIs or properties below.

### APIs (14)

- [Writ Account API](https://apis.io/apis/withwrit-com/withwrit-com-account-api/) — Key issuance, invites, and tenant identity.
- [Writ Agent API](https://apis.io/apis/withwrit-com/withwrit-com-agent-api/) — The portal agent. A conversational shell over the tenant's own management APIs. Every mutating tool call is checked against the tenant's policy under…
- [Writ Audit log API](https://apis.io/apis/withwrit-com/withwrit-com-audit-log-api/) — Receipts — reading, streaming, and verifying the tamper-evident chain.
- [Writ Badge API](https://apis.io/apis/withwrit-com/withwrit-com-badge-api/) — The dynamic README badge — prove your agent's writes are gated.
- [Writ Checks API](https://apis.io/apis/withwrit-com/withwrit-com-checks-api/) — The point-of-action decision — the core of Writ.
- [Writ Custom verbs API](https://apis.io/apis/withwrit-com/withwrit-com-custom-verbs-api/) — Tenant-specific verbs — the tenant's own domain language for policies and checks.
- [Writ Custom Verbs API](https://apis.io/apis/withwrit-com/withwrit-com-customverbs-api/) — Tenant-specific verbs — the tenant's own domain language for policies and checks.
- [Writ Enforcement API](https://apis.io/apis/withwrit-com/withwrit-com-enforcement-api/) — Credential vault, gated execution leases, and CI attestation manifests.
- [Writ GitHub App API](https://apis.io/apis/withwrit-com/withwrit-com-github-app-api/) — Install the Writ GitHub App on selected repositories. The app scans every push and pull request for ungated write-sites, posts a neutral check run, and…
- [Writ Git Hub App API](https://apis.io/apis/withwrit-com/withwrit-com-githubapp-api/) — Install the Writ GitHub App on selected repositories. The app scans every push and pull request for ungated write-sites, posts a neutral check run, and…
- [Writ Grants and approvals API](https://apis.io/apis/withwrit-com/withwrit-com-grants-and-approvals-api/) — Human sponsor approvals and the kill switch. Sponsor-token auth; the agent API key is not accepted. Over MCP these tools register only in a separate…
- [Writ Grants And Approvals API](https://apis.io/apis/withwrit-com/withwrit-com-grantsandapprovals-api/) — Human sponsor approvals and the kill switch. Sponsor-token auth; the agent API key is not accepted. Over MCP these tools register only in a separate…
- [Writ Policy API](https://apis.io/apis/withwrit-com/withwrit-com-policy-api/) — Read and update the tenant's verb policy — the tenant default plus per-environment (dev, staging, prod) overrides. Policy mutation is admin-only; agent…
- [Writ Principals API](https://apis.io/apis/withwrit-com/withwrit-com-principals-api/) — The tenant's identity directory — the teams, services, and agents API keys are issued to.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Withwrit Com Webhooks](https://apis.io/asyncapis/withwrit-com/withwrit-com-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Writ Agentic Access](https://apis.io/agentic-access/withwrit-com/withwrit-com-agentic-access/)

#### JSON Schema (7)

The data models the API reads and writes.

- [Agent_approveAPendingAgentAction_Response_200](https://apis.io/schemas/withwrit-com/withwrit-com-agent-approve-apending-agent-action-response-200/)
- [Agent_sendAMessageToThePortalAgent_Response_200](https://apis.io/schemas/withwrit-com/withwrit-com-agent-send-amessage-to-the-portal-agent-response-200/)
- [Enforcement_getTheLatestManifestAndDriftForARepo_Response_200](https://apis.io/schemas/withwrit-com/withwrit-com-enforcement-get-the-latest-manifest-and-drift-for-arepo-response-200/)
- [GitHub App_listGitHubInstallationsForTheTenant_Response_200](https://apis.io/schemas/withwrit-com/withwrit-com-git-hub-app-list-git-hub-installations-for-the-tenant-response-200/)
- [Request](https://apis.io/schemas/withwrit-com/withwrit-com-request/)
- [V1AgentActionsActionIdApprovePostRequestBodyContentApplicationJsonSchemaParams](https://apis.io/schemas/withwrit-com/withwrit-com-v1-agent-actions-action-id-approve-post-request-body-content-application-json-schema-params/)
- [V1ManifestsPostRequestBodyContentApplicationJsonSchemaManifest](https://apis.io/schemas/withwrit-com/withwrit-com-v1-manifests-post-request-body-content-application-json-schema-manifest/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Withwrit Com Context](https://apis.io/jsonld/withwrit-com/withwrit-com-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Writ Openapi Overlay](https://apis.io/overlays/withwrit-com/withwrit-com-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Writ API Rules](https://apis.io/rules/withwrit-com/withwrit-com-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Writ Authentication](https://apis.io/security/withwrit-com/withwrit-com-authentication/)
- [Writ Domain Security](https://apis.io/security/withwrit-com/withwrit-com-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Writ Plans Pricing](https://apis.io/plans/withwrit-com/withwrit-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Writ Rate Limits](https://apis.io/rate-limits/withwrit-com/withwrit-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://withwrit.com/)
- [Documentation](https://docs.withwrit.com/)
- [Getting started](https://docs.withwrit.com/quickstart)
- [API reference](https://docs.withwrit.com/api-reference)
- [Pricing](https://withwrit.com/#pricing)
- [Terms of service](https://withwrit.com/terms)
- [Privacy policy](https://withwrit.com/privacy)
- [GitHub](https://github.com/withwrit)

## API Evangelist rating

**Kin Score 65.6** — strong · rubric 0.45.0 · scored 2026-12-30

| Facet | Score |
|---|---|
| Discoverability | 86.7 |
| Contract quality | 73.1 |
| Contract governance | 35.6 |
| Operational transparency | 57.1 |
| Developer ergonomics | 64.5 |
| Access clarity | 61.7 |

**Agent readiness 58.0** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | half (partial credit) |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |
| Billing Self Service API | na |

**Regulatory alignment 26.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/withwrit-com/](https://apis.io/providers/withwrit-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Writ: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/withwrit-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
