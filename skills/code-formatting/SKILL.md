---
name: code-formatting
description: Sets up Prettier code formatting in a JavaScript/TypeScript project with J's standard config. Installs prettier as a dev dependency, writes .prettierrc and a stack-specific .prettierignore, and adds format and format:check scripts. Use when adding, setting up or standardizing code formatting or Prettier in a project.
---

# Code formatting (Prettier)

1. **Package manager (`<pm>`)**: match the lockfile. `pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `bun.lock`/`bun.lockb` → bun. Use npm otherwise.
2. **Install**: `npm i -D prettier` (or `<pm> add -D prettier`).
3. **`.prettierrc`** at the project root, with exactly this content. Delete any other Prettier config (`.prettierrc.*`, `prettier.config.*`, the `"prettier"` key in package.json), because those would override it.
   ```json
   {
     "singleQuote": true,
     "bracketSpacing": true,
     "semi": true,
     "trailingComma": "es5",
     "printWidth": 100,
     "tabWidth": 2,
     "arrowParens": "avoid"
   }
   ```
4. **`.prettierignore`**: Prettier 3 already skips `node_modules` and everything in `.gitignore`. Work out the stack from package.json and the config files. Then list only the stack-specific paths that `.gitignore` doesn't already cover, such as build output, generated code, lockfiles, minified or vendored files, static assets (e.g. `public/`) and env files. If the file already exists, keep its valid entries. Keep it short.
5. **Scripts** in package.json (add them, or replace existing ones):
   ```json
   "format": "prettier --write .",
   "format:check": "prettier --check ."
   ```
6. Tell the user to run `<pm> run format`. Don't run it yourself.
