Decided 2026-09-16. Moved here on 2026-12-14 from the shared decision log, where it was `2026-09-16-auditmos-ts-template-result-type.md`.

## Decision: ts-template ships `Result<T, E = Error>` as the contract for recoverable errors, with `ok()` / `err()` constructors and deliberately no type-guard, `unwrap`, or combinator helpers

Implemented 2026-09-16 in `Auditmos/ts-template` as `src/lib/result.ts`, exported from the
package API. The type had been documented in `AGENTS.md` one commit earlier (`7fe8f07`)
without existing in code; this closes that gap.

```ts
export type Result<T, E = Error> = { ok: true; data: T } | { ok: false; error: E };
export function ok<T>(data: T): Result<T, never>;
export function err<E = Error>(error: E): Result<never, E>;
```

## Context

The repo had just adopted deep modules and a `Type & Error Design` section saying "return
`Result<T>` for recoverable errors". Nothing implemented it, so the rule pointed at a shape
rather than a symbol — an instruction every generated project would have had to re-invent
slightly differently.

`ts-template` is scaffolding for other projects, so whatever lands here becomes the default
error contract of everything generated from it. That raises the cost of a wrong guess and
argues for the smallest surface that is still honest.

## Alternatives considered

1. **A dependency — `neverthrow`, or `Either` from `fp-ts`/`effect`.** Mature, with the full
   combinator set (`map`, `andThen`, `orElse`, async variants).
2. **Throw-only, no `Result` at all.** Idiomatic TypeScript; let every failure be an
   exception and type nothing.
3. **Hand-rolled `Result` with the full ergonomic set** — `isOk` / `isErr` guards, `unwrap`,
   `unwrapOr`, `map`, `andThen`.
4. **Hand-rolled minimal `Result` — type plus two constructors** (chosen).

## Reasoning

Option 1 puts a runtime dependency in a template whose entire dependency surface is two
packages. It also imports a whole idiom; a project that wants `neverthrow` can add it, but
a project that does not cannot easily remove it once every signature names its types.

Option 2 was rejected by the `Type & Error Design` rule already committed — the point of
that section is that recoverable failure should be in the type, not in control flow.

Option 3 is the interesting rejection, and it is the deep-modules rule applied to itself.
`isOk` / `isErr` are redundant: the union discriminates on `ok`, so `if (result.ok)` narrows
natively in both branches, and a guard function would be a second way to do the same thing.
`unwrap` is worse than redundant — it reintroduces throwing at exactly the call sites that
chose `Result` to avoid it. The combinators (`map`, `andThen`) are genuinely useful, but
nothing in the repo calls them yet, so shipping them would be widening an interface with no
caller — which Knip would flag as an unused export and which the repo's own decision check
("does a caller actually need this?") forbids. They can be added the day a caller exists.

The generic signatures matter more than they look: `ok()` returns `Result<T, never>` and
`err()` returns `Result<never, E>` so that a function returning either branch unifies to
`Result<T, E>` without annotation at the return sites. Verified with a real
`parsePort(raw: string): Result<number>` returning both branches through a ternary.

Built via TDD per the repo's own workflow — test red first (module absent), then green,
10 tests total. Consistent with `docs/decisions/deep-modules.md`: `result.ts`
stays in single-file form because it has no internals to hide.

## Trade-offs accepted

- **No combinators.** Chained fallible operations are `if (!r.ok) return r;` today. This is
  verbose and is the most likely reason to revisit this decision.
- **`ok` names both the discriminant field and a constructor.** Readable in practice
  (`ok(42)` vs `result.ok`) but it does mean `import { ok }` takes a very generic name into
  a consumer's namespace.
- **Biome's `useSortedKeys` forces `{ data, ok: true }`**, so the discriminant is no longer
  written first in the literal. Cosmetic, but it fights the way the type reads. Sorting won
  because fighting the formatter is worse.
- **`E` defaults to `Error`,** which quietly encourages `err(new Error(...))` — the bare
  error the same `AGENTS.md` section tells you not to throw. The default is for ergonomics;
  typed error classes remain the documented practice.
