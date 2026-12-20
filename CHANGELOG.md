# Changelog

All notable changes to this project, newest first.

## 0.3.2

**One session no longer speaks for another.** The baseline is now keyed by
**(session, file path)** instead of file path alone, and a `compaction/end`
only clears the baselines of the session that compacted.

### What was wrong

0.3.1 kept one baseline per file path, shared by every session. But "what the
model has in its context" is a property of **one** session: two sessions that
load the same `AGENTS.md` each hold their own copy.

Measured on a real session, one restart window (2026-12-20 04:23 → 16:43):

| | |
|---|---|
| Injections that went out as full text because another session had advanced the shared baseline | 5 |
| Of those, what a per-session baseline would have sent instead | 1,468 B / 18,751 B / 4,338 B / 1,665 B / 12,439 B |
| Full-text bytes that could have been saved | ~268 KB |
| One more full-text injection caused by a **sibling session's compaction** clearing this session's baseline | 64,966 B (a 7,375 B diff was possible) |

The mechanism: a dream sub-session edited `AGENTS.md` and got 7 diffs, each
advancing the shared baseline. The main session's next injection was then
byte-identical to that baseline, so it hit `SKIP identical to baseline` and the
full text went out — even though the main session had never seen those diffs.

### What changed

- `states` is keyed `(sessionId, filePath)`. The session id comes from the
  `agent/pre-step` payload (`agent.session.id`, the same header id that
  `session/event` carries).
- `compaction/end` clears only the compacting session's entries. With no id to
  match, it clears everything — the old, safe direction.
- `agent/disposed` drops that session's entries: dream sub-sessions and
  subagents come and go constantly, and a per-session baseline is a full copy
  of every instruction file it loaded. Without this the map would only grow.
- No payload agent (older host, or a hand-built hook call): one shared bucket,
  i.e. exactly 0.3.1's behaviour rather than a wrong answer.
- Still one in-memory map, still zero file IO. A restart drops it, so each
  session's first injection after a restart is full text.

### Verified

`tools/check-context-diff.mjs` grew from 84 to 98 assertions, including a new
group A3 that runs the real cordis waterfall with two sessions: a sibling's
baseline neither hands you a diff you cannot apply nor skips you into full
text, a sibling's compaction does not clear your baseline, your own compaction
does, and a disposed session's baseline is dropped without touching anyone
else's.

## 0.3.1

**No functional change.** Same plugin code as 0.3.0; the build stamp and the
version number are the only differences.

This is the first release published by **npm trusted publishing**: the
`.github/workflows/publish.yml` workflow runs on a `v*` tag, exchanges a
GitHub Actions OIDC token for a short-lived npm token, and publishes — no
long-lived npm token and no interactive 2FA involved. 0.3.0 was pushed by hand
with a bypass-2FA token and therefore carries no provenance attestation; from
this release on every publish is signed and traceable to the workflow run.

It also completes the trusted-publisher configuration: a newly added trusted
publisher must succeed at least once within two days, or it expires and can
only be deleted and recreated.

## 0.3.0

**The diff was never reaching the model.** From the day 0.1.0 was installed
(2026-11-18) until 2026-12-20, every version shipped this bug: the plugin
computed a diff, logged it, advanced its baseline — and the adapter still
received the full text.

This is a **minor** bump, not a patch: the rewrite point moved from `llm/stream`
to `agent/pre-step`, so what the session log records for a new instruction
injection is now the diff rather than the full file. Anything reading those
messages sees the smaller body.

### Why it never worked

The rewrite lived on the `llm/stream` hook and ended with:

```js
return next({ ...options, messages: nextMessages })
```

Two independent reasons that cannot work:

1. **cordis' `waterfall` discards the argument.** `next` is defined as
   `() => dispatch()` (`cordis/lib/index.js`), so the object passed to `next()`
   is thrown away; `dsh-llm`'s inner closure had already captured the original
   `options`, so the adapter always saw the original `messages`.
2. **The request is frozen.** `dsh-agent-loop` `deepFreeze`s the request before
   `llm.stream`, and the `llm/stream` contract says listeners "read it, never
   rewrite it". Assigning `options.messages` in place throws
   `Cannot assign to read only property 'messages'`.

Measured on a real cordis instance: the plugin logged `DIFF … 14869B -> 482B`
while the adapter received the 15072B original. In a real session, ten such
`DIFF` decisions were each followed by a prompt jump of +17k–19k tokens — the
full 56 KB injection — never the diff.

### The fix: rewrite on `agent/pre-step`

The plugin now registers on `agent/pre-step` with `prepend: true`, so it is the
outermost listener: it awaits `next()` (letting `dsh-agent-instructions` insert
the newly composed injection into `decision.messages`) and then replaces that
one message's `content` with the diff, returning a shallow copy of the decision.

That is the last point where a new injection is still an ordinary array element:
it has not been appended to the session surface and has not been frozen into a
request. Messages already in the surface are still never touched, and the
message's `source` (including `changes[]` and `baseline`) is left byte-identical
so the host's own digest-based dedupe keeps working.

### Tests

The old suite grepped source shapes (`nextMessages[idx] =`, `!messages.splice`)
and hand-rolled `next(o)` — it asserted the plugin's *assumption* that `next()`
accepts arguments, which is why a month of green checks hid a dead feature.
The suite now runs a **real cordis `Context`**, a real `ctx.waterfall`, and
replicates `dsh-agent-instructions`' own pre-step insertion, then asserts that
the message that would be appended already carries the diff.

`tools/try-context-diff.mjs` was rewritten the same way.

### Verified on a real session

After restarting DSH (host started 04:23:41, plugin written 03:57), the test was
a real edit to a real `AGENTS.md`: one line appended, then removed again.

| | before (2026-12-20 04:14, old code) | after (04:35, this version) |
|---|---|---|
| body of the new `user/message` | 57,803 B full file | **432 B diff** |
| that step's `inputTokens` delta | **+18,248** | **+462** |
| removed again, same way | — | 432 B diff, delta +452 |

Both injections carry `source.kind = "agent-instructions"` with the original
`changes[]` and digest untouched, and `surfaceOp: "append"`. The host log shows
`DIFF 1 file(s): AGENTS.md 1h | file text 57711B -> diff 426B, message 432B` —
this time that line is backed by what the session actually recorded.

---

## 0.2.0

This release widens what the plugin can handle. Earlier versions assumed one
instruction file per injection; a single injection can carry several, and this
one handles that properly.

### Multiple instruction files per injection

`changes[]` is an array and the injected body is those files' sections joined
together. 0.1 keyed a single baseline on the first file and stored the whole
joined body, so a message carrying two files kept both under one entry.

0.2 splits the body into per-file sections and keeps **one baseline per file
path**. Each changed file gets its own section in the output, with its own path
and its own line count, and files are only ever compared against themselves.

A message is rewritten only when every file in it can be — if any file has no
baseline yet, has been removed, or would not gain anything from a diff, the whole
message goes out as the host wrote it. A partial rewrite would tell the model
that a file it still has is gone.

### Line endings are normalised before comparing

The same file can be rendered with CRLF on one turn and LF on another; an editor
that saves as LF is enough, and nothing warns you. Compared byte for byte, every
line then differs, and a small file is reported as entirely removed.

0.2 normalises line endings in memory before comparing. Nothing is written back —
the only thing that has to match is the two strings being compared.

### Diagnostics go to stdout

`ctx.logger` output does not reach a terminal or a file on every host, so the
debug lines were invisible in practice. They now go to `console.log`, which is
stdout, and can be captured by redirecting the host's output. `DSH_CONTEXT_DIFF_DEBUG=1`
still controls whether anything is printed, and the plugin still writes no file.

### Self-checks

The suite that ships with this project grew from 55 checks to 69, covering
per-file sectioning, line-ending normalisation, and the pass-through paths.

---

## 0.1.4

- Documentation: the DSH links point at the real repository.

## 0.1.3

- Worth-it guard: when the rendered diff would be at least as large as the
  original text, the full text is sent instead.

## 0.1.1

- First stable publish.

## 0.1.0

- Initial release: line-level diff (Myers) for repeated `AGENTS.md` / `CLAUDE.md`
  injections, per-file state, fail-open.
