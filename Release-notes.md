Long-form release notes for deep6. The README carries cliff-notes (one or two
lines per release); this page is the canonical history.

## 1.2.2 — 2026-05-07

A bugfix release. Every behavioral change brings the implementation in line
with what the docs already promised — there are no new features.

**Cycle-detection corner cases under `circular: true` (the default for
`equal()` and `match()`).** `unify()` and `walk()` were over-eagerly seen-
tracking values that don't recurse into children — atomic registered types
(`Date`, `RegExp`, `URL`, typed arrays, `Promise`) and custom `Unifier`
instances. The same instance reused at multiple positions on one side hit
the seen-set on the second visit and was wrongly rejected. Examples now
fixed: `equal({a: d, b: d}, {a: new Date(t), b: new Date(t)})` returned
`false`, now `true`; `match(['1', '2'], [m, m])` where `m` is a reused
`matchString` returned `false`, now `true`. Cycle tracking now applies
only to types whose handlers actually recurse via children (plain objects,
arrays, `Map`, and the `Wrap` instances produced by `open()` / `soft()`).
Genuine cycles through plain objects, arrays, and Maps still detect
correctly.

**Array-vs-object collision in `equal()`.** The fast path that skips the
type registry for plain prototypes fell through to `unifyObjects` without
checking that both sides were the same kind, so `equal([1, 2, 3], {0: 1,
1: 2, 2: 3})` and `equal([], {})` returned `true`. Both now correctly
return `false`.

**`Wrap.unify` fall-through type-parity.** The outer parity check covered
arrays only; `Map`/`Set` were checked per-branch but the plain-object
fall-through had no parity check at all. Empty pattern wrapped via
`open({})` would trivially match any object whose own enumerable keys are
empty — `Date`, `RegExp`, `Promise`, `URL`, `ArrayBuffer`, `DataView`. Now
the outer check enforces array/`Map`/`Set` parity, and the fall-through
gates on prototype kind (both plain or both same non-plain prototype),
preserving typed-array prefix-match via `open()`.

**`clone()` and `assemble()` / `deref()` with unbound variables and no
`env`.** Calling `clone({a: variable('x')})` without an env crashed in
`processVariable` dereferencing `null.values`. The variable is now passed
through unchanged when no env is supplied.

**`match()` opens arrays by default.** `defaultMatchOptions` was missing
`openArrays: true` despite documenting `openObjects` / `openMaps` /
`openSets` defaults symmetrically. `match([1, 2, 3], [1, 2])` now returns
`true` (was `false`), matching the symmetric "open all containers" semantic
the wiki promised.

**`Ref` is now a named export of `deep6/unifiers/ref.js`.** The `Ref`
class was always documented in the wiki and accessible via `ref.Ref`, but
the runtime didn't expose it as a named export. `import {Ref} from
'deep6/unifiers/ref.js'` now works.

**Strict boolean returns from `matchString.unify(...)` and
`matchInstanceOf.unify(...)`.** These methods were declared `boolean` in
their `.d.ts` sidecars but the JS implementations returned the raw
`RegExp.exec` result (a `RegExpExecArray | null`) or the result of a
short-circuited boolean expression on falsy `val` (could be `0`, `''`,
`null`). Returns are now coerced to strict `boolean` so the `.d.ts`
contract is honest — no behavioral change for truthy/falsy callers.

**TypeScript typing fixes.** Phantom `registry` / `filters` top-level
exports in `unify.d.ts` (they were always `unify.registry` / `unify.filters`
attached to the function, never named exports) moved to the function
intersection. `assemble()` and `deref()` are now generic in the source
type — `<T>(source: T, …) => T` — preserving structural type for callers.
`open()` and `soft()` return a phantom-branded `Wrapped<T>` so the type
system distinguishes wrapped values from the original (preventing the
silent-no-op trap of `equal(a, open(a))`). `Unifier.unify` is widened from
`boolean` to `unknown` (the dispatcher uses a truthy check, not strict
equality), with built-in subclasses narrowing back to `boolean`.

**Engine, CI, and tooling.** `engines.node: ">=22"` declared (Node 20
EOL'd 2026-04-30). CI matrix bumped to `[22, 24, 26]`. Wiki submodule
URL switched from SSH to HTTPS. Each `src/**/*.js` now carries a
`// @ts-self-types="./<file>.d.ts"` directive on line 1 so IDE/LSP hover
defers to the `.d.ts` sidecar. `.github/dependabot.yml` upgraded to the
fleet-canonical form (grouped per ecosystem, `versioning-strategy:
'increase-if-necessary'` on `npm`).

**Tests.** `tests/test-edge-cases.js` added — 38 regression tests
covering each fix above. Total now 611 tests across all runtimes (Node,
Bun, Deno).

**Internal docs.** `dev-docs/env-design-alternatives.md` added — a
critique of the prototypal-inheritance generational design in `src/env.js`
with two alternative sketches (rollback DSU + journaled flat Maps;
linked-list frames with per-frame Map) and a tradeoff table. Recommendation
is do not refactor without a measured workload reason; the existing design
trades V8 hidden-class friendliness for O(1) push and trivial revert.

## Earlier releases

Reproduced as-is from the README cliff-notes — no detail beyond what
shipped originally.

- 1.2.1 — AI-friendliness: added shippable `use-deep6` skill, `bugs` /
  `homepage` / `llms` / `llmsFull` fields in `package.json`, ship
  `AGENTS.md` and `ARCHITECTURE.md` to npm.
- 1.2.0 — added `URL` support, bug fixes (`RegExp` flag comparison, Map
  assembly / deref, `env.ensure()`), performance optimizations, improved
  TypeScript typings, expanded tests (~573).
- 1.1.4 — updated dev deps.
- 1.1.3 — updated dev deps.
- 1.1.2 — updated dev deps.
- 1.1.1 — reformulated `any` as a well-known symbol.
- 1.1.0 — separated from [yopl](https://npmjs.org/package/yopl), extensive
  refactoring.
- 1.0.1 — added the exports statement.
- 1.0.0 — the first 1.0 release.
