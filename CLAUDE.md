# CLAUDE.md

Guidance for agents working in this repo. Read this before editing code. AGENTS.md files (root + `packages/*/AGENTS.md` + `specs/effect/migration.md`) are authoritative — this file highlights the deeper patterns they don't spell out.

## Project shape

- Monorepo, Bun workspaces. Default branch: `dev` (not `main`).
- `packages/opencode` — core CLI, server, TUI. Effect-based architecture.
- `packages/app` — SolidJS web UI (also used by `desktop` / `desktop-electron` Tauri/Electron shells).
- `packages/plugin` — public plugin types.
- `packages/sdk` — generated from server OpenAPI (regenerate via `./script/generate.ts`).
- Tests: run from package dir, never repo root. `bun typecheck` per package, never raw `tsc`.

## Golden style rules (summary — full text in AGENTS.md)

- No `try`/`catch`, no `else`, no `any`, no `let` when `const` + ternary works.
- Inline single-use values. No unnecessary destructuring — use dot notation.
- No barrel `index.ts` for multi-sibling directories (kills tree-shaking). Each sibling self-exports.
- No `export namespace Foo { ... }`. Use flat exports + `export * as Foo from "./foo"` at file bottom.
- Drizzle: snake_case columns, no redundant string names (`text()` not `text("id")`).
- Bun APIs (`Bun.file`) over Node equivalents when applicable.
- Functional array methods over `for` loops; filter with type guards to preserve inference.

## Module & import conventions

**Self-reexport pattern.** Every module ends with a namespace projection so callers import the namespace, not individual symbols:

```ts
// src/bus/index.ts
export const publish = ...
export const subscribe = ...
export * as Bus from "."
```

```ts
// consumer
import { Bus } from "@/bus"
Bus.publish(MyEvent, { ... })
```

**Path alias.** `@/` → `packages/opencode/src/`. Use `@/` for cross-module imports; relative paths only within the same module. Import order: stdlib → npm → `@opencode-ai/shared` → `@/…` → relative.

**Multi-sibling dirs** (`src/session/`, `src/config/`, `src/util/`): each file self-exports its own namespace. Consumers import the specific sibling (`import { SessionRetry } from "@/session/retry"`), not a barrel.

**File naming:** kebab-case (`bus-event.ts`, `message-v2.ts`, `effect-zod.ts`, `session.sql.ts`).

## Effect patterns (see `specs/effect/migration.md`)

**Service definition.**

```ts
export interface Interface { readonly doThing: (...) => Effect.Effect<...> }
export class Service extends Context.Service<Service, Interface>()("@opencode/Bus") {}
export const layer = Layer.effect(Service, Effect.gen(function* () { ... return Service.of({...}) }))
export const defaultLayer = layer
```

**`Effect.fn` / `Effect.fnUntraced`.** Use `Effect.fn("Domain.method")` for traced named operations; `Effect.fnUntraced` for internal helpers. They accept pipeable operators as trailing args — no need for outer `.pipe()`.

**`InstanceState.make`.** For per-directory/per-project state that needs cleanup:

```ts
const state = yield* InstanceState.make<State>(
  Effect.fn("Bus.state")(function* (ctx) {
    const wildcard = yield* PubSub.unbounded<Payload>()
    yield* Effect.addFinalizer(() => PubSub.shutdown(wildcard))
    return { wildcard }
  }),
)
```

Rules: do work directly in the `make` closure, use `Effect.addFinalizer`/`Effect.acquireRelease` for cleanup, `Effect.forkScoped` for background consumers. Don't add `started` flags or ad-hoc fiber management.

**Runtime.** `makeRuntime(Service, layer)` (from `src/effect/run-service.ts`) returns `{ runPromise, runFork, runCallback }`. Shared `memoMap` deduplicates layer construction. Prefer this over ad-hoc Promise wrappers.

**Native callbacks.** Wrap with `Instance.bind(fn)` so AsyncLocalStorage context survives into native-addon callbacks (`@parcel/watcher`, `node-pty`, `fs.watch`). Not needed for `setTimeout`/`Promise.then`/Effect fibers.

**Preferred Effect services over platform APIs:** `FileSystem.FileSystem`, `HttpClient.HttpClient`, `Path.Path`, `Clock`, `DateTime`, `ChildProcessSpawner`.

**Errors in Effect.** `Schema.TaggedErrorClass` for typed errors, `Schema.Defect` instead of `unknown` for defects, `yield* new MyError(...)` (not `yield* Effect.fail(new MyError(...))`) for early-failure branches.

**Effect v4 beta:** no `Effect.fork`/`Effect.forkDaemon` — use `Effect.forkIn(scope)`.

## Schemas & types

**Zod is runtime; Effect Schema is used for IDs/newtypes.** Both coexist.

**Branded IDs.** `src/id/id.ts` generates 26-char prefixed IDs (`ses_…`, `msg_…`, `per_…`). Ascending (monotonic, timestamp-extractable) or descending (newest-first sort). Wrap with Effect `Schema.brand` + `ZodOverride` annotation so the same ID works on both type systems (`src/session/schema.ts`).

**JSON Schema refs.** Annotate schemas intended for API output with `.meta({ ref: "Event.foo" })` — these become `$ref` entries in the generated OpenAPI/SDK (`src/bus/bus-event.ts:26`, `src/util/log.ts:8`).

**`z.infer` vs `z.output`.** Use `z.infer` for input types (what callers pass), `z.output` for post-parse types (what handlers receive). `publish` takes `z.output` because the schema has already validated.

**Rely on inference.** Avoid explicit annotations unless exported or needed for clarity. Don't create `interface`s just to name inferred shapes.

## Event bus

**Define events at module top-level** using `BusEvent.define(type, zodSchema)`. Naming: lowercase dotted (`"permission.asked"`, `"tui.prompt.append"`, `"server.instance.disposed"`). The `define` call registers into a module-level `Map`; `BusEvent.payloads()` turns the registry into a Zod union for API schema.

**Publish.** `await Bus.publish(MyEvent, { … })` — validated + typed + broadcasts through GlobalBus.

**Subscribe — two flavors.**

```ts
// Callback (sync return unsubscribe)
const off = Bus.subscribe(MyEvent, (evt) => handle(evt))

// Effect Stream
bus.subscribe(MyEvent).pipe(Stream.runForEach(...))
```

## Error handling without try/catch

- `.catch(...)` on Promises.
- `Effect.catch`, `Effect.catchIf`, `Effect.catchTag`, `Effect.orDie`, `Effect.ignore` on effects.
- Custom `Error` subclasses that stash `name` for categorization (`LocalContext.NotFound`).
- Helpers in `src/util/error.ts`: `errorMessage`, `errorFormat`, `errorData`. Use `errorData(err)` as the extras object when logging failures.

## State management (UI — SolidJS)

- **`createStore` over multiple `createSignal`s** (explicit rule in `packages/app/AGENTS.md`).
- Mutations via `produce`; diffs via `reconcile`.
- **Custom context helper** `createSimpleContext({ name, init })` (`src/cli/cmd/tui/context/helper.tsx`) wraps `createContext` + `useContext` + an optional `ready` gate. Use this instead of raw `createContext`.
- Keep derivations in `createMemo`. Read params via `useParams` and decode at the memo boundary.

## Plugin hooks

Plugin-facing surface is in `packages/plugin/src/index.ts`. When adding a new extension point, it goes into the `Hooks` interface with the `(input, output) => Promise<void>` signature — plugins mutate `output`. Current hooks: `chat.message`, `chat.params`, `chat.headers`, `permission.ask`, `tool.execute.before`/`.after`, `tool.definition`, `shell.env`, `command.execute.before`, plus `experimental.*` ones. Hook keys use dotted lowercase; `experimental.` prefix for unstable APIs.

## Testing (Bun)

```ts
import { describe, expect, test } from "bun:test"
```

- Live in `packages/<pkg>/test/…`, mirror source structure.
- No mocks — test real behavior (lock fairness, lazy cache, signal race).
- Use `using` + `Symbol.dispose` for resources (`using writer = await Lock.write(key)`).
- A `do-not-run-tests-from-root` guard exists — always `cd packages/opencode` first.

## Logging

```ts
const log = Log.create({ service: "bus" })
log.info("publishing", { type: def.type })
log.error("subscriber failed", { type, cause: errorData(err) })
using t = log.time("Session.create", { id })  // auto-logs duration on dispose
```

Loggers are cached by `service`. Levels: DEBUG / INFO / WARN / ERROR. INFO for state transitions; ERROR for failures; DEBUG for verbose flow.

## Util helpers worth knowing

- **`lazy(fn)`** — memoize with `.reset()`. Use for top-level singletons like `server.Default`.
- **`defer(fn)`** — returns a `Disposable`+`AsyncDisposable` that runs `fn` on dispose. Pair with `using`.
- **`iife(() => expr)`** — inline expression block when you need early-return logic mid-expression.
- **`Lock.read(key)` / `Lock.write(key)`** — reader-writer lock (writer-preferred, no starvation). Returns Disposable.
- **`AsyncQueue<T>`** — push/next + async iteration.
- **`queue.work(concurrency, items, fn)`** — fixed-pool concurrent runner.
- **`LocalContext.create<T>(name)`** — typed AsyncLocalStorage. `.provide(val, fn)` enters; `.use()` throws `NotFound` if not inside.
- **`fn(schema, cb)`** — Zod-validated wrapper; `.force(input)` bypasses validation, `.schema` exposes the zod type.
- **`errorData(err)`** — structured `{ type, message, stack, cause, formatted }` for log extras.

## Tool definitions (LLM tools)

Each tool = `foo.ts` + `foo.txt` (markdown description). Pattern:

```ts
const parameters = z.object({
  filePath: z.string().describe("..."),
})

export const ReadTool = Tool.define(
  "read",
  Effect.gen(function* () {
    const fs = yield* AppFileSystem.Service
    const run = Effect.fn("ReadTool.execute")(function* (params, ctx) {
      // ...
      return { title, output, metadata: { preview, truncated, loaded } }
    })
    return {
      description: DESCRIPTION,     // imported from read.txt
      parameters,
      execute: (params, ctx) => run(params, ctx).pipe(Effect.orDie),
    }
  }),
)
```

`ctx` exposes `sessionID`, `messageID`, `abort` signal, `ask(permission)`, `metadata(...)`. Return `ExecuteResult` — output truncation & `outputPath` are auto-injected by the framework unless the tool sets `metadata.truncated` itself.

## Database (Drizzle)

- Schemas live in `src/**/*.sql.ts`. snake_case columns. FK via `references(() => Other.id, { onDelete: "cascade" })`. JSON columns with `text({ mode: "json" }).$type<T>()`.
- Type markers: `text().$type<SessionID>()` preserves branded-ID types.
- Queries: `yield* db(d => d.select().from(Table).where(eq(Table.id, id)).get())`.
- Migrations: `bun run db generate --name <slug>` → `migration/<ts>_<slug>/migration.sql` + `snapshot.json`. Per-folder layout (no `_journal.json`).
- Operators re-exported from `@/storage` (`eq`, `and`, `or`, `inArray`, `desc`, etc.) — import from there, not raw drizzle.

## Server (Hono + hono-openapi)

- Middleware chain: `onError → Auth → Logger → Compression → Cors`. Add new middleware in the existing chain in `server.ts`.
- Routes are **functions** returning Hono sub-apps (`InstanceRoutes(upgradeWebSocket)`, `GlobalRoutes()`). Compose with `.route("/prefix", subApp)`.
- Instance scoping: `InstanceMiddleware` reads `directory` from query/header/cwd and wraps the request in `Instance.provide` + `WorkspaceContext.provide` before `next()`.
- OpenAPI: `generateSpecs(app, config)` drives SDK regeneration. After changing routes, run `./script/generate.ts`.

## Resource management

Embrace `using` + `Symbol.dispose`:

- `using lock = await Lock.write(key)` — auto-release.
- `using t = log.time(label)` — auto-log duration.
- `defer(() => cleanup())` — pair with `using` to schedule teardown.
- Effect side: `Effect.addFinalizer` / `Effect.acquireRelease` inside `InstanceState.make` / layers.

## Concurrency

- Shared-in-flight dedup: `Effect.cached` (don't hand-roll `Fiber | undefined` / `Promise | undefined`).
- Background loops: `Effect.repeat`/`Effect.schedule` + `Effect.forkScoped` inside the layer.
- Non-blocking init: fork at the call site via `Effect.forkIn(scope)`, not inside `InstanceState.make`. `src/project/bootstrap.ts` wraps every `init()` in `Effect.forkDetach` — keep `init()` methods synchronous internally.

## When adding a new feature module

1. Create `src/<feature>/<feature>.ts` (or a directory with multiple files, each self-exporting).
2. Define Effect `Service` + `Interface` + `layer` + `defaultLayer`.
3. End with `export * as Feature from "./feature"` (or `from "."` if `index.ts`).
4. Co-locate schemas (`schema.ts`), tables (`feature.sql.ts`), prompts (`prompt/` dir with `.txt`).
5. Log under `Log.create({ service: "feature" })`.
6. Publish events via `Bus.publish(…)` with `BusEvent.define`'d types.
7. Add tests in `packages/<pkg>/test/<feature>/` using `bun:test`, no mocks.
8. If the feature exposes HTTP, add a route module under `src/server/routes/…` and wire it in `server.ts`. Regenerate SDK afterwards.

## Common anti-patterns to avoid

- `try { … } catch (e) { … }` → use `.catch` or Effect combinators.
- `else` branches / reassigned `let` → early return / ternary.
- `any` / `unknown` as ergonomics shortcut → precise types, or `Schema.Defect`.
- `interface Foo { … }` just to name an inferred type → let inference do it.
- `const fooPath = …; const foo = …(fooPath)` → inline.
- `const { a, b } = obj` for simple field access → `obj.a`.
- Barrel `index.ts` re-exporting every sibling → per-sibling self-export only.
- `export namespace Foo { … }` → flat exports + `export * as Foo`.
- Drizzle `text("id").$type<ID>()` → `text().$type<ID>()` (snake_case field name).
- Manual `Fiber`/`Promise` caching → `Effect.cached`.
- `new Date(yield* Clock.currentTimeMillis)` → `DateTime.nowAsDate`.
- Raw `fs/promises`/`fetch` in Effect code → yield `FileSystem.FileSystem` / `HttpClient.HttpClient`.
- `createSignal` pile-up in UI → `createStore`.
- Restarting the server or app while debugging UI (`packages/app/AGENTS.md`).
