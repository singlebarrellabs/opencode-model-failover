# opencode-model-failover

Native model failover for OpenCode v2: move a failed session onto the next
healthy model in a chain you define.

When a session fails because a model is rate-limited, overloaded, or otherwise
unreachable, this plugin moves the session onto the next healthy model in the
chain. It runs on the OpenCode v2 plugin API only: no HTTP client, no vendor
software development kit (SDK), and no runtime dependencies.

## Requirements

- OpenCode v2 (`opencode --version` reports 2.x). OpenCode v1 used a different
  plugin API and is not supported.
- Node 22 or newer.
- No runtime dependencies; only `node:` builtins are imported.

## Install

From npm:

```bash
opencode plugin add opencode-model-failover
```

From GitHub:

```bash
opencode plugin add github:singlebarrellabs/opencode-model-failover
```

Or add it to `opencode.json(c)` directly:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-model-failover"]
}
```

Manual install: copy this directory to
`.opencode/plugins/opencode-model-failover/` (project) or
`~/.config/opencode/plugins/opencode-model-failover/` (global), then list it:

```jsonc
{
  "plugins": [{ "package": "./.opencode/plugins/opencode-model-failover" }]
}
```

The v2 loader resolves `index.js` inside the directory; the `package.json`
`main` field is not consulted.

Prerelease builds are published to the npm `beta` tag:

```bash
opencode plugin add opencode-model-failover@beta
```

## Options

The plugin does nothing until you supply a chain. Pass options through the
plugin entry in your OpenCode config:

```jsonc
{
  "plugins": [
    {
      "package": "opencode-model-failover",
      "options": {
        "fallbackModels": ["provider-a/model-x", "provider-b/model-y"],
        "maxAttempts": 2,
        "cooldownMs": 60000,
        "autoRetry": false,
        "notify": true,
        "logFile": "/tmp/model-failover.log"
      }
    }
  ]
}
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `fallbackModels` | `string[]` | `[]` | Ordered `provider/model` chain, tried in order. |
| `maxAttempts` | `number` | `2` | Failovers per failure sequence before giving up. |
| `cooldownMs` | `number` | `60000` | Skip a model this long after a failed switch. |
| `autoRetry` | `boolean` | `false` | Replay the last user message after switching. |
| `notify` | `boolean` | `true` | Log each failover to standard error. |
| `logFile` | `string` | `""` | Also append log lines to this file. |

A `provider/model` string is split on the first `/`. Entries without a `/` are
dropped from the chain.

## Behavior

- **Only retryable failures trigger a failover**: for example rate limits,
  quotas, overload, unavailable or server errors, timeouts, provider and
  network errors, and HTTP 429/502/503/504. Validation errors are
  ignored instead of burning attempts.
- **`autoRetry` is off by default**, because replaying the last user message is
  a state-changing action.
- **Progression:** each failure advances along your chain instead of
  re-selecting the entry that just failed. `maxAttempts` counts failovers
  within one failure sequence, not per session lifetime.
- **Cooldown:** a model whose switch fails is skipped for `cooldownMs`, so a
  broken target is not retried on every failure. A failed inference does not
  cool the model down; it advances only that session's position.
- A completed or interrupted run ends the sequence, so the next failure starts
  at the top of the chain again.

Event-stream internals and state handling: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Observing it

Every decision is logged with a `[model-failover]` prefix. Set `notify: false`
to silence standard error, and `logFile` (or the `MODEL_FALLBACK_LOG`
environment variable) to append to a file:

```bash
MODEL_FALLBACK_LOG=/tmp/model-failover.log opencode
```

Typical lines:

```text
[model-failover] 2026-01-01T00:00:00.000Z setup: chain=[provider-a/model-x] maxAttempts=2 autoRetry=false
[model-failover] 2026-01-01T00:00:01.000Z failed event: session=ses_123 error=provider.rateLimit msg=429
[model-failover] 2026-01-01T00:00:01.010Z availability=12 models; looking for next in chain
[model-failover] 2026-01-01T00:00:01.020Z session ses_123 moved to provider-a/model-x (attempt 1/2)
```

## Development

```bash
npm install
npm run lint       # biome check + markdownlint-cli2
npm run lint:fix   # apply safe fixes
npm test           # node:test
npm run check      # lint + test
```

Release mechanics are in [RELEASING.md](RELEASING.md).

## License

Released under the MIT license. See [LICENSE](LICENSE).
