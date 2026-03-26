# AI Skills

Claude Code skills for building and maintaining React + Vite applications. These skills enforce consistent architecture, styling, and code quality across the project.

## Skills

### [FDD-architecture](skills/FDD-architecture/)

Feature-Driven Development standards for organizing React + Vite apps. Covers project structure, feature encapsulation, import conventions, naming, and React quality principles (KISS, YAGNI, Composition, a11y).

**Triggers on:** project structure, feature organization, component placement, building new features, React patterns

### [tailwind-v4-best-practices](skills/tailwind-v4-best-practices/)

Production-grade Tailwind CSS v4 with design system thinking. Covers semantic design tokens, `@theme` configuration, OKLCH colors, and v3-to-v4 migration.

**Triggers on:** Tailwind CSS, styling, design tokens, theme config, OKLCH, component styling

### [code-review](skills/code-review/)

Review orchestrator that validates code against the other two skills plus frontend security standards. Produces structured `.md` review reports with severity ratings and merge decisions.

**Triggers on:** code review, PR review, security audit, standards check

## How They Work Together

```
FDD-architecture          tailwind-v4-best-practices
(structure + React)       (styling + design tokens)
        \                       /
         \                     /
          v                   v
         code-review
         (validates against both + security)
```

- **FDD-architecture** and **tailwind-v4-best-practices** are the source of truth for how to write code
- **code-review** doesn't define its own standards — it loads the other skills and checks code against them

## Skill Structure

Each skill follows this pattern:

```
skill-name/
├── SKILL.md              # Core instructions (always loaded when triggered)
├── references/           # Deep-dive docs (loaded selectively by topic)
├── rules/                # Granular rules (loaded selectively by need)
└── evals/
    └── evals.json        # Test cases for validating the skill
```

`SKILL.md` is kept lean (~100-200 lines) with reference tables that tell the agent which file to load for which task. This avoids dumping the entire skill into context when only part of it is needed.

## Installation

Add this repo as a skills source in your Claude Code project:

```bash
claude mcp add-skills /path/to/ai-skills/skills
```

Or reference individual skills by path in your project's `.claude/settings.json`.

## Adding a New Skill

1. Create `skills/your-skill/SKILL.md` with YAML frontmatter (`name`, `description`)
2. Keep the SKILL.md body under 500 lines
3. Put detailed content in `references/` with a loading table in SKILL.md
4. Add test cases in `evals/evals.json`
5. If the skill is used during code review, update `code-review/SKILL.md` to reference it
