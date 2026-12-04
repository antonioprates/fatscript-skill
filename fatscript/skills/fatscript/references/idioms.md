# Suggested Project Conventions

These are the conventions of the existing FatScript libraries and apps
(postgres.fat, zlib.fat, qrcode.fat, htmlbox). Follow them for consistency in
the ecosystem; adapt license, author and layout to the project at hand.

## Single-file library layout

One `.fat` file per library, named after the project (`postgres.fat`, `zlib.fat`). Top-to-bottom order:

1. **Header docblock** — `#` comments: `@file`, `@brief` (with project URL), optional `@note` (upstream lib URL), `@author Name <email>`, `@version`, `@date`, `@copyright MIT License`, blank line, `Copyright (c) YYYY Name`. Follow with a usage comment: import line (`zlib <- zlib`), 2–4 example lines, "See example usage at the bottom of this file", plus docker instructions for the test instance when relevant.
2. **Imports block** — aligned `<-` arrows; type imports use `_` binding, modules use their name:
   ```
   _       <- fat.type.Text
   _       <- fat.type.Chunk
   _       <- fat.type.Error
   bridge  <- fat.bridge
   failure <- fat.failure
   ```
3. **DLL / setup** — `libPQ = DLL('libpq.so')  # tested with X y.z`, then destructured ctypes: `{ sint, string, voidP } = bridge.ctype`.
4. **Error type aliases** — plain aliasing, base first, specifics after, SQLSTATE/code comments inline:
   ```
   PostgresError = Error
   PostgresConnectionError = PostgresError
   PostgresUniqueViolation = PostgresError  # 23505
   ```
5. **Data types** — small record types: `PostgresResult = ( count: Number = 0, rows: List/Scope = [] )`.
6. **FFI bindings + private helpers** — grouped in a scope (`pqFFI = {...}`, `internals = {...}`) so siblings resolve each other; error-mapping helper (`mapZlibError`, `mapSqlError`) uses `>>` match.
7. **Entity client type** — capitalized type with fields, `~` for mutables, and `apply` for validation/setup. `apply` validates inputs (raising `ValueError`) and/or captures module scope onto `self` so methods work from any call site, returning `self`:
   ```
   PostgresConnection = (
     conn: CPointer = null
     ~ open: Boolean = true

     apply = <> {
       self.internals = internals  # capture module scope for entity methods
       self
     }

     execute = (query: Text, params: Scope = {}): PostgresResult -> { ... }
     close = Void <> { ... }
   )
   ```
   Methods start by destructuring `self`: `{ conn, pqFFI, internals } = self`. Each public method has a one-line `#` doc comment above it.
8. **Public functions** — e.g. `connect = (connectionString: Text): PostgresConnection -> {...}`. Some libs annotate `compress: Method = (...) -> ...`.
9. **`$isMain` demo** at the bottom:
   ```
   # Example usage: (delete the lines below if not needed)
   $isMain ? {
     console <- fat.console
     conn = connect('host=localhost ... user=test password=test')
     console.log('connected to PostgreSQL {conn.serverVersion}')
     ...
     conn.close
   }
   ```

## Test conventions (`test.fat`)

Plain top-to-bottom script, no framework. Skeleton:

```
# <Project description>
# <project> project <https://gitlab.com/<user>/project>
# Original author: <name>
# License: MIT

# First, start a <service> instance:
# docker run --rm --name project-fat-test \
#   -e ... -p 5432:5432 -d image:tag
# Wait a few seconds for startup, then test like:
# fry test.fat
# Cleanup: docker stop project-fat-test

console <- fat.console
failure <- fat.failure
time    <- fat.time
_       <- postgres

# Retry until the container is ready to accept connections
tryConnect = (attempt: Number): PostgresConnection -> {
  connect('{connString} connect_timeout=3') ?? {
    attempt >= 15 ? Error('cannot reach the test instance')
    time.wait(1000)
    tryConnect(attempt + 1)
  }
}

# Run unsafe code and return the raised error as text (or 'no error')
capture = (unsafe: Method): Text -> {
  failure.trapWith(err -> err.toText)
  result = unsafe()
  failure.untrap
  'no error: {result}'
}

renderProgressBar = -> console.showProgress(
  'Project tests:  '
  [ r1, r2, r3 ].size / 3
)

renderProgressBar

# 1: what this checks
r1 = conn.isAlive & conn.serverVersion >= 100000

renderProgressBar

# 2: ...
r2 = ...

renderProgressBar

$result
r1 & r2 & r3 => 'pass'
_            => 'fail'
```

Key points:

- Each check is a boolean `rN` variable; numbered `# N: description` comments; `renderProgressBar` called after each — `console.showProgress` divides `[ r1..rN ].size / N` (unset vars drop out, so the bar tracks completion).
- Connect-retry loop uses `??` (error coalescing) plus `time.wait(1000)` and recursive attempt counter capped (~15).
- Error-path checks use `?? 'sentinel'` comparisons, or the `capture` helper (`failure.trapWith` in its own frame, `failure.untrap` after) to grab error text; typed-error checks compare with `err == PostgresUniqueViolation & err <= PostgresError`.
- Tests are idempotent (`DROP TABLE IF EXISTS` up front) and clean up after themselves.
- File ends with `$result` guard mapping the AND of all `rN` to `'pass'` / `'fail'`.
- Optional `test_import.fat`: verifies namespaced import (`postgres <- postgres`) with hostile shadow bindings to prove entity methods are self-contained.

## README structure

Title with emoji (`# postgres.fat 🐘`) + MIT badge; one-paragraph intro linking the wrapped tech; then sections: **Features** (bullets), **Requirements** (`fry` version, system libs), **Installation** (chef: `chef menuadd fatscript.org` / `chef include x` / `chef restock`, OR `git clone <repo url>`), **Usage** (subsections with fenced examples), **Limitations**, **Testing** (docker command + `fry test.fat`), **Contributing** (issue tracker; optional sponsorship link), **License** (`[MIT](LICENSE) © YYYY Name`).

## App structure (server-app layout)

```
src/
  config.fat        # app config scope
  server.fat        # imports all, routes: List/Route = [...], http.listen(port, routes)
  models/           # one type per file, PascalCase filenames (User.fat)
  services/         # domain logic, camelCase filenames (auth.fat)
  routes/           # Route definitions grouped by page/area
  utils/            # helpers (Memo-wrapped getDataPath, date, html)
  stock/            # chef-managed vendored libs
  testXxx.fat       # per-area test scripts at src root
```

- Files start with a `# Requires fat.std, config, models._ and utils._.` comment instead of importing (imports resolved by the entry point: `_ <- utils._`, `_ <- models._`, `_ <- services._`). Cross-file calls resolve at call time through the shared scope, so load order doesn't matter for functions.
- Models mix in `Storable`, use `apply` to fill `id` (`enigma.genUUID`) and timestamps, declare mutable fields with `~`, and define `dataStore = Text <> getDataPath + 'TypeName'`. Persistence via `User.list`, `User.load(id)`, `user.save`.
- Services hold plain functions + small local types; mutation goes through hot-copy helpers that re-freeze identity fields.
- Config module side effects run at import — the right place for process-wide setup like `time.setZone(timezoneOffset)` (every entrypoint imports config, so tests and scripts get it too).

### Storable data-modeling patterns

- **Id choice IS the query plan.** `Model.list` returns ids only (cheap); any
  by-field lookup is an O(N) load-all scan. Deterministic composite ids —
  `'{parentId}-{childId}'`, `'{groupId}-{userId}-{role}'` — buy O(1) existence
  checks (`Model.list.contains(-> _ == id)`) and cheap prefix queries
  (`.filter(-> _.startsWith('{parentId}-'))`) with zero loads. Random-UUID ids
  force full scans: acceptable at small scale, but document it; a DB is the
  eventual answer.
- **Edit via hot-copy, freeze identity:**
  ```
  hot = Model * recode.toHotCopy(Scope * Model.load(id))
  hot.id.freeze
  hot.createdAt.freeze
  hot.field = 'new value'
  hot.save
  ```
- Records that anchor to other records by id (child → parentId) constrain
  deletion/regeneration of the parent: either forbid the destructive op while
  children exist, or render defensively (`Model.list.contains(...)` before
  `load`) — a dangling `load` raises FileError and can brick a whole page.
- Record decisive facts AT WRITE TIME (e.g. the role a certificate attests)
  instead of re-deriving them from live records at render time — later
  mutations must not rewrite history.
- Constructing without `.save` gives a plain value — handy in tests.

### Route handlers: guard every raising path

`http.listen` turns an uncaught handler error into a bare 500, which is a
safety net, not error handling. Wrap handlers so services can raise
`ValueError` with a user-facing message:

```
guardFeedback = (fallbackMsg: Text, guardThunk: Method): HttpResponse -> {
  failure.trapWith(err -> {
    err == ValueError => feedback(err.toText - 'ValueError: ')  # show user text
    _                 => {
      console.stderr(err.toText)        # log unexpected errors
      feedback(fallbackMsg)             # never leak internals
    }
  })
  guardThunk()
}

post = (request: HttpRequest): HttpResponse -> guardFeedback(
  'Could not complete the operation.'
  -> { ... body that may raise ValueError(...) ... }
)
```

Note the distinctive param name `guardThunk` (semantics.md §1). Server-root
bindings (shared header lists, etc.) aren't loaded by test processes: define
them in the test file too.

### Filesystem lock (single-writer critical sections)

`mkdir` is atomic: `system.capture('mkdir {path}')` succeeding == lock acquired;
write owner metadata + `expiresAt` inside; remove dir to release; steal expired
locks. `time.now` is MILLIS — TTL is `ttlMinutes * 60 * 1000` (seconds-vs-millis
here once produced ~2-second locks). Wrap usage as
`withLock(op, key, owner, -> {...})` releasing in all paths, and send
notifications AFTER the lock block returns. With a database, the same shape is
a row inserted with `ON CONFLICT DO NOTHING` (valid across hosts).

### Test hardening (beyond the skeleton)

- Give every test run an isolated data dir (`env APP_DATA_DIR={tmp}-{uuid} fry
  test.fat` from the runner) and remove it after.
- Add a smoke test that *loads every route/module file* and counts them —
  parse errors in files the suite never imports are invisible otherwise.
- Assert render output by interpolating composed values into Text
  (`html = '{doc.compose(blocks)}'` → `html.contains(...)`); needles
  containing `{}` must be double-quoted or pre-bound.
- Prove critical assertions are load-bearing by MUTATION: temporarily break
  the code (invert the filter, drop the guard), watch the suite fail, restore.
  A test that passes both ways is decoration.
- For behaviors gated on wall-clock time, direct-save fixture records with
  past timestamps instead of sleeping.
- Boundary-pin numeric caps exactly (N-1, N, N+1) — off-by-ones hide behind
  `>=` asserts.

## CLI and small-tool patterns

- Stdin filter loop (cat-style): `(~ line = console.input(null, 'plain')) != Void @ { process(line) }` — `input` returns Void at EOF; the `~` is required because while-blocks share their frame across iterations.
- Argv dispatch without a flags library: `$isMain ? app`, where `app` is a guard chain over `system.args` — `args.contains(-> _ == '--help') => usage`, `args.nonEmpty => run(args.join(' '))`, `_ => stdinLoop`.
- Load-time strategy selection — a `>>` switch returning a Method, bound once: `render = color.detectDepth >> { 16777216 => color.to24Bit, 256 => color.to256, _ => -> null }`; the hot path calls `render(...)` unconditionally.
- Tagged-Text phantom type: `HtmlText = Text`; cast with `HtmlText * encoded`; guard `x != HtmlText => encode(x)` prevents double-encoding — a type tag with zero runtime structure.

## Naming and formatting

- camelCase for values/methods/files, PascalCase for types; error types end in `Error`/violation names.
- 2-space indent; `fry -f` enforces formatting — notably aligned `=`, `==`, `&`, `=>` columns inside blocks and match arms:
  ```
  $result
  r1 & r2 => 'pass'
  _       => 'fail'
  ```
- Multi-arg calls split across lines with no commas between lines; comments are sentence-case, terse, often trailing (`# libpq-malloc'd: free first...`).
- Statements returning values that must be discarded end with `()`; mutables marked `~`; `>>` for matching, `?`/`:` for conditionals, `??` for error coalescing, `@` for iteration.
