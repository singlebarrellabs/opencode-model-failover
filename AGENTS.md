# AGENTS.md

Native model failover for OpenCode v2: on a retryable model failure it moves
the session to the next healthy model in a configured chain. Global OpenCode
rules apply in addition to this file.

## Layout

- `index.js`: the whole plugin (v2 `id`/`setup` shape, event subscription,
  chain selection, logging).
- `test/failover.test.mjs`: `node:test` suite.
- No runtime dependencies; only `node:` builtins are imported.

## Commands

Node 22 or newer; continuous integration (CI) uses Node 24. Requires OpenCode
v2.

```bash
npm install
npm run lint
npm run lint:fix
npm test
npm run check
```

`npm run check` runs lint (Biome plus markdownlint-cli2) and tests.

## Traps

- The default chain is empty; the plugin does nothing until `fallbackModels`
  is set.
- Only retryable failures trigger a failover; validation and similar errors are
  ignored.
- `autoRetry` is off by default because replaying a prompt is state-changing.
- Model availability is checked with `ctx.model.list()`; a failed switch cools
  the target down without consuming an attempt.
- There is no build step; the v2 loader resolves `index.js` directly.
- CI publishes from `.github/workflows/ci.yml` with npm trusted publishing;
  that filename must stay.
