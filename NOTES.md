# NOTES.md

## CLAUDE.md: what I kept and what I left out

I kept what Claude can't work out quickly from reading one file:

- **Commands:** `dev`, `test` and `lint`, plus how to run a single test file or filter by test name. CI runs lint and then tests on Node 22.
- **Conventions:** CommonJS only, because ESLint uses `sourceType: "script"` and `import`/`export` fails lint. Modules with several exports use an object of named members, as `db/store.js` does. Unused args must be named `_`, `req`, `res` or `next`. Routes return `{ error: "<message>" }` with a 400 or 404.
- **Architecture:** the `require.main === module` guard in `server.js` is why tests can import `app` without opening a port. Routes go through `db/store.js` and never touch data directly. `req.params.id` is a string and needs `Number()` before the store lookup.

I left out:

- **Listings and generic advice:** a full file listing, a description of every endpoint, and generic advice such as "write tests". Claude can read the code or already knows this.
- **Secrets and config values:** no secrets, no values from `.env`, and no copy of `.env.example`. The file only says where the config lives.
- **One-off tasks:** nothing tied to this exercise, such as the PR steps. They would go stale and cost context on every session.

Both `CLAUDE.md` files and the global instructions say to use named exports. Express needs `module.exports = app` and `module.exports = router`, so those two stay as exceptions. Everything else uses named members.

## Permission rules (`.claude/settings.json`)

- **Allow:** `npm test`, `npm run lint` and `node --test`. They are read-only checks I run constantly, so prompting each time only slows things down.
- **Ask:** `git push` and `npm install`. A push is visible to others and hard to undo. An install can change `package-lock.json` and pull in new code, so I want to see it first.
- **Deny:** `Read(./.env)`, `git push --force` and `git push -f`.

Without the deny rules:

- **Reading `.env`:** Claude could read real secrets, such as a `DATABASE_URL` with a password, into the conversation. That content is sent to the model provider and can end up in transcripts or logs.
- **Force-pushing:** a force-push can overwrite shared history on the remote and destroy other people's commits. A single approved `git push` prompt shouldn't also cover that.

`.env.example` stays readable because it holds only sample values. Deny rules take priority over ask and allow rules, so a force-push stays blocked even though a plain push is only an "ask".

## Verification

- `/memory` shows the project `CLAUDE.md` loaded: _to confirm in a fresh session_
- `/permissions` shows the allow, ask and deny rules: _to confirm in a fresh session_

I checked that `npm test` (4 of 4 passing) and `npm run lint` (clean) both run.
