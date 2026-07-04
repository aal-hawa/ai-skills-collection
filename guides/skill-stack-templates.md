# Guide — Skill Stack Templates

Ready-to-use skill stacks for common project types. Pick the template that matches your project, install the skills, and start building.

---

## Template 1: Modern SaaS Landing Page

**Use case:** Marketing site, product landing page, startup homepage.

### Skills to Load
```bash
# Tier 1 — Core
npx skills add https://github.com/Leonxlnx/taste-skill
npx skills add https://github.com/anthropics/skills/tree/main/skills/frontend-design
npx skills add https://github.com/bitjaru/styleseed
npx skills add https://github.com/shadcn-ui/ui

# Tier 2 — Polish (optional)
npx skills add https://github.com/pbakaus/impeccable
npx skills add https://github.com/emilkowalski/skills
npx skills add https://github.com/meodai/skill.color-expert
```

### Brand Skin Suggestion
Pick one from `styleseed`:
- **Linear skin** → sleek dark minimal (tech studio, dev tools)
- **Vercel skin** → bold black/white tech (developer tools, infrastructure)
- **Stripe skin** → friendly professional (fintech, B2B SaaS)
- **Toss skin** → Korean fintech polish (fintech, consumer apps)
- **Notion skin** → clean editorial (productivity, docs)
- **Raycast skin** → developer productivity (dev tools, macOS apps)
- **Arc skin** → playful modern (consumer, browser, creative tools)

### Stack
- Next.js 16 + Tailwind v4 + shadcn/ui
- Motion (formerly Framer Motion) for animations

---

## Template 2: Full-Stack Cloudflare Workers App

**Use case:** Edge-first web app on Cloudflare (Workers + D1 + R2 + KV).

### Skills to Load
```bash
# Frontend
npx skills add https://github.com/Leonxlnx/taste-skill
npx skills add https://github.com/anthropics/skills/tree/main/skills/frontend-design
npx skills add https://github.com/shadcn-ui/ui

# Backend + Cloudflare
npx skills add https://github.com/cloudflare/skills
npx skills add https://github.com/dmmulroy/cloudflare-skill
npx skills add https://github.com/jezweb/claude-skills

# Security
npx skills add https://github.com/cloudflare/security-audit-skill

# Backend patterns
npx skills add https://github.com/softaworks/agent-toolkit
```

### Stack
- Cloudflare Workers + Hono
- D1 (SQL), R2 (object storage), KV (key-value)
- Durable Objects for stateful coordination
- Pages for static frontend

---

## Template 3: Research / Academic Project

**Use case:** Literature review, paper writing, experiments, paper-to-code.

### Skills to Load
```bash
# Full research pipeline
npx skills add https://github.com/imbad0202/academic-research-skills

# Paper writing
npx skills add https://github.com/Master-cai/Research-Paper-Writing-Skills

# Paper search
npx skills add https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep

# Paper to course/code
npx skills add https://github.com/KaguraTart/paper-to-course

# Experiments
npx skills add https://github.com/firecrawl/AI-research-SKILLs
```

---

## Template 4: SaaS Dashboard

**Use case:** Internal admin panel, analytics dashboard, B2B SaaS UI.

### Skills to Load
```bash
# Foundation
npx skills add https://github.com/anthropics/skills/tree/main/skills/frontend-design
npx skills add https://github.com/shadcn-ui/ui

# Component library (2500+ blocks)
npx skills add https://github.com/masonjames/shadcnblocks-skill

# Polish
npx skills add https://github.com/emilkowalski/skills
npx skills add https://github.com/meodai/skill.color-expert

# Data visualization
# (use data-visualization-expert from mcpmarket.com)
```

### Stack
- Next.js 16 + Tailwind v4 + shadcn/ui
- TanStack Table v8 for data tables
- Recharts or Visx for charts

---

## Template 5: Security Audit / Pentest

**Use case:** Auditing existing app for vulnerabilities, authorized pentest engagement.

### Skills to Load
```bash
# Audit
npx skills add https://github.com/cloudflare/security-audit-skill

# AppSec
npx skills add https://github.com/AgentSecOps/SecOpsAgentKit

# Pentest
npx skills add https://github.com/transilienceai/communitytools
npx skills add https://github.com/waybarrios/cyber-agent

# General cybersecurity
npx skills add https://github.com/mukul975/Anthropic-Cybersecurity-Skills

# Trail of Bits security
npx skills add https://github.com/trailofbits/skills
```

---

## Template 6: AI Agent on Cloudflare

**Use case:** Building stateful AI agents using Cloudflare's Agents SDK.

### Skills to Load
```bash
# Cloudflare Agents SDK (official)
npx skills add https://github.com/cloudflare/skills
npx skills add https://github.com/cloudflare/agents
npx skills add https://github.com/cloudflare/agents-starter

# Plus the standard Cloudflare skills
npx skills add https://github.com/dmmulroy/cloudflare-skill
```

### Stack
- Cloudflare Workers + Agents SDK
- Durable Objects for state
- Workers AI for inference (no API key needed)
- WebSockets for realtime

---

## Template 7: Educational Platform

**Use case:** Online course platform, tutoring system, learning management.

### Skills to Load
```bash
# Pedagogy
npx skills add https://github.com/GarethManning/education-agent-skills

# Tutoring
npx skills add https://github.com/HKUDS/DeepTutor
npx skills add https://github.com/bevibing/tutor-skills
npx skills add https://github.com/Bhala-Srinivash/agent-tutor-skill

# Content creation
npx skills add https://github.com/KaguraTart/paper-to-course
```

---

## Template 8: Marketing / SEO Site

**Use case:** Content site focused on SEO, lead generation, conversion.

### Skills to Load
```bash
# Marketing
npx skills add https://github.com/coreyhaines31/marketingskills
npx skills add https://github.com/kostja94/marketing-skills
npx skills add https://github.com/AgricIDaniel/claude-seo
npx skills add https://github.com/ericosiu/ai-marketing-skills

# Frontend
npx skills add https://github.com/Leonxlnx/taste-skill
npx skills add https://github.com/anthropics/skills/tree/main/skills/frontend-design
npx skills add https://github.com/shadcn-ui/ui
```

---

## Template 9: DevOps / Infrastructure

**Use case:** IaC, CI/CD, Kubernetes, AWS, Terraform.

### Skills to Load
```bash
# AWS
npx skills add https://github.com/aws-samples/sample-code-for-devops-agent-skills

# Terraform
npx skills add https://github.com/antonbabenko/terraform-skill
npx skills add https://github.com/terramate-io/agent-skills

# Kubernetes
npx skills add https://github.com/kubetail-org/kstack
npx skills add https://github.com/chaterm/terminal-skills

# General DevOps
npx skills add https://github.com/Jeffallan/claude-skills
```

---

## Template 10: Creative / Content Production

**Use case:** Video production, social media content, generative media.

### Skills to Load
```bash
# Video
npx skills add https://github.com/digitalsamba/claude-code-video-toolkit
npx skills add https://github.com/video-db/skills
npx skills add https://github.com/shengshu-ai/vidu-skills

# Social media
npx skills add https://github.com/inference-sh/skills

# Multi-modal
npx skills add https://github.com/SamurAIGPT/Generative-Media-Skills
npx skills add https://github.com/aicontentskills
```

---

## Template 11: Rapid Prototype / MVP

**Use case:** Build something fast, polish later.

### Skills to Load (Minimal)
```bash
# Just 3 skills — keep context lean for speed
npx skills add https://github.com/anthropics/skills/tree/main/skills/frontend-design
npx skills add https://github.com/shadcn-ui/ui
npx skills add https://github.com/obra/superpowers
```

### Why Minimal?
- Fast iteration
- Less context overhead
- Once MVP is validated, add specialized skills

---

## Template 12: Production Hardening

**Use case:** Take existing prototype to production-grade.

### Skills to Load
```bash
# Methodology
npx skills add https://github.com/obra/superpowers
npx skills add https://github.com/gsd-build/get-shit-done

# Context optimization
npx skills add https://github.com/mksglu/context-mode

# Security audit
npx skills add https://github.com/cloudflare/security-audit-skill
npx skills add https://github.com/trailofbits/skills

# Testing (if Cloudflare stack)
npx skills add https://github.com/cloudflare/skills
```

---

## How to Use These Templates

1. **Pick the template** that matches your project
2. **Install all skills** in the listed order
3. **Add GLM-specific tweaks** if using GLM 5.2 (see [glm-optimized-usage.md](glm-optimized-usage.md))
4. **Verify each skill** loaded successfully (`/skills` in Claude Code)
5. **Start building** with confidence

---

## See Also

- [choosing-skills.md](choosing-skills.md) — decision framework
- [glm-optimized-usage.md](glm-optimized-usage.md) — GLM-specific tweaks
- [../INSTALL.md](../INSTALL.md) — install commands per agent
