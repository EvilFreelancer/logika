# Authoring & maintaining the `logika` skill

Agent guide for working **inside this skill repository**. Read it before editing `SKILL.md`, the README,
or any plugin manifest.

> Naming (Russian): the adjective for "agent / agentic" is **«агентный»**, never «агентский».

## Repository layout

This skill is packaged for **Claude Code**, **Cursor**, and **OpenAI Codex** (and installs as a plain
skill folder for Kimi Code CLI and others). **Coddy** installs it from the `rpa-skills` catalog,
which Coddy has built in.

```
logika/
├─ .claude-plugin/
│  └─ plugin.json        # Claude Code plugin manifest
├─ .cursor-plugin/
│  └─ plugin.json        # Cursor plugin manifest
├─ .codex-plugin/
│  └─ plugin.json        # Codex plugin manifest (interface block + skills: "./")
├─ SKILL.md              # CANONICAL skill: YAML frontmatter + instructions (repo root)
├─ references/           # bundled assets (Russian, terminology per Chelpanov)
├─ commands/
│  └─ review.md          # /logika:review plugin command (analysis-only mode)
├─ docs/
│  └─ konspekt.md        # per-chapter конспект of the source textbook
├─ source/               # Chelpanov's textbook in Markdown (README.md) and illustrations (assets/)
├─ README.md             # human overview
├─ AGENTS.md             # this file
└─ LICENSE
```

## ⚠️ Golden rule: a change anywhere must be synced across the whole skill

The same facts (the skill text, its `version`, its `description`) are duplicated in several files so the
skill works across platforms. **Whenever you edit one, propagate the change to every place it is mirrored —
in the same commit.** Nothing here is allowed to drift.

### 1. `SKILL.md` lives at the repo root — single canonical copy

- `SKILL.md` (repo root) — **canonical**. The repo itself is the skill folder: copy or symlink the whole
  repository into `~/.claude/skills/logika/`, `~/.cursor/skills/logika/`, etc.
- Bundled assets (`references/`, `docs/`, `source/`) live next to it and are referenced by relative path.
- The skill text and its `references/` are **in Russian** (terminology per Chelpanov); keep new material
  in Russian too.

### 2. `version` must match in every manifest

When you bump the version, update it in **all** of these:

- `metadata.version` in the `SKILL.md` frontmatter (repo root).
- `.claude-plugin/plugin.json`
- `.cursor-plugin/plugin.json`
- `.codex-plugin/plugin.json`

Then mirror the new number into the `rpa-skills` catalog - see section 4.

### 3. `description` must stay consistent across manifests

The `description` in `SKILL.md` is Russian (it drives auto-triggering for Russian users); the three
plugin manifests share one consistent English description (plus a shorter `interface.shortDescription`
in the Codex manifest). Keep the meaning in step when either changes.

Quick check that the version is identical everywhere:

```bash
grep -RhoE '"version"\s*:\s*"[^"]+"' .claude-plugin .cursor-plugin .codex-plugin | sort -u
```

### 4. Every version bump must be mirrored into the `rpa-skills` catalog

This skill is published through the **[rpa-skills](https://github.com/EvilFreelancer/rpa-skills)** marketplace,
which keeps its **own copy** of this skill's `version` and `description`. Until the catalog is updated, anyone
installing from the marketplace still gets the old metadata. The catalog **follows, never leads** - release
here first, then update it in the same session. The full process lives in that repo's `AGENTS.md`.

**MANDATORY** whenever `version` or `description` changes here:

1. `.claude-plugin/marketplace.json` (catalog) - in the `logika` entry set `version` to the new number and
   refresh `description` if it changed.
2. `.agents/plugins/marketplace.json` (catalog, Codex) - no per-plugin `version` there; the entry points at
   `ref: main`, so the version follows by itself. Refresh `description` if it changed, and the `ref` only
   when the entry pins a tag or a sha.
3. Top-level `metadata.version` in **both** catalog manifests - bump the **patch** level on every mirrored
   skill release (`2.2.0` -> `2.2.1`), and keep the two manifests identical. A skill added, removed, or
   renamed is a bigger event and takes a minor bump instead.
4. `README.md` (catalog) - the Skills-table row, only when the purpose or the description changed.

Verify from a checkout of the catalog:

```bash
grep -A3 '"name": "logika"' .claude-plugin/marketplace.json
python3 -m json.tool .claude-plugin/marketplace.json  >/dev/null && echo claude-ok
python3 -m json.tool .agents/plugins/marketplace.json >/dev/null && echo codex-ok
```

## `SKILL.md` frontmatter

```yaml
---
name: logika
metadata:
  version: "<semver>"       # major.minor.patch
description: >
  When to use this skill and the triggers that should load it. Be specific — the agent uses this text
  to auto-select the skill.
---
```

- `name` **must** equal the directory name `logika` and the slash command (`/logika`).
- Bump `version` on every substantive change, and mirror it into the `rpa-skills` catalog (section 4).

## README.md

Human-facing overview: purpose, when to use, usage examples, install (plugin + folder), and a
**Source & attribution** section. Keep it in step with `SKILL.md`.

## If the skill ships code

Put scripts under `scripts/` at the repo root. Add tests where it makes sense and make sure they pass
before committing.

## Commit checklist

- [ ] `SKILL.md` edited where needed (Russian, terminology per Chelpanov).
- [ ] `version` bumped and identical in `SKILL.md`, `.claude-plugin/plugin.json`,
      `.cursor-plugin/plugin.json`, `.codex-plugin/plugin.json`.
- [ ] `description` consistent across all manifests (and `interface.shortDescription` in Codex).
- [ ] README updated.
- [ ] Release mirrored into the `rpa-skills` catalog: plugin `version` and `description` in
      `.claude-plugin/marketplace.json`, `description` in `.agents/plugins/marketplace.json`,
      catalog `metadata.version` patch-bumped in both, README row when the description changed.
- [ ] Conventional commit message, e.g. `feat(logika): …` / `fix(logika): …`.

---

Part of the **[rpa-skills](https://github.com/EvilFreelancer/rpa-skills)** collection — see its `AGENTS.md`
for the collection-wide authoring process, and [cursor-vibe-prompts](https://github.com/EvilFreelancer/cursor-vibe-prompts).
