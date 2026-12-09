Unreleased
==========
- Removed the Go port (`go/`) and its spec. Its runtime-typed `[]any` steps
  could not carry the typed dataflow the TypeScript builder checks. The ideas
  now ship as coding-style prompts in `docs/style/` (Go, Rust, Zig).

0.21.0 2026-11-17
=================
- Added parts: `sp.steps(name).pipe(...)` declares a named, frozen run of
  steps and `.use(part)` adds them to a pipeline as if written inline. A part
  copies its spec arrays, holds steps only, cannot use another part, and only
  works with pipelines of the factory that declared it. `run.pipeline` marks
  its steps with `part`; `StepDescription` gains `part?: string` and `Part` is
  exported. The `typed()` builder refuses `.use` for now. TypeScript only; Go
  composes `[]Def` slices instead.
- Added `run.pipeline`, a frozen description of the pipeline a runner was built
  from: its `name`, whether it is `async`, the declared `inputs`, each step's
  `name`, `injected`/`not`/`optional` flags and declared `input`/`output`
  specs, and the final `output`. It is set by `.end()`, `.endAsync()` and the
  declarative form, typed on the `typed()` runners, and does not affect a run.
  The public `PipelineDescription`, `StepDescription`, `DescribedSpec`,
  `DescribedRunner` and `PipelineRunner` types describe it; spec arrays in it
  are copied when the runner is built and typed read-only. TypeScript only;
  the Go port has no counterpart.
- The untyped `.end()` and the declarative form are now typed as
  `PipelineRunner` (`(...args: unknown[]) => PipeOutput` plus `pipeline`)
  instead of `Function` and `(...args: unknown[]) => void`. Assigning a runner
  to `Function` or casting it to a specific signature keeps compiling.
- Added opt-in literal pipeline names: `typed<typeof deps, Pipelines>(deps)`,
  where `Pipelines` maps each name to its invocation arguments, accepts only a
  single registered string literal as the name, takes the runner's arguments
  from the registry, and types `run.pipeline.name` as that literal. A string,
  a template built from a string or an unregistered name is refused at the
  name; a union of registered names yields a `TypedError`. Types only;
  `PipelineDescription` and `DescribedRunner` gain a name parameter that
  defaults to `string`, and `typed(deps)` without a registry is unchanged.

0.20.0 2026-10-11
=================
- 0.19.0 was never published to npm; its exit channel ships in this release.
- Added `typed(deps)`, a typed entry point over the same runtime. The builder
  carries the context record through the type system: `.input` binds the
  declared invocation arguments, `.pipe` checks input names and the function's
  parameters positionally and binds outputs (single name, array destructure,
  `'{...}'` merge, `result:<name>` gates), `.end`/`.endAsync` infer the runner
  signature with the value plus the reasons of same-named gates and `undefined`
  only where an earlier exit can leave the name unset, `.reason` receives the
  union of gate reasons, and reserved or dependency-shadowing output names fail
  at compile time, as do the builder ordering rules and malformed specs the
  runtime would throw on. Sync `.end(name)` is refused once a pipe is async.
  Brace picks and `src:dst` renames are not typed yet. Consumers need
  TypeScript 5.0 or later. The untyped API is unchanged.
- `superpipe()(name)` now returns `PipelineAPI` and `superpipe()(name, defs)`
  the runner, so the untyped builder no longer needs an `as PipelineAPI` cast.
- Fixed the CommonJS build dropping every named export: `require('superpipe')`
  now exposes `typed` and the error classes alongside the default export.

0.19.0 2026-09-15
=================
- Added an exit channel. `.onExit(handler)` runs once when a run settles,
  however it ended, receiving a `PipelineExit` — `via`
  (`value`/`reason`/`halt`/`error`/`abort`), the `step` and `name` of the stage
  that ended the run, the rejected `reason`, and the `error` — plus a snapshot
  of the container without the pipeline's `next`. `.reason(handler)` gives a
  typed rejection the first-class handling `.error(handler)` already had.
  Handlers are contained, including rejected promises they return, so one that
  fails cannot change the run's outcome. Halting and continuation semantics are
  unchanged.
- Go: added `Result(name)` output specs with sealed `Value(v)` and `Reason(r)`
  outcomes. `Reason` binds the selected business reason and stops the run
  successfully, matching the opt-in TypeScript `result:<name>` protocol while
  preserving Go errors for failures.

0.18.0 2026-09-02
=================
- Added opt-in `result:<name>` outputs for business outcomes. A stage returns
  exactly one own `{ value }` or `{ reason }` arm: `value` binds `<name>` and
  continues, while `reason` binds `<name>` and resolves the run without
  starting the remaining stages. The public `Result`, `ResultValue`, and
  `ResultReason` types describe that protocol.
- Result objects are validated at the producing stage; malformed, ambiguous,
  or extra-key objects raise `OutputKeyError`. Promise and `next` deliveries
  follow the same protocol. Terminal results suppress late callbacks and
  promise completions while allowing `endAsync` to settle once in-flight work
  has drained.
- Preserved channel separation: ordinary data named `error` remains data, and
  `next(error, partialValue)` retains the original error even when the partial
  value is not a valid Result object. The established `result:<name>` rename
  remains compatible for returned `{ result: value }` objects.
- Added the documented Go reference implementation and its semantic spec, plus
  a JavaScript benchmark harness for call, async, and memory baselines.

0.17.0 2026-08-19
=================
- **Output binding grammar:** a pipe's output spec now decides how its
  return value is stored, independent of the value's runtime type. A
  single name (`'out'`) binds the whole return value; `'{a, b}'` picks
  named properties; `['a', 'b']` destructures (positional for array
  returns, by name for objects); `'{...}'` (new) merges every key of a
  returned object; a missing spec means effects only.
- **Output validation:** destructure output specs check what they name —
  a pick naming a key the returned object does not have throws
  `OutputKeyError` at the producing pipe (deliberate break: previously
  stored `undefined` silently), a positional spec exceeding an array
  return throws, and any destructure spec receiving a return it cannot
  destructure (a list or pick against a primitive — one output name or
  many) is a spec/return mismatch that throws instead of storing
  nothing, and a pipe that owns no `next` but returns nothing (a bare
  return, or a promise resolving to nullish) fails the same way —
  `next()` deliveries stay exempt as the protocol's explicit
  nothing-to-merge. Presence, not truthiness, is the contract — a
  present-but-`undefined` key binds fine and prototype-inherited keys
  count. Partial values delivered with an error (`next(error,
  partialValue)`) merge leniently, shape mismatches included, so a
  partial can never mask the real error. The modernized form of 0.14's
  `supplies` contract.
- **Behavior of output mapping (deliberate break):** a single output name
  no longer property-picks object returns or takes only the first element
  of array returns — it binds the whole value (use `'{name}'` to pick a
  property, `['name']` for positional). A pipe without an output spec now
  discards its return value instead of implicitly spreading a plain
  object into the store — declare `'{...}'` to keep the merge. Brace
  specs never switch to positional mapping for array returns, and a
  one-name list spec (`['first']`) stores nothing for a non-structural
  return instead of the whole value. Near-miss spellings of the merge
  form (`'{a, ...}'`, `'{...rest}'`, a bare `'...'`) are rejected at
  construction instead of storing a literal `...` key.

0.16.0 2026-08-18
=================
- `.endAsync(output)` — a promise-returning `.end()` for async pipelines.
  Resolves with the output (or partial snapshot on a flow-control halt),
  rejects with the active error on failure. Sync `.end()` is unchanged;
  fully-sync pipelines resolve immediately under `.endAsync()`.
- Per-run cancellation: the runner returned by `.endAsync()` exposes
  `withSignal(signal, ...args)`, binding one AbortSignal to one execution.
  Aborting rejects that run's promise with PipelineAbortedError and leaves
  the runner reusable; concurrent runs cancel independently.
- Stack safety: the synchronous pipe cascade is trampolined. Pipelines of
  any length run in O(1) stack (previously RangeError at ~2,000 sync pipes);
  async pipes were already safe.
- Thenable returns are sugar for `next`: a pipe that does not declare `next`
  may return a promise — resolution continues the pipeline, rejection routes
  to the error handler. Returning a thenable from a pipe that also declares
  `next` throws AmbiguousContinuationError. Fully synchronous pipelines stay
  synchronous.
- Contract change: `false` returned from a pipe function is ordinary data —
  it is stored under the output name and the pipeline continues. Boolean
  flow control lives only on the declarative channels (raw boolean
  dependencies and `!`-prefixed pipes).
- Contract change: a pipe result or output named `error` is ordinary data
  and no longer fires the error handler; the active error travels on
  execution state instead of the dependency container.
- Stricter namespace validation: outputs (declared, renamed, or merged) and
  invocation inputs named `next` throw, as do pipe outputs that collide with
  a configured dependency name (OutputNameError). Invocation inputs may
  still deliberately override a configured dependency.
- Public contracts are `any`-free: PipeResult and PipeOutput are `unknown`,
  AnyFunction uses `never[]` parameters, and PipeRename / PipeName are
  exported. `Function` remains in the PipeFunction union for compatibility.
- Toolchain: Vitest 4 replaces mocha/chai/nyc; tsdown (rolldown) replaces
  tsc+Babel+Rollup (one config emits CJS, ESM, .d.ts, .d.mts plus the
  superpipe.js / superpipe.min.js browser bundles); Biome replaces ESLint 8;
  TypeScript 7.0.2 (native port). Standards-compliant `exports` map with
  per-condition types — Node ESM consumers now resolve real ESM.
- CI: coverage badge published to the badges branch, HTML report uploaded
  as a workflow artifact; publint + attw package lint gate.

0.15.0 2026-08-14
=================
- New internal architecture: pipeline decomposed into builder / executor /
  parameter (Fetcher, Producer) modules with independent tests.
- Flow-control parity with the documented contract: `false` halts a pipeline,
  `!` inverts boolean results, `?` marks optional pipes (prefix), and raw
  boolean dependencies act as flow control.
- Input/output resolution now matches master's semantics: configured
  dependencies resolve as pipe inputs, no-input pipes receive the invocation
  arguments, arrays map positionally, objects map by property name, and
  plain-object returns merge when no output is declared.
- `.end(output)` can return a value (synchronous pipelines only);
  `.end()` without an output returns `undefined`.
- `source:destination` output renaming and `{a, b}` object-string syntax.
- Duplicate-`next` detection is bound per pipe (NextCalledTwiceError); a
  stale `next` from an earlier pipe can no longer skip a waiting one.
- Unhandled `Error` instances propagate as-is; non-Error failures are
  wrapped in an Error. An `error` property merged from a pipe result routes
  to the error handler.
- Multiple `.input()` declarations accumulate; `.pipe('input', ...)` and
  `.pipe('error', ...)` reserved forms restored; the configured dependency
  container is live (mutations after `.end()` are visible).
- Toolchain modernized: exact-pinned devDependencies (typescript 5.9,
  babel 7.29, rollup 4, mocha 11), Node >= 18, GitHub Actions CI,
  CircleCI on Node 20/22/24, callable UMD global.
- Compatibility type exports: Dependencies, PipelineAPI, Pipeline, Pipe,
  PipeState, Store, SuperPipeFactory, PipelineDefinition.

0.10.3 2016-03-23
=================
- Superpipe instance is completely optional when executing pipelines.
- Call pipeline instance with superpipe instance equals to clone and connect to
that superpipe before pipeline execution.
- Reorganize dependency management functions to `lib/dep.js`.
- Add support for `NOT` pipe:
  `.pipe('!willStopWhenReturnsTrue')`

0.10.0 2016-02-29
=================
- Add `clone` method to Pipeline instance.

0.10.1 2016-02-27
=================
- Do not catch exceptions for pipeline executions.
- Put error function body to dependency `errPipeBody` if possible.

0.10.0 2016-02-25
=================
- Name of error pipe can be retrived by dependency `errPipeName` in the error handler.
- `setDep` can be called through `next.setDep` to reduce the number of arguments
needed for pipe functions when both `next` and `setDep` are required.


0.9.0 2016-01-12
================
- Call `Superpipe` constructor directly returns a new Pipeline instance.
- Class `Pipeline` can be used without Superpipe.
- New prototype methods for Pipeline:
  - `push` is a unified interface for adding pipes to pipeline.
  - `seal` can seal the pipeline which prevent adding more pipes to it.
  - `toCurriedPipe` converts a pipeline into a curry function which connect an
  instance of Superpipe or Injector with the pipeline and returns it. (Later binding)
- Pipeline now returns a function as its instance when initialized/called.

0.8.0 2015-12-15
================
- Upgrade `insider@0.4.0`
- Put number as the first element of dependencies array to indicate the number of
default arguments you want to feed to the piped function.

0.7.1 2015-11-17
================
- Use `#pipe('emit', 'event name', deps)` to emit events.

0.7.0 2015-11-17
================
More strict api.
- `#pipe` only accepts three arguments: `function`, `dependencies` and `supplies`
- New signature `#listenTo('emitterName', eventName)` which allows listen
an emitter which can be found from dependencies (now or later).

0.6.0 2015-10-25
================
- Fully compatible with IE 6/7/8/9.

0.5.0 2015-10-13
================
- `Pipeline.trigger`, `Pipeline.toTrigger` and `Pipeline.emitter` have been removed
- `SuperPipe.listenTo` and `Pipeline.listenTo` use instance of superpipe
as emitter if only event name is provided.

0.4.0 2015-09-23
================
- `#pipe` now accepts number as millisecond for throttling event stream

0.3.0-3 2015-09-16
================
- Bug fix for error handler not getting error object.
- Fix an issue when works with jspm.

0.2.0 2015-05-06
================

- No `this` for piped function.
- Use `next` as error trigger.
- Supprt dependency injection for error handler.


0.1.0 2015-05-04
================

- Initial release.
