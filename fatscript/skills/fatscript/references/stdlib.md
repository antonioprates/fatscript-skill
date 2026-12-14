# FatScript Stdlib — Condensed API Reference

Notation: `name = (args: Types): Ret` is a method; `name: Ret <>` marks a zero-arg method (called without parens). `??=` = define-if-absent (shared with other libs, e.g. `verifySSL`/`setSSL` shared by socket and http).

## fat.socket — TCP sockets (plain or SSL)
- `connect = (addr: Text, port: Number, useSSL: Boolean = false): ClientSocket`
- `bind = (port: Number): ServerSocket`
- `verifySSL = (enabled: Boolean): Void` (client mode) / `setSSL = (certPath: Text, keyPath: Text): Void` (server mode)
- `ClientSocket` — `id: Number` (fd), `peer: Text`, `connection: Chunk` (internal handle); `receive = (nBytes: Number): Chunk` (up to nBytes; empty chunk on EOF), `send = (data: Chunk): Void` (raises if the peer hung up), `close: Void <>`. Shareable between workers; after any holder closes it, the others get "socket is closed"
- `ServerSocket` — `id`, `connection`; `accept = (wait: Number)` -> ClientSocket, `close: Void <>` (releases workers blocked in accept)

## fat.http — HTTP client + server framework
- Client: `get = (url: Text, wait: Number = 30000)`, `post = (url, body: Any = null, wait = 30000)`, `put = (url, body = null, wait = 30000)`, `delete = (url, wait = 30000)` — all return HttpResponse-shaped result; `setHeaders = (headers: List/Text): Void`; `stream = (url: Text, onData: Method, method: Text = 'GET', body: Any = null, wait = 30000): Number`
- Server: `listen = (port: Number, routes: List/Route, msMax: Number = 5000, bytesMax: Number = null): Void` — requests are served one at a time; an uncaught handler error returns a bare 500 and the server keeps running (still wrap handlers for proper messages, see idioms.md)
- `Route = (path: Text = '*' (wildcard ok), post/get/put/delete/options: Method = null)` — handlers are `HttpRequest -> HttpResponse`
- `HttpRequest = (method, path, headers: List/Text, params: Scope/Text, body: Any)`; `HttpResponse = (status: Number = 200, headers: List/Text = null, body: Any = null)`
- `setName = (name: Text): Void`; `verifySSL`/`setSSL` as in socket

## fat.smtp — Email sending
- `config = (from: ContactInfo, server: Text, username: Text, password: Text, useSSL: Boolean = true): Void` — raises on failure
- `send = (to: List/ContactInfo, subject: Text, body: Text): Text` — returns message UUID; raises on failure
- `ContactInfo = (email: Text, name: Text = '')`

## fat.file — File I/O
- `read = (path: Text): Text`, `readBin = (path): Chunk`, `readSys = (path): Text` (system/virtual files), `write = (path, src: Any): Void`, `append = (path, src: Any): Void`, `remove = (path): Void`
- `exists = (path): Boolean`, `isDir = (path): Boolean`, `mkDir = (path, safe: Boolean = false): Void`, `lsDir = (path): List/Text`, `stat = (path): FileInfo` (`modTime: Epoch`, `size: Text` bytes), `resolve = (path): Text` (canonical), `basePath: Text <>` (base path of app call)

## fat.system — Shell/process/OS
- `args: List/Text <>`, `exit = (code: Number)`, `getEnv = (var: Text): Text`
- `shell = (cmd: Text): ExitCode`, `capture = (cmd: Text): CommandResult` (`{ code: ExitCode, out: Text }`), `fork = (args: List/Text, out: Text = null): Number` (background PID at once; `out` null inherits stdout/stderr, a path appends; the way to run CPU-heavy work beside a server, see semantics.md §10), `kill = (pid: Number): Void` (SIGTERM)
- `sync: Void <>`, `getLocale`/`setLocale`, `getMacId: Text <>`, `blockSig = (enabled: Boolean): Void` (blocks SIGINT/SIGHUP/SIGTERM); constants `successCode`=0, `failureCode`=1

## fat.bridge — FFI to C shared libraries
- `ctype` scope of `CType` constants: `sint, uint, float, double, schar, uchar, sshort, ushort, slong, ulong` (+`...P` pointer variants), `string` (dyn-alloc null-term char* -> Text), `void`, `voidP`
- `DLL = (filename: Text)` — construct to load .so; `FFI = (lib: DLL, name: Text, in: List/CType, out: CType)` with `call = (_0.._9): Any` (up to 10 args)
- `unsafeCStr = (ptr: CPointer): Text`, `unsafePeek = (ptr, offset: Number, len: Number): Chunk`, `marshal = (val: Any, type: CType): Chunk`, `unmarshal = (raw: Chunk, type: CType): Any`, `detachNode = (node: Any): Void` (release memory ownership), `getErrno: Number <>`, `sizeOf = (type: CType): Number`

## fat.enigma — Crypto, hash, UUID
- Simple (marked unsafe): `getHash = (key: Text): Number` (32-bit), `genUUID: Text <>` (v4), `genKey = (len: Number): Text`, `derive = (secret, salt = '', iter = 1): Text`, `encrypt`/`decrypt = (msg: Text, key: Text = null): Text` (encrypt already returns base64; decrypt returns NULL on input that key didn't produce; `key = null` means no secrecy)
- OpenSSL-backed: `digest = (data: Chunk, algo: Text = 'sha256'): HugeInt`, `bytes = (len: Number): Chunk` (CSPRNG), `pbkdf2 = (secret, salt = '', iter = 1234, algo = 'sha256'): HugeInt`, `hmac = (data: Chunk, key: Chunk, algo = 'sha256'): HugeInt`, `encryptAES`/`decryptAES = (data: Chunk, key: Chunk): Chunk` (AES-256-CCM)

## fat.recode — Format conversion
- `toJSON = (val: Any): Text`, `fromJSON = (json: Text, tolerant: Boolean = false): Any`
- `toBase64 = (data: Chunk): Text`, `fromBase64 = (b64: Text): Chunk`, `toURL`/`fromURL = (Text): Text`
- `toFormData = (data: Scope): Text`, `fromFormData = (data: Text): Scope`
- `toCSV = (header: List/Text, rows: List/Scope): Text`, `fromCSV = (csv: Text): List/Scope` — tunable mutable params `csvSeparator = ','`, `csvQuote = '"'`; fields trimmed; values pass through `inferType`. First line is ALWAYS the header (a headerless file silently loses its first row — guard for it); a BLANK line anywhere raises a TypeError, not a friendly error — strip empty lines before parsing user-pasted input
- `inferType = (val: Text): Any` — converts text to void/boolean/number when applicable; disable by overriding `inferType = -> _`
- `toRLE`/`fromRLE = (Chunk): Chunk` (compression), `minify = (src: Text): Text` (FatScript source), `toFrostCopy = (item): Any` (deep immutable copy: freezes+seals), `toHotCopy = (item): Any` (deep mutable copy)

## fat.async — Threads/workers
- `Worker = (task: Method, wait: Number = 0 ms)` — construct then `start: Worker <>`, `await: Worker <>` (creates `result` property), `cancel: Void <>`, `isDone: Boolean <>`; errors if no task
- `atomic = (op: Method): Any` — atomic execution, returns the op's value (`id = async.atomic(-> self.top += 1)` is fetch-and-add), `unchecked = (op: Method): Any` (unsafe; also silences concurrent-access warnings), `selfCancel: Void <>` (terminate own thread), `processors: Number <>`
- Worker thunks run on a FRESH stack — curry spawner state into the thunk (see semantics.md §10)

## fat.time — Time (Epoch = Unix ms)
- `now: Epoch <>` (UTC), `format = (ems: Epoch, fmt: Text = null): Text`, `parse = (date: Text, fmt: Text = null): Epoch`
- `setZone = (offset: Number ms): Void`, `getZone: Number <>`, `wait = (ms: Number): Void` (sleep), `getElapsed = (since: Epoch): Text` (human-readable, ms/s/m/h)
- `fmt` is strftime-style: `time.format(now, '%Y-%m-%d %H:%M')` — note bare `now` works as an argument (holder-scope resolution). Default format is `'YYYY-MM-DD HH:MM:SS.mmm'`, zero-padded.
- App idiom: pin the process timezone ONCE in a config module every entrypoint imports — `timezoneOffset = -Duration(3).hours` + `time.setZone(timezoneOffset)` at top level — then format/parse are deterministic regardless of the server's TZ (verified identical under -03, UTC and Asia/Tokyo).

## fat.math — Math
- Constants: `e`, `pi`, `maxInt`/`minInt` (±9007199254740992)
- `abs, ceil, floor, round, sqrt = (x: Number): Number`; `truncate` lives on Number proto; `isInf = (x): Boolean`, `isNaN = (x: Any): Boolean`, `logN = (x, base = e): Number`, `random: Number <>` (0 <= n < 1), `exp`, `fact`, `sigmoid`, `relu`
- Trig: `sin, cos, tan, asin, acos`, `atan = (x, y = 1)`, `radToDeg`, `degToRad`; hyperbolic `sinh, cosh, tanh`
- Stats over `List/Number`: `mean, median, sigma (stddev), variance, max, min, sum = (v: List/Number): Number`

## fat.color — ANSI colors
- Constants 0–7 (`black..white`) + `bright.{black..white}` 8–15
- `detectDepth: Number <>` (console color depth); converters take a hex Text or r,g,b: `to8 / to16 / to256 / to24Bit = (xr: Any, g: Number = null, b: Number = null): Number`

## fat.console — Console I/O
- `log` / `print` (no newline) / `stderr` `= (msg: Any, fg: Number = null, bg: Number = null): Void` (colors from fat.color)
- `input = (msg: Any, mode: Text = null): Text` — modes: `'plain'`, `'quiet'`, `'secret'`
- `flush: Void <>`, `cls: Void <>`, `moveTo = (x, y): Void`, `isTTY: Boolean <>`, `showProgress = (label: Text, fraction: Number 0..1): Void`

## fat.curses — Terminal UI (positions are `{ x, y }` scopes)
- `box = (p1: Scope, p2: Scope): Void`, `fill = (p1, p2, p: Text = ' '): Void`, `clear: Void <>`, `refresh: Void <>` (render buffer), `getMax: Scope <>` (screen size), `printAt = (pos: Scope, msg: Any, width: Number = null): Void`, `frameTo = (cols, rows): Void` (center view)
- Colors: `makePair = (fg = null, bg = null): Number`, `usePair = (pair): Void`
- Input: `readKey: Text <>`, `setMouse = (enabled): Void` (mouse tracking for readKey, fatcurses only), `readText = (pos: Scope, width: Number, prev: Text = null): Text`, `readBlur: Text <>` (last readText break key), `flushKeys: Void <>`
- `endCurses: Void <>`

## fat.failure — Error handling
- `trap: Void <>` — installs generic handler (prints `** err` red to stderr + stack trace, exits code 1, ends curses first)
- `trapWith = (handler: Method): Void` — custom handler for errors in context; `untrap: Void <>` removes it
- `noCrash = (unsafe: Method): Any` — run method, continue on error (error value returned instead of crashing)

## fat.sdk — Dev/introspection utilities
- `eval = (_: Text): Any` (evaluate FatScript), `stringify = (_): Text` (JSON-like serialization), `ast = (_): Void`, `probe = (source: Text): CodeAnalysis` (`{ diagnostics: List/Diagnostic, symbols: List/Symbol, version }`; raises an UNCATCHABLE Fatal on unparseable source — treat empty output as "no report")
- `typeOf = (_): Text`, `getTypes: List <>`, `getDef = (name: Text): Type`, `defaultsOf = (name: Text): Scope`
- `getVersion: Text <>`, `getMeta: Scope <>`, `readLib = (ref: Text): Text`, `printStack`/`getStack = (depth: Number)`, `setKey = (key: Text): Void` (obfuscated bundles), `setMem = (n: Number): Void` (node-count memory limit), `runGC: Number <>` (elapsed ms)

---

# Type prototypes (fat.type.*)

All types share: `apply` constructor (e.g. `Text(x)` converts), `isEmpty`/`nonEmpty: Boolean`, `size: Number`, `toText: Text`, `freeze: Void`, and `some: Option <>` (wraps in Some).

**Text**: `replace(old: Text, new: Text): Text`, `indexOf(frag): Number`, `contains(frag): Boolean`, `count(frag): Number`, `startsWith(frag)`, `endsWith(frag)`, `split(sep: Text): List`, `toLower`, `toUpper`, `trim`, `reverse`, `isBlank: Boolean`, `match(re: Text, iCase: Boolean = false): Boolean`, `groups(re: Text, iCase = false): Scope` (regex capture groups), `repeat(n): Text`, `overlay(base: Text, align: Text = 'left'): Text`, `patch(i: Number, n: Number, val: Text = ''): Text` (splice; i<0 prepends), `toChunk: Chunk`, `toNumber: Number`. `size` is char count.

**Number**: `format(fmt: Text): Text`, `truncate: Number`. Aliases: `Epoch`, `ExitCode`, `Millis`. Format patterns: `"02.0"` zero-pads to 2 digits (5→'05'), `"04.0"` to 4 (years), `"0.2"` two decimals, `'%.17g'` round-trip floats. `%` modulo can return negatives — normalize with `((x % k) + k) % k`.

**Chunk** (binary buffer): `toBytes: ByteArray` (List/Number), `toHugeInt`, `seek(frag: Chunk, offset = 0): Number`, `seekByte(byte: Number, offset = 0): Number`, `patch(i, n, val: Chunk = null): Chunk`, `fit(len: Number): Chunk` (left-pad with zero bytes or truncate), `reverse`, `toText`.

**List**: `join(sep: Text): Text`, `flatten`, `find(p: Method): Any`, `contains(p: Method): Boolean` (predicate, not value!), `filter(p)`, `map(m)`, `reduce(m: (acc, item) -> acc', acc: Any = null)`, `walk(m): Void`, `reverse`, `shuffle`, `unique`, `sort`, `sortBy(key)`, `indexOf(item): Number`, `head`, `tail`, `last`, `patch(i, n, val: List = [])`. Option helpers: `headOption`, `itemOption(index)`, `findOption(p)`.

**Scope**: `seal: Void` / `isSealed: Boolean`, `copy: Scope`, `keys: Keyset` (List/Text), `keysOf(val: Any): Keyset`, `valuesOf(t: Type): List`, `pick(keys: Keyset): Scope`, `omit(keys): Scope`, `vmap(m: Method): Scope` (map over values), `maybe(key: Text): Option`.

**Boolean**: `toNumber` (0/1). **Method**: `arity: Number`; alias `Procedure = Method`. **HugeInt** (bignum): `modExp(exp: HugeInt, mod: HugeInt): HugeInt`, `toNumber`, `toChunk`. **Error**: aliases `AssignError, AsyncError, CallError, FileError, IndexError, KeyError, SyntaxError, TypeError, ValueError` (all = Error). **Void**: `some` -> `none`.

---

# Extras (fat.extra.*)

**Storable** — filesystem persistence mixin; extend it and instances get a per-type folder (`dataStore: Text <>` defaults to type name; override for custom; on web no slashes/commas). `id: Text` prop used as filename (defaults to random UUID on construct). Contract: `list: Keyset <>` (ids of stored instances, `[]` if folder absent); `load(id: Text): Any` — decodes and rebuilds instance; stored values win, declared type defaults backfill absent keys (records survive schema evolution); nested types NOT recovered recursively (override `load` for advanced strategies); `save: Void <>` (creates folder if needed); `erase: Void <>` (deletes file for id). Codec overridable: `encode(_): Text` (default stringify/JSON), `decode(json: Text): Any` (FileError on bad payload). `EncryptedStorable` subtype: must override `getEncryptionKey: Text <>`; encodes/decodes via `enigma.encrypt/decrypt`.

**HashMap** (`_ <- fat.extra.HashMap`) — faster key-value store than Scope for huge datasets. `HashMap(capacity: Number = 97)`: capacity is the number of pots (prime, min 53; less raises ValueError), and each pot is a Scope holding many keys, so it is NOT sized to the entry count: the default 97, or 53, serves thousands of keys, while a big capacity only builds that many empty scopes up front. `set(key: Text, value: Any): Any`, `get(key: Text): Any` (null when absent), `keys: Keyset`, `size`.

**Stack** — generic LIFO. Init from List: `Stack([..])`. `push(value): Void` (Void values ignored), `pop: Any` (CallError if empty), `peek: Any`, `toList: List`, `size`. `shrinkFactor: Number = 1.5` controls memory reclaim on pop (1.0 tightest, infinity disables).

**Option / Some / None** — optional values. `Option(val)`; `get` (NoSuchElement error if empty), `getOrElse(default)`, `map(fn): Option` (Void result -> none), `flatMap(fn)`, `filter(p)`, `toList`, `isEmpty/nonEmpty`. `Some(val)` (CallError on nothing), `none` singleton. Most prototypes expose `.some` and List/Scope have `headOption`/`maybe(key)` bridges.

**Date** — calendar type `(year = 1970, month = 1, day = 1, tms: Millis = 0)`; validates on construct (ValueError if bad). `fromEpoch(ems: Epoch): Date`, `toEpoch: Epoch`, `truncate: Date` (drop time-of-day), `addYears/addMonths/addWeeks/addDays(n): Date` (calendar-aware, clamps day, e.g. Feb 29; negative n works), `dayCount: Number` (days since 1970-01-01, negative earlier), `dayOfWeek: Number` (0 = Sunday..6 = Saturday), `isLeapYear(year)`, `daysInMonth(year, month)`, `isValid(...)` (callable on the type: `Date.isValid(y, m, d, Millis * 0)`). Import with `_ <- fat.extra.Date` (`X <- fat.extra.Date` is an invalid-import error). Fields interpolate UNPADDED (`'{d.month}'` → '7') — format 'YYYY-MM-DD' output yourself with `.format("02.0")`. fromEpoch/toEpoch honor `time.setZone`.

**Duration** — ms builder: `Duration(n).nanos/micros/millis/seconds/minutes/hours/days/weeks` each return Millis (e.g. `Duration(2).hours` = 7200000).

**Logger** — `Logger(level: Text = 'debug', showTime = true)`; levels `debug|info|warn|error` (error never suppressed). `debug/info/warn/error(_1.._5)` var-args up to 5 (extras warn); non-Text args stringified. `setLevel(level)`, `setShowTime(b)`; override `asMessage(level, args): Text` for format or `log(msg, fg)` for output (default stderr, colored). `FileLogger(logfile = 'log.txt', withConsole = false)` appends atomically to file.

**Memo** — memoization: `Memo(method)` — method arity must be <= 1 (ValueError otherwise). `call(arg)` caches: a Text arg is used directly as cache key, other args are stringified — pass a Scope (`{ query, flags }`) for compound cache keys. `asMethod` returns a plain callable wrapper.

**Param** — runtime check of context parameter: `Param(_exp: Text, _typ: Type, strict = false).get` — KeyError if not defined in execution context, TypeError on mismatch (non-strict allows subtype/alias). Helpers: `Using(name, Type)` / `UsingStrict(name, Type)`; `Implicitly(name)` declares implicit usage, zero overhead parse-time only.

**Fuzzy** — probabilistic value 0..1 (default 0.5): `and(other)` (product), `or(other)` (inclusion-exclusion), `not`, `decide: Boolean` (random draw), `size` = percent, `toText` = `'NN%'`.

**Opaque** — soft encapsulation: `Opaque(data: Scope)` wraps a copy of the scope behind a closure.

**Sound** — CLI audio player wrapper via fork/kill: `Sound(path: Text, duration: Number = 0 ms, player: List/Text = ['aplay','-q'])` (try mpg123, afplay, ffplay); warns to stderr if path missing. `play: Void` (won't restart while playing), `isPlaying: Boolean` (estimate from duration), `stop: Void`.

**MouseEvent** — parses `curses.readKey` mouse strings: `MouseEvent(val).{ code, x, y, isRelease }` (null if not a mouse event; x/y zero-based), `name: Text` -> `'leftPress'`, `'scrollUp'`, `'Ctrl+rightDrag'`, etc.

Source files: run `fry -x` (`--export`) to export the stdlib to `./fat` — `fat/*.fat`, `fat/type/*.fat` (also contains `Void.fat`), `fat/extra/*.fat` (sound is `extra/Sound.fat`, not top-level; `extra/MouseEvent.fat` also present).
