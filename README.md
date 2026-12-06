# build-like-j

A Claude Code plugin of skills that make an AI agent build software the way J does.

## Install

```
/plugin marketplace add "J:/Jivee/Codes/AI Agent Skills/build-like-j"
/plugin install build-like-j@build-like-j
```

From GitHub: `/plugin marketplace add <owner>/<repo>`, then the same install command.

Try it without installing: `claude --plugin-dir "J:/Jivee/Codes/AI Agent Skills/build-like-j"`

## Sub-skills

| Skill           | Invoke                          | Does                                                                                                                                                                     |
| --------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| code-formatting | `/build-like-j:code-formatting` | Sets up Prettier as a dev dependency with `.prettierrc`, a `.prettierignore` that fits the stack, and `format` / `format:check` scripts                                  |
| phase-planning  | `/build-like-j:phase-planning`  | Splits a medium or large change into bottom-up phases in `docs/<feature>/`: an `index.md` status table plus one plan file per phase, each implemented in its own session |

Each skill also triggers on its own when a request matches its `description`.

## Add a sub-skill

1. Create `skills/<name>/SKILL.md` with frontmatter:
   - `name`: lowercase letters, numbers and hyphens, at most 64 characters.
   - `description`: third person, says what the skill does and when to use it, under 1024 characters.
2. Keep the body minimal. It loads into the agent's context every time the skill runs.
3. Add a row to the table above, then run `/reload-plugins`.
