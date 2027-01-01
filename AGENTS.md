# Agent Conventions

Guidance for AI agents working in this repository.

## Skill Structure

### YAML Frontmatter

Every `SKILL.md` starts with YAML frontmatter containing `name` and `description`; both are required because skills missing either field fail to install via `npx skills`.

| Field | Rule |
|-------|------|
| `name` | Lowercase kebab-case, matching the skill's directory name. |
| `description` | The primary mechanism for triggering the skill — state **what** it does *and* **when** to use it (specific phrases, file types, contexts). |

### Constraint Lists (MUST DO / MUST NOT DO)
- Each bullet must be a **single concise line** — no nested examples, no YAML blocks, no multi-sentence explanations.
- A constraint is an actionable rule ("Use secrets for sensitive data"), not a tutorial.
- If a constraint needs context, examples, or a rationale, move it to a dedicated section below the list.

```markdown
<!-- Good -->
- Add a `kubernetes.io/description` annotation to every resource

<!-- Bad — too long for a list item -->
- Add a `kubernetes.io/description` annotation to every resource with a
  concise one-line summary of what the resource does; this makes
  `kubectl describe` output far more readable, e.g.:
      ```yaml
      ...
      ```
```

### Detailed Explanations
When a constraint or pattern needs supporting detail (examples, rationale, tables of good vs. bad values), create a dedicated section rather than expanding the list item. Place this section **after** Constraints and **before** Common YAML Patterns.

```markdown
## Annotations

### `kubernetes.io/description`
Every resource should include this annotation with a single-line, human-readable
summary of **what the resource does**. ...

| Kind | Description |
|------|-------------|
| Deployment | "`my-api` - stateless web API handling image processing" |
```

### Progressive Disclosure
Follow the three-level structure already established in existing skills:
1. **SKILL.md** — concise rules and patterns (under 500 lines)
2. **references/** — deep-dive docs loaded on demand
3. **scripts/** — deterministic utilities

Do not bloat SKILL.md with content that belongs in `references/`.

### Writing Style
- Explain **why** behind instructions rather than relying on emphasis (all-caps, "must", "always").
- Use imperative mood for actionable rules.
- Prefer tables over paragraphs when presenting reference data.
- Keep examples concrete and drawn from real use cases, not toy examples.

### Sanitizing Sensitive URLs
- Replace all references to internal hostnames, domains, or URLs (e.g. `*.duckdns.org`, Gogs/self-hosted URLs) with generic placeholder domains like `example.com` before sharing code publicly.

## Creating New Skills

- Place new skills in `skills/<skill-name>/SKILL.md`; this is the standard discovery directory for the `npx skills` CLI, and skills install as `--skill <skill-name>`.
- Follow the `opencode-skill-creator` skill installed at `.agents/skills/opencode-skill-creator/` for the full authoring, evaluation, and optimization workflow.
- Keep one skill per directory; don't mix unrelated guidance into a single SKILL.md.

## README Skills Index

The root `README.md` has a "Skills" section that indexes every skill in the repository with a link and a one-line description. Keep it in sync with the `skills/` directory whenever skills are added, updated, or removed:

- Update the "Skills" section of `README.md` when a skill is created, renamed, or deleted.
- Add a new entry for each new skill, alphabetically ordered, linking to `skills/<name>` with a one-line description derived from the skill's purpose.
- Remove entries for deleted skills and update descriptions that no longer match the skill's current behavior.
- Verify that every directory in `skills/` appears in the "Skills" section before committing changes.