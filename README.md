# Business Website Generator Skill

A reusable agent skill for building polished, industry-specific, functional business websites.

## Install for Claude Code

User-wide installation:

```bash
mkdir -p ~/.claude/skills
unzip business-website-generator.zip -d /tmp
cp -R /tmp/business-website-generator ~/.claude/skills/business-website
```

Then invoke:

```text
/business-website
```

Project-only installation: copy the `business-website-generator` folder into:

```text
your-project/.claude/skills/business-website/
```

## Install for Codex

User-wide installation:

```bash
mkdir -p ~/.agents/skills
unzip business-website-generator.zip -d /tmp
cp -R /tmp/business-website-generator ~/.agents/skills/business-website
```

Then start/reload Codex if needed and invoke the skill using `$business-website` or select it from `/skills`.

Project-only installation: copy the folder into:

```text
your-project/.agents/skills/business-website/
```

## Frontend design skill (recommended)

Install Anthropic's separate frontend-design skill to strengthen visual direction and implementation.

Claude Code:

```bash
npx skills@latest add anthropics/skills --skill frontend-design --agent claude-code --yes
```

Codex:

```bash
npx skills@latest add anthropics/skills --skill frontend-design --agent codex --yes
```

The business-website skill works without it, but will use its own design discovery and critique process if the design skill is unavailable.

## Usage

```text
/business-website
```

Optional arguments:

```text
/business-website bakery
/business-website "pet supplies ecommerce website"
```

The skill will inspect the repository, ask for missing configuration, ask for additional notes last, summarize the brief, and then implement the agreed website.

## Notes

- The folder name determines the slash-command name in Claude Code.
- Codex skill invocation is generally `$business-website` or through the skill picker; exact slash-command behavior can differ by Codex surface/version.
- The skill does not provision paid services, create external accounts, deploy, or perform destructive database operations without approval.
- Fictional portfolio brands can look polished without pretending invented reviews, credentials, or transactions are genuine.
