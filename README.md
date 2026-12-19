<a href="https://adhikbuilds.github.io"><img src="./pet.svg" width="480" alt="a tiny pixel cat pops up and says: hi, i'm adhik. i keep LLM gateways up at 3am. kubernetes, CI and AI infra."></a>

platform and AI infra engineer at SeedlingLabs. i run LLM gateways and kubernetes in production, and fix things upstream in the tools i depend on.

**shipped lately:** merged into [LLMKube](https://github.com/defilantech/LLMKube/pull/2637), [SpiceDB](https://github.com/authzed/spicedb/pull/3521) and [txtai's MCP server](https://github.com/neuml/txtai/pull/1763). [all my merged upstream PRs →](https://github.com/pulls?q=is%3Apr+author%3Aadhikbuilds+is%3Amerged+-user%3Aadhikbuilds)

**say hi:** [portfolio](https://adhikbuilds.github.io) · adhikagarwal16@gmail.com · open to platform, infra and AI engineering roles

<details>
<summary><b>more about me</b>: upstream work, what i do at work, projects, stack</summary>



### Merged upstream

| Project | What I changed |
|---|---|
| [**LLMKube**](https://github.com/defilantech/LLMKube)<br><sub>Kubernetes operator for LLM inference · Go</sub> | Added `spec.swapDelay` to model pools. A request for a model that isn't loaded now waits before unloading the idle one, so clients that probe every model with short timeouts no longer trigger swaps that nobody is waiting for (the cause of a user's router 499s). Designed with the maintainer in the issue, then shipped in [v0.11.0](https://github.com/defilantech/LLMKube/releases/tag/v0.11.0). [#2637](https://github.com/defilantech/LLMKube/pull/2637) |
| [**SpiceDB**](https://github.com/authzed/spicedb)<br><sub>Zanzibar-style authorization database · Go</sub> | Fixed a server-wide crash on Postgres, CockroachDB and MySQL: when a `ReadRelationships` client disconnected and its query then timed out, the iterator yielded after the consumer had stopped and Go panicked. Regression test included. [#3521](https://github.com/authzed/spicedb/pull/3521)<br>Follow-up: the query error dropped after a client leaves is now recorded on the trace span. [#3559](https://github.com/authzed/spicedb/pull/3559) |
| [**txtai**](https://github.com/neuml/txtai)<br><sub>AI framework for semantic search and LLM workflows · Python</sub> | Moved txtai's MCP server from fastapi-mcp to FastMCP (Streamable HTTP), forwarding the caller's bearer token so agent tool calls respect the API's authorization. Kept coverage at the project's required 100%. [#1763](https://github.com/neuml/txtai/pull/1763)<br>Then, from my proposal the maintainer approved: readable tool names, choosing which endpoints become tools, and read-only/destructive hints [#1777](https://github.com/neuml/txtai/pull/1777); auth headers or an `MCP_TOKEN` token for agents calling protected MCP servers [#1778](https://github.com/neuml/txtai/pull/1778).<br>Then: the same MCP tools served over stdio for local AI clients such as desktop and IDE assistants [#1791](https://github.com/neuml/txtai/pull/1791), and a `txtai://application` MCP resource that tells clients which index, pipelines, workflows and agents they're connected to [#1811](https://github.com/neuml/txtai/pull/1811). |

<details>
<summary><b>In review</b> (live status)</summary>

| PR | |
|---|---|
| LLMKube [#2638](https://github.com/defilantech/LLMKube/pull/2638): namespace-scoped install, with per-namespace RBAC and webhooks | ![](https://img.shields.io/github/pulls/detail/state/defilantech/LLMKube/2638?label=&style=flat-square) |
| txtai [#1805](https://github.com/neuml/txtai/pull/1805): MCP tools return structured results (lists stay lists) and declare their output type | ![](https://img.shields.io/github/pulls/detail/state/neuml/txtai/1805?label=&style=flat-square) |
| PipeCD [#7660](https://github.com/pipe-cd/pipecd/pull/7660): Live State page crash when a deploy target disappears | ![](https://img.shields.io/github/pulls/detail/state/pipe-cd/pipecd/7660?label=&style=flat-square) |
| lakeFS [#10620](https://github.com/treeverse/lakeFS/pull/10620): `log --stop-at` with a path filter walked past the stop commit | ![](https://img.shields.io/github/pulls/detail/state/treeverse/lakeFS/10620?label=&style=flat-square) |
| LiteLLM [#52021](https://github.com/BerriAI/litellm/pull/52021): streamed `/v1/responses` tool calls crashed the generic guardrail | ![](https://img.shields.io/github/pulls/detail/state/BerriAI/litellm/52021?label=&style=flat-square) |

</details>

### At work

Platform engineer at SeedlingLabs since July 2025 (intern, then full-time): an AI developer platform, an AI test-automation product and edtech products on AWS.

- **LLM gateway:** multi-key load balancing and cross-provider failover for the gateway behind our AI coding tools and voice, plus a fix for a concurrency bug that let team budgets be overrun under load.
- **CI:** main-branch CI cut from about 60 to about 20 minutes across 16,000+ tests; 24 workflows consolidated into 14, with keyless OIDC to AWS.
- **Kubernetes:** three production EKS clusters upgraded across five minor versions (1.31 → 1.36) with enterprise customers live and no data loss.
- **Tenant isolation:** dedicated compute and gateways for four enterprise customers, including a zero-loss migration of a live one.
- **Postgres:** fixed a row-level-security migration that broke upgrades of existing databases while passing CI on fresh installs, and proved the final schema was unchanged.
- **Security:** remediation from an external penetration test, including a web application firewall validated against 72 hours of replayed traffic.

### Projects

| | |
|---|---|
| **[Solum](https://github.com/adhikbuilds/solum)**<br>[▶ live](https://solum-city.vercel.app) | Land feasibility and development appraisal for Dubai: live plot records, setback geometry and residual land value, with all 100k+ city plots served as vector tiles from PostGIS. |
| **[HireLane](https://github.com/adhikbuilds/hirelane)** | Job board built from Greenhouse, Lever and Ashby APIs, plus an AI agent that drafts applications and flags what it must not guess. Postgres RLS, explainable match scores, per-user LLM spend caps. |
| **[WarmPath](https://github.com/adhikbuilds/warmpath)**<br>[▶ live](https://warmpath-eta.vercel.app) | B2B outbound built on relationship graphs: Next.js 15 with a [FastAPI intelligence service](https://github.com/adhikbuilds/warmpath-intelligence) for signals and AI-drafted warm intros. |
| **[Roofline](https://github.com/adhikbuilds/roofline)** | Rental-market explorer for Bangalore: deterministic ingestion and dedup, a fair-rent model, deal detection and commute comparison. |

### Stack

| | |
|---|---|
| **AI** | LLM gateways (LiteLLM) · MCP / FastMCP · Claude and OpenAI APIs |
| **Infrastructure** | Kubernetes (EKS) · Helm · Terraform · AWS · GitHub Actions · Prometheus / Grafana |
| **Languages** | Go · Python · TypeScript |
| **Data** | PostgreSQL / PostGIS · row-level security · Redis |

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adhikbuilds/adhikbuilds/output/snake-dark.svg">
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/adhikbuilds/adhikbuilds/output/snake.svg">
</picture>
