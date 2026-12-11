# `libzed` — The Standard Library of the Zed Programming Language

`libzed` is the pure-Zed standard library layered cleanly atop the embedded Zed
prelude (`core`, `math`, `text`, `interval_set`, `algebras`, `linalg`, `codec`,
`codec_text`, `codec_bin`).

## Domain Directory Layout (`src/`)

All `48` top-level standard-library modules (`118` total `.zed` files under
`src/`, including internal submodules) are organized under 8 domain directories
(zero flat `src/*.zed` files). Every pure module carries zero ambient
capabilities; only capability-safe I/O modules receive explicit least-privilege
grants in [`zed.manifest`](zed.manifest).

### `src/core/` — Nominal Brands, Data Structures, Hashing & Interning
- `src/core/brand.zed`: Zero-byte `#semantic brand(#tag)` nominal handle facets (`ArenaIdx`, `NodeIdx`, `EdgeIdx`, `SymIdx`, `FileIdx`, `ByteOff`, `LineIdx`, `DiagIdx`, `WorkId`, `TxMark`, `SeedKey`, `FrameTag`).
- `src/core/ds.zed`: Flat `IntArena`/`StrArena`, direct-indexed `DenseIntMap`, 60-bit unboxed word-packed `BitSet`, iterative path-compressing `UnionFind`, `O(edits)` transactional `UndoLog`, and stable 8-bit LSD radix sort.
- `src/core/hash.zed`: Domain-separated length-framed BLAKE3-256 (`FramedHasher`, `Digest256`, full multi-block/multi-chunk Merkle tree), exact 64-bit FNV-1a, and reproducible keyed `SplitMix64` PRNG.
- `src/core/intern.zed`: Arena `StringInterner`, dense `SymMap`/`SymSet`, `O(L)` Mersenne-prime (`2^61 - 1`) rolling prefix hashes, bounded Damerau-Levenshtein distance, and SymSpell single-edit `SpellingIndex`.

### `src/math/` — Exact Number Theory, Tensors & Autograd
- `src/math/num.zed`: Exact unbounded number theory (`floor_div`, `ceil_div`, `egcd`, `mod_inv`, refusal-safe `crt`, `pow_mod`), canonical exact `Rat`, unbounded `IntInterval` & `Congruence` domains, canonical IEEE `f64` total ordering, tensor shape/stride/broadcasting & quantization/AD Revolve descriptors, and scaling-ratio predicates.
- `src/math/tensor_ad.zed`: Hierarchical `(Shape, Stride)` layout combinators, GF(2) bank-conflict-free XOR swizzle algebra, Deterministic Autograd Contract (`jvp`/`vjp`/`hvp`), and Griewank-Walther Revolve checkpoint scheduler.

### `src/algo/` — Graphs, Fixpoints, E-Graphs, PEG, Incremental DAGs & Semantic Diff
- `src/algo/graph.zed`: Flat CSR `DiGraph`, deterministic Kahn `topo_sort`, strictly iterative `O(V + E)` Tarjan SCC, iterative Bourdoncle Weak Topological Ordering (`bourdoncle_wto`), iterative immediate dominators & dominance frontiers, and canonical `O(V + E)` shortest cycle extraction.
- `src/algo/fixpoint.zed`: Iterative Bourdoncle WTO chaotic fixpoint solver over exact `Interval`, `Congruence`, Granger reduced product, and UTVPI relational domains.
- `src/algo/egraph.zed`: Flat-arena congruence-closure equality-saturation e-graph, Knuth-Dijkstra acyclic extractor, and independent proof-forest congruence verifier.
- `src/algo/incremental.zed`: Incremental dependency DAG, dirty-cone invalidation, Adapton early-cutoff memoization, and 5-tier `ChangeStratum` budget planner.
- `src/algo/peg.zed`: Packrat / left-recursive PEG grammar compiler & runtime plus bijective pretty-printer combinators.
- `src/algo/diff_patch.zed`: Alpha-invariant structural DAG diffing, CSR impact cones, and atomic hash-checked multi-edit patch application.

### `src/text/` — Text, Spans, Diagnostics & Structured Logging
- `src/text/text.zed`: Strict RFC 3629 UTF-8 byte validation & scalar boundary clamping, ASCII predicates, newline normalization, `Span`, `O(log L)` `LineIndex`, `SourceMap`, and exact decimal/hex formatting & parsing.
- `src/text/diag.zed`: Immutable `DiagDoc`/`DiagBag`, verified closed repair menus, non-overlapping `FixPlan` builder, control-character sanitizer, and deterministic plain / ANSI / JSON renderers.
- `src/text/log.zed` (`grants: stdio, clock, log`): Level-filtered structured `LogRecord`/`LogSink` with monotonic sequence IDs, deterministic logical clock, plain / JSON formatters, and capability-checked OS clock (`clockNow`/`now`/`wallTime`), log (`logWrite`), and explicit `MainArgs` stdio entrypoints.

### `src/sys/` — Caches, CLI, Effect-Oriented Workflows, Capability-Safe I/O, Hardware PMU & Deterministic Parallelism
- `src/sys/cache.zed`: Content-addressed open-addressed flat cache, bounded LRU cache, and refcount-GC eviction cache.
- `src/sys/cli.zed`: Pure deterministic CLI subcommand/flag/option parser (`--long`, `-s`, `--`, repeated flags, `--flag=value` splitting, SymSpell typo suggestions, and usage renderer).
- `src/sys/eop.zed` (pure; submodules `src/sys/eop/{schedule,workflow,resilience,cache,wire,test_clock}.zed`): Effect-Oriented Programming (EOP) workflow and resilience SDK — composable flat-arena `Schedule` algebra, deferred workflow combinators (`retry_with`, `repeat_with`, `timeout_check`, `timed`, `or_else`, `or_else_fail`, `tap_error`, `collect_all_successes`), shareable `RateLimiter`, `Bulkhead`, and `CircuitBreaker` state machines, singleflight bounded-LRU TTL `SingleflightCache`, acyclic `WireGraph` dependency assembler, and deterministic `TestClock`/`TestRandom`/`TestAspect` testing primitives.
- `src/sys/fs.zed` (`grants: fs`): Lexical path normalization with `#pathTraversal` rejection, segment-boundary prefix checks, `FsCap` allowlist, deterministic `VirtualFs`, transactional `AtomicStage` with BLAKE3 digest guards, and capability-checked OS filesystem port entrypoints (`readFile`, `writeFile`, `fileExists`, `readDir`, `os_fs_stage_write_verify`).
- `src/sys/parallel.zed` (pure): Cost-guarded `ForkMode` admission, balanced `0..<n` chunk partitioning, explicit `WorkBudget`, amortized-`O(1)` FIFO `WorkQueue`, Kahn level-synchronized DAG waves, canonical balanced-tree associative reductions, and multicore parallel `&&&`/`|||` cost-guarded combinators (`par_and`, `par_or`, `par_all_guarded`, `par_any_guarded`, `par_all_slice`, `par_any_slice`, `par_chunk_reduce_add`).
- `src/sys/pmu.zed` (`grants: pmu`): Capability-checked hardware PMU counter handle registry (`MAX_OPEN_PMU_HANDLES = 64`, ABA-safe generational slots, idempotent double-close, strict `@pure`/`@cryptosafe` exclusion, `#pmuUnavailable`/`#pmuMultiplexed` fail-closed validation), heap-allocation telemetry helpers, exact integer-ratio `1x -> 8x` scaling verdict evaluator (`<= 9.0x` preferred, `< 10.5x` hard cap, `<= 1.5x` `O(1)` `#expectZero`, `<= 2.0x` `O(log n)`), benchmark name classification, and `zedc.bench.v1` JSON formatter.
- `src/sys/proc.zed` (`grants: proc, env`): Hermetic `EnvFilter` (`PATH=/nonexistent`, `LC_ALL=C`, `TZ=UTC`), least-privilege `ProcCap` allowlists, `ProcSpec`, exit codes, deterministic `MockProcRunner`, and capability-checked OS process execution (`runProc`, `os_proc_run`, `os_proc_run_hermetic`, `os_proc_audit_allowlist`).

### `src/proto/` — Protocols & RPC Framing
- `src/proto/json_rpc.zed`: Strict RFC 8259 iterative JSON lexer/parser/serializer plus `Content-Length` (LSP) and NDJSON (MCP stdio) JSON-RPC 2.0 frame codecs.

### `src/codec/` — Binary, Text, Compression & Archive Codecs
- `src/codec/base.zed`: Lossless binary stream `BinWriter`/`BinReader` (fixed-width endian ints, ULEB128/SLEB128, magic+version frames with base-byte `BadEncoding` offsets), strict Hex & Base64 codecs, streaming `JsonWriter`, and RFC 4180 CSV encoder.
- `src/codec/{crc,deflate_huff,deflate,gzip,bzip2_dec,bzip2,lzma2,xz,compress}.zed`: Pure-Zed CRC-32, DEFLATE/GZIP, BZIP2, and XZ/LZMA2 compression codecs with bounded inflation guards.
- `src/codec/{archive_base,tar,zip,rar_lzss,rar,archive}.zed`: Pure-Zed TAR, ZIP, RAR4/RAR5, and unified container archive codecs.

### `src/vfs/` — Container-Agnostic Virtual Filesystem & Perceus Resources
- `src/vfs/core.zed`: Unified VFS facade, recursive directory walk, nested archive resolution, and teardown context.
- `src/vfs/{slice,policy,cache,zip_view,tar_view,rar_view,container,resource}.zed`: Zero-copy slices, materialization & retry/hedge policies, tiered LRU cache, container views, and universal `PerceusResource` lifecycle accounting.

## Architecture & Verification

- Full 22-crate inventory and complexity contracts: [`docs/bootstrap_manifest.md`](docs/bootstrap_manifest.md)
- Post-bootstrap push-down extraction plan: [`docs/extract_plan.md`](docs/extract_plan.md)
- Package manifest & capability grants: [`zed.manifest`](zed.manifest)
- License: [`LICENSE`](LICENSE)
- Verification & benchmark suites (`17` entrypoints, `21` total `.zed` files under `tests/` including `*/cases.zed` submodules):
  - Core, math, text & diagnostics: `tests/ds_math_test.zed`, `tests/text_diag_test.zed`, `tests/all_test.zed`, `tests/bench_drivers.zed`
  - Capability-safe I/O, PMU & EOP workflows: `tests/io_sys_test.zed`, `tests/io_sys_live.zed`, `tests/pmu_test.zed`, `tests/eop_test.zed`, `tests/eop_bench.zed`
  - Push-down algorithms & hardening: `tests/pushdown_test.zed`, `tests/pushdown_bench.zed`, `tests/hardening_test.zed`, `tests/hardening_bench.zed`
  - Compression, archives & VFS: `tests/codec_archive_test.zed`, `tests/codec_archive_bench.zed`, `tests/vfs_test.zed`, `tests/vfs_bench.zed`
