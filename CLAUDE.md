# CLAUDE.md

This file gives guidance to Claude Code (and other AI assistants) when working in this
repository.

## Repository status

> **This repository is currently empty.** At the time this file was written there were no
> commits, no source files, and no build tooling — only an initialized git repository on the
> `claude/claude-md-docs-m9c4ph` branch.

Because there is nothing to describe yet, this document captures the **conventions and
workflow** to follow as the project takes shape, rather than documenting existing code. When
real code lands, **update this file** so the sections below reflect the actual structure,
commands, and architecture.

- Repository: `wesam4191974/Wesam`
- Default development branch for AI work: `claude/claude-md-docs-m9c4ph`

## How to keep this file current

Whenever you add or change a significant part of the codebase, revisit the relevant section
below and replace the placeholder guidance with concrete facts:

1. **Overview** — what the project does and the tech stack it uses.
2. **Project structure** — the top-level directory layout and what each part is for.
3. **Development workflow** — the real commands for install, build, run, test, and lint.
4. **Conventions** — language/style choices, naming, and any patterns the code follows.

Prefer documenting things that are **not obvious from a quick read** of the code: how pieces
fit together, why a non-standard choice was made, and the exact commands that actually work.

## Overview

_To be filled in._ Describe the purpose of the project, the primary language(s) and
framework(s), and any external services it depends on.

## Project structure

_To be filled in._ Once files exist, document the directory layout, for example:

```
/            Project root
  src/       Application source code
  tests/     Test suites
  docs/      Documentation
```

## Development workflow

_To be filled in._ Capture the canonical commands once tooling exists. Typical entries:

- **Install dependencies:** _e.g._ `npm install`, `pip install -r requirements.txt`
- **Build:** _e.g._ `npm run build`, `make`
- **Run locally:** _e.g._ `npm start`, `python -m app`
- **Test:** _e.g._ `npm test`, `pytest` — note how to run a single test
- **Lint / format:** _e.g._ `npm run lint`, `ruff check .`

Always run the test and lint commands before committing once they exist.

## Conventions

_To be filled in._ Record code style, formatting tools, commit message conventions, and any
project-specific patterns to follow and pitfalls to avoid.

## Git workflow

- Do all AI-assisted development on the designated feature branch
  (`claude/claude-md-docs-m9c4ph` unless a task specifies otherwise).
- Make small, focused commits with clear, descriptive messages.
- Push with `git push -u origin <branch-name>`.
- Open a pull request for the branch once changes are ready; keep it as a draft until it is
  ready for review.
- Do not force-push or push to branches other than the designated one without explicit
  permission.
