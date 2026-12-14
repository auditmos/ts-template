Decided 2026-09-16. Moved here on 2026-12-14 from the shared decision log, where it was `2026-09-16-auditmos-ts-template-deep-modules.md`.

## Decision: ts-template adopts deep modules (Ousterhout) as its standing implementation rule, enforced from `AGENTS.md` rather than from a skill or a standalone reference doc

Two linked choices, made together on 2026-09-16 in `Auditmos/ts-template`:

1. **The rule.** Every implementation in the repo is a deep module — small interface, large
   implementation. Adapted from a sibling repo's `data-ops` / `data-service` version, whose
   Drizzle/Hono/Durable-Object boundary table does not exist here.
2. **Where it lives.** A `## Deep Modules` section in `AGENTS.md` (symlinked as `CLAUDE.md`),
   plus a short human-facing `## Architecture` section in `README.md`.

## Context

The source material was a monorepo's deep-module doc with a six-row boundary table keyed to
Cloudflare primitives. `ts-template` is a near-empty scaffold — `src/index.ts`,
`src/config/index.ts`, `src/lib/env.ts`, `src/lib/example.ts` — that other projects get
generated from. So the rule had to survive being applied to a codebase that starts flat and
has no domains yet, which the original table assumes away (its domains are already folders).

The open question the operator raised explicitly was placement: skill, reference doc, or
`AGENTS.md`. It came up in the same session that deleted five of the repo's six Claude Code
skills for being unused, so re-adding a skill needed to clear a real bar.

## Alternatives considered

1. **A `.claude/skills/deep-modules/SKILL.md`.** Matches the repo's existing extension
   mechanism and keeps `AGENTS.md` short.
2. **A reference doc (`docs/deep-modules.md`) linked from `AGENTS.md`.** Keeps the always-on
   context small; the agent follows the link when it matters.
3. **A section in `AGENTS.md`** (chosen), with a README summary for humans.
4. **Port the source table verbatim**, keeping its DB/handler/service/middleware/DO/workflow
   rows as aspirational slots.

## Reasoning

The operator's requirement was "każda implementacja w tym repo" — *every* implementation.
That is an unconditional constraint, and only `AGENTS.md` is unconditionally in context.
A skill loads when its description matches the task; a rule that must hold for every file
creation would silently not fire on the many tasks that don't look like architecture work,
which is precisely the wrong failure mode. Option 2 fails the same way one step later: an
unfollowed link is an unapplied rule, and nothing forces the read.

Option 4 was rejected because rows for layers the repo doesn't have (middleware, Durable
Objects, workflows) read as instructions to create those layers. The table was rewritten to
four rows that describe what actually exists — package API, domain, config, env.

The genuinely new part is the **growth path**, which the source doc had no need for: a domain
starts as one file and is promoted to a folder only when it grows internals. Without it, a
deep-module rule applied to an empty template produces premature folder trees — shallow
modules wearing the shape of deep ones.

Enforcement leans on tooling already in CI rather than new machinery: Knip's unused-export
detection is exactly "don't export what no caller needs", and it exits non-zero. Verified
that day with a planted canary export plus an orphan file — both caught. Biome's
`performance/noBarrelFile` stays `off`, which had looked like a lint concession and is
actually load-bearing: the `index.ts` barrel *is* the module interface.

Consistent with `ogsfrompoly/docs/decisions/cli-split-shared-helper-promotion.md`, which forbids
feature→feature imports in `poly_track/cli/`; the "never reach into another domain's
internals — import from its `index.ts` or promote the shared piece" line is that same rule
one level up.

## Trade-offs accepted

- `AGENTS.md` roughly doubled (72 → ~110 lines), and it is loaded every session. Paid
  deliberately: this is the repo's core structural constraint, not conditional guidance.
- The ~500-line split threshold is inherited from the source doc and is not calibrated to
  anything in this repo. It is a smell trigger, not a measurement.
- The rule is advisory where it matters most. Knip catches a widened interface only once
  nothing imports it; it cannot catch a shallow module whose exports all have callers.
  Depth itself stays a judgement call at review time.
- Choosing `AGENTS.md` means projects scaffolded from this template inherit the rule only
  if they keep the file — no mechanism propagates it to an already-generated project.
