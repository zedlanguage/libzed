# `libzed` — The Standard Library of the Zed Programming Language

`libzed` is the pure-Zed standard library layered cleanly atop the embedded Zed
prelude (`core`, `math`, `codec`, `codec_bin`, `codec_text`, `algebras`,
`linalg`).

## Bootstrap Core Modules (`R8-00`)

Every pure module carries zero ambient capabilities; only I/O modules receive
explicit least-privilege grants in `zed.manifest`.

### Data Structures, Graphs, Math, Hashing & Nominal Brands
- `src/brand.zed`: Zero-byte `#semantic brand(#tag)` nominal handle facets (`ArenaIdx`, `NodeIdx`, `EdgeIdx`, `SymIdx`, `FileIdx`, `ByteOff`, `LineIdx`, `DiagIdx`, `WorkId`, `TxMark`, `SeedKey`, `FrameTag`).
- `src/ds.zed`: Flat `IntArena`/`StrArena`, direct-indexed `DenseIntMap`, 60-bit unboxed word-packed `BitSet`, iterative path-compressing `UnionFind`, `O(edits)` transactional `UndoLog`, and stable 8-bit LSD radix sort.
- `src/graph.zed`: Flat CSR `DiGraph`, deterministic Kahn `topo_sort`, strictly iterative `O(V + E)` Tarjan SCC, iterative Bourdoncle Weak Topological Ordering (`bourdoncle_wto`), iterative immediate dominators & dominance frontiers, and canonical `O(V + E)` shortest cycle extraction.
- `src/num.zed`: Exact unbounded number theory (`floor_div`, `ceil_div`, `egcd`, `mod_inv`, refusal-safe `crt`, `pow_mod`), canonical exact `Rat`, unbounded `IntInterval` & `Congruence` domains, canonical IEEE `f64` total ordering, tensor shape/stride/broadcasting & quantization/AD Revolve descriptors, and scaling-ratio predicates.
- `src/hash.zed`: Domain-separated length-framed BLAKE3-256 (`FramedHasher`, `Digest256`, full multi-block/multi-chunk Merkle tree), exact 64-bit FNV-1a, and reproducible keyed `SplitMix64` PRNG.

### Text, Interning, Diagnostics, Codecs & CLI
- `src/text.zed`: Strict RFC 3629 UTF-8 byte validation & scalar boundary clamping, ASCII predicates, newline normalization, `Span`, `O(log L)` `LineIndex`, `SourceMap`, and exact decimal/hex formatting & parsing.
- `src/intern.zed`: Arena `StringInterner`, dense `SymMap`/`SymSet`, `O(L)` Mersenne-prime (`2^61 - 1`) rolling prefix hashes, bounded Damerau-Levenshtein distance, and SymSpell single-edit `SpellingIndex`.
- `src/diag.zed`: Immutable `DiagDoc`/`DiagBag`, verified closed repair menus, non-overlapping `FixPlan` builder, control-character sanitizer, and deterministic plain / ANSI / JSON renderers.
- `src/codec.zed`: Lossless binary stream `BinWriter`/`BinReader` (fixed-width endian ints, ULEB128/SLEB128, magic+version frames with base-byte `BadEncoding` offsets), strict Hex & Base64 codecs, streaming `JsonWriter`, and RFC 4180 CSV encoder.
- `src/cli.zed`: Pure deterministic CLI subcommand/flag/option parser (`--long`, `-s`, `--`, repeated flags, `--flag=value` splitting, SymSpell typo suggestions, and usage renderer).

### Capability-Safe System & Deterministic Parallelism
- `src/fs.zed` (`grants: fs`): Lexical path normalization with `#pathTraversal` rejection, segment-boundary prefix checks, `FsCap` allowlist, deterministic `VirtualFs`, and transactional `AtomicStage` with BLAKE3 digest guards.
- `src/proc.zed` (`grants: proc, env`): Hermetic `EnvFilter` (`PATH=/nonexistent`, `LC_ALL=C`, `TZ=UTC`), least-privilege `ProcCap` allowlists, `ProcSpec`, exit codes, and deterministic `MockProcRunner`.
- `src/log.zed` (`grants: stdio, clock`): Level-filtered structured `LogRecord`/`LogSink` with monotonic sequence IDs, deterministic logical clock, and plain / JSON formatters.
- `src/parallel.zed` (pure): Cost-guarded `ForkMode` admission, balanced `0..<n` chunk partitioning, explicit `WorkBudget`, amortized-`O(1)` FIFO `WorkQueue`, Kahn level-synchronized DAG waves, and canonical balanced-tree associative reductions (`1-core == N-core` bit-identical).

## Architecture & Verification

- Full 22-crate inventory and complexity contracts: `docs/bootstrap_manifest.md`
- Package manifest & capability grants: `zed.manifest`
- Verification & benchmark suites: `tests/ds_math_test.zed`, `tests/text_diag_test.zed`, `tests/io_sys_test.zed`, `tests/all_test.zed`, and `tests/bench_drivers.zed`
