# AGENTS.md

Guidance for coding agents in this repository. `CLAUDE.md` only imports this file.

## Project

SuperPipe is a pipeline engine for composing (a)sync operations with dependency injection. The
invariants (declared dataflow, one error channel, one continuation channel, one cancellation gate)
live in the executor, not in call-site discipline.

The TypeScript implementation lives in `src/` and is published to npm as `superpipe`. Other
languages get the ideas as coding-style prompts in `docs/style/`, not as ports.

A behavior change in `src/` is done only when the README and its contract suite agree with it.

## Commands

Building needs Node `^22.18.0 || >=24.11.0` (tsdown). CI tests on Node 22/24/26.

```bash
npm test                    # vitest over test/**/*.test.mjs, imports src/ directly
npx vitest run -t "name"    # tests matching a pattern
npm run typecheck           # tsc on src, then on the type tests (test/typed.test-d.ts)
npm run lint                # biome check src test
npm run check:no-comments   # fails on any comment in a tracked .ts file
npm run build && npm run lint:pkg
```

`Makefile` and `rollup.config.mjs` are dead leftovers; don't use or extend them.

## Conventions

- Biome: single quotes, no semicolons, trailing commas, 2-space indent, 100 columns.
- No comments in any tracked `.ts` file. Only the directives in `scripts/strip-comments.mjs`'s
  keep list are allowed. `.mjs` and `bench/` files may have comments.
- Tests use vitest with chai-style `expect(x).to.equal(y)`.
- README behaviors are pinned by contract suites; change them together:
  `test/flow-control-contract.test.mjs`, `test/exit-channel.test.mjs`,
  `test/result-protocol.test.mjs`, `test/pipeline-description.test.mjs`, `test/typed.test-d.ts`.
- `test/typed.test-d.ts` is only compiled by `npm run typecheck`, never run; vitest's typecheck
  mode misses its errors.
- Conventional commit prefixes (`feat:`, `fix:`, `docs:`, `chore:`, `feat(go):`, ...).
- Release: a `chore(release): X.Y.Z` commit bumps `package.json`, the lockfile and dates the
  `Unreleased` section of `CHANGELOG.md`; pushing tag `vX.Y.Z` publishes via
  `.github/workflows/release.yml`. Never `npm publish` by hand.

## Code map

- `src/index.ts`: `superpipe(deps)` factory.
- `src/pipeline/Pipeline.ts`: fluent builder; `.end()` / `.endAsync()` return reusable runners.
- `src/pipeline/executor.ts`: one `PipeState` per run; trampolined `next()`, error dispatch,
  cancellation, exit channel.
- `src/parameter/Fetcher.ts` / `Producer.ts`: input spec → arguments, return value → container.
- `src/typed.ts`: types-only builder; errors surface as `TypedError<message>` return types.

## Invariants

- The active error lives on `PipeState`, not in the container; a value named `error` is data.
- One continuation channel per pipe: a return value or `next`, never both.
- Framework errors (`NextCalledTwiceError`, `OutputNameError`, `OutputKeyError`,
  `AmbiguousContinuationError`) go to the caller, never to the error handler.
- Container writes go through `setEntry()`, so `__proto__` becomes an own key.
- Deps stay live by reference after `end()`; errors and abort are per run and never mutate the
  runner.
