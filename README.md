# paddock

**English** | [한국어](README_KO.md)

> **A Claude Code plugin that installs an AI work process tailored to your project.**
> In the target repo, say **"apply paddock to this repo"** (「이 레포에 paddock 적용해줘」). paddock reads the codebase, drafts a
> project-specific design, gets your approval, then installs rules, roles, skills, approval gates and tool mappings.
> When a new version ships, it updates while keeping what your project filled in.

**Status:** 0.x, under development. Minor versions may include breaking changes ([CHANGELOG](CHANGELOG.md)).
**Everything paddock installs — rules, skills, task documents — is written in Korean.** Prompts can be in any language, but the installed files are Korean.

## What it fixes

- **"Done!" but it isn't.** Pass criteria are fixed before implementation, a separate session reviews, and only what has evidence is recorded as passing.
- **Context vanishes when a session ends.** Analysis, criteria, reviews and verdicts all live in files, and sessions hand off through files.
- **The AI runs to the finish on its own.** It always stops for approval at three points: before implementing, before adopting the result, and before opening a PR.
- **Every project rebuilds its process from scratch.** The skeleton is copied as is; the LLM writes only the parts that must differ, after reading the codebase.
- **Installed copies drift from the original.** A version lock and `sync` update only the fixed parts, and stop instead of overwriting what the project changed.

## Getting started

```sh
claude plugin marketplace add byun618/paddock
claude plugin install paddock@paddock
```

Then, in the target repo:

```
apply paddock to this repo
```

Requires Claude Code, git, [GitHub CLI](https://cli.github.com/), Node.js and [gitleaks](https://github.com/gitleaks/gitleaks) (**without it the pre-commit hook blocks every commit**). Codex or Grok CLI are optional, for reviews by a different tool.

## What to say

| You want to | Say | Skill |
| --- | --- | --- |
| Install into a repo | "apply paddock to this repo" · `/paddock:adopt` | adopt |
| Change an installed design | "switch the harness to orca" | adopt (re-apply) |
| Start one task | "let's start ABC-12" (a slug if there is no tracker) | task-start → task-coordinate |
| Wrap up after merge | "let's wrap up ABC-12" | task-close |
| Pick up a new version | "update paddock" · `/paddock:sync` | sync |

Not for: writing or editing a single CLAUDE.md / AGENTS.md, assembling an agent team, one-off code review.

## How one task flows

```
main session   task-start      worktree + branch, launch a coordinator session
                  │
coordinator    analysis → criteria → kickoff      ── ⛔ gate ⓪  approve implementation
                  │
worker         implement (separate session and branch)
                  │
reviewer       code review (different session; re-reviews too)
                  │
coordinator    verdict → spec check with you      ── ⛔ gate ①  approve adoption
               your hands-on check                ── ⛔ gate ②  approve PR
                  │
main session   task-close      merge (after you confirm), post-merge checks, retro, cleanup
```

Between gates it proceeds on its own; at a gate it always stops. Task documents pile up in a separate repo, `<project>-specs/<task>/`.

## What gets installed

```
your-project/
├── AGENTS.md · CLAUDE.md      # the map: flow, branch rules, where to change what
├── .agents/                   # source of rules, roles, task skills, harness mapping
├── .claude/ · .codex/         # links into .agents/ — Claude Code and Codex read the same rules
├── .githooks/ · scripts/      # secret scan · PR and cleanup scripts
└── .paddock/                  # version, lock, design record
```

Full tree: [docs/reference.md](docs/reference.md#적용-결과) (Korean).

## How it works

**Fixed skeleton + design slots.** The gate flow, verdict table, reviewer and scripts are rendered deterministically and installed as is.
Only what must differ per project — test commands, the run path users actually use, data that must not be touched, review focus, how you release —
is left as marked slots, which adopt fills with facts found in the repo. `sync` overwrites only the fixed parts and carries slot contents over.

**Fix the big frame, settle details in conversation.** Things that vary a lot between projects, like releasing, are not decided in advance.
adopt proposes options and you choose ("not decided" is always an option).

**Procedure separated from tools.** Task skills contain no terminal commands — only capability names like "launch session" or "detect completion";
commands live in per-tool mappings. It runs in a plain terminal (tmux, iTerm2) too, and what a tool cannot do is recorded as a gap in the verdict — never a weak guarantee written as a strong one.

Details: [docs/reference.md](docs/reference.md) (Korean) — layers and modules, design slots, sync handling, harness guarantee levels.

## Recent changes

- **0.12** — before adoption, the spec is checked line by line with you (`spec-check.md`). adopt and sync ask decisions through a choice dialog
- **0.11** — releasing moved out of a fixed layer into options proposed at apply time. Worktrees opened by the coordinator are grouped in the sidebar and cleaned up after review

## This repo

`skills/` (adopt, sync) · `bin/` (paddock-render, paddock-check) · `assets/` (what gets installed) · `templates/` · `evals/` · `scripts/` (checks and tests).
The source of truth for asset conventions is [`assets/README.md`](assets/README.md).

## License

[MIT](LICENSE)
