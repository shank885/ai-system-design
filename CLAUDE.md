# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

The owner's personal, **in-progress** system design learning path (Level 0 →
AI/ML systems), written as Markdown. There is no code, build, lint, or test
tooling — the "work" here is writing and revising modules. The owner is working
through it in order: a module is written, they read it and take its quiz, and
only then is it marked done and the next one started. Check `PROGRESS.md` for
where they currently are; later modules don't exist yet, so don't write ahead
or reference unwritten modules as if they exist.

## Layout and how the pieces connect

- `README.md` — the curriculum index. Lists all 44 modules (00–43) grouped into
  Parts 0–IX, with a status column (✅/⬜). Completed modules are links; not-yet-
  written ones are plain text.
- `PROGRESS.md` — status table with completion dates (⬜ / 🔶 / ✅ = quiz passed).
- `modules/NN-kebab-slug.md` — one file per module, two-digit zero-padded number.
- `glossary.md` — `### Term` + one-paragraph definition ending in
  `See [Module NN](modules/NN-slug.md).` Terms are appended in module order as
  they are introduced.
- `cheatsheets/numbers.md` — intended to collect quantitative facts
  incrementally (currently only a stub).
- `cheatsheets/further-reading.md` — real-world engineering write-ups grouped
  under `## Module NN — Title` headings (this is "Part IX" in the README).

### Writing and completing a module touches four files

1. Add `modules/NN-slug.md`.
2. `README.md`: turn the module's row into a link.
3. `PROGRESS.md` / `README.md` status: 🔶 once the module is written but the
   quiz hasn't been taken; ✅ plus the date (YYYY-MM-DD) in `PROGRESS.md` only
   when the owner says they passed the quiz.
4. `glossary.md`: append entries for the new terms the module introduces.

Commit message style: `Complete Module NN: <Short Title>, record quiz pass`
(append `— closes Part X (<Part name>)` when it's the last module of a Part).
For a module written but not yet passed: `Add Module NN: <Short Title> (quiz pending)`.

### Git workflow

- Commit and push directly to `main`; don't create feature branches.
- Don't mention Claude/AI anywhere in commit messages, branch names, or
  GitHub content: no `Co-Authored-By`, session-link, or "Generated with"
  trailers. Write plain, descriptive messages.

## Module structure (keep new modules consistent with existing ones)

Modules are ~400–550 lines and follow this skeleton:

```
# Module NN — <Title from README>

> **TL;DR:** <one paragraph, framed relative to earlier modules>

---

## 1. <Section>          (numbered sections, ### N.M subsections, `---` between)
...
## Cheat Sheet (for fast revision)   (bullet list recap)
## Quiz                               (numbered questions, ~6–8)
<details><summary><b>Answers — click to expand</b></summary> ...full answers... </details>
## What's next                        (bolded name of the next module + why it follows)
```

Conventions used inline (defined in README):
- `⚠️ Trap` — common misconception / interview failure mode.
- `🤖 AI/ML Callout` — how the concept maps to ML/LLM infrastructure (used in
  every module so far).
- `📐 Numbers` — quantitative reasoning the reader should reproduce.
- `🎤 Interview Angle` — how the topic is probed in interviews.

Callouts appear either as blockquotes (`> **🎤 Interview Angle:** ...`) or as
bold bullets (`- **⚠️ Trap:** ...`).

Pedagogical style to preserve:
- Classical (non-AI) examples teach fundamentals; AI/ML links go in callouts.
  Part VII (24–27) is entirely AI systems.
- Heavy explicit cross-referencing: new concepts are framed as "Module 09's X,
  applied at Y scale" and quiz questions often ask the reader to connect the
  answer to a named earlier module. Only reference modules that already exist.
- Quiz questions demand explanation and quantification, not recall; answers
  are long and precise.
- The "What's next" section must match the next module's title in README.
