# AI Skills Collection

> A comprehensive, categorized directory of **Agent Skills** (SKILL.md format) for AI coding assistants — Claude Code, OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot, Windsurf, OpenCode, GLM, and more.

[![Skills Count](https://img.shields.io/badge/Skills-200+-blue)](categories)
[![Categories](https://img.shields.io/badge/Categories-15-green)](categories)
[![Last Updated](https://img.shields.io/badge/Updated-2026--07-orange)](https://github.com)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

---

## What is an Agent Skill?

An **Agent Skill** is a self-contained folder with a `SKILL.md` file (plus optional scripts/resources) that an AI coding assistant dynamically loads into context when relevant. Unlike always-on context files (CLAUDE.md, AGENTS.md), skills are **triggered on-demand** by the agent runtime — keeping context lean.

**The standard launched October 16, 2025** by Anthropic, open-sourced December 2025. Now supported by:
- Claude Code, Claude.ai, Claude API
- OpenAI Codex CLI
- GitHub Copilot (Dec 18, 2025)
- Gemini CLI
- Cursor, Cline, Windsurf, OpenCode, Antigravity
- GLM-based agents

---

## Categories

| # | Category | Description | File |
|---|----------|-------------|------|
| 01 | **Official Skills** | Skills from Anthropic, OpenAI, NVIDIA, Cloudflare, AWS, Google | [categories/01-official-skills.md](categories/01-official-skills.md) |
| 02 | **Awesome Lists & Aggregators** | Curated mega-lists (1000+ skills each) | [categories/02-awesome-lists.md](categories/02-awesome-lists.md) |
| 03 | **Frontend Design** | Anti-slop, taste, brand, motion, color, components | [categories/03-frontend-design.md](categories/03-frontend-design.md) |
| 04 | **Backend & Architecture** | API patterns, validation, error handling, DB design | [categories/04-backend-architecture.md](categories/04-backend-architecture.md) |
| 05 | **Cloudflare** | Workers, Pages, D1, R2, KV, Durable Objects, Agents SDK | [categories/05-cloudflare.md](categories/05-cloudflare.md) |
| 06 | **DevOps & Cloud** | AWS, Terraform, Kubernetes, Docker, CI/CD | [categories/06-devops-cloud.md](categories/06-devops-cloud.md) |
| 07 | **Security** | Pentest, AppSec, audit, Zero Trust | [categories/07-security.md](categories/07-security.md) |
| 08 | **Research & Academic** | Paper writing, literature review, arXiv, Semantic Scholar | [categories/08-research-academic.md](categories/08-research-academic.md) |
| 09 | **Creative & Content** | Video, image, audio, generative media | [categories/09-creative-content.md](categories/09-creative-content.md) |
| 10 | **Data & Analytics** | Visualization, SQL, pandas, dashboards | [categories/10-data-analytics.md](categories/10-data-analytics.md) |
| 11 | **Business & Marketing** | SEO, finance, trading, growth | [categories/11-business-marketing.md](categories/11-business-marketing.md) |
| 12 | **Education & Learning** | Tutors, courses, pedagogy | [categories/12-education-learning.md](categories/12-education-learning.md) |
| 13 | **Context Engineering** | Token optimization, memory, harness | [categories/13-context-engineering.md](categories/13-context-engineering.md) |
| 14 | **Browser Automation** | Playwright, scraping, MCP browser | [categories/14-browser-automation.md](categories/14-browser-automation.md) |
| 15 | **Marketplaces & Directories** | Web-based skill hubs (npm-for-skills) | [categories/15-marketplaces-directories.md](categories/15-marketplaces-directories.md) |

---

## Guides

| Guide | Description |
|-------|-------------|
| [Installation Guide](INSTALL.md) | How to install skills across Claude Code, Cursor, Codex, GLM, and more |
| [Choosing Skills](guides/choosing-skills.md) | How to pick the right skills without bloating context |
| [GLM-Optimized Usage](guides/glm-optimized-usage.md) | Tuning skill usage for GLM 5.2 (and other non-Claude models) |
| [Skill Stack Templates](guides/skill-stack-templates.md) | Ready-to-use skill stacks for common project types |

---

## Quick Install Examples

### Claude Code
```bash
# Plugin marketplace
/plugin marketplace add cloudflare/skills
/plugin install cloudflare@cloudflare

# Single skill
npx skills add https://github.com/Leonxlnx/taste-skill
```

### Cursor
```
Settings → Add Rule → Remote Rule (GitHub) → cloudflare/skills
```

### OpenAI Codex
```bash
npx skills add https://github.com/openai/skills
```

### General (skills.sh)
```bash
npx skills find <keyword>
npx skills add <repo>
```

See [INSTALL.md](INSTALL.md) for full instructions per agent.

---

## How to Use This Repo

1. **Browse categories** — find skills relevant to your project
2. **Read descriptions** — verify the skill matches your need
3. **Check the source repo** — verify last-update date and stars
4. **Install** — use the install command for your agent
5. **Load selectively** — don't load more than 5–7 skills at once (context bloat hurts quality)

---

## Key Ecosystem Facts (as of mid-2026)

- **Standard launched:** October 16, 2025 (Anthropic); open-sourced Dec 2025
- **Format:** `SKILL.md` + optional scripts/resources
- **Loading model:** on-demand by agent runtime (not always-on)
- **Cross-tool support:** 10+ agents and growing
- **Largest marketplace:** SkillsMP (~1.6M–2M indexed)
- **Largest verified registry:** skills.sh (110K+ scanned, Vercel-backed)
- **Top starred skill repos:** `obra/superpowers` (~228K★), `anthropics/skills` (~151K★), `leonxlnx/taste-skill` (~55.9K★)

---

## Contributing

PRs welcome! To add a skill:
1. Pick the right category file
2. Add a row to the table with: name, URL, description, last-update, stars
3. Verify the URL is real (no fabrication)
4. Open a PR

---

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

This is a curated directory. Star counts and update dates were accurate at research time (July 2026) but may have changed. Always verify at the source repo before relying on a skill for production work. Skill quality varies — read the `SKILL.md` before trusting any skill with production code.
