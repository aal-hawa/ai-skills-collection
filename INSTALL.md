# Installation Guide

How to install Agent Skills across major AI coding assistants.

---

## Table of Contents
- [Claude Code](#claude-code)
- [Cursor](#cursor)
- [OpenAI Codex CLI](#openai-codex-cli)
- [GitHub Copilot](#github-copilot)
- [Gemini CLI](#gemini-cli)
- [Windsurf](#windsurf)
- [OpenCode](#opencode)
- [Cline](#cline)
- [GLM-based Agents](#glm-based-agents)
- [Universal (skills.sh)](#universal-skillssh)

---

## Claude Code

### Install via Plugin Marketplace (recommended for full skill packs)
```bash
/plugin marketplace add <owner>/<repo>
/plugin install <plugin-name>@<owner>
```

**Example — Cloudflare official skills:**
```bash
/plugin marketplace add cloudflare/skills
/plugin install cloudflare@cloudflare
```

### Install via npx skills CLI
```bash
npx skills add https://github.com/<owner>/<repo>
```

### Manual install
```bash
git clone https://github.com/<owner>/<repo> ~/.claude/skills/<skill-name>
```

Then in Claude Code: `/skills` to verify loaded.

---

## Cursor

### Via Remote Rule
1. Settings → Rules → Add Rule
2. Choose "Remote Rule (GitHub)"
3. Enter `<owner>/<repo>` (e.g., `cloudflare/skills`)
4. Cursor pulls the latest SKILL.md on each session

### Via local file
```bash
git clone https://github.com/<owner>/<repo> ~/.cursor/skills/<skill-name>
```

---

## OpenAI Codex CLI

### Install
```bash
npx skills add https://github.com/<owner>/<repo>
```

### Use OpenAI's curated skills
OpenAI maintains a curated skills repo with vendored versions of popular skills:
```bash
npx skills add https://github.com/openai/skills
```

Notable curated skills:
- `openai/skills/.curated/cloudflare-deploy`
- `openai/skills/.curated/figma-implement-design`

---

## GitHub Copilot

Copilot supports Agent Skills (since Dec 18, 2025) via AgentRC:
```bash
# Generate .github/copilot-instructions.md from skills
npx agentrc init
npx agentrc add <owner>/<repo>
```

Or manually drop `SKILL.md` files into `.github/skills/`.

---

## Gemini CLI

```bash
npx skills add https://github.com/<owner>/<repo>
```

Skills load into Gemini CLI's context window on-demand.

---

## Windsurf

```bash
npx skills add https://github.com/<owner>/<repo>
```

Or via Windsurf's plugin marketplace UI.

---

## OpenCode

OpenCode auto-discovers skills from common locations:
- `~/.config/opencode/skills/`
- `./skills/` in project root

```bash
git clone https://github.com/<owner>/<repo> ~/.config/opencode/skills/<skill-name>
```

---

## Cline

```bash
git clone https://github.com/<owner>/<repo> ~/.cline/skills/<skill-name>
```

---

## GLM-based Agents

GLM-based agents (including z.ai assistants) follow the same `SKILL.md` format. Install paths vary by host:

```bash
# Generic install
npx skills add https://github.com/<owner>/<repo>
```

See [GLM-Optimized Usage guide](guides/glm-optimized-usage.md) for model-specific tweaks.

---

## Universal (skills.sh)

`skills.sh` is the npm-for-skills registry (Vercel-backed, 110K+ skills scanned, security-scored 0–100):

### Search
```bash
npx skills find <keyword>
# Example:
npx skills find frontend design
```

### Install
```bash
npx skills add <owner>/<repo>
# or by skills.sh ID:
npx skills add <skill-id>
```

### Security
Skills with security scores <30 require explicit confirmation before install.

---

## Tips

### 1. Don't overload context
**Rule of thumb:** Load no more than 5–7 skills at once. Every skill adds tokens to context — too many dilutes focus and hurts output quality.

### 2. Verify before trusting
- Check the repo's last commit date
- Read the `SKILL.md` to understand what it actually does
- Check star count and issues
- For security skills: review the skill's own code before running

### 3. Pin specific versions
```bash
git clone --branch v1.0.0 https://github.com/<owner>/<repo>
```

### 4. Project-local vs global
- **Global skills** (in `~/.claude/skills/`): use across all projects
- **Project-local skills** (in `./skills/`): use only in this project, version-controlled with the code

### 5. Stack, don't pile
Stack complementary skills (e.g., `taste-skill` + `frontend-design` + `styleseed`). Avoid piling overlapping skills that fight for the same decisions.

---

## Uninstall

### Claude Code
```bash
/plugin uninstall <plugin-name>
```

### Manual installs
```bash
rm -rf ~/.claude/skills/<skill-name>
```

### npx skills
```bash
npx skills remove <skill-name>
```
