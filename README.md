# GrowthBook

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

GrowthBook is an open source feature flagging and experimentation platform with a warehouse-native statistics engine. It enables product teams to ship features confidently by allowing them to run A/B tests, target releases, and analyze results using data they own. The platform offers a robust API for managing flags, experiments, and metrics, and integrates with modern data warehouses for real‑time analytics.

**Areas:** Feature Flags · Experimentation · Open Source · A/B Testing · Analytics

## GrowthBook on APIs.io

Everything profiled for GrowthBook is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/growthbook/](https://apis.io/providers/growthbook/)** — or go straight to one of the APIs or properties below.

### APIs (51)

- [GrowthBook AnalyticsExplorations API](https://apis.io/apis/growthbook/growthbook-analyticsexplorations-api/) — The AnalyticsExplorations API from GrowthBook — 3 operation(s) for analyticsexplorations.
- [GrowthBook Archetypes API](https://apis.io/apis/growthbook/growthbook-archetypes-api/) — Archetypes allow you to simulate the result of targeting rules on pre-set user attributes
- [GrowthBook Attributes API](https://apis.io/apis/growthbook/growthbook-attributes-api/) — Used when targeting feature flags and experiments.
- [GrowthBook Code References API](https://apis.io/apis/growthbook/growthbook-code-references-api/) — Intended for use with our code reference CI utility, [`gb-find-code-refs`](https://github.com/growthbook/gb-find-code-refs).
- [GrowthBook Dashboards API](https://apis.io/apis/growthbook/growthbook-dashboards-api/) — The Dashboards API from GrowthBook — 3 operation(s) for dashboards.
- [GrowthBook Data Sources API](https://apis.io/apis/growthbook/growthbook-data-sources-api/) — How GrowthBook connects and queries your data, including cached database schema metadata (information schemas) for tables and columns.
- [GrowthBook Dimensions API](https://apis.io/apis/growthbook/growthbook-dimensions-api/) — Dimensions used during experiment analysis
- [GrowthBook Environments API](https://apis.io/apis/growthbook/growthbook-environments-api/) — GrowthBook comes with one environment by default (production), but you can add as many as you need. When used with feature flags, you can enable/disable…
- [GrowthBook Experiments API](https://apis.io/apis/growthbook/growthbook-experiments-api/) — Experiments (A/B Tests)
- [GrowthBook Fact Metrics API](https://apis.io/apis/growthbook/growthbook-fact-metrics-api/) — Fact Metrics are metrics built on top of Fact Table definitions
- [GrowthBook Fact Tables API](https://apis.io/apis/growthbook/growthbook-fact-tables-api/) — Fact Tables describe the shape of your data warehouse tables
- [GrowthBook Feature Revisions API](https://apis.io/apis/growthbook/growthbook-feature-revisions-api/) — Draft revisions for feature flags, including rules, scheduling, and approval workflows. **These are v1 endpoints.** New integrations should use the v2…
- [GrowthBook Feature Revisions V2 API](https://apis.io/apis/growthbook/growthbook-feature-revisions-v2-api/) — Draft revisions for feature flags, including rules, scheduling, and approval workflows. Revision `rules` is a flat array with per-rule scope fields.
- [GrowthBook Features API](https://apis.io/apis/growthbook/growthbook-features-api/) — Control your feature flags programatically. **These are v1 endpoints.** New integrations should use the v2 Feature Flags endpoints, which expose a unified…
- [GrowthBook Features V2 API](https://apis.io/apis/growthbook/growthbook-features-v2-api/) — Control your feature flags programatically. Rules are returned as a unified top-level array; each rule carries `allEnvironments` / `environments` scope…
- [GrowthBook Members API](https://apis.io/apis/growthbook/growthbook-members-api/) — Members are users who have been invited to an organization.
- [GrowthBook Metrics API](https://apis.io/apis/growthbook/growthbook-metrics-api/) — Metrics used as goals and guardrails for experiments
- [GrowthBook Namespaces API](https://apis.io/apis/growthbook/growthbook-namespaces-api/) — Namespaces partition your user population into buckets so that experiments using the same hash attribute do not overlap unintentionally. Each namespace…
- [GrowthBook Organizations API](https://apis.io/apis/growthbook/growthbook-organizations-api/) — Organizations are used for multi-org deployments where different teams can run their own isolated feature flags and experiments. These endpoints are only…
- [GrowthBook Projects API](https://apis.io/apis/growthbook/growthbook-projects-api/) — Projects are used to organize your feature flags and experiments
- [GrowthBook Queries API](https://apis.io/apis/growthbook/growthbook-queries-api/) — Retrieve queries used in experiments to calculate results.
- [GrowthBook Ramp Schedules API](https://apis.io/apis/growthbook/growthbook-ramp-schedules-api/) — Multi-step rollout schedules that gradually ramp feature rule changes over time, with support for interval, approval, and scheduled triggers.
- [GrowthBook RampScheduleTemplates API](https://apis.io/apis/growthbook/growthbook-rampscheduletemplates-api/) — Reusable step configurations for ramp schedules.
- [GrowthBook Saved Groups API](https://apis.io/apis/growthbook/growthbook-saved-groups-api/) — Defined sets of attribute values which can be used with feature rules for targeting features at particular users.
- [GrowthBook SDK Connections API](https://apis.io/apis/growthbook/growthbook-sdk-connections-api/) — Client keys and settings for connecting SDKs to a GrowthBook instance
- [GrowthBook Sdk Payload API](https://apis.io/apis/growthbook/growthbook-sdk-payload-api/) — The Sdk Payload API from GrowthBook — 1 operation(s) for sdk payload.
- [GrowthBook Segments API](https://apis.io/apis/growthbook/growthbook-segments-api/) — Segments used during experiment analysis
- [GrowthBook Settings API](https://apis.io/apis/growthbook/growthbook-settings-api/) — Get the organization settings.
- [GrowthBook Snapshots API](https://apis.io/apis/growthbook/growthbook-snapshots-api/) — Experiment Snapshots (the individual updates of an experiment)
- [GrowthBook Teams API](https://apis.io/apis/growthbook/growthbook-teams-api/) — The Teams API from GrowthBook — 3 operation(s) for teams.
- [GrowthBook Transform Copy API](https://apis.io/apis/growthbook/growthbook-transform-copy-api/) — The Transform Copy API from GrowthBook — 1 operation(s) for transform copy.
- [GrowthBook Usage API](https://apis.io/apis/growthbook/growthbook-usage-api/) — Usage information for metrics in experiments.
- [GrowthBook Visual Changesets API](https://apis.io/apis/growthbook/growthbook-visual-changesets-api/) — Groups of visual changes made by the visual editor to a single page
- [GrowthBook Auto Runs API](https://apis.io/apis/growthbook/growthbook-autoruns-api/) — The AutoRuns API from GrowthBook — 3 operation(s) for autoruns.
- [GrowthBook Config Revisions API](https://apis.io/apis/growthbook/growthbook-config-revisions-api/) — **Beta** — these endpoints are new and may change in backwards-incompatible ways. Draft revisions for configs, including value and schema edits, schema…
- [GrowthBook Configs API](https://apis.io/apis/growthbook/growthbook-configs-api/) — **Beta** — these endpoints are new and may change in backwards-incompatible ways. Reusable, typed, inheritable JSON objects referenced from feature flag…
- [GrowthBook Constant Revisions API](https://apis.io/apis/growthbook/growthbook-constant-revisions-api/) — **Beta** — these endpoints are new and may change in backwards-incompatible ways. Draft revisions for constants, including pending changes, approvals, and…
- [GrowthBook Constants API](https://apis.io/apis/growthbook/growthbook-constants-api/) — **Beta** — these endpoints are new and may change in backwards-incompatible ways. Reusable named values referenced from feature flag values as `@const:key`…
- [GrowthBook Contextual Bandit Queries API](https://apis.io/apis/growthbook/growthbook-contextualbanditqueries-api/) — The ContextualBanditQueries API from GrowthBook — 2 operation(s) for contextualbanditqueries.
- [GrowthBook Contextual Bandits API](https://apis.io/apis/growthbook/growthbook-contextualbandits-api/) — The ContextualBandits API from GrowthBook — 15 operation(s) for contextualbandits.
- [GrowthBook Custom Hooks API](https://apis.io/apis/growthbook/growthbook-custom-hooks-api/) — Sandboxed JavaScript validation hooks that run when features, configs, or their revisions are saved or published. Throwing an Error blocks the save;…
- [GrowthBook Holdouts API](https://apis.io/apis/growthbook/growthbook-holdouts-api/) — Hold a share of traffic out of all experiments to measure their combined effect.
- [GrowthBook Learnings API](https://apis.io/apis/growthbook/growthbook-learnings-api/) — Saved learnings captured across experiments, including AI-discovered patterns.
- [GrowthBook Meta API](https://apis.io/apis/growthbook/growthbook-meta-api/) — Server metadata, including the running build's version and commit for version-skew checks.
- [GrowthBook Populations API](https://apis.io/apis/growthbook/growthbook-populations-api/) — **Beta** — these endpoints are new and may change in backwards-incompatible ways. Populations define a set of units by the steps they must complete, such as…
- [GrowthBook Releases API](https://apis.io/apis/growthbook/growthbook-releases-api/) — **Beta** — these endpoints are new and may change in backwards-incompatible ways. Coordinated multi-entity publishing: publish a set of revisions across…
- [GrowthBook Reports API](https://apis.io/apis/growthbook/growthbook-reports-api/) — Custom analysis reports built on top of experiment snapshots. Reports let you re-run analysis with different metrics, date ranges, stats engines, and other…
- [GrowthBook Saved Group Revisions API](https://apis.io/apis/growthbook/growthbook-saved-group-revisions-api/) — Draft revisions for saved groups, including pending changes, approvals, and lifecycle (publish, discard, revert). Most callers can interact with these…
- [GrowthBook Custom Fields API](https://apis.io/apis/growthbook/growthbook-custom-fields-api/) — The Custom Fields API from GrowthBook, for custom fields.
- [GrowthBook Experiment Templates API](https://apis.io/apis/growthbook/growthbook-experiment-templates-api/) — The Experiment Templates API from GrowthBook, for experiment templates.
- [GrowthBook Metric Groups API](https://apis.io/apis/growthbook/growthbook-metric-groups-api/) — The Metric Groups API from GrowthBook, for metric groups.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [growthbook](https://apis.io/servers/growthbook/growthbook/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [GrowthBook Agentic Access](https://apis.io/agentic-access/growthbook/growthbook-agentic-access/)

#### JSON Schema (112)

The data models the API reads and writes.

- [AggregatedFactTable](https://apis.io/schemas/growthbook/growthbook-aggregated-fact-table/)
- [AggregatedTableRun](https://apis.io/schemas/growthbook/growthbook-aggregated-table-run/)
- [AggregatedTableRunSummary](https://apis.io/schemas/growthbook/growthbook-aggregated-table-run-summary/)
- [AnalyticsExploration](https://apis.io/schemas/growthbook/growthbook-analytics-exploration/)
- [approvalFlows](https://apis.io/schemas/growthbook/growthbook-approval-flows/)
- [Archetype](https://apis.io/schemas/growthbook/growthbook-archetype/)
- [artifacts](https://apis.io/schemas/growthbook/growthbook-artifacts/)
- [Attribute](https://apis.io/schemas/growthbook/growthbook-attribute/)
- [AutoRun](https://apis.io/schemas/growthbook/growthbook-auto-run/)
- [bypassedGates](https://apis.io/schemas/growthbook/growthbook-bypassed-gates/)
- [checklistItems](https://apis.io/schemas/growthbook/growthbook-checklist-items/)
- [checks](https://apis.io/schemas/growthbook/growthbook-checks/)
- [CodeRef](https://apis.io/schemas/growthbook/growthbook-code-ref/)
- [columns](https://apis.io/schemas/growthbook/growthbook-columns/)
- [Config](https://apis.io/schemas/growthbook/growthbook-config/)
- [ConfigRevision](https://apis.io/schemas/growthbook/growthbook-config-revision/)
- [ConfigSchemaSource](https://apis.io/schemas/growthbook/growthbook-config-schema-source/)
- [ConfigSchemaWarning](https://apis.io/schemas/growthbook/growthbook-config-schema-warning/)
- [Confirmation](https://apis.io/schemas/growthbook/growthbook-confirmation/)
- [conflicts](https://apis.io/schemas/growthbook/growthbook-conflicts/)
- [Constant](https://apis.io/schemas/growthbook/growthbook-constant/)
- [ConstantRevision](https://apis.io/schemas/growthbook/growthbook-constant-revision/)
- [ConstantRevisionRef](https://apis.io/schemas/growthbook/growthbook-constant-revision-ref/)
- [constants](https://apis.io/schemas/growthbook/growthbook-constants/)
- [ContextualBandit](https://apis.io/schemas/growthbook/growthbook-contextual-bandit/)
- …and 87 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Growthbook Context](https://apis.io/jsonld/growthbook/growthbook-context/)

#### Collections (36)

Postman and Open Collection request collections.

- [GrowthBook REST AnalyticsExplorations API](https://apis.io/collections/growthbook/open-growthbook-analyticsexplorations-api/)
- [GrowthBook REST AnalyticsExplorations archetypes API](https://apis.io/collections/growthbook/open-growthbook-archetypes-api/)
- [GrowthBook REST AnalyticsExplorations attributes API](https://apis.io/collections/growthbook/open-growthbook-attributes-api/)
- [GrowthBook REST AnalyticsExplorations code-references API](https://apis.io/collections/growthbook/open-growthbook-code-references-api/)
- [GrowthBook REST AnalyticsExplorations CustomFields API](https://apis.io/collections/growthbook/open-growthbook-customfields-api/)
- [GrowthBook REST AnalyticsExplorations Dashboards API](https://apis.io/collections/growthbook/open-growthbook-dashboards-api/)
- [GrowthBook REST AnalyticsExplorations data-sources API](https://apis.io/collections/growthbook/open-growthbook-data-sources-api/)
- [GrowthBook REST AnalyticsExplorations dimensions API](https://apis.io/collections/growthbook/open-growthbook-dimensions-api/)
- [GrowthBook REST AnalyticsExplorations environments API](https://apis.io/collections/growthbook/open-growthbook-environments-api/)
- [GrowthBook REST AnalyticsExplorations experiments API](https://apis.io/collections/growthbook/open-growthbook-experiments-api/)
- [GrowthBook REST AnalyticsExplorations ExperimentTemplates API](https://apis.io/collections/growthbook/open-growthbook-experimenttemplates-api/)
- [GrowthBook REST AnalyticsExplorations fact-metrics API](https://apis.io/collections/growthbook/open-growthbook-fact-metrics-api/)
- [GrowthBook REST AnalyticsExplorations fact-tables API](https://apis.io/collections/growthbook/open-growthbook-fact-tables-api/)
- [GrowthBook REST AnalyticsExplorations feature-revisions API](https://apis.io/collections/growthbook/open-growthbook-feature-revisions-api/)
- [GrowthBook REST AnalyticsExplorations feature-revisions-v2 API](https://apis.io/collections/growthbook/open-growthbook-feature-revisions-v2-api/)
- [GrowthBook REST AnalyticsExplorations features API](https://apis.io/collections/growthbook/open-growthbook-features-api/)
- [GrowthBook REST AnalyticsExplorations features-v2 API](https://apis.io/collections/growthbook/open-growthbook-features-v2-api/)
- [GrowthBook REST AnalyticsExplorations members API](https://apis.io/collections/growthbook/open-growthbook-members-api/)
- [GrowthBook REST AnalyticsExplorations MetricGroups API](https://apis.io/collections/growthbook/open-growthbook-metricgroups-api/)
- [GrowthBook REST AnalyticsExplorations metrics API](https://apis.io/collections/growthbook/open-growthbook-metrics-api/)
- [GrowthBook REST AnalyticsExplorations namespaces API](https://apis.io/collections/growthbook/open-growthbook-namespaces-api/)
- [GrowthBook REST AnalyticsExplorations organizations API](https://apis.io/collections/growthbook/open-growthbook-organizations-api/)
- [GrowthBook REST AnalyticsExplorations projects API](https://apis.io/collections/growthbook/open-growthbook-projects-api/)
- [GrowthBook REST AnalyticsExplorations queries API](https://apis.io/collections/growthbook/open-growthbook-queries-api/)
- [GrowthBook REST AnalyticsExplorations ramp-schedules API](https://apis.io/collections/growthbook/open-growthbook-ramp-schedules-api/)
- …and 11 more published on APIs.io

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [GrowthBook API Rules](https://apis.io/rules/growthbook/growthbook-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [GrowthBook Authentication](https://apis.io/security/growthbook/growthbook-authentication/)
- [GrowthBook Domain Security](https://apis.io/security/growthbook/growthbook-domain-security/)
- [GrowthBook Trust Center](https://apis.io/security/growthbook/growthbook-trust-center/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [GrowthBook Plans Pricing](https://apis.io/plans/growthbook/growthbook-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [GrowthBook Rate Limits](https://apis.io/rate-limits/growthbook/growthbook-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [GrowthBook Finops](https://apis.io/finops/growthbook/growthbook-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.growthbook.io/)
- [Documentation](https://docs.growthbook.io/api)
- [Getting started](https://www.growthbook.io/get-started)
- [Pricing](https://www.growthbook.io/pricing)
- [Support](https://www.growthbook.io/support)
- [Changelog](https://www.growthbook.io/tags/releases)
- [Blog](https://www.growthbook.io/blog)
- [Security](https://www.growthbook.io/platform/security)
- [Compliance](https://www.growthbook.io/platform/security)
- [Privacy policy](https://www.growthbook.io/legal/privacy-notice)
- [GitHub](https://github.com/growthbook)

## API Evangelist rating

**Kin Score 36.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.7 |
| Contract quality | 57.4 |
| Contract governance | 13.6 |
| Operational transparency | 9.5 |
| Developer ergonomics | 23.8 |
| Access clarity | 14.9 |

**Agent readiness 52.6** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | partial |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 10.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/growthbook/](https://apis.io/providers/growthbook/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for GrowthBook: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/growthbook/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
