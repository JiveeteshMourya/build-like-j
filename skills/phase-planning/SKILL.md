---
name: phase-planning
description: Plans a medium or large code change (feature, migration, refactor, upgrade) as ordered phases in docs/<feature>/, with an index.md status table and one high-to-mid-level plan file per phase, so each phase is implemented in its own agent session. Use when a requested change is too big to do safely in one session, e.g. a JS-to-TS migration, a new auth system or a cross-cutting refactor.
---

# Phase planning

One session rushing a big change misses edge cases. Plan it in phases, and let separate sessions implement them.

Nothing is committed until the user has reviewed it, whether it is the plan or a phase. Before each commit, list the changed files with a line on what changed in each, and ask the user to review them. Make the changes they ask for, and commit only after they approve.

1. **Size it.** If it is tiny (a few files, one concern), skip this skill and just make the change. If it is medium or huge, continue.
2. **Understand it.** Read the relevant code. Ask the user about unclear requirements before writing plans.
3. **Folder.** Use `docs/<feature-slug>/` at the repo root, and create `docs/` if it is missing. If the folder already exists, update it.
4. **Phases.** Order them bottom-up: foundations first, then what depends on them (e.g. auth: DB schema → models → services → controllers/routes → UI). After each phase the code should still build and pass tests. Merge phases too small to verify on their own, and split phases too big for one session.
5. **Phase files** `NN-<slug>.md`: high to mid level only. Leave out low-level steps, because the implementing session works those out. Suggested sections: Goal, Depends on, Scope (in/out), Changes (areas, files, interfaces), Edge cases & risks, Done when.
6. **`index.md`**, with the branch and the status table first:
   ```markdown
   # <Feature>

   Branch: `<branch>`

   | #   | Status  | Phase                        |
   | --- | ------- | ---------------------------- |
   | 1   | pending | [DB schema](01-db-schema.md) |

   > Agents: implement only the first pending phase.
   >
   > 1. Switch to the branch above. Fetch it first if it is only on the remote.
   > 2. Read the phase file and set its status to `in progress`.
   > 3. Implement it, and set it to `done` when its "Done when" checks pass.
   > 4. Ask the developer to review the changes. Commit them, with this file, and push to the branch only after they approve.
   >
   > After the last phase, ask the developer to delete or gitignore this folder.

   ## Scope

   Goal, in and out of scope, key decisions, constraints.
   ```
7. **Branch and review.** Ask the user which branch the plan will be implemented on, suggesting `feat/<feature-slug>` or the current branch, and ask them to review the plan files. Every commit, from this plan to the last phase, goes on that branch. Revise the plan until they approve, and write the branch into `index.md`. If `index.md` already names a branch, keep it unless the user picks another.
8. **Commit the folder.** Switch to the branch, creating it from the current one if it does not exist. Commit the folder and push with `git push -u origin <branch>`, or skip the push if there is no remote. The folder stays tracked until the feature is done. Stop here and implement nothing. Tell the user to run each phase in a new session: "Implement the next pending phase in `docs/<feature-slug>/index.md`."

This layout is a guide. Adapt the files and sections to the change.
