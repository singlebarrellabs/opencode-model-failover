# Architecture

## Event stream

The plugin subscribes to the v2 event stream:

```js
ctx.event.subscribe({ signal })
// session.execution.failed        -> { data: { sessionID, error: { type, message } } }
// session.execution.succeeded     -> { data: { sessionID } }
// session.execution.interrupted   -> { data: { sessionID } }
// session.model.selected          -> { data: { sessionID, model: { providerID, id } } }
// session.step.started            -> { data: { sessionID, model: { providerID, id } } }
// session.deleted                 -> { data: { sessionID } }
```

On a retryable `session.execution.failed` it:

1. reads the models that actually resolve with `ctx.model.list()`;
2. picks the first chain entry that resolves, is not cooling down, is not the
   model the session is already on, and has not been tried in this failure
   sequence;
3. moves the session with `ctx.session.switchModel({ sessionID, model })`.

If `autoRetry` is on, it then reads the transcript with
`ctx.session.context({ sessionID })` and replays the last user message with
`ctx.session.prompt({ sessionID, text })`.

## Progression and reset

`maxAttempts` counts failovers within one failure sequence, not per session
lifetime, and each completed switch is remembered so the next failure moves to
the entry after it. That is what lets a session reach a later provider: without
it every failure re-selected the first available entry.

- A failed `switchModel` is a provider problem, not a failed inference: the
  model is cooled down for `cooldownMs`, but no attempt is used and the chain
  position does not move.
- A failed inference does not cool the model down. It advances this session's
  position instead, so a sibling session can still land on that model: the
  failure is the model's problem for this request, and a process-wide cooldown
  would take a working model away from everyone.
- `session.execution.succeeded` and `session.execution.interrupted` end the
  sequence, so the next failure starts at the top of the chain again.
- `session.model.selected` and `session.step.started` record the model the
  session is on, so a failure never selects that model again in the same
  sequence.
- `session.deleted` drops the session's state.

The `id`/`setup` plugin shape, the `plugins` config key, and the methods above
are the whole v2 surface it uses.
