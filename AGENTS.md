# Agent rules

User instructions override this file. This file overrides skills.

## Skills

- At the start of each session, load `ponytail` and read
  `~/.agents/skills/unslop/SKILL.md`. The skill tool cannot load `unslop`.
- Before you write a skill, `AGENTS.md`, or other instructions for agents,
  load `writing-for-agents`.
- Before you change code, use `ast-grep-outline` and `ast-grep` to find the
  relevant code. If they fail, use `rg`.

## Writing

- Write in ASD-STE100 Simplified Technical English, unless the user asks for
  another style. Technical names are permitted.
- Apply `unslop` to all text that people read.
- Use the terms in `CONTEXT.md`, if it exists. If `CONTEXT-MAP.md` exists,
  use it to find the correct `CONTEXT.md`.
- `CONTEXT.md` replaces `GLOSSARY.md`, and `CONTEXT-MAP.md` replaces
  `GLOSSARY-MAP.md`. When a skill names a `GLOSSARY` file, read or write the
  `CONTEXT` file instead.
- Start each Markdown file in `docs/`, except `index.md`, with YAML
  frontmatter that has a `type`. This is the OKF format:
  https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md

## ADRs and issues

- An ADR records why one decision was made. Before you create, change, or
  delete an ADR, read `docs/adr/adr-conventions.md`.
- An issue records work to do. Before you create, change, or close an issue,
  read `docs/issues/issues-conventions.md`.
- These paths are relative to the project root. If they do not exist, copy
  them from `~/.agents/docs/`.
- If a document disagrees with an accepted ADR, the ADR wins.

## Limits

- Do only the work that the user requested. If more work is necessary, ask
  first.
- Ask before you make a change that you cannot fully undo.
- Do not use `sudo`. Do not change files that user `cri` cannot write.
- Do not leave mocks, partial implementations, or unreachable code.
- Do not add code comments unless the user asks. This includes the
  `shortcut:` comments from `ponytail`.
- In commit messages, describe the change. Do not add `Co-authored-by` or
  `Signed-off-by` lines.
