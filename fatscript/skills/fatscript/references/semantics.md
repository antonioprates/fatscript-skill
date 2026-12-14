# FatScript Semantics — the non-obvious parts

Verified on fry 4.7.0. Each section: the rule, a minimal example, the fix.

## 1. Name resolution (dynamic scoping)

Order: current frame → the method's bound scope (module, or captured frame)
→ live caller frames, nearest first → root. A free name in a lambda is looked
up when the lambda RUNS, against whatever frames are live then.

**Wrapper params shadow the lambda's names.**

```
wrapper = (name: Text, th: Method) -> th()
caller  = (name: Text) -> wrapper('W', -> name)
caller('C')   # 'W' — the wrapper's param wins
```

Same with stdlib methods: `List.map` takes `m`, `sortBy` `key`, `reduce`
`m`/`acc`, `indexOf` `item`, `patch` `i`/`n`/`val`. An outer `m` read inside a
lambda nested in another `.map` is `List.map`'s Method param. The direct
lambda's own params are safe (own frame first); native `@` loops are not
calls and are safe.

Fix: wrappers take names nobody uses in bodies (`dbTxWork`, `guardThunk`);
lambdas passed to wrappers avoid those names; hoist or rename outer values.

**Root is last resort.** Any live frame binding a name shadows a root binding
of that name, including names merged into root by `_ <- mod` (a caller param
`pi` changes what a helper's free `pi` means). `root.name = v` writes and
`root('name')` reads root explicitly.

**`^name` checks existence** (fry 4.7): true when the current scope has the
entry, even with a null value. `box.{ ^key }` or `^box.key` checks another
scope. Not allowed inside text templates — bind first.

## 2. Closures

A lambda returned by a factory captures the factory's frame only when it is
the factory's expression body:

```
ok  = (a: Text): Method -> (x) -> a + x          # ok('A')('x') == 'Ax'
bad = (a: Text): Method -> {
  log('building')
  (x) -> a + x                                   # a is null when called
}
```

Same failure for `{ (x) -> a + x }` and for a named inner `f = ...; f`. Body
locals are never captured. Fix: keep factories body-less; thread state
through params — `withState = (st: Scope, id: Text) -> (a, b) -> { st.x = a }`
and `make = (id) -> withState({ ~ x = 0 }, id)`. The INNER lambda may have a
block body (`(a) -> (x) -> { y = 1; a + x }` works). Mutating a captured
Scope's `~` field writes through.

Captured names still lose to live frames (section 1): a captured `produce`
read inside a thunk that runs under a wrapper whose param is `produce` gets
the wrapper's value — possibly the thunk itself, ending in "call stack depth
limit exhausted".

## 3. Dotted calls push the holder

`holder.fn(args)` pushes `holder` for the call. Module functions called as
`mod.fn()` see their siblings, and args resolve against holder members
first:

- Feature: `time.format(now, '%Y-%m-%d')` — bare `now` is `time.now`.
- Trap: a local named like a holder member is shadowed in that call. With
  htmlbox, a local `form` passed to `doc.sectionTitle('{form.name}')` is the
  `doc.form` builder. Don't name locals after members of objects you call.

Entity-instance methods see only instance entries plus the caller's stack,
not their defining module. Libraries capture module internals in `apply`:

```
internals = { ffi = ..., helper = ... }    # one scope: helpers see siblings
MyClient = (
  apply = <> {
    self.internals = internals   # resolved now, module scope in context
    self
  }
  doIt = <> self.internals.helper(...)
)
```

Symptoms of skipping this: works under `_ <- mod`, breaks under
`mod <- mod` ("nothing to call"), or picks up the caller's same-named
bindings. Type names and named imports resolve from anywhere (named import
handles bind in their declaring scope since 4.7).

## 4. Assignment and mutability

- Immutable by default; `~ x = 0` declares mutable. Immutability is of the
  binding: `s = { a = 1 }; s.c = 3` is allowed (scopes are references;
  `copy` duplicates, `seal` blocks new keys).
- Plain `=` in a nested lambda creates a local, silently:
  `~ c = 0; [1,2,3] @ x -> { c = c + 1 }` leaves `c == 0`. Compound assigns
  (`+=`, `-=`...) search outward and write the nearest entry. `Implicitly('c')`
  only documents the reference; it doesn't make `=` write through.
- Field writes reach any frame: `st.v = n`, and `holder.{ ... }` runs inside
  the holder (`state.{ total += n }`, `id = self.{ count += 1; 'id-{count}' }`).
- `+=` auto-vivifies: `n += 1` on an undeclared name gives 1;
  `groups[key] += [ item ]` seeds a bucket.
- `cond @ { ... }` and `cond ? { ... }` blocks share the frame: plain
  rebinds work there, but per-iteration bindings need `~` ("reassignment to
  immutable" on the second pass otherwise).
- A `~` variable passed as an argument is copied into the callee; an
  immutable is shared. For FFI numeric out-params the receiving variable must
  be immutable (`outLen: Number = 0`), see ffi.md.
- Loaded records with frozen fields: edit a hot copy, re-freeze identity:
  `hot = Model * recode.toHotCopy(Scope * Model.load(id)); hot.id.freeze`.

## 5. Braces: block or scope

`{...}` is a BLOCK (value = last statement) when it is a whole lambda body
or a branch of `?`, `=>`, `??`. It is a scope literal as an assignment RHS
or a nested trailing expression.

```
f = (x) -> { a = 1, b = x }       # returns x
f = (x) -> ({ a = 1, b = x })     # returns the scope
n == 0 ? ({ total = 0 }) : ...    # unparenthesized: tries to reassign total
c ? {} : rows.head                # {} branch yields null, not an empty scope
props ?? ({})                     # scope fallback; `?? {}` yields null
connect(cs) ?? { log('retry'); retry() }   # block fallback, type preserved
v ??= { k = 1 }                   # ??= always assigns the scope literal
```

`p = {}` is an empty scope (`p.keys` empty, `p('x')` null). In statement
position (a REPL line, a branch) `{}` is an empty block → null.

## 6. Lists, scopes, null

- Lists are homogeneous (type from first item); `[1, 'x']` raises TypeError.
- Null items are dropped: `[1, null, 3].size == 2`. Use it: `cond ? item` in
  a literal is a conditional element; a mapper returning item-or-null is
  map+filter (`files @ f -> keep(f) ? f`).
- Mixed or nullable data goes in a Scope. Scope keys iterate alphabetically.
  `@` over a scope skips null-valued keys (`.keys` still lists them), so
  `s[k] = null` removes k from iteration.
- Append: `list += [ item ]` or `list[list.size] = item`. Single-index out of
  bounds raises IndexError; out-of-bounds ranges return empty.
- Arithmetic is not allowed in a range bound: `t(..<t.size - 1)` and
  `0..n - 1` misparse. Offsets from the end need none: negative bounds
  count from the end, so `t(..<-1)` drops the last item or char and
  `t(..-2)` is the same. Bind first only for other computed bounds:
  `last = t.size - 3; t(0..last)`.
- Interpolating a List prints `List`, a Scope `Scope`: `.join(', ')` for
  display.
- "can't resolve scope of 'x'" on member access usually means the
  receiver is null/Void, or its prototype isn't imported
  (`_ <- fat.type.List`) in a standalone script.

## 7. Text

- `'...'` interpolates `{expr}`; `"..."` does not. Escapes work in both.
- Regexes in single quotes break silently: `'^[0-9]{4}$'` becomes `^[0-9]4$`.
  Use `"^[0-9]{4}$"`. Same for `.format` patterns and JSON:
  `recode.fromJSON('{}')` parses `'null'` (an empty interpolation renders as
  `null`). Either escape the opening brace (`'\{"a": 1}'`) or use a raw text
  and escape inner double quotes (`"{\"a\": 1}"`).
- Inside `{...}`: no same-type quote (alternate: `'{xs.join(", ")}'`) and no
  escape sequences — `'{x.replace("\n", " ")}'` is an uncatchable parse
  error at runtime. Bind the value outside and interpolate the name.
- No multi-line literals: concatenate with `+` across lines.
- `'{n}'` shows small floats with `%.11f`; use `n.format('%.17g')` for
  round-trip, `n.format("02.0")` for zero padding (`"04.0"` for years).
- `''.toNumber == 0` silently, `'abc'.toNumber` raises: validate with a regex
  first when 0 is meaningful.
- Text interpolation takes a global runtime lock: in Worker tasks build text
  with `+`/`join`, and never `await`/`cancel` inside `'{...}'` (deadlocks if
  the worker also interpolates).

## 8. Methods

- Auto-return; no `return`, no early exit. Guard clauses are `Cases` at the
  end of the method body:

  ```
  validate = (url: Text): Text -> {
    url.isEmpty             => 'error: empty URL'
    !url.startsWith('http') => 'error: invalid URL'
    _                       => store(url)
  }
  ```

  A branch that needs several steps calls its own method. Small methods,
  each one decision, is the intended structure.
- Bare method references bind, not call: `x = someMethod`. Niladic lambdas
  need `()`. Procedures (`name = Type <> body`, single-word type) run on bare
  reference; entity members with no args auto-invoke via dot (`conn.close`).
- Passing a Type where a Method is expected fails: `.map(-> _.toNumber)`, not
  `.map(Number)`.
- A stray value as a block's last line becomes its return value (including a
  `$break` or a trailing string).

## 9. Errors and traps

- Raising = evaluating an Error value: `cond ? ValueError('msg')`; even
  `e = Error('x')` raises. `err.toText` gives `'ValueError: msg'`; there is
  no `.message`/`.val`.
- Subtypes by alias: `MyError = Error`. Match strictly (`err == MyError`),
  along the chain (`err <= BaseError`), or as `>>` cases.
- `x ?? fallback` catches raised errors and null.
- `failure.trapWith(handler)` UNWINDS to the function that installed it: the
  handler's return value becomes that function's return value; the rest of
  the body is skipped. One-shot, frame-scoped. Installing it at the top level
  of a script ends the script on the first error.

  ```
  capture = (unsafe: Method): Text -> {
    failure.trapWith(err -> err.toText)
    r = unsafe()
    failure.untrap
    'ok: {r}'
  }
  ```

- A handler that RETURNS an error re-raises it (the normal way to pass an
  error up). A handler that returns a non-error swallows it. A raise inside
  a handler or `??` fallback is an ordinary raise for the next outer trap.
- A stored error (boxed in a scope, or returned from normal flow) is inert:
  `??` still coalesces it, trapWith won't fire. `err.raise` re-throws it with
  type and message intact.
- Pass-through masking: `useUser(mayRaise(x))` with a typed param reports
  `TypeError: type mismatch > u > ValueError provided, but User expected`.
  Bind first: `v = mayRaise(x); useUser(v)`.
- `failure.noCrash(-> ...)` continues past an error and returns it as value.
- Errors print to stderr. In logged batch jobs, a crash shows only as the
  log stopping: capture stderr too.

## 10. Concurrency

- `Worker(thunk)` runs on a fresh stack: its own frames, curried/captured
  frames, and root — never the spawner's locals (they read as null). Curry:
  `task = (s: Scheduler) -> -> s.run; Worker(task(self)).start`.
- A raise in a worker kills only the worker. `await` on a crashed or
  cancelled worker raises AsyncError without the original message: trap
  inside the task if you need it. `Worker(task, waitMs)` cancels on timeout.
- `async.atomic(-> self.top += 1)` is a fetch-and-add.
- GC runs only on the main thread. A server blocked in `http.listen` (in
  `accept`) doesn't allocate, so CPU-heavy Workers starve waiting for GC.
  Run heavy background work as a child process:
  `system.fork(['nice', '-n', '10', 'fry', 'job.fat', arg], logPathOrNull)`
  (returns the PID immediately; no zombies; the child reads `system.args`).
- `http.listen` serves requests sequentially; one shared DB connection per
  process is safe.
- Sockets are safe to share between workers (fry 4.7): closing releases
  blocked readers; others then get "socket is closed".

## 11. Numbers and time

- Number is a double; `==` uses epsilon 1e-6. `0 == null` is false. `0 / 0`
  is NaN (`x != x`); `infinity` exists; `format` renders `-nan`/`inf`.
- `%` can be negative: `((x % k) + k) % k`.
- HugeInt: unsigned up to 4096 bits, hex literals only (`0xff`), no implicit
  mixing with Number.
- `time.now` is epoch MILLISECONDS (fractional). Multiply TTL seconds by 1000
  or use `Duration(n).minutes`.
- Zero-padded `'YYYY-MM-DD HH:MM'` texts sort chronologically with `<`/`>`.
