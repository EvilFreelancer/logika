# Logika (formal logic)

**Purpose**: Provides the agent with a classical formal-logic framework based on G. Chelpanov's textbook («Учебник логики»). It enables the model to review and fix the logic of Russian texts, perform rigorous logical analysis, construct and evaluate syllogisms, detect logical fallacies, and apply inductive reasoning methods. All reference material is in Russian.

## Modes

| Mode | How to invoke | What it does |
|------|---------------|--------------|
| **Review** (`logika:review`) | `/logika:review <текст>` (plugin command), or ask: «проверь логику», «логическое ревью», «найди логические ошибки» | Analysis-only report: argument structure, every fallacy named (Russian + Latin), why it is an error, how to fix. The text is **not** rewritten. |
| **Fix** (default) | `/logika` + text, or ask: «исправь логику», «поправь аргументацию» | Short diagnosis, then the text rewritten with corrected reasoning (author's style preserved, minimal edits) + a list of changes. |
| **Problems** | Give a logic textbook problem | Step-by-step solution: check a syllogism, convert a judgment, find the figure/mood, identify Mill's method, restore an enthymeme. |
| **Benchmark** | Only for explicit BQA (yes/no) / MCQA (A/B/C/D) tasks | Single JSON object `{"reasoning": ..., "answer": ...}` for automated grading. |

**When to use**

- Reviewing or fixing the argumentation of a (Russian) text.
- Analyzing arguments or checking the validity of inferences.
- Classifying concepts, judgments, or logical forms; checking definitions and divisions.
- Building or reducing syllogisms, proving statements, or identifying logical errors.
- Applying the laws of thought (identity, non-contradiction, excluded middle, sufficient reason).
- Performing inductive reasoning using Mill's methods, analogies, or hypothesis evaluation.
- Checking the grounds for causal claims and distinguishing a useful measure from a necessary one.

**Core workflow**

1. Identify the argument structure: thesis, premises, conclusions.
2. Determine the form of each inference (syllogism, conditional, disjunctive, immediate, induction, analogy).
3. Load the relevant guides from `references/`. For causal claims, look for independent evidence or a mechanism and check whether it supports the strength of the claim.
4. Name every error (Russian + Latin) and produce the mode-specific output: report, fixed text, or solution.

### Reference files

Six guides cover Chelpanov's terminology. A seventh covers causal claims.

- [`references/concepts.md`](references/concepts.md) — понятия: классификация, определение, деление.
- [`references/judgments.md`](references/judgments.md) — суждения: A/E/I/O, логический квадрат, распределённость, непосредственные умозаключения.
- [`references/syllogism.md`](references/syllogism.md) — силлогизм: фигуры и модусы, сведение, условные/разделительные, энтимемы и сориты.
- [`references/causal.md`](references/causal.md) - обоснование причинно-следственных связей, правило третьего элемента.
- [`references/induction.md`](references/induction.md) — индукция: методы Милля, гипотеза, аналогия, классификация.
- [`references/errors.md`](references/errors.md) — каталог логических ошибок, софизмы и паралогизмы.
- [`references/laws.md`](references/laws.md) — четыре закона мышления.

**Docs**

- [Конспект](docs/konspekt.md) по 26 главам с примерами и чек-листами. В главе XXII разобрана проверка гипотез, в главе XXIV - условия расчёта вероятности;
- [Текст учебника](source/README.md) в формате Markdown, 26 глав с иллюстрациями.

**Why it matters**

Embedding a structured logical reasoning skill allows the agent to go beyond heuristic pattern matching and produce traceable, rule-based arguments. This improves reliability for tasks that require precise logical validation, such as reviewing argumentative texts, educational tutoring, formal debate assistance, or error-checking of analytical writing.

## Install

This skill is distributed through the **rpa-skills** catalog (a Claude Code plugin marketplace), and also installs as a plain **skill folder** (Cursor, OpenAI Codex, Kimi Code CLI, and others).

**As a plugin (Claude Code)** — add the catalog once, then install this skill from it:

```text
/plugin marketplace add EvilFreelancer/rpa-skills
/plugin install logika@rpa-skills
```

**In Coddy**: the rpa-skills catalog is built into [Coddy](https://coddy.dev) as a system source,
so there is nothing to connect. One sync installs this skill together with the rest of the collection
into `~/.coddy/skills/logika/` and keeps it up to date (or press **Sync all** in Settings → Skills):

```bash
coddy skills sync
```

**As a plain skill folder** — copy or symlink this repository into a skill root (its `SKILL.md` lives at the repo root):

| Tool          | Path                          |
|---------------|-------------------------------|
| Coddy         | `~/.coddy/skills/logika/`       |
| Claude Code   | `~/.claude/skills/logika/`      |
| Cursor        | `~/.cursor/skills/logika/`      |
| OpenAI Codex  | `~/.agents/skills/logika/`      |
| Kimi Code CLI | `~/.kimi/skills/logika/`        |

The directory name must match the `name` field in `SKILL.md`.

### Codex standalone installation

Logika uses the repository root as the skill directory. For a new installation, clone the full tree into an unused directory:

```bash
git clone --depth 1 https://github.com/EvilFreelancer/logika.git ~/.agents/skills/logika
```

Alternatively, pass `--repo EvilFreelancer/logika --path . --name logika --method download --dest "$HOME/.agents/skills"` to `$skill-installer`'s `install-skill-from-github.py`. This downloads the complete archive. If your setup uses `~/.codex/skills/`, use that directory instead of `~/.agents/skills/` throughout.

**If `SKILL.md` is present but `references/` is missing**, a root-only sparse checkout may have excluded all subdirectories ([#3](https://github.com/EvilFreelancer/logika/issues/3)). For a dedicated Logika clone with sparse checkout enabled, restore the full tree:

```bash
skill="$HOME/.agents/skills/logika"
[ -e "$skill/.git" ] && git -C "$skill" sparse-checkout disable
```

For a copy without Git metadata, back up the incomplete folder and reinstall from the full archive or clone above. Before restarting Codex, look for `references/`, `docs/` and `source/` alongside `SKILL.md`. The `references/` directory should contain all seven [reference files](#reference-files).

## How to invoke

- **Slash command** — type `/logika` in agent chat; with the plugin installed, `/logika:review` runs the analysis-only mode.
- **`@` context** — attach the skill folder or `SKILL.md` to ground the message in these instructions.
- **Automatic** — the agent may load the skill on its own when your request matches the `description` in `SKILL.md`.

## Source & attribution

Part of **[rpa-skills](https://github.com/EvilFreelancer/rpa-skills)** — [Pavel Rykov](https://t.me/evilfreelancer)'s agent-skills collection (see [notes on vibe coding](https://t.me/evilfreelancer/1485) and the prompt collection [cursor-vibe-prompts](https://github.com/EvilFreelancer/cursor-vibe-prompts)).

The six core guides draw on **G. Chelpanov's** classical formal-logic textbook «Учебник логики» (public domain). The [included text](source/README.md) and the [study notes](docs/konspekt.md) use the same chapter numbering.

The supplementary [causal guide](references/causal.md) adapts the third-element heuristic described in [PR #8](https://github.com/EvilFreelancer/logika/pull/8) in the context of Goldratt's thinking processes. It is not a rule from Chelpanov's textbook.

Licensed under the MIT License — see [LICENSE](LICENSE).
