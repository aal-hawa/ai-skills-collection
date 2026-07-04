# Contributing

PRs welcome! This is a curated directory of AI Agent Skills.

## How to Add a Skill

1. **Pick the right category file** in `categories/`
2. **Add a row** to the appropriate table with:
   - Skill name (linked to GitHub repo)
   - URL (real, verified — no fabrication)
   - 1-sentence description
   - Last update date
   - Star count (if available)
3. **Verify the URL** is real by visiting it
4. **Open a PR** with a clear commit message

## Categories

| # | Category | File |
|---|----------|------|
| 01 | Official Skills | `categories/01-official-skills.md` |
| 02 | Awesome Lists | `categories/02-awesome-lists.md` |
| 03 | Frontend Design | `categories/03-frontend-design.md` |
| 04 | Backend & Architecture | `categories/04-backend-architecture.md` |
| 05 | Cloudflare | `categories/05-cloudflare.md` |
| 06 | DevOps & Cloud | `categories/06-devops-cloud.md` |
| 07 | Security | `categories/07-security.md` |
| 08 | Research & Academic | `categories/08-research-academic.md` |
| 09 | Creative & Content | `categories/09-creative-content.md` |
| 10 | Data & Analytics | `categories/10-data-analytics.md` |
| 11 | Business & Marketing | `categories/11-business-marketing.md` |
| 12 | Education & Learning | `categories/12-education-learning.md` |
| 13 | Context Engineering | `categories/13-context-engineering.md` |
| 14 | Browser Automation | `categories/14-browser-automation.md` |
| 15 | Marketplaces & Directories | `categories/15-marketplaces-directories.md` |

## Rules

- **No fabricated URLs.** Every URL must be real and verified.
- **No duplicates.** Check existing entries first.
- **Prefer 2025–2026 skills.** The ecosystem moves fast — old skills may be outdated.
- **Include stars if known.** If GitHub stars are visible in the README, include them.
- **Categorize correctly.** A Cloudflare skill goes in `05-cloudflare.md`, not `04-backend-architecture.md`.
- **One skill per row.** Don't bundle multiple skills in one table row.

## Format

```markdown
| **owner/repo-name** | https://github.com/owner/repo-name | Description here. ~XXK★ | 2025–2026 |
```

Use:
- `**` for bold skill names
- Direct GitHub URLs (not marketplace mirrors, unless that's the only source)
- `~XXK★` for approximate star counts (with tilde to indicate approximate)
- `2025–2026` for last-update range (or specific date like `Jul 2, 2026`)

## Style

- Description: 1 sentence, focused on what the skill does
- Be honest about caveats (e.g., "star count unverifiable")
- Note if a skill is proposal-stage or unverified

## Issues

If you find a broken link or outdated info, please open an issue rather than a PR — easier to track.

## License

By contributing, you agree that your contributions are licensed under the MIT License.
