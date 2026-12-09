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
3. **One error channel.** Inside a step, every fallible call either propagates with `try`
   or handles the error explicitly with `catch |err|` (the retry step below does). Never
   `catch {}` and never `catch return` a default unless the fallback is a correct result;
   when it is, a helper name says why (`pushKeepaliveBestEffort`), or a short comment does
   where the codebase allows comments. A
   swallowed `OutOfMemory` while appending text turns a failure into a silently truncated
   success. A step has one failure representation: an error, with any provider text kept
   by its owner rather than in a second return arm.
4. **One outcome.** The worker computes a single value, for example
   `union(enum) { success: Message, failure: Failure }`, where `Failure` holds the text
   and whether it owns it, and one top-level function switches on it to publish and free.
   Nothing below the outer function publishes a terminal event.
5. **Cleanup with `defer`/`errdefer` next to the acquisition.** A resource with one owner
   is a scoped local freed by `defer`. Only when resources must outlive the step that
   creates them (request, buffers, parser shared across steps) may the outer function
   group them, for example in a storage struct with optional fields deinit'd by `defer`.
6. **One loop for stream reading.** Stream reading is one reusable I/O step. A provider
   supplies a state type with `start(model) Event`, `push(gpa, Decoded, *Events) !void`
   and `finish(gpa, now_ms, *Events) !Message`. `Decoded` is the provider's decoded event
   union, `Event` is what the loop publishes, and `now_ms: i64` is read by the loop. A
   provider error is `error.ProviderFailed`, with its text copied into the state. One
   shared loop owns read, cancellation checks (before each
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
const State = struct {
    text: std.ArrayList(u8) = .empty,
    provider_error: ?[]u8 = null,
    ...

    fn deinit(self: *State, gpa: Allocator) void {
        self.text.deinit(gpa);
        if (self.provider_error) |m| gpa.free(m);
    }

    fn start(model: Model) Event {
        return .{ .start = .{ .partial = Message.empty(model) } };
    }

    fn push(self: *State, gpa: Allocator, ev: Decoded, out: *Events) !void {
        switch (ev) {
            .text_delta => |t| {
                try self.text.appendSlice(gpa, t);
                try out.append(gpa, .{ .text_delta = t });
            },
            .api_error => |m| {
                self.provider_error = try gpa.dupe(u8, m);
                return error.ProviderFailed;
            },
            ...
        }
    }

    fn finish(self: *State, gpa: Allocator, now_ms: i64, out: *Events) !Message { ... }
};

fn readStream(ctx: *const ThreadCtx, reader: *Reader) WorkerOutcome {
    var state = State{};
    defer state.deinit(ctx.allocator);
    return stream_loop.run(State, &state, ctx, reader);
}
```

`stream_loop.run` reads, checks cancellation, sends keepalives, pushes events, reads the
clock once at the end and passes it to `finish`, and turns any error into the failure arm.
For `error.ProviderFailed` it moves `state.provider_error` into an owned `Failure` and sets
the field to null, so the provider's text survives and the top-level switch is the one that frees it. On success, `finish` moves
the text out with `try self.text.toOwnedSlice(gpa)` into the returned `Message`, which then
owns it, so `defer state.deinit` frees only what is left and nothing in the `Message`
dangles. The worker stays a short list of steps: build the request, send with retry, check
the status, call `readStream`, and a top-level `switch (outcome)` that publishes once.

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
Split it into `readErrorBody` (I/O, bounded) and `failureOutcome(allocator, status, body)`
(decision). The outer function then becomes:

```zig
if (status(response) != .ok) {
    const body = readErrorBody(allocator, &response);
    defer if (body) |b| allocator.free(b);
    return failureOutcome(allocator, status(response), body);
}
```

Here `readErrorBody` returns `?[]u8` the caller owns, and `failureOutcome` is the decision.
It copies what it needs into an owned `Failure`, so freeing the body is safe. It never
returns an error: when allocation fails it falls back to a borrowed message with
`owned = false`.

## Checklist before you finish

- No `catch {}` in a step. Any remaining one is inside a helper whose name says why.
- Each step fails one way, every allocated error text has one owner, and that owner frees it.
- Every I/O call is inside a named step; no decision is computed inline in an I/O step or
  in the outer function.
- The function that publishes the terminal event is the only one that can.
- A new provider adds a state type and a decoder, not a new read loop.
- Tests drive decisions and `push`/`finish` directly with decoded events and a fixed `now_ms`,
  without a socket or a clock.
