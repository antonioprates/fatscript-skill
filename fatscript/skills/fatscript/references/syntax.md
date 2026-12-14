# FatScript Syntax Reference (condensed)

FatScript is interpreted by `fry`. Whitespace/indentation are irrelevant. A newline ends an expression, **except** when the line ends with an operator, the next line starts with a non-unary operator, or inside parentheses. Multiple expressions on one line are separated by `,` or `;`.

## Comments

```
a = 5  # comment to end of line
```

`#` only — no multiline comments. Beware: a stray text literal as the last line of a block becomes its return value (auto-return).

## Entries (variables/constants)

Key–value pairs living in the scope where declared. Names must start lowercase (`camelCase`); case-sensitive. Uppercase initial = Type.

```
age: Number = 25   # typed declaration
age = 25           # type inferred
~ count = 0        # tilde = MUTABLE entry (variable)
count = 1          # ok
age = 26           # ERROR: immutable by default
```

Semantics:

- Immutability applies to the **binding**, not scope contents: `s = { a = 1 }` then `s.c = 3` is allowed (scopes pass by reference; use Scope proto `copy` to duplicate, `seal` to block new members).
- Immutable lists reject additions.
- A mutable entry cannot change type unless erased first: `x = null` deletes it (type erased); redeclare with `~` again if it should stay mutable.
- JSON-like syntax works (`"age": 25,`) but always creates immutable entries.

Dynamic entries (arbitrary names, always mutable):

```
ref = 'popCorn'
options = { [ref] = 'is tasty' }
options[ref]     # read/write access
options(ref)     # read-only (get syntax)
options.popCorn  # dot syntax (must follow naming rules)
```

### Destructuring assignment

Works on scopes, lists, and imports:

```
{ x, y } = position        # from Scope: copies entries x, y (by KEY, order-free)
{ x, y } = [ 3, 5 ]        # from List: positional (first, second item)
{ _, b, _, d } = lista     # `_` DISCARDS positional items you don't want
{ y, m, d } = date.split('-').map(-> _.toNumber)   # split-and-name idiom
{ log } = console          # cherry-pick from a named import
```

Both shapes use braces (unlike JS's `[]`/`{}` split).

Capturing outer values in a scope literal: `a = 5; s = { a, b = 7 }` gives `{ a = 5, b = 7 }`.

## Core types

Type names start uppercase. Natives: `Any, Void, Boolean, Number, HugeInt, Text, Method, List, Scope, Error, Chunk`. Import `fat.type.X` (or `fat.type._` for all) to get prototype members (e.g. `text.size`, `list.size`, `scope.copy/seal`).

### Text

```
s = 'hello {name}'   # single quotes = SMART text: {expr} interpolated with current scope
r = "hello {name}"   # double quotes = RAW text: no interpolation
```

- Escape interpolation with `\{`; no newlines/nested smart texts inside `{...}` (call a method for complex composition).
- Escapes: `\'` `\"` (only the delimiter type needs escaping), `\b \n \r \t \e \\`, octal `\ooo`, hex `\xhh`.
- `+` concatenates; `-` removes a substring: `'ab cd' - ' '` → `'abcd'`.
- Indexing/selection (UTF-8 aware, char = one unit): `t(1)` char, `t(2, 4)` fragment, `t(..2)` inclusive, `t(..<2)` exclusive end. Out-of-bounds single index errors; out-of-bounds range returns `''`.
- Mutation by position on mutable entries: `text[1] = 'e'`.
- Comparison `== != < <= > >=` (alphanumeric); `& |` coerce to boolean (empty text falsy).

### Number

IEEE 754 double. `a = 5`, `d = 43.14`, `infinity` keyword. Operators: `+ - * / % **`, comparisons, `& |` (0 falsy, non-zero truthy). Equality uses epsilon `1.0e-06`. `0 == null` is **false** (falsy but defined). Contiguous integers up to 2^53; beyond that use HugeInt. Compound assigns: `+= -= *= /= %= **=`.

### HugeInt

Unsigned integers up to 4096 bits, **always written in hexadecimal**: `h = 0x123456789abcdef`. Same operator set as Number. No implicit mixing with Number — convert via the `HugeInt` constructor (prototype extension). Overflow raises `ValueError`.

### Boolean

`true` / `false`. `&` AND and `|` OR **short-circuit** (AND on false left side, OR on true left side). `%` is XOR (always evaluates both sides). `!!x` coerces anything to boolean: null/zero/empty text-list-scope-chunk/error → `false`; non-zero/non-empty/method → `true`. `& |`, `=>`, `?` coerce implicitly. Toggle across scopes: `flag += !flag`.

### List

Ordered, homogeneous (type fixed by first item; empty list untyped). `null` items are skipped: `[ 1, missing, 3 ]` → `[ 1, 3 ]`.

```
list: List/Text = [ 'apple', 'pizza', 'pear' ]
list(0)      # 'apple' (read-only call access); list[0] read/write
list(-1)     # 'pear' (negatives index from end)
list(1..-1)  # [ 'pizza', 'pear' ]  ranges: OOB returns [] (no error)
list(..1)    # open-ended start/end allowed
list(..<-1)  # all but the last (pop; [] on an empty list), list(1..) all but the first
```

Single-index OOB access errors. `+` concatenates, `-` removes elements present in the other operand, `~ list += [ v ]` fast append (also auto-initializes an undeclared entry). Nested lists: `matrix(1)(0)`.

### Scope

Dictionary/object, `{}` literal; entries stored alphabetically.

```
s = { place = 'here', when = 'now' }
s.place       # dot access (read/write)
s('place')    # get access (read-only); missing prop → null
s['place']    # dynamic access (read/write)
maybe?.prop   # optional chaining: null instead of error when maybe is null
```

`+` merge (right side wins), `-` difference (removes identical entries), `& |` (empty falsy). Scoped block executes in a scope's context:

```
x = {}
x.{ a = 5, b = a + 3 }  # a, b become properties of x; outer scope readable
```

Scoping: `=` creates in the current scope (shadowing); compound assigns write the nearest existing entry and auto-initialize missing ones (details: semantics.md §4).

### Method

```
add = (a: Number, b: Number): Number -> a + b   # typed params + return
double = -> _ * 2       # arity-zero method: implicit argument `_`
greet = (name = 'World') -> 'Hello, {name}'     # default = optional param
curry = (a) -> (b) -> a + b; curry(2)(3)        # currying / closures
```

- **Auto-return**: the last evaluated value is returned; there is no `return` and no early exit (use Cases). `{ ... }` for multiline bodies.
- Params are immutable inside the method. Extra args are ignored (no varargs; use defaults `(v1 = null, v2 = null, ...)`).
- Implicit `_` works only on arity-zero methods.
- A declared return type still allows returning `null`; wrong non-null types raise `TypeError` at runtime.
- Argument labels: `add(a = 1, b = 2)` — validated against names but resolved **sequentially**; out-of-order labels error (unlike type instantiation).
- Zero-arity methods require `()` to run. **Procedures** auto-run on reference:

```
now = Text <> time.format(time.now)   # <identifier> = <SingleWordType> <> <recipe>
now          # auto-invokes; passing args errors
foo.~bar     # or ~ myProcedure / self('name'): reference WITHOUT calling
```

- Tail recursion optimized when: explicit params, branch via if-else/cases/switch, self-call by name as final op. Wrap call in `(...)` to disable.

### Error

Raised via constructors; always **falsy**; comparable to their type.

```
_ <- fat.type.Error
Error('boom')            # raise generic error
MyMistake = Error        # subtype by aliasing
MyMistake('specific')    # raises MyMistake
result ?? log('failed')  # ?? also catches errors (see flow)
```

Handling: `failure.trapWith` (unwinds; see semantics.md §9). `storedErr.raise` re-throws a boxed error. No `.message`: use `err.toText`.

### Chunk

Binary data; constructor only (`_ <- fat.type.Chunk`): `Chunk(null)` empty, `Chunk(4)` four zero bytes, `Chunk('ABC')` → bytes `[65,66,67]`, `Chunk([65,66,67])` (values must be 0–255). `+` concatenation, `== !=`, indexing like lists (`c(1)` → byte as Number, ranges → sub-chunk), mutation `chunk[2] = 68`.

### Void / null

- Undefined entry evaluates to `null`. `null == ()` — both mean nothing; `() == Void` and `null == Void` are true; `0`, `''`, `[]`, `{}`, `false` are **not** Void.
- Assigning `null`: undeclared → declares valueless entry; existing mutable → **deletes** value and type; existing immutable non-null → error.
- No value-less declarations exist; use `null` for optional params or `()` as a "returns nothing" idiom.

### Any / Type checks

`Any` is the default annotation, disables type checking. Check types by comparison: `x == Text`, `Number == Type` (is-a-type). Alias subtypes: `Id = Text` → `Id == Text` true, but instance `Id(123) == Text` false; use `x <= Text` to accept the whole alias chain. Type cast tags a value without conversion: `Epoch * 1688257765448`.

## Entity (custom) types

```
Car = (km: Number = 0, color: Text = 'white')    # parens or {} equivalent
car  = Car()                     # instance = scope of props
red  = Car(color = 'red')        # labels matched BY NAME, out-of-order OK
old  = Car(38000, 'blue')        # positional, definition order
```

- Type names are **globally unique** (duplicate definition → `AssignError`; identical redefinition ignored).
- `apply` procedure overrides the constructed value:

```
Sum = (a: Number, b: Number, apply = <> a + b)
Sum(1, 2)  # 3 (props are lost; apply sees instance props directly)
```

- Prototype members (methods stored in the type) use `self` for the instance:

```
Counter = {
  ~ n: Number
  inc = -> self.n = self.n + 1
  get = (): Number -> self.n
}
```

- Inheritance/mixin: list the parent type inside the definition; redeclare props to accept them as constructor args; redefinitions override:

```
RentalCar = { Car, price: Number }
RentalCar(50)   # { color = 'white', km = 0, price = 50 }
```

- Base-type flexibility: types sharing a base are interchangeable where the base is accepted; include `StrictType` in a definition to force exact matches.
- Composite types with `/`: `List/Number`, `List/List/Number`, `Scope/Number`, `Method/ListOfNumbers`. For procedures the type must be a single word — alias composites first.

## Operators summary

| Class           | Operators                                                                                             |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| Arithmetic      | `+ - * / % **` (`%` = XOR on booleans; `+`/`-` = merge/diff on lists & scopes, concat/remove on text) |
| Compound assign | `+= -= *= /= %= **=` (`+=` auto-init; compound ops target nearest outer entry)                        |
| Comparison      | `== != < <= > >=` (`==` vs a Type checks type; `<=` checks alias chain; epsilon 1e-6 for numbers)     |
| Logical         | `&` AND, `\|` OR (short-circuit, implicit bool coercion),`%`XOR,`!!` coerce to bool                   |
| Nullish         | `x ?? fallback` — fallback when x is `null` **or an Error**; `??=` assign form                        |
| Ternary/if      | `cond ? then` (else → null), `cond ? then : else`                                                     |
| Cases           | `cond => result` auto-chained if-else-if; `_ => default` catch-all                                    |
| Switch          | `value >> { match => result ... _ => default }` (cases may be expressions)                            |
| Tap             | `result << method` — passes value to method for side effects, keeps original value; chainable         |
| Ranges          | `a..b` inclusive both ends (may descend); `a..<b` excludes right end (ascending only)                 |
| Optional chain  | `maybe?.prop`                                                                                         |
| Cast            | `Type * value`                                                                                        |
| Loop            | `expr @ body`                                                                                         |
| Import          | `name <- module`                                                                                      |
| Defined check   | `^name` true if the current scope has the entry (even null); `^box.key` / `box.{ ^key }` for another scope |

## Flow control

```
x > 0 ? 'pos' : 'neg'          # if-else (blocks: cond ? { ... } : { ... })
choose = (x) -> {              # guard chain: first true condition wins, no fall-through
  x == 1 => 'a'
  x == 2 => 'b'
  _      => 'other'            # without catch-all, no match → null
}                              # no `return` keyword: Cases ARE the guard clauses
kind = -> _ >> {               # switch on a value
  1 => 'one'
  2 => 'two'
  _ => 'many'
}
val = compute() << console.log  # tap: logs val, still returns val
```

## Loops

All loops use `@`.

**While form** — body repeats while the left expression is truthy (true, non-zero number, non-empty text/chunk); stops on false, null, zero, empty text/chunk, or error:

```
~ i = 0
(i < 4) @ { log(i), i += 1 }
```

**Mapper form** — maps ranges/lists/scopes through a method, producing a **new List** of the mapper's returns:

```
4..0 @ n -> n + 1                    # ranges inclusive: [ 5, 4, 3, 2, 1 ]
0..<3 @ n -> n * 2                   # half-open: [ 0, 2, 4 ]
[ 3, 1, 2 ] @ item -> item + 1       # [ 4, 2, 3 ]
{ b = 2, a = 1 } @ key -> key        # scope maps over KEYS alphabetically: [ 'a', 'b' ] (null-valued keys skipped)
myScope @ key -> myScope(key)        # values via named outer scope (access is cached)
```

## Imports

`<-` imports anywhere in code; "import once" dedup by default.

```
console <- fat.console      # NAMED import: immutable handle in the declaring scope, visible from anywhere
_ <- fat.math               # LOCAL import: merges contents into current scope (sqrt(...))
{ log } = console           # extract selected members
ref <- folder.filename      # project-local file (omit .fat); slashes also work: folder/filename
lib <- folder._             # all files directly in folder (a _.fat file overrides this)
ref <- '_dir/file.other'    # literal path (any name/ext; resolved at runtime, smart text OK)
```

- `fat.*` = stock standard library (e.g. `fat.console`, `fat.math`, `fat.type.Text`, `fat.type._` for all prototypes); chef (package manager) dependencies are imported the same way from the project tree.
- Avoid `_ <-` inside method bodies (re-evaluates per call, leaks memory) and `{ x } = { _ <- lib }` closures (reloads lib each time). Import at top level.

## $-builtins (embedded commands)

Always available, no imports, `$` prefix. They take **no arguments** — they read named entries from the current scope or interpreter state:

- `$isMain` — true when the file runs as main, not as an imported module (`$isMain ? main()`)
- `$result` — toggles printing of the final result at end of execution
- `$exit` — terminates program; uses numeric entry `code` from current scope as exit code if present
- `$break` — breakpoint: opens debug console (requires `fry -i`); returns null (beware auto-return)
- `$root` / `$self` — global-scope / instance-scope references (the `root` and `self` keywords lift to these)
- `$nodesUsage` / `$bytesUsage` — current allocated nodes / max allocated bytes
- `$keepDotFry` — keep `.fryrc` entries in the global scope
- `$port` — actual port bound by the HTTP server

Stdlib methods wrap other embedded commands (e.g. sdk `stringify` serializes any value to JSON-like text; math `floor = (x: Number): Number -> $floor`). Direct use pattern: `x = 2.53` then `$floor`. Prefer library wrappers.

## Tooling / runtime quick facts

- `fry file.fat` run; `fry` REPL; `fry -p` probe (static analysis, shows TRO hints); `fry -f` auto-format; `fry -i` interactive (enables `$break`); `fry -e` continue on error (auto-on in REPL/probe); `fry -b out in` bundle (`-o` obfuscated); `-j` jail/sandbox (blocks FS/network/sys calls); `-n 5k`/`-n 10m` node memory limit; `-k` stack depth; `-c` timing logs.
- `fry - <args>` runs source piped on STDIN; args after `-` appear in `system.args` (the embedding hook for other runtimes). A numeric final value becomes the process exit code (mod 256).
- `.fryrc` beside the program (or in cwd) runs as a precook phase (e.g. `_ <- fat.sdk; setMem(64000)`, preload `fat.type._`); scope discarded unless `$keepDotFry`.
- `chef` is the package manager (`gitlab.com/fatscript/chef`).
