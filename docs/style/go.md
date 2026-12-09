# Go coding style: steps, one outcome

Use this style when a function does several things in sequence and any of them can fail:
request handling, stream reading, multi-stage parsing, goroutine workers. Do not use it for
small helpers, straight-line glue, or hot loops where splitting forces extra allocations.

The idea: a function is an ordered list of steps. A step is either a decision (data in,
data out) or one I/O concern (send a request, read a chunk, write a file, push an event).
Both kinds follow the same rules. The outer function runs the steps in order and settles
success or failure in one place. It stays short because every decision and every I/O call
in it is a named step.

This style is for hand-written code. Do not build a step runner that erases step types
with `any` (`func(ctx, []any) (any, error)`, registries keyed by string) to get it: Go
cannot type-check one, so it moves errors from compile time to run time. The SuperPipe Go
engine has that shape on purpose and pins its behavior with contract tests; use it as a
library when you want an engine, not as a model for application code. Typed generics and
small interfaces do fit the style.

## Rules

1. **Typed steps.** A step takes concrete parameters and returns `(T, error)` or a typed
   value. No `map[string]any`, `any` or `interface{}` values past the decode boundary (`any`
   as a type-parameter constraint is fine). Decode each
   payload into a struct or a small sum type (a struct with a `kind` field, or a sealed
   interface) first; steps switch on that.
2. **A step is a decision or one I/O concern, never both.** A decision takes data and
   returns data. It does no I/O, reads no clock and does not sleep, so it is tested without
   mocks. An I/O step does one external job and follows every other rule here: typed input
   and output, failure only through the one error channel, cancellation passed in, cleanup
   next to acquisition, clock passed in. When an I/O step needs a policy (retry or not, how
   long to wait, which fallback), it calls a decision function for it instead of deciding
   inline. The outer function is the list of steps plus the one place that settles the
   outcome. It may branch on a decision's result; it does not compute one. The rules are
   the same for synchronous code and goroutines; only the call form changes. Cancellation
   is `context.Context`, or the codebase's existing cancel func where the call chain
   already uses one. A step that blocks takes it as the first argument.
3. **One error channel per step.** A step reports failure only through its `error` return.
   No side-channel flags on the state (`state.failedLate = true`) that the caller must
   remember to check, and no `_ =` on an error unless ignoring it is correct and the
   surrounding name says why.
4. **One outcome.** Terminal events (done, error) are emitted in one place: the outer
   function maps the final `(Message, error)` to exactly one of them. For a stream, the
   pump is that outer function. Steps never call `sink.fail`. Nothing below the outer
   function publishes a terminal event.
5. **Cleanup with `defer` next to the acquisition.** `defer` the release right after
   acquiring a resource. The outer function owns anything that lives across steps.
6. **One loop for stream reading.** Stream reading is one reusable I/O step. A provider
   supplies a state type with `Start(now int64) Event`, `Decode(data string) (C, error)`,
   `Push(chunk C, out *[]Event) error` and `Finish(now int64) (Message, error)`, where `C`
   is the provider's decoded chunk type and the pump reads the clock to pass `now`. One
   function owns read, cancellation checks (before each read and between events),
   keepalive, emitting, the end-of-input flush, and the terminal event. When `Push` fails,
   the loop first drains the events it already appended for that chunk, then publishes the
   error, so progress order is kept. Providers do not copy that loop. A small generic
   interface is enough; no reflection.

## Stream reading: before

```go
func StreamProvider(sink *EventSink, model Model, opts Options, read ReadChunkFunc, cancelled CancelledFunc) {
	state := newState(model)
	sink.emit(state.startEvent())
	parser := NewSSEParser()
	for {
		if pingDue(state.clock) {
			sink.emit(Event{Kind: EventKeepalive})
		}
		if cancelled != nil && cancelled() {
			sink.fail("request cancelled")
			return
		}
		chunk, err := read()
		if err != nil {
			sink.fail("read error")
			return
		}
		if len(chunk) == 0 {
			break
		}
		events, err := parser.Feed(chunk)
		...
		for _, ev := range events {
			state.applyData(ev.Data)
			state.emitFor(sink)
			if state.lateArguments {
				sink.fail(LateArgumentsReason)
				return
			}
		}
	}
	state.finish(sink)
}
```

The same loop is copied into every provider.

## Stream reading: after

```go
type streamState[C any] interface {
	Start(now int64) Event
	Decode(data string) (C, error)
	Push(chunk C, out *[]Event) error
	Finish(now int64) (Message, error)
}

func pump[C any](ctx context.Context, sink *EventSink, s streamState[C], read ReadChunkFunc, clock Clock) {
	msg, err := pumpEvents(ctx, sink, s, read, clock)
	if err != nil {
		sink.fail(err.Error())
		return
	}
	sink.emit(Event{Kind: EventDone, Message: &msg})
}

func pushOne[C any](sink *EventSink, s streamState[C], data string) error {
	chunk, err := s.Decode(data)
	if err != nil {
		return err
	}
	var out []Event
	err = s.Push(chunk, &out)
	for _, ev := range out {
		sink.emit(ev)
	}
	return err
}

func (s *openAIState) Push(chunk openAIChunk, out *[]Event) error {
	for _, d := range chunk.toolDeltas {
		call, tracked := s.calls[d.index]
		if tracked && !call.open {
			return errLateArguments
		}
		s.appendArguments(d, out)
	}
	s.applyText(chunk, out)
	return nil
}
```

`pumpEvents` holds the read loop once: keepalive, cancellation, read, feed, `pushOne`,
flush, and `Finish`, passing `clock.Millis()` to `Start` and `Finish`. Late arguments are a
fact about stream state (the tool call is tracked but already closed), so `Push` detects
them and returns the error; there is no flag to poll.

## Request path: before

```go
func (d Discoverer) cacheThenProbe(ctx context.Context, t target, token string, mode Mode, skipCache bool) (listing, error) {
	name := cacheName(t)
	if mode == AllowCache && !skipCache {
		if models := d.Cache.load(name, MaxAge); models != nil {
			return listing{models: models}, nil
		}
	}
	body, err := d.fetchListing(ctx, t, token)
	var refused refusal
	if errors.As(err, &refused) {
		if dropsOnRefusal(d.Catalog, t.id) {
			return listing{}, refused
		}
		...
	}
	if err != nil {
		return d.cachedOrNothing(name, skipCache), nil
	}
	if models, err := ParseListing(body); err == nil && len(models) > 0 {
		d.Cache.save(name, body)
		return listing{models: models, fetched: true}, nil
	}
	return d.cachedOrNothing(name, skipCache), nil
}
```

Cache policy, refusal policy and the fallback choice are mixed into the I/O calls.

## Request path: after

```go
func (d Discoverer) cacheThenProbe(ctx context.Context, t target, token string, mode Mode, skipCache bool) (listing, error) {
	name := cacheName(t)
	if useCache(mode, skipCache) {
		if models := d.Cache.load(name, MaxAge); models != nil {
			return listing{models: models}, nil
		}
	}
	fetched, err := d.probe(ctx, t, token)
	switch plan := afterProbe(fetched, err, dropsOnRefusal(d.Catalog, t.id)); plan.kind {
	case planSave:
		d.Cache.saveBestEffort(name, fetched.body)
		return listing{models: fetched.models, fetched: true}, nil
	case planRefuse:
		return listing{}, plan.refusal
	default:
		return d.fallback(name, skipCache, plan.refusedKey), nil
	}
}
```

`probe` is one I/O step: fetch, then parse. It returns `(probeResult, error)`, where the
error is the transport, refusal or parse failure unchanged. The outer function passes that
error to `afterProbe` rather than returning it, so `afterProbe` sees why the probe failed.
`afterProbe` is a decision you can test with a table and no server: it picks save, refuse
or fallback, and pulls the refused key out of a refusal error into `plan.refusedKey`.
`d.fallback` returns the cached listing with that key still set, so a cache hit does not
lose the refusal.

`d.Cache.load` and `d.Cache.saveBestEffort` are named I/O steps, and the outer function
calls them directly. Their best effort lives inside them: `load` treats a missing or
unreadable entry as a miss and returns nil, and `saveBestEffort` logs a write failure
instead of returning it, as its name says.

## Checklist before you finish

- Every step's failure is in its `error` return; no flags the caller must poll.
- Every I/O call is a named step: a function or method that does only that I/O, such as
  `d.Cache.load` or `d.probe`. The outer function may call it directly; no decision is
  computed inline in an I/O step or in the outer function.
- Only the outer function emits terminal events (for a stream, the pump), once.
- A new provider adds a state type and a decoder, not a new read loop.
- Tests call decisions and `Push`/`Finish` directly with decoded events, without a reader
  or a clock.
