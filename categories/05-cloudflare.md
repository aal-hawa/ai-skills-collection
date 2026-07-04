# Category 05 — Cloudflare

Skills for the entire Cloudflare Developer Platform: Workers, Pages, D1, R2, KV, Durable Objects, Queues, Workflows, Containers, Hyperdrive, Vectorize, Workers AI, Agents SDK, Cloudflare One (Zero Trust), Email Workers, and more.

---

## Official Cloudflare Skills (Primary Source)

| Skill | URL | Description | Last Updated |
|-------|-----|-------------|--------------|
| **cloudflare/skills** | https://github.com/cloudflare/skills | Official Cloudflare collection of Agent Skills. One plugin bundles 8 skills + 2 commands. Compatible with Claude Code, OpenCode, OpenAI Codex, Pi, Cursor. | 2025–2026 |
| **cloudflare/security-audit-skill** | https://github.com/cloudflare/security-audit-skill | Turns agent into a security auditor — 6-phase pipeline (RECONNAISSANCE → ...). Machine-readable findings. | Jun 30, 2026 |
| **cloudflare/agent-skills-discovery-rfc** | https://github.com/cloudflare/agent-skills-discovery-rfc | RFC defining skill discovery via `.well-known` URI path prefix. | 2025–2026 |
| **cloudflare/agents** | https://github.com/cloudflare/agents | The Agents SDK itself — Durable Objects-powered stateful agents. | 2025–2026 |
| **cloudflare/agents-starter** | https://github.com/cloudflare/agents-starter | Starter template for AI chat agents on Cloudflare (Workers AI, no API key needed). | 2025–2026 |
| **cloudflare/mcp-server-cloudflare** | https://github.com/cloudflare/mcp-server-cloudflare | Companion MCP servers (bundled with the Cloudflare Skills plugin). | 2025–2026 |

### The 8 skills bundled in the official `cloudflare` plugin

| Skill | URL | Description |
|-------|-----|-------------|
| `cloudflare` | https://github.com/cloudflare/skills/blob/main/skills/cloudflare/SKILL.md | Comprehensive consolidated platform skill with decision trees for picking the right product. |
| `workers-best-practices` | https://www.truefoundry.com/skills-registry/skill/cloudflare-skills-workers-best-practices | Reviews and authors Workers code against production best practices. |
| `wrangler` | https://mcpservers.org/agent-skills/cloudflare/wrangler | Wrangler CLI — deploying, developing, and managing Workers, KV, R2, D1, Vectorize, Hyperdrive, Workers AI, Containers, Queues, Workflows, Pipelines. |
| `agents-sdk` | https://github.com/cloudflare/skills/blob/main/skills/agents-sdk/SKILL.md | Build AI agents on Cloudflare Workers using the Agents SDK — stateful agents, durable workflows, real-time WebSockets. |
| `durable-objects` | https://mcpservers.org/agent-skills/cloudflare/durable-objects | Create and review Cloudflare Durable Objects — chat rooms, multiplayer games, booking systems. |
| `cloudflare-one` | https://www.remoteopenclaw.com/skills/cloudflare/skills/cloudflare-one | Guides Cloudflare One / Zero Trust / SASE work — Access, Gateway, WARP, Tunnel, Magic WAN, DLP, CASB. |
| `cloudflare-email-service` | https://www.truefoundry.com/skills-registry/skill/cloudflare-skills-cloudflare-email-service | Cloudflare Email Service skill — Workers binding, REST API sending, email routing. |
| `building-ai-agent-on-cloudflare` | https://mcpservers.org/agent-skills/cloudflare/building-ai-agent-on-cloudflare | Builds AI agents on Cloudflare with state management, real-time WebSockets, scheduled tasks. |

### Cloudflare One Stack (June 2026 release)
- **Announcement:** https://blog.cloudflare.com/cloudflare-one-stack
- Library of skills for planning, deploying, managing, and migrating Zero Trust environments
- Migration skills from: Legacy VPN, Zscaler, Palo Alto, SWG, SASE environments

### Reference sub-files in cloudflare/skills
- `skills/cloudflare/references/wrangler/patterns.md` — https://github.com/cloudflare/skills/blob/main/skills/cloudflare/references/wrangler/patterns.md
- `skills/agents-sdk/references/email.md` — https://github.com/cloudflare/skills/blob/main/skills/agents-sdk/references/email.md
- `skills/agents-sdk/references/mcp.md` — https://github.com/cloudflare/skills/blob/main/skills/agents-sdk/references/mcp.md
- `commands/build-agent.md` — https://github.com/cloudflare/skills/blob/main/commands/build-agent.md

---

## OpenAI's Curated Cloudflare Skill (for Codex)

| Skill | URL | Description |
|-------|-----|-------------|
| **openai/skills — cloudflare-deploy** | https://github.com/openai/skills/blob/main/skills/.curated/cloudflare-deploy/SKILL.md | OpenAI's curated, vendored copy of the consolidated Cloudflare skill. 40+ Cloudflare products organized by use case. |
| **LobeHub listing** | https://lobehub.com/skills/openai-skills-cloudflare-deploy | Marketplace mirror. Updated Jul 1, 2026. |

---

## Top Community Cloudflare Skills

### dmmulroy/cloudflare-skill (~2.8K stars)
- **URL:** https://github.com/dmmulroy/cloudflare-skill
- **AGENTS.md:** https://github.com/dmmulroy/cloudflare-skill/blob/main/AGENTS.md
- **Description:** Comprehensive Cloudflare platform reference docs structured for AI/LLM consumption. Originally authored for OpenCode.
- **Coverage:** Workers, Pages, Durable Objects, Workflows, Containers, KV, D1, R2, Queues, Vectorize, Workers AI, Agents SDK, Flagship.

### jezweb/claude-skills (a.k.a. kmcquade/jezweb-claude-skills)
- **URL:** https://github.com/kmcquade/jezweb-claude-skills
- **Discussion:** https://github.com/anthropics/skills/issues/308
- **Description:** Production-ready skills for building modern web apps with Cloudflare, React, Tailwind v4, and AI integrations. 87 production-ready skills with 39 agents (20 Cloudflare-specific).
- **Optimization claims:** "52.5% average token savings and 100% error prevention."
- **Per-service skills:**
  - `cloudflare-worker-base` — https://claudemarketplaces.com/skills/jezweb/claude-skills/cloudflare-worker-base
  - `cloudflare-durable-objects` — https://claudemarketplaces.com/skills/jezweb/claude-skills/cloudflare-durable-objects
  - `cloudflare-queues` — https://claudemarketplaces.com/skills/jezweb/claude-skills/cloudflare-queues
  - `cloudflare-hyperdrive` — https://claudemarketplaces.com/skills/jezweb/claude-skills/cloudflare-hyperdrive
  - `cloudflare-kv` — https://claudemarketplaces.com/skills/jezweb/claude-skills/cloudflare-kv
  - `cloudflare-api` — https://explainx.ai/skills/jezweb/claude-skills/cloudflare-api
  - `cloudflare-workflows` — https://tessl.io/registry/skills/github/jezweb/claude-skills/cloudflare-workflows
  - `hono-api-scaffolder` — https://explainx.ai/skills/jezweb/claude-skills/hono-api-scaffolder

### secondsky/claude-skills
- **URL:** https://github.com/secondsky/claude-skills
- **Marketplace:** https://www.claudepluginhub.com/marketplaces/secondsky-claude-skills
- **Description:** Production-ready, battle-tested skills for Cloudflare, AI integrations, React, Tailwind, TanStack Table v8 + Workers + D1.
- **Sub-skills:**
  - `cloudflare-manager` — https://claudemarketplaces.com/skills/secondsky/claude-skills/cloudflare-manager — comprehensive account management: Workers, KV, R2, Pages, DNS, Routes.
  - `cloudflare-workers-ai` — https://www.claudepluginhub.com/plugins/secondsky-cloudflare-workers-ai-plugins-cloudflare-workers-ai-2 — serverless GPU AI inference.

---

## Other Community Cloudflare Skills

| Skill | URL | Description | Coverage |
|-------|-----|-------------|----------|
| **null-shot/cloudflare-skills** | https://github.com/null-shot/cloudflare-skills | Community mirror/fork of the official `cloudflare/skills` repo. | Same as official |
| **bobmatnyc/hono-cloudflare** | https://claudemarketplaces.com/skills/bobmatnyc/claude-mpm-skills/hono-cloudflare + https://skills.re/skill/bobmatnyc/claude-mpm-skills/hono-cloudflare | `hono-cloudflare` skill — Hono framework + Cloudflare ecosystem. | Workers + Hono |
| **danielmiessler/Personal_AI_Infrastructure (Cloudflare)** | https://github.com/danielmiessler/Personal_AI_Infrastructure/blob/main/Packs/Utilities/src/Cloudflare/SKILL.md | Personal AI Infrastructure skill for deploying and managing Cloudflare Workers, Pages, and services. | Workers, Pages |
| **danielmiessler v3.0 path** | https://github.com/danielmiessler/Personal_AI_Infrastructure/blob/main/Releases/v3.0/.claude/skills/Cloudflare/SKILL.md | v3.0 alt path. | Workers, Pages |
| **mukul975/deploying-cloudflare-access-for-zero-trust** | https://github.com/mukul975/Anthropic-Cybersecurity-Skills/blob/main/skills/deploying-cloudflare-access-for-zero-trust/SKILL.md | Skill for deploying Cloudflare Access with Cloudflare Tunnel for Zero Trust. | Access, Tunnel, Zero Trust |
| **tech-leads-club/agent-skills** | https://github.com/tech-leads-club/agent-skills | Community skills catalog with `cloudflare-deploy` skill. | Workers (deployment), Cron Triggers |
| **tech-leads-club cron-triggers** | https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/(cloud)/cloudflare-deploy/references/cron-triggers/README.md | Reference docs for Cloudflare Cron Triggers. | Cron Triggers |
| **JSONbored/cloudflare-workers-d1-kv-r2-capability-pack** | https://github.com/JSONbored/awesome-claude/blob/main/content/skills/cloudflare-workers-d1-kv-r2-capability-pack.mdx | Expert Cloudflare capability skill for designing Workers combining D1, KV, and R2. | Workers, D1, KV, R2 |
| **jackspace/cloudflare-vectorize** | https://lobehub.com/skills/jackspace-claudeskillz-cloudflare-vectorize | Production-ready, globally distributed vector database for semantic search and RAG. | Vectorize |
| **hoodini/ai-agents-skills — cloudflare** | https://claudemarketplaces.com/skills/hoodini/ai-agents-skills/cloudflare | Cloudflare skill covering wrangler CLI setup, routing patterns, batch database operations. | Workers, AI inference, D1, wrangler |
| **joabgonzalez/ai-agents-skills — hono** | https://lobehub.com/tr/skills/joabgonzalez-ai-agents-skills-hono | Hono skill — minimal, high-performance framework for edge/serverless APIs. | Hono + Workers |
| **G4brym/workers-research** | https://skillsllm.com/skill/workers-research | Serverless, AI-powered deep research agent built with Cloudflare Workers and Google Gemini 2.5. | Workers |
| **centminmod/my-claude-code-setup (CLAUDE-cloudflare.md)** | https://github.com/centminmod/my-claude-code-setup/blob/master/CLAUDE-cloudflare.md | Cloudflare-specific memory file for Claude Code. | Workers, general |
| **auth0-lab/cloudflare-agents-starter** | https://github.com/auth0-lab/cloudflare-agents-starter | Starter kit for building secure AI agents on Cloudflare with Auth0 authentication. | Cloudflare Agent + Auth0 |

---

## Cloudflare Skill Bundles Listed on Marketplaces

### MCP Market (mcpmarket.com)

| Skill | URL | Coverage |
|-------|-----|----------|
| Cloudflare Pages Deploy | https://mcpmarket.com/tools/skills/cloudflare-pages-deployment | Pages |
| Cloudflare Wrangler CLI | https://mcpmarket.com/tools/skills/cloudflare-wrangler-cli | Workers, Pages, KV, R2, D1 |
| Cloudflare Zero Trust | https://mcpmarket.com/tools/skills/cloudflare-zero-trust-security | Access, Gateway DNS, IdPs |
| Cloudflare VPC Services for Workers | https://mcpmarket.com/tools/skills/cloudflare-vpc-services-for-workers-1 | Workers → private AWS/Azure/GCP/on-prem |

### LobeHub Skills Marketplace

| Skill | URL |
|-------|-----|
| cloudflare (consolidated) | https://lobehub.com/bg/skills/cloudflare-skills-cloudflare |
| wrangler | https://lobehub.com/nl/skills/cloudflare-skills-wrangler |
| cloudflare-deploy (openai curated) | https://lobehub.com/skills/openai-skills-cloudflare-deploy |
| cloudflare-vectorize (jackspace) | https://lobehub.com/skills/jackspace-claudeskillz-cloudflare-vectorize |
| hono (joabgonzalez) | https://lobehub.com/tr/skills/joabgonzalez-ai-agents-skills-hono |

### Truefoundry Skills Registry

| Skill | URL |
|-------|-----|
| Wrangler CLI | https://www.truefoundry.com/skills-registry/skill/cloudflare-skills-wrangler |
| Workers Best Practices | https://www.truefoundry.com/skills-registry/skill/cloudflare-skills-workers-best-practices |
| Cloudflare Email Service | https://www.truefoundry.com/skills-registry/skill/cloudflare-skills-cloudflare-email-service |
| Cloudflare Turnstile Setup | https://www.truefoundry.com/skills-registry/skill/cloudflare-skills-turnstile-spin |

### Other Registries

| Skill | URL |
|-------|-----|
| wrangler (AwesomeSkill.ai) | https://awesomeskill.ai/skill/cloudflare-skills-wrangler |
| agents-sdk (AwesomeSkill.ai) | https://awesomeskill.ai/skill/cloudflare-skills-agents-sdk |
| Cloudflare Workers AI Edge Functions (HeyClaude) | https://heyclau.de/entry/skills/cloudflare-workers-ai-edge |
| dmmulroy/cloudflare-skill (Claude Marketplaces) | https://claudemarketplaces.com/skills/dmmulroy/cloudflare-skill |
| Tessl Registry (jezweb workflows) | https://tessl.io/registry/skills/github/jezweb/claude-skills/cloudflare-workflows |
| Tessl Registry (secondsky) | https://tessl.io/registry/skills/github/secondsky/claude-skills |
| AI MCP Hub (cloudflare-hyperdrive) | https://www.aimcp.info/en/skills/69e05f8a-37e0-499e-80dc-553b7b8c8656 |
| ClaudeSkills.info | https://claudeskills.info/skill/cloudflare |
| Remote OpenClaw (cloudflare-one) | https://www.remoteopenclaw.com/skills/cloudflare/skills/cloudflare-one |
| EasyGlobe (awesome-cloudflare-agents-sdk) | https://easyglobegrowth.com/skills-hub/skills/awesome-cloudflare-agents-sdk |
| Mentalok | https://mentalok.io/en/skills-hub/s/cloudflare%20workers |
| AwesomeSkills.dev (openai-cloudflare-deploy) | https://www.awesomeskills.dev/en/skill/openai-cloudflare-deploy |
| Awamer.ai (Cloudflare Workers Best Practices) | https://awamer.ai/en/ai-agent-skills/cloudflare-workers-best-practices |
| ClaudePluginHub (jezweb) | https://www.claudepluginhub.com/plugins/jezweb-cloudflare-plugins-cloudflare |
| ClaudePluginHub (secondsky workers-ai) | https://www.claudepluginhub.com/plugins/secondsky-cloudflare-workers-ai-plugins-cloudflare-workers-ai-2 |

---

## Cloudflare's Official Agent Setup Docs (per AI tool)

| Agent | Setup URL |
|-------|-----------|
| Claude Code | https://developers.cloudflare.com/agent-setup/claude-code |
| Cursor | https://developers.cloudflare.com/agent-setup/cursor |
| OpenAI Codex | https://developers.cloudflare.com/agent-setup/codex |
| GitHub Copilot | https://developers.cloudflare.com/agent-setup/github-copilot |
| Windsurf | https://developers.cloudflare.com/agent-setup/windsurf |
| Docs for agents (overview) | https://developers.cloudflare.com/docs-for-agents |
| Agent Skills concept doc | https://developers.cloudflare.com/agents/runtime/execution/agent-skills |
| Cloudflare's own MCP servers | https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare |
| Workers prompting guide | https://developers.cloudflare.com/workers/get-started/prompting |

---

## Coverage Matrix — Cloudflare Service → Best Skill

| Cloudflare Service | Best Skill to Use |
|--------------------|------------------|
| **Workers** | Official `workers-best-practices` + `cloudflare-worker-base` (jezweb) |
| **Pages** | Official `wrangler` + `cloudflare-manager` (secondsky) |
| **Workers AI** | `cloudflare-workers-ai` (secondsky) + `cloudflare/agents-starter` |
| **D1** | Official `wrangler` + `cloudflare-hyperdrive` (jezweb) |
| **R2** | Official `wrangler` + JSONbored capability pack |
| **KV** | Official `wrangler` + `cloudflare-kv` (jezweb) |
| **Durable Objects** | Official `durable-objects` + `cloudflare-durable-objects` (jezweb) |
| **Queues** | Official `wrangler` + `cloudflare-queues` (jezweb) |
| **Email Workers** | Official `cloudflare-email-service` (brand new) |
| **Access / Zero Trust** | Official `cloudflare-one` + Cloudflare One Stack (Jun 2026) |
| **Vectorize** | `cloudflare-vectorize` (jackspace) |
| **Hyperdrive** | `cloudflare-hyperdrive` (jezweb) |
| **Workflows** | `cloudflare-workflows` (jezweb) |
| **Containers** | Official `wrangler` |
| **Agents SDK** | Official `agents-sdk` + `cloudflare/agents-starter` |
| **Wrangler CLI** | Official `wrangler` |
| **Hono + Workers** | `hono-cloudflare` (bobmatnyc) + `hono-api-scaffolder` (jezweb) |
| **Cron Triggers** | `tech-leads-club/cloudflare-deploy` |
| **Turnstile** | Official `cloudflare-skills-turnstile-spin` |
| **Tunnel / Magic WAN** | Official `cloudflare-one` |
| **Flagship (feature flags)** | Official `cloudflare` consolidated |

---

## Articles & Discussions

- Reddit r/CloudFlare — "Anyone else using Cloudflare's new 'Skills' repo for their AI agents?" — https://www.reddit.com/r/CloudFlare/comments/1rqltcj/
- InfoQ — "Cloudflare Ships Agent Skills for Zero Trust Deployment and Migration" — https://www.infoq.com/news/2026/06/cloudflare-one-stack-agents
- Cloudflare Blog — "Introducing the Cloudflare One stack" — https://blog.cloudflare.com/cloudflare-one-stack
- Cloudflare Blog — "Cloudflare Email Service: now in public beta" — https://blog.cloudflare.com/email-for-agents
- Cloudflare Blog — "Code Mode: give agents an entire API in 1,000 tokens" — https://blog.cloudflare.com/code-mode-mcp
- Cloudflare Blog — "The AI engineering stack we built internally" — https://blog.cloudflare.com/internal-ai-engineering-stack
- Cloudflare Blog — "Announcing Claude Managed Agents on Cloudflare" — https://blog.cloudflare.com/claude-managed-agents
- Medium — "Anatomy of an Excellent OpenCode Skill: Lessons from cloudflare-skill" — https://blog.devgenius.io/anatomy-of-an-excellent-opencode-skill-lessons-from-cloudflare-skill-0f853babc471
- LinkedIn — "The Ultimate Codex Skills Directory - 2026" — https://www.linkedin.com/pulse/ultimate-codex-skills-directory-2026-josip-vlah-4btvf
- YouTube — "Faster Cloudflare Development with These Claude Skills" — https://www.youtube.com/watch?v=L5VAPmc1K3I

---

## Gaps (No Standalone Skills Yet)

- **AI Gateway** — only covered inside consolidated `cloudflare` skill
- **Stream** — no dedicated skill
- **Images** — no dedicated skill
- **Cache Reserve / Tiered Cache** — no dedicated skill

---

## See Also

- [01-official-skills.md](01-official-skills.md) — Cloudflare official skills summary
- [07-security.md](07-security.md) — Cloudflare security-audit-skill
