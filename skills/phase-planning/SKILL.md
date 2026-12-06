---
name: phase-planning
description: Plans a medium or large code change (feature, migration, refactor, upgrade) as ordered phases in docs/<feature>/, with an index.md status table and one high-to-mid-level plan file per phase, so each phase is implemented in its own agent session. Use when a requested change is too big to do safely in one session, e.g. a JS-to-TS migration, a new auth system or a cross-cutting refactor.
---

# Phase planning

One session rushing a big change misses edge cases. Plan it in phases, and let separate sessions implement them.

1. **Size it.** If it is tiny (a few files, one concern), skip this skill and just make the change. If it is medium or huge, continue.
2. **Understand it.** Read the relevant code. Ask the user about unclear requirements before writing plans.
3. **Folder.** Use `docs/<feature-slug>/` at the repo root, and create `docs/` if it is missing. If the folder already exists, update it.
4. **Phases.** Order them bottom-up: foundations first, then what depends on them (e.g. auth: DB schema → models → services → controllers/routes → UI). After each phase the code should still build and pass tests. Merge phases too small to verify on their own, and split phases too big for one session.
5. **Phase files** `NN-<slug>.md`: high to mid level only. Leave out low-level steps, because the implementing session works those out. Suggested sections: Goal, Depends on, Scope (in/out), Changes (areas, files, interfaces), Edge cases & risks, Done when.
6. **`index.md`**, with the status table first:
   ```markdown
   # <Feature>

   | #   | Status  | Phase                        |
   | --- | ------- | ---------------------------- |
   | 1   | pending | [DB schema](01-db-schema.md) |

   > Agents: implement only the first pending phase. Read its file and set it to `in progress`. Set it to `done` when its "Done when" checks pass. After the last phase, ask the developer to delete or gitignore this folder.

   ## Scope

   Goal, in and out of scope, key decisions, constraints.
   ```
7. **Commit the folder.** It stays tracked until the feature is done. Stop here and implement nothing. Tell the user to run each phase in a new session: "Implement the next pending phase in `docs/<feature-slug>/index.md`."

This layout is a guide. Adapt the files and sections to the change.
