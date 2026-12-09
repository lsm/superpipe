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
   Protocol events and their required fields are typed: decode raw bytes into an `enum`
   first; steps `match` on it. A payload that is dynamic by design (tool arguments, user
   metadata) may stay a `serde_json::Value` or map; use the types and framing the protocol
   needs, not a stringly typed stand-in for a known shape. Keep "unknown
   event, ignore it" and "malformed input" as different variants, so a parse failure
   cannot pass as a no-op.
2. **A step is a decision or one I/O concern, never both.** A decision takes data and
   returns data. It does no I/O, reads no clock and does not sleep, so it is tested without
   mocks. An I/O step does one external job and follows every other rule here: typed input
   and output, failure only through the one error channel, cancellation passed in, cleanup
   next to acquisition, clock read by the I/O step and passed into state transitions as a
   value (`now: i64`). When an I/O step needs a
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
   function maps the final `Result<Message, Failure>` to exactly one of them, whether the
   failure came from the HTTP status, the transport or the stream. `finish` returns that
   `Result`; it does not push the terminal event itself. Nothing below the
   outer function publishes a terminal event.
5. **Cleanup through ownership.** `Drop` and scoped values release resources. A step that
   consumes its state (`fn finish(self, ...)`) makes reuse after the end a compile error.
6. **One loop for stream reading.** Stream reading is one reusable I/O step. A provider
   supplies a state type with `start(&self, now: i64) -> Event`,
   `push(&mut self, event, now: i64, &mut Vec<Event>) -> Result<(), Failure>` and
   `finish(self, raw_body: &str, now: i64) -> Result<Message, Failure>`; the pump reads
   the clock and passes `now`, so the state holds no clock (the raw body feeds the
   empty-response diagnostic). One generic pump owns read, cancellation checks (before
   each read and between events), keepalive, emitting progress events and the
   end-of-input flush, and returns `Result<Message, Failure>`. Providers do not copy that
   loop. If the codebase already has a shared SSE pump, change it to this shape instead
   of writing another.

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
pub fn push(&mut self, event: ProviderEvent, now: i64, out: &mut Vec<Event>) -> Result<(), Failure> {
    match event {
        ProviderEvent::ApiError(reason) => return Err(Failure::Api(reason)),
        ProviderEvent::BlockDelta { index, delta } => self.extend(index, delta, now, out),
        ProviderEvent::Unknown => {}
        ...
    }
    Ok(())
}

pub fn finish(mut self, raw_body: &str, now: i64) -> Result<Message, Failure> {
    ...
    if self.completed.is_empty() {
        return Err(Failure::Empty(empty_response_reason(raw_body)));
    }
    Ok(self.message(now))
}
```

The pump is an I/O step like any other. It decodes each payload (`decode(&data)?`), calls
`push` with the current time, drains `out` to the consumer, and at end of input returns
`state.finish(&raw_body, now())`.
It emits no terminal event. The outer function settles HTTP and stream failures in one
place:

```rust
fn run(req: Request, cancel: &Cancel, sink: &mut impl Sink) {
    let outcome = send(&req, cancel)
        .and_then(|resp| check_status(resp, cancel))
        .and_then(|resp| pump_sse(resp, State::new(), cancel, sink));
    sink.emit(match outcome {
        Ok(message) => Event::Done { message },
        Err(failure) => Event::Error { reason: failure.reason() },
    });
}
```

`check_status` is the non-200 branch: `error_body(resp)` is the bounded I/O step, and
`status_failure(status, &body)` is the decision that turns it into a `Failure`.

## Checklist before you finish

- Every step's failure is visible in its signature.
- Every I/O call is inside a named step; no decision is computed inline in an I/O step or
  in the outer function.
- Only the outer function emits terminal events, once, from one `match`.
- A new provider adds a state type and a decoder, not a new read loop.
- Tests drive decisions and `push`/`finish` directly with decoded events, without a socket
  or a clock.
