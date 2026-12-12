# Business Website Skills

Two reusable agent skills for business websites:

| Skill | Use it to |
|-------|-----------|
| [`business-website`](business-website/SKILL.md) | Build a new polished, industry-specific, functional business website from a guided configuration. |
| [`business-website-redesign`](business-website-redesign/SKILL.md) | Audit an existing business website and improve its design, content, and functionality in place, without rebuilding the app. |

## Install for Claude Code

User-wide installation:

```bash
git clone https://github.com/rkbart/business-website-generator /tmp/business-website-generator
mkdir -p ~/.claude/skills
cp -R /tmp/business-website-generator/business-website ~/.claude/skills/
cp -R /tmp/business-website-generator/business-website-redesign ~/.claude/skills/
```

Project-only installation: copy the skill folders into `your-project/.claude/skills/`.

Then invoke:

```text
/business-website
/business-website-redesign
```

## Install for Codex

User-wide installation:

```bash
git clone https://github.com/rkbart/business-website-generator /tmp/business-website-generator
mkdir -p ~/.agents/skills
cp -R /tmp/business-website-generator/business-website ~/.agents/skills/
cp -R /tmp/business-website-generator/business-website-redesign ~/.agents/skills/
```

Project-only installation: copy the skill folders into `your-project/.agents/skills/`.

Start/reload Codex, then invoke with `$business-website` / `$business-website-redesign` or pick from `/skills`.

## Install for opencode

opencode also discovers skills in `~/.agents/skills/` (and `~/.config/opencode/skills/`), so the Codex install above works. To get slash commands, add a command file per skill, e.g. `~/.config/opencode/commands/business-website.md`:

```markdown
---
description: Build a business website (loads the business-website skill)
---

Use the skill tool to load the `business-website` skill, then follow it.

$ARGUMENTS
```

Do the same for `business-website-redesign.md`.

## Frontend design skill (recommended)

Both skills use Anthropic's separate frontend-design skill for visual direction when it is installed.

```bash
npx skills@latest add anthropics/skills --skill frontend-design --agent claude-code --yes
npx skills@latest add anthropics/skills --skill frontend-design --agent codex --yes
```

They work without it, using their own design process.

## Usage

### Build a new site

```text
/business-website
/business-website bakery
/business-website "pet supplies ecommerce website"
```

Run it in an empty folder for a new site. It inspects the repository, asks for missing configuration (additional notes last), summarizes the brief, then implements the agreed website. Mobile is built and checked as its own layout (390 / 768 / 1440px), not a squeezed desktop.

### Redesign an existing site

```text
/business-website-redesign
/business-website-redesign "homepage and booking flow, make it feel more premium"
```

Run it inside the existing project. It audits the site (desktop and mobile screenshots, content, UX, bugs, accessibility, SEO, performance), reports ranked findings, confirms scope with you, then applies the smallest effective changes and verifies them with before/after comparisons. It keeps the current stack, URLs, data, and working features, and only proposes a rebuild with evidence and your approval. If the project has no git history, it offers to snapshot it first so every change can be reverted. Mobile responsiveness is always part of the audit and the fixes.

## Notes

- The folder name determines the slash-command name in Claude Code.
- Codex invocation is generally `$skill-name` or through the skill picker; exact behavior can differ by Codex surface/version.
- Neither skill provisions paid services, creates external accounts, deploys, or performs destructive database operations without approval.
- Fictional portfolio brands can look polished without pretending invented reviews, credentials, or transactions are genuine.
