# Installation Guide

The skill is a folder with `SKILL.md` at the root and a `references/` directory. Install it wherever your agent looks for skills.

---

## Clone

```bash
git clone https://github.com/navidamirnejat-design/ecommerce-seo-skill.git
cd ecommerce-seo-skill
```

---

## Claude Code

### Global (all projects)

```bash
mkdir -p ~/.claude/skills
cp -R /path/to/ecommerce-seo-skill ~/.claude/skills/ecommerce-seo
```

Result:

```text
~/.claude/skills/ecommerce-seo/
├── SKILL.md
├── references/
└── ...
```

### Project-level

```bash
mkdir -p .claude/skills
cp -R /path/to/ecommerce-seo-skill .claude/skills/ecommerce-seo
```

Restart the agent or reload the session, then invoke it by name or by asking an SEO question.

---

## OpenCode

### Project-level

```bash
mkdir -p .opencode/skills
cp -R /path/to/ecommerce-seo-skill .opencode/skills/ecommerce-seo
```

### Global

```bash
mkdir -p ~/.config/opencode/skills
cp -R /path/to/ecommerce-seo-skill ~/.config/opencode/skills/ecommerce-seo
```

The skill should appear in the available skills list after a reload.

---

## Cursor

Cursor supports project rules and agent skills depending on version.

**Option A — skills folder (if supported):**

```bash
mkdir -p .cursor/skills
cp -R /path/to/ecommerce-seo-skill .cursor/skills/ecommerce-seo
```

**Option B — project rules:**

1. Copy `SKILL.md` content into `.cursor/rules/ecommerce-seo.mdc`.
2. Keep `references/` in the repo.
3. Add: “Read `references/INDEX.md` and the matching reference before answering SEO questions.”

---

## Codex / other agents

If the agent supports `SKILL.md`-style skills, point it at the folder. If not:

1. Paste `SKILL.md` into the system prompt / project instructions.
2. Keep `references/` in the project.
3. Tell the agent to read the relevant file before answering.

Example system instruction:

```text
You are an e-commerce SEO assistant. Before answering, read SKILL.md and the
reference file that matches the task from references/INDEX.md. Cite the file
and source URL for non-obvious claims. Never invent statistics.
```

---

## Manual use (no agent)

1. Read `references/INDEX.md`.
2. Pick the file for your task.
3. Use `references/12-playbooks.md` as the execution checklist.
4. Use `references/14-templates-scripts.md` for templates.

---

## Verify the install

Ask the agent:

```text
What files are in your ecommerce-seo skill references folder?
```

It should list `00-framework.md` through `16-sxo-and-drift.md`.

Or:

```text
Use the ecommerce-seo skill to audit my category pages.
```

If the skill does not appear:

- Confirm `SKILL.md` is at the root of the installed folder.
- Confirm the folder name is `ecommerce-seo`.
- Restart the agent/session.
- Check that the agent's skills directory is correct for your version.

---

## Updating

```bash
cd /path/to/ecommerce-seo-skill
git pull
cp -R . ~/.claude/skills/ecommerce-seo
```

Or use a symlink for development:

```bash
ln -s /path/to/ecommerce-seo-skill ~/.claude/skills/ecommerce-seo
```

---

## Uninstalling

Remove the installed folder:

```bash
rm -rf ~/.claude/skills/ecommerce-seo
```

No other files are modified.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Skill not listed | Check folder name and `SKILL.md` location; restart |
| Agent ignores references | Add an explicit instruction to read `references/INDEX.md` |
| Paths break after copying | Keep the folder structure (`SKILL.md` + `references/`) |
| Agent gives generic advice | Ask it to cite the reference file and source URL |
| Agent invents data | Remind it of the “do not invent statistics” rule in `SKILL.md` |
