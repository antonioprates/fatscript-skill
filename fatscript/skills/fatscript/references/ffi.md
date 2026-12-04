# FatScript FFI / Interop Reference (fat.bridge)

## Setup & declaration

```
_      <- fat.type._      # Chunk, HugeInt, etc.
bridge <- fat.bridge      # DLL, FFI, CPointer, CType, ctype scope

# Guard: no FFI in web/Emscripten builds or jail mode
sdk.getMeta.ffiSupport == false ? system.exit(successCode)

# Load lib with ?? fallback chain (any error triggers the fallback)
libm = meta.platform == 'macos'
  ? DLL('libm.dylib')
  : DLL('libm.so') ?? DLL('libm.so.6')

{ double, sint, string, voidP, void } = bridge.ctype

# FFI(lib, name, in: List/CType, out: CType)
cosFFI = FFI(libm, 'cos', [ double ], double)
r = cosFFI.call(2)   # call(args...) — MAX 10 ARGS (_0.._9)
```

Aliases: `CPointer = Chunk`, `CType = Number`. `FFI.call` auto-marshals/unmarshals ALL types, including pointers — manual `marshal` is only for composing raw buffers.

## CType table

| ctype     | C type          | FatScript |     | ctype     | C type                     | FatScript        |
| --------- | --------------- | --------- | --- | --------- | -------------------------- | ---------------- |
| `sint`    | int             | Number    |     | `sshort`  | short                      | Number           |
| `sintP`   | int\*           | Number    |     | `sshortP` | short\*                    | Number           |
| `uint`    | unsigned int    | Number    |     | `ushort`  | unsigned short             | Number           |
| `uintP`   | unsigned int\*  | Number    |     | `ushortP` | unsigned short\*           | Number           |
| `float`   | float           | Number    |     | `slong`   | long                       | Number           |
| `floatP`  | float\*         | Number    |     | `slongP`  | long\*                     | Number           |
| `double`  | double          | Number    |     | `ulong`   | unsigned long              | Number           |
| `doubleP` | double\*        | Number    |     | `ulongP`  | unsigned long\*            | Number           |
| `schar`   | char            | Chunk(1)  |     | `string`  | dyn-alloc null-term char\* | Text             |
| `scharP`  | char\*          | Chunk     |     | `void`    | void (return)              | Void             |
| `uchar`   | unsigned char   | Chunk(1)  |     | `voidP`   | void\*                     | Chunk (CPointer) |
| `ucharP`  | unsigned char\* | Chunk     |     |           |                            |                  |

- Unsigned types reject negative Numbers (TypeError "type mismatch for arg").
- Any pointer RETURN type (`sintP`...`voidP`, all except `string`) comes back as a `CPointer` Chunk of size 0; C NULL returns become FatScript `null`.
- Bare `null` (or `Chunk(null)`) passed as any pointer-ctype arg = C `NULL` (fry ≥ 4.6.0; omitted `call` args default to null). Null for a VALUE ctype raises a catchable TypeError; a null `*P` out-param skips write-back.

## Memory ownership rules

- **`string` as RETURN type**: fry wraps the returned char\* and TAKES OWNERSHIP (will free it). Only use for memory the callee dynamically allocated and handed over. **Never declare `string` return for C-owned/static memory** — declare `voidP` instead, then `bridge.unsafeCStr(ptr)` (managed copy via strlen) and `bridge.detachNode(ptr)`.
- **`voidP` return**: fry attaches to the pointer; when the Chunk is garbage collected fry frees it. If the library owns the memory, `detachNode(ptr)` after extracting data (via `unsafePeek`/`unsafeCStr`).
- **Library-malloc'd memory with its own free function** (PQfreemem-style): free FIRST, then detach:
  ```
  ptr = ffi.unescapeBytea.call(val, outLen)          # voidP return
  data = bridge.unsafePeek(ptr, 0, outLen)           # copy out
  ffi.freemem.call(ptr)    # libpq-malloc'd: free first...
  bridge.detachNode(ptr)   # ...then release fry's claim
  ```
- **Handing memory TO C** via `marshal`: if C will free it (or it may be returned back), `detachNode(original)` to prevent double free. After detach: `Text` becomes `''`, `Chunk` becomes `Chunk(null)`. If C only mutates the buffer in place, do NOT detach.
- `unsafeCStr` / `unsafePeek` always take managed COPIES — safe, but no bounds checking (`unsafePeek(ptr, offset, len)`).
- `bridge.getErrno` — errno cached from last FFI call. `bridge.sizeOf(ctype)` — byte size.

## marshal / unmarshal

`marshal(val, type): Chunk` / `unmarshal(raw: Chunk, type): Any` round-trip all value types. **Only `string` (Text) and `voidP` (Chunk) are valid POINTER types for marshal** — `sintP`, `ucharP`, etc. raise "unsupported marshaling". `unmarshal` requires `raw.size == sizeOf(type)` exactly (except `string`/`voidP` which reattach to the address).

```
textPtr = bridge.marshal('hello', ctype.string)    # 8-byte Chunk holding char*
bridge.unmarshal(textPtr, ctype.string)            # reattach -> Text (strlen)
voidPtr = bridge.unmarshal(chunkPtr, ctype.voidP)  # reattach -> CPointer (size lost)
bridge.unsafePeek(voidPtr, 0, knownSize)           # need size to read back
```

**Composing a C array of char\* (e.g. PQexecParams paramValues)** — concatenate marshaled pointers; a zeroed `Chunk(ptrSize)` is a NULL slot:

```
ptrSize = bridge.sizeOf(string)
~ ptrs = Chunk(null)
..<n @ i -> {
  isNull(i) ? ptrs += Chunk(ptrSize)               # NULL entry (zeroed bytes)
            : ptrs += bridge.marshal(texts(i), string)
  ()
}
pqFFI.execParams.call(conn, sql, n, Chunk(null), ptrs, Chunk(null), Chunk(null), 0)
```

## Numeric out-params (sintP / ulongP / ...)

Passing a Number as `*P` type points C directly at the variable's storage; after the call the written value is cast back to the FatScript Number. **The caller's variable is updated ONLY if declared immutable** — mutable (`~`) variables are copied into the call frame, so writes are lost:

```
# note: outLen must be immutable to receive the value written by the call
outLen: Number = 0                      # NOT `~ outLen`
ptr = ffi.unescapeBytea.call(val, outLen)   # [ string, ulongP ] -> voidP
# outLen now holds the decoded length
```

Compress-into-buffer pattern: allocate worst-case (`Chunk(bound)`), let C write the actual size into a `*P` out-param, then slice to fit with a range call: `destBuff(..<outLen)`.

## unsafePeek struct reading (qrcode.fat pattern)

Walk struct fields by `sizeOf` offsets (assumes no padding):

```
intSize = sizeOf(sint)
~ offset = 0
version = unmarshal(unsafePeek(qrCodePtr, offset, intSize), sint); offset += intSize
width   = unmarshal(unsafePeek(qrCodePtr, offset, intSize), sint); offset += intSize
dataPtr = unmarshal(unsafePeek(qrCodePtr, offset, sizeOf(ucharP)), ucharP)
data    = unsafePeek(dataPtr, 0, width ** 2)
```

## Chunk as byte buffer

```
Chunk(10)          # 10 ZEROED bytes (number = size)
Chunk('AB')        # from text (UTF-8); .toChunk on Text also works
Chunk([65, 66])    # from byte list
Chunk(null)        # empty; .isEmpty, size 0  (== C NULL when passed as arg)
c.size / c.toBytes / c.toText          # invalid UTF-8 -> replacement chars
Chunk('A') + c                          # concatenation; == / != compare
c.seekByte(101)  c.seekByte(108, 3)     # byte find (+optional offset), -1 if absent
c.seek(otherChunk, offset?)             # subsequence find, -1 if absent
c.reverse
```

**Big-endian integers** (crypto keys, network ints) via HugeInt:

```
key.toChunk                 # HugeInt -> big-endian bytes (minimal length)
key.toChunk.fit(32)         # left-pad/truncate to exactly 32 bytes; fit(-1) -> empty
chunk.toHugeInt             # big-endian bytes -> HugeInt (round-trips text too)
```

## Error handling idioms

```
result = risky() ?? fallback                 # ?? catches errors -> fallback
failure.trapWith(handler)                    # scoped handler; return non-Error to recover
failure.noCrash(-> myMethod(x))              # run despite internal errors
error == ValueError => 0                     # match error type in handler

# capture-then-match handler (fry >= 4.6.0): recurse to retry, return err to re-raise
failure.trapWith(-> (err = _) >> {
  BufferTooSmall => uncompress(source, maxRatio * 2)   # retryable: recurse bigger
  _              => err                                # other: re-raise upward
})
```

## Binary socket idioms

**Accumulate-receive loop** (t145): empty chunk = stream ended; trap reset-by-peer as end:

```
tryReceive = (con: Any): Chunk -> {
  failure.trapWith(-> ''.toChunk)   # reset by peer also ends the stream
  con.receive(512)
}
~ response = ''
~ part = tryReceive(con)
part.size > 0 @ {
  response += part.toText
  part = tryReceive(con)
}
con.close
```

**Delimited-message reassembly** (chat_client, in a Worker): keep partial tail in a Chunk buffer:

```
~ buffer = Chunk(null)
infinity @ {
  ~ part = con.receive(chunkBytes)
  part.isEmpty ? { ...connection closed by server...; async.selfCancel }
  buffer += part
  ~ lines = buffer.toText.split('\n')
  ~ completeCount = lines.size - 1        # all but last are complete messages
  ..<completeCount @ i -> handle(lines(i))
  buffer = lines(completeCount).toChunk   # partial leftover for next iteration
}
con.send(Chunk(payload + '\n'))           # send Text as Chunk with delimiter
```

Sources: the bridge chapter at fatscript.org; in the fry repo (gitlab.com/fatscript/fry): `test/t123.fat`, `t100.fat`, `t119.fat`, `t053.fat`, `t118.fat`, `t145.fat`, `src/stdlib/bridge.c`, `sample/chat_client.fat`; real-world wrappers `qrcode.fat` and `postgres.fat` (gitlab.com/aprates).
