# Guide — Choosing Skills

How to pick the right skills without bloating context or hurting output quality.

---

## The 5 Golden Rules

### 1. Less is More
**Load no more than 5–7 skills at once.** Every skill adds tokens to context — too many dilutes focus and hurts output quality. The AI can't follow 20 sets of rules simultaneously.

### 2. Stack Complementary, Not Overlapping
- ✅ Good stack: `taste-skill` (anti-slop) + `frontend-design` (principles) + `styleseed` (brand skin) + `shadcn/ui` (components)
- ❌ Bad stack: `taste-skill` + `impeccable` + `hallmark` + `calm-design` (all anti-slop skills — they fight for the same decisions)

### 3. Match Skill to Stack
- React project → `shadcn/ui` skill
- Vue project → find Vue-specific skills
- Cloudflare Workers → `cloudflare/skills`
- Postgres → DB skills, not MongoDB skills

### 4. Check the Date
Skills can be outdated:
- Tailwind v3 skills don't help with v4
- Next.js 14 skills miss App Router features
- Always check last-update date before loading

### 5. Read the SKILL.md
Skill quality varies wildly. Some are excellent (anthropics/skills, obra/superpowers). Some are stubs with 1 paragraph. Read before trusting.

---

## Decision Framework

### For Frontend Work
```
Do you want anti-AI-look design?
├── YES → Load taste-skill + anthropics/frontend-design
│   ├── Need brand-specific look? → Add styleseed (pick skin)
│   ├── Need slop detection? → Add impeccable
│   ├── Need motion polish? → Add emilkowalski/skills
│   └── Need color science? → Add meodai/skill.color-expert
└── NO → Just use shadcn/ui skill + Tailwind

What component library?
├── shadcn/ui → Official shadcn skill + masonjames/shadcnblocks-skill
├── Radix → Radix UI Design System skill
├── Tailwind only → Tailwind v4 + design system skills
└── Custom → design-system-builder-skills
```

### For Backend Work
```
What's your stack?
├── Cloudflare Workers → cloudflare/skills (official) + dmmulroy/cloudflare-skill
├── Hono + Workers → Add bobmatnyc/hono-cloudflare
├── Node.js API → softaworks/agent-toolkit + iliaal/ai-skills
├── Database work → Check 10-data-analytics.md for DB skills
└── General methodology → obra/superpowers or gsd-build/get-shit-done
```

### For DevOps
```
What's your cloud?
├── AWS → aws-samples/sample-code-for-devops-agent-skills + aws-agent-skills
├── Cloudflare → cloudflare/skills (official)
├── Terraform → antonbabenko/terraform-skill
├── Kubernetes → kubetail-org/kstack + chaterm/terminal-skills
└── Multi-cloud → Check 06-devops-cloud.md
```

### For Security
```
What's the goal?
├── Audit existing code → cloudflare/security-audit-skill
├── AppSec (SAST/DAST) → AgentSecOps/SecOpsAgentKit
├── Pentesting → transilienceai/communitytools + waybarrios/cyber-agent
├── Zero Trust → cloudflare-one + Cloudflare One Stack
└── General cybersecurity → mukul975/Anthropic-Cybersecurity-Skills
```

### For Research
```
What phase of research?
├── Lit review → semantic-scholar skill + Arxiv Search
├── Paper writing → Master-cai/Research-Paper-Writing-Skills
├── Full pipeline → imbad0202/academic-research-skills
├── Experiments → firecrawl/AI-research-SKILLs
└── Paper → code/course → KaguraTart/paper-to-course
```

---

## Anti-Patterns to Avoid

### ❌ Loading 15 skills because "more is better"
Result: context bloat, AI gets confused, output quality drops.

### ❌ Loading skills for stack you don't use
Example: Loading Vue skills for a React project. Just noise.

### ❌ Trusting skills blindly for production
Always review generated auth/security code, even from the best skills.

### ❌ Mixing competing skills
Example: taste-skill + hallmark + calm-design all try to do "anti-slop." Pick one.

### ❌ Loading old skills for new frameworks
Tailwind v3 skill + Tailwind v4 project = broken output.

---

## Project-Type Quick Picks

### Landing Page / Marketing Site
- `leonxlnx/taste-skill`
- `anthropics/frontend-design`
- `bitjaru/styleseed` (pick brand skin)
- Official `shadcn/ui` skill

### SaaS Dashboard
- `anthropics/frontend-design`
- Official `shadcn/ui` skill
- `masonjames/shadcnblocks-skill` (2500+ blocks)
- `meodai/skill.color-expert`
- `emilkowalski/skills` (for motion)

### Cloudflare Workers App
- `cloudflare/skills` (official)
- `dmmulroy/cloudflare-skill`
- `jezweb/claude-skills` (per-service)
- `cloudflare/security-audit-skill`

### Research Project
- `imbad0202/academic-research-skills`
- `Master-cai/Research-Paper-Writing-Skills`
- `semantic-scholar skill`
- `KaguraTart/paper-to-course`

### Educational Platform
- `GarethManning/education-agent-skills` (165 pedagogical skills)
- `HKUDS/DeepTutor`
- `bevibing/tutor-skills`

### E-commerce Site
- `anthropics/frontend-design`
- Official `shadcn/ui` skill
- `coreyhaines31/marketingskills`
- `AgricIDaniel/claude-seo`

---

## See Also

- [skill-stack-templates.md](skill-stack-templates.md) — ready-to-use stacks
- [glm-optimized-usage.md](glm-optimized-usage.md) — GLM-specific tweaks
- [../INSTALL.md](../INSTALL.md) — install commands per agent
