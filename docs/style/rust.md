# Rust coding style: steps, one outcome

Use this style when a function does several things in sequence and any of them can fail:
request handling, stream reading, multi-stage parsing, worker threads. Do not use it for small
helpers, straight-line glue, or hot loops where splitting forces extra allocations or clones.

The idea: a function is an ordered list of steps. A step is either a decision (data in,
data out) or one I/O concern (send a request, read a chunk, write a file, push an event).
Both kinds follow the same rules. The outer function runs the steps in order and settles
success or failure in one place. It stays short because every decision and every I/O call
in it is a named step.

## Rules

1. **Typed steps.** A step takes concrete types and returns a concrete type or `Result`.
   No `serde_json::Value`, `HashMap<String, _>` or `Box<dyn Any>` past the decode
   boundary. Decode raw bytes into an `enum` first; steps `match` on it. Keep "unknown
   event, ignore it" and "malformed input" as different variants, so a parse failure
   cannot pass as a no-op.
2. **A step is a decision or one I/O concern, never both.** A decision takes data and
   returns data. It does no I/O, reads no clock and does not sleep, so it is tested without
   mocks. An I/O step does one external job and follows every other rule here: typed input
   and output, failure only through the one error channel, cancellation passed in, cleanup
   next to acquisition, clock passed in (`now: impl Fn() -> i64`). When an I/O step needs a
   policy (retry or not, how long to wait, which fallback), it calls a decision function for
   it instead of deciding inline. The outer function is the list of steps plus the one place
   that settles the outcome. It may branch on a decision's result; it does not compute one.
   The rules are the same for synchronous and asynchronous code; only the call form
   changes. Cancellation is whatever the codebase already passes (a `cancelled` closure, a
   token, or dropping a future). Blocking and async I/O steps follow the same rules.
3. **One error channel per step.** A step reports failure only through its return type:
   `Result<_, Failure>` or `ControlFlow<Failure>`. It does not also push an error event and
   return `false`; two signals for one fact can disagree. Use `?` inside steps; no
   `let _ =` or `.ok()` on a fallible call unless ignoring it is correct and the binding's
   name says why.
4. **One outcome.** Terminal events (`Done`, `Error`) are emitted in one place: the outer
   function maps the final `Result<Message, Failure>` to exactly one of them. `finish`
   returns that `Result`; it does not push the terminal event itself. Nothing below the
   outer function publishes a terminal event.
5. **Cleanup through ownership.** `Drop` and scoped values release resources. A step that
   consumes its state (`fn finish(self, ...)`) makes reuse after the end a compile error.
6. **One loop for stream reading.** Stream reading is one reusable I/O step. A provider
   supplies a state type with `start() -> Event`,
   `push(&mut self, event, &mut Vec<Event>) -> Result<(), Failure>` and
   `finish(self) -> Result<Message, Failure>`. One generic pump owns read, cancellation
   checks (before each read and between events), keepalive, emitting, the end-of-input
   flush, and the terminal event. Providers do not copy that loop. If the codebase
   already has such a pump, extend it instead of writing another.

## Stream reading: before

```rust
pub fn push(&mut self, data: &str, out: &mut Vec<Event>) -> bool {
    match parse_event(data) {
        Some(ProviderEvent::ApiError(reason)) => {
            out.push(Event::Error { reason });
            return false;
        }
        Some(ProviderEvent::BlockDelta { index, delta }) => self.extend(index, delta, out),
        ...
        None => {}
    }
    true
}

pub fn finish(mut self, raw_body: &str, out: &mut Vec<Event>) {
    ...
    if self.completed.is_empty() {
        out.push(Event::Error { reason: empty_response_reason(raw_body) });
        return;
    }
    out.push(Event::Done { message: self.message() });
}
```

## Stream reading: after

```rust
pub fn push(&mut self, event: ProviderEvent, out: &mut Vec<Event>) -> Result<(), Failure> {
    match event {
        ProviderEvent::ApiError(reason) => return Err(Failure::Api(reason)),
        ProviderEvent::BlockDelta { index, delta } => self.extend(index, delta, out),
        ProviderEvent::Unknown => {}
        ...
    }
    Ok(())
}

pub fn finish(mut self, raw_body: &str) -> Result<AssistantMessage, Failure> {
    ...
    if self.completed.is_empty() {
        return Err(Failure::Empty(empty_response_reason(raw_body)));
    }
    Ok(self.message())
}
```

The pump is an I/O step like any other. It decodes each payload (`decode(&data)?`), calls
`push`, drains `out` to the consumer, and maps the one `Result` to `Event::Done` or
`Event::Error`. The non-200 branch before it follows the same split: `error_body(body)` is
the bounded I/O step, and the message formatting is a decision that takes the parsed value,
not the reader.

## Checklist before you finish

- Every step's failure is visible in its signature.
- Every I/O call is inside a named step; no decision is computed inline in an I/O step or
  in the outer function.
- Only the pump emits terminal events.
- A new provider adds a state type and a decoder, not a new read loop.
- Tests drive decisions and `push`/`finish` directly with decoded events, without a socket
  or a clock.
