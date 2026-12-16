# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Starter Express API (users + health endpoints) with an in-memory data store. It is the base repo for the Claude Code course projects.

## Commands

- `npm run dev` — start the API with `node --watch` on http://localhost:3000 (`PORT` overrides)
- `npm test` — run all tests (Node's built-in runner, `node --test`)
- `node --test tests/users.test.js` — run a single test file
- `node --test --test-name-pattern="<name>"` — run tests matching a name
- `npm run lint` — ESLint (`eslint:recommended`); CI runs lint then tests on Node 22

## Conventions

- CommonJS only (`require` / `module.exports`); ESLint is configured with `sourceType: "script"`, so `import`/`export` syntax will fail lint.
- For modules that export several things, export an object of named members (`module.exports = { getAllUsers, ... }` as in `db/store.js`). Don't add default-style exports beyond the existing `app` and `router` exports, which Express needs.
- Unused args must be named `_`, `req`, `res` or `next`; any other unused variable is a lint warning.
- Routes validate input themselves and respond with `{ error: "<message>" }` and the proper status (400 / 404).

## Architecture

- `server.js` builds the Express app, mounts each router (`/users`, `/health`) and exports `app`. It calls `listen` only when run directly (`require.main === module`), so tests import `app` and drive it with `supertest` without opening a port. Keep that guard.
- `routes/` holds one router file per resource. Mount a new one in `server.js`.
- Routes never touch data directly; they go through `db/store.js`, an in-memory stand-in for a database. Data resets on every restart, and IDs come from a module-level counter. `req.params.id` is a string, so convert it with `Number()` before calling the store.
- `.env` is git-ignored; `.env.example` shows the expected variables.
