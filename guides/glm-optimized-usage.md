# Guide — GLM-Optimized Usage

How to get the most from Agent Skills when using **GLM 5.2** (or any non-Claude model). Most skills were written for Claude, but they transfer well — with a few tweaks.

---

## What Transfers Perfectly

These parts are **model-agnostic** — any capable model benefits:

| Part of typical skills | Why it works for GLM |
|-----------------------|---------------------|
| Design principles (hero as thesis, typography carries personality, etc.) | Universal design truth — not Claude-specific |
| 6-step workflows (brainstorm → explore → plan → critique → build → critique) | Pure process — works for any reasoning model |
| "Three AI default looks" warnings | Helps GLM too — GLM has its own defaults that overlap |
| Self-critique loops | GLM is good at self-reflection when prompted |
| "Spend boldness in one place" rule | Universal design wisdom |
| Writing/copy guidance | Pure craft — not model-tied |

**Verdict:** ~85% of typical skill content is pure gold for GLM. Load skills as-is.

---

## Where GLM 5.2 Differs From Claude

### 1. Voice / Framing Sensitivity
Skills often open with persona-framing like *"Approach this as the design lead at a small studio..."*

- **Claude:** Responds strongly to roleplay, persona activates deeply
- **GLM 5.2:** More task-oriented, responds better to direct instructions than character setup

**Fix:** Add an explicit persona-priming line to your prompt:
> "Adopt this persona fully: you are a design lead at a small studio..."

### 2. GLM's Default Looks Differ
Skills often warn about Claude's defaults (cream background, serif+terracotta, newspaper layouts). GLM has its own defaults:

- More "corporate" feel — tends toward blue gradients
- Cleaner/more conventional layouts than Claude
- Slightly less editorial, slightly more "SaaS-template"
- Strong on technical UI, weaker on editorial flourish

**Fix:** Add a "GLM anti-defaults" block to design prompts:
```
GLM-specific anti-defaults (also avoid):
- Blue gradient hero sections
- Generic SaaS card grids (3 features × icon+title+text)
- "Trusted by [logos]" strips
- Default Tailwind blue (#3B82F6)
- Centered everything
- Indigo→violet gradients
```

### 3. GLM's Strengths vs Claude's
| Capability | Claude | GLM 5.2 |
|-----------|--------|---------|
| Editorial typography | Stronger | Good, but more conventional |
| Bold aesthetic risk-taking | Stronger | More conservative by default |
| Technical UI (dashboards, etc.) | Strong | **Stronger** |
| Multilingual (CJK + Latin) | Good | **Stronger** |
| Following complex multi-step briefs | Strong | Strong |
| Self-critique loops | Strong | Good (needs explicit prompt) |

**Fix:** Push harder in your prompt — explicitly ask for "one bold aesthetic risk" since GLM won't take it on its own.

---

## GLM-Specific Prompt Additions

### Tweak 1: Add an explicit anti-GLM-defaults block
Add this to design prompts:
```
GLM-specific anti-defaults (also avoid):
- Blue gradient hero sections
- Generic SaaS card grids (3 features × icon+title+text)
- "Trusted by [logos]" strips
- Default Tailwind blue (#3B82F6)
- Centered everything
- Indigo→violet gradients
```

### Tweak 2: Force the persona
GLM responds well to explicit role-priming:
```
Before generating, write 2 sentences in character as the
[studio design lead / senior engineer / etc.] describing
your read on this brief. Then design.
```

### Tweak 3: Force the self-critique
GLM needs it made explicit:
```
After your first draft, write a "Critique" section listing:
- What feels templated
- What feels AI-generated  
- What you'd revise
Then apply the revisions.
```

### Tweak 4: Force boldness
```
Take ONE real aesthetic risk you can justify. Don't play it safe.
```

### Tweak 5: Pair with taste-skill
`taste-skill` was built model-agnostically and adds **tunable variance** — which compensates for GLM's conservative tendencies. Set variance to "high" for GLM.

---

## Skills That Work Best for GLM

### Strong Fit (Load Confidently)
- `cloudflare/skills` — structured technical content, GLM excels
- `anthropics/frontend-design` — principles transfer perfectly
- `bitjaru/styleseed` — explicit brand skins override any model defaults
- `shadcn/ui` skill — component patterns are universal
- `softaworks/agent-toolkit` — backend patterns, GLM's strength
- `cloudflare/security-audit-skill` — structured audit pipeline
- `meodai/skill.color-expert` — analytical, fits GLM's analytical strength
- `imbad0202/academic-research-skills` — structured research workflow

### Needs Tweaking (Load with GLM Additions)
- `leonxlnx/taste-skill` — works but add GLM anti-defaults
- `pbakaus/impeccable` — slop detectors catch Claude defaults; add GLM defaults
- `emilkowalski/skills` — motion principles transfer; explicitly ask for boldness

### Skip for GLM (Claude-Specific in Practice)
- Skills that depend on Claude's Artifacts feature
- Skills that assume Claude's specific style tendencies

---

## The GLM 5.2 Quality Comparison

| Model | With `anthropics/frontend-design` | Result |
|-------|----------------------------------|--------|
| Claude 4.5 Sonnet | The skill was made for it | Best-in-class output |
| GPT-5 / Codex | Skill transfers well | Excellent output |
| **GLM 5.2** | Skill works, needs tweaks | **Strong output, slightly safer** |
| Gemini 2.5 | Skill works | Good output |
| Llama 3.3 | Skill works but model weaker | Decent output |

**Verdict for GLM 5.2:** 8/10 with the skill as-is, 9/10 with the tweaks above, 10/10 with `taste-skill` + `styleseed` stacked.

---

## Sample GLM-Optimized Prompt Template

```
[Skills loaded]
- anthropics/frontend-design
- leonxlnx/taste-skill
- bitjaru/styleseed (Linear skin)

[Project]
Redesign the homepage of [site]. Stack: Next.js 16 + Tailwind v4 + shadcn/ui.

[Persona]
Adopt fully: you are a design lead at a small studio known for distinctive
visual identities. Before generating, write 2 sentences describing your
read on this brief.

[Visual Direction]
- Linear-style aesthetic: dark navy background, sharp geometric typography
  (Inter or Geist), single electric accent color
- No gradients, no cream, no newspaper layouts

[GLM anti-defaults — also avoid]
- Blue gradient hero sections
- Generic SaaS card grids
- "Trusted by [logos]" strips
- Default Tailwind blue (#3B82F6)
- Indigo→violet gradients

[Boldness]
Take ONE real aesthetic risk you can justify.

[Workflow]
1. Brainstorm a compact design plan (color, type, layout, signature element)
2. Critique the plan — revise if any part feels templated
3. Build following the revised plan
4. Self-critique the output — list what feels AI-generated, then revise

[Constraints]
- Preserve existing brand: [list brand elements]
- Mobile-first responsive
- Reduced-motion respected
```

---

## See Also

- [choosing-skills.md](choosing-skills.md) — picking the right skills
- [skill-stack-templates.md](skill-stack-templates.md) — ready-to-use stacks
