# Zig coding style: steps, one outcome

Use this style when a function does several things in sequence and any of them can fail:
request handling, stream reading, multi-stage parsing, worker threads. Do not use it for small
helpers, straight-line glue, or hot loops where splitting forces extra allocations.

The idea: a function is an ordered list of steps. A step is either a decision (data in,
data out) or one I/O concern (send a request, read a chunk, write a file, push an event).
Both kinds follow the same rules. The outer function runs the steps in order and settles
success or failure in one place. It stays short because every decision and every I/O call
in it is a named step.

## Rules

1. **Typed steps.** A step takes concrete parameters and returns a concrete type or error
   union. No `anytype` bags, no `std.json.Value` or string-keyed maps past the decode
   boundary. Decode raw bytes into a `union(enum)` event first; steps switch on that.
2. **A step is a decision or one I/O concern, never both.** A decision takes data and
   returns data. It does no I/O, reads no clock and does not sleep, so it is tested without
   mocks. An I/O step does one external job and follows every other rule here: typed input
   and output, failure only through the one error channel, cancellation passed in, cleanup
   next to acquisition, clock passed in. When an I/O step needs a policy (retry or not, how
   long to wait, which fallback), it calls a decision function for it instead of deciding
   inline. The outer function is the list of steps plus the one place that settles the
   outcome. It may branch on a decision's result; it does not compute one. The rules are
   the same for synchronous and asynchronous code; only the call form changes.
   Cancellation is the codebase's cancel token (`?CancelToken`) or `std.Io` handle,
   checked inside the I/O step before each blocking call.
3. **One error channel.** Inside a step, every fallible call uses `try`. Never `catch {}`
   and never `catch return` a default unless the fallback is a correct result. Code
   carries no comments, so a real fallback lives in a helper whose name says why
   (`pushKeepaliveBestEffort`). A swallowed `OutOfMemory` while appending text turns a
   failure into a silently truncated success.
4. **One outcome.** The worker computes a single value, for example
   `union(enum) { success: Message, failure: OwnedSlice(u8) }`, and one top-level
   function switches on it to publish and clean up. Nothing below the outer function
   publishes a terminal event.
5. **Cleanup with `defer`/`errdefer` next to the acquisition.** The outer function owns
   resources that live across steps (request, buffers, parser) in one storage struct whose
   fields are optional and deinit'd by `defer`.
6. **One loop for stream reading.** Stream reading is one reusable I/O step. A provider
   supplies a state type with `start() Event`, `push(decoded_event, *Events) !Flow` and
   `finish(*Events) !Message`. One shared loop owns read, cancellation checks (before each
   read and between events), keepalive, pushing events, the end-of-input flush, and mapping
   errors to the failure arm. Providers do not copy that loop.
7. **Explicit best effort.** If something really is best effort (a keepalive push), isolate
   it in one named I/O step, not scattered through decisions.

## Stream reading: before

```zig
fn readStream(ctx: *const ThreadCtx, reader: *Reader) WorkerOutcome {
    var current_text = std.ArrayList(u8).empty;
    defer current_text.deinit(ctx.allocator);
    ...
    while (true) {
        if (ping_due()) stream.push(.{ .keepalive = {} }) catch {};
        if (cancelled(ctx)) return .fail("request cancelled");
        const n = readResponse(reader, &buf) catch return .fail("read error");
        if (n == 0) break;
        for (parser.feed(buf[0..n]) catch |e| return .fail(msg(e))) |ev| {
            switch (parseEvent(ev.data) catch return .fail("event parse error")) {
                .text_delta => |t| {
                    current_text.appendSlice(ctx.allocator, t) catch {};
                    _ = stream.pushBlocking(.{ .text_delta = t });
                },
                ...
            }
        }
    }
    ...
}
```

## Stream reading: after

```zig
const Flow = union(enum) { more, failed: []const u8 };

const State = struct {
    text: std.ArrayList(u8) = .empty,
    ...

    fn push(self: *State, gpa: Allocator, ev: Event, out: *Events) !Flow {
        switch (ev) {
            .text_delta => |t| {
                try self.text.appendSlice(gpa, t);
                try out.append(gpa, .{ .text_delta = t });
            },
            .api_error => |m| return .{ .failed = m },
            ...
        }
        return .more;
    }

    fn finish(self: *State, gpa: Allocator, out: *Events) !Message { ... }
};

fn readStream(ctx: *const ThreadCtx, reader: *Reader) WorkerOutcome {
    var state = State{};
    defer state.deinit(ctx.allocator);
    return stream_loop.run(State, &state, ctx, reader);
}
```

`stream_loop.run` reads, checks cancellation, sends keepalives, pushes events, calls
`finish`, and turns any error or `.failed` into the failure arm. The worker stays a short
list of steps: build the request, send with retry, check the status, call `readStream`,
and a top-level `switch (outcome)` that publishes once.

## Request path

This is already the right shape. Each I/O step has typed errors and one job, and the retry
policy is a decision it calls:

```zig
fn sendWithRetry(client: *HttpClient, target: *const Target, body: []const u8,
    attempts: *retry.Attempts, cancel: ?CancelToken, ...) SendError!Response {
    while (true) {
        if (isCancelled(cancel)) return error.Cancelled;
        const response = sendAttempt(client, target, body, cancel, ...) catch |err| {
            if (err == error.Cancelled) return err;
            const delay = attempts.afterTransportError() orelse return err;
            if (!retry.sleepMs(delay, cancel)) return error.Cancelled;
            continue;
        };
        if (response.head.status == .ok) return response;
        const delay = attempts.afterStatus(status(response), retryAfter(response)) orelse return response;
        if (!retry.sleepMs(delay, cancel)) return error.Cancelled;
    }
}
```

What breaks the rule is the next function doing more inline. After the call, the outer
function reads the error body, extracts the detail and formats the message, all in one block.
Split it into `readErrorBody` (I/O, bounded) and `failureOutcome(status, body)` (decision).
The outer function then becomes
`if (status != .ok) return failureOutcome(status, readErrorBody(allocator, &response))`.
Here `readErrorBody` returns `?[]u8`, and `failureOutcome` is the decision. It never
returns an error: when allocation fails it falls back to a borrowed message.

## Checklist before you finish

- No `catch {}` in a step. Any remaining one is inside a helper named for why.
- Every I/O call is inside a named step; no decision is computed inline in an I/O step or
  in the outer function.
- The function that publishes the terminal event is the only one that can.
- A new provider adds a state type and a decoder, not a new read loop.
- Tests drive decisions and `push`/`finish` directly with decoded events, without a socket.
