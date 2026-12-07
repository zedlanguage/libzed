# `libzed` Bootstrap Standard Library Manifest (`R8-00`)

This document is the architectural inventory and module contract for the `libzed`
bootstrap standard-library core (`R8-00/libzed-audit`). It maps every reusable
data structure, graph/numerical algorithm, nominal brand facet, text/interning
engine, diagnostic renderer, binary/text codec, CLI parser, and capability-safe
system utility identified across all 22 Rust `zedc` compiler crates and the
curated external reference software list (`docs/reference_software.md`) into 14
modular, pure-Zed packages under `src/`.

---

## 1. Boundary with the Embedded Prelude (`zed/prelude/`)

`libzed` builds cleanly **atop** the embedded standard prelude (`zed/prelude/*.zed`)
and **never duplicates** symbols already provided automatically to every Zed
compilation unit:

| Prelude File | Already Provided (Never Duplicated in `libzed`) | How `libzed` Builds Atop It |
|---|---|---|
| `core.zed` | `Ordering`, `IntOption`, `BoolOption`, `StrOption`, `IntResult`, `StrResult`, `Pair`, `identity`, `always`, `bool_not`, `compare`, `is_lt`/`is_eq`/`is_gt`, `flip_ordering`, `ordering_to_int`, `swap_pair`, `is_some`/`is_none`, `unwrap_or`, `map_option`, `and_then_option`, `is_ok`/`is_err`, `result_or`, `map_result`, `err_message`, `checked_div`, `div_or`, `mod_or` | Uses `Ordering`, `IntOption`, `StrOption`, `IntResult`, `StrResult`, `Pair`, and `compare` directly in arenas, graph algorithms, sorting, codecs, and CLI parsing. |
| `math.zed` | `clamp`, `sign`, `is_even`, `is_odd`, `in_range`, `abs_diff`, `square`, `cube`, `midpoint`, `lerp`, `gcd`, `lcm`, `pow_int`, `factorial`, `sat_sub` | `src/math/num.zed` delegates scalar `gcd`/`lcm`/`clamp`/`pow_int`/`sat_sub` to prelude and adds extended GCD, modular inverse, refusal-safe CRT, exact `floor_div`/`ceil_div`, canonical rationals, interval/congruence bounds, canonical IEEE float ordering, and tensor shape/quantization descriptors. |
| `codec.zed` | `CodecOpenRule`, `BadEncoding`, `SyntaxError`, `ParseError`, `CodecError`, `InvertibilityTier`, `CodecClass`, `LossyCodec`, `Codec`, `CanonicalCodec`, `CodecLayer`, `codec_class_rank`/`meet`/`tier`, `codec_is_lossless`/`canonical`, `invertibility_rank`/`meet`, `codec_compose_offset`, `codec_then_layer`, `codec_bad_encoding`, `codec_error_pos`, `codec_rebase_bad_encoding` | `src/codec/base.zed` builds concrete byte readers/writers, varint/LEB128 encoders, framed binary envelopes, hex/base64 coders, and structured JSON/text escaping directly on top of prelude `CodecLayer` and `CodecError` atoms. |
| `codec_bin.zed` | `Endian`, `BinWidth`, `bin_is_big_endian`, `bin_length_prefix_width`, `bin_zigzag_encode`, `bin_zigzag_decode`, `bin_uleb128_size`, `bin_u8`..`bin_i64`, `bin_f32`/`bin_f64`, `bin_uleb128`/`bin_sleb128`, `bin_fixed_size`, `bin_length_prefixed`, `bin_delimited`, `bin_hex`, `bin_base64` | `src/codec/base.zed` reuses `Endian`, `BinWidth`, `bin_zigzag_encode`, `bin_zigzag_decode`, and `bin_uleb128_size` to implement full `Bytes` stream serialization and decoding. |
| `codec_text.zed` | `InvalidMode`, `NewlineMode`, `CsvQuote`, `text_newline_bytes`, `text_is_strict_invalid`, `text_escape_needed`, `text_csv_needs_quote`, `utf8Text`, `utf8TextReplace`, `utf16Text`, `utf32Text`, `utf16Units`, `lines`, `linesCrlf`, `rawLines`, `textLines`, `csv`, `textDelimited`, `escaped` | `src/text/text.zed` and `src/codec/base.zed` reuse `NewlineMode`, `CsvQuote`, `text_escape_needed`, and `text_csv_needs_quote` for UTF-8 line indices, CSV quoting, and safe diagnostic sanitization. |
| `algebras.zed` | `Complex`, `Quat`, `Oct`, `ComplexInt`, `ComplexF64`, `QuatInt`, `QuatF64`, `OctInt`, `OctF64`, `isqrt`, `iroot`, `ilog`, `ilog2`, `hypot`, `expm1`, `log1p`, `alg_*`, `cexp`/`clog`/`csqrt`/`cpow` | `src/math/num.zed` reuses `isqrt`/`iroot`/`ilog2` and focuses on arbitrary-precision/number-theory, canonical `Rat`, shape/stride arithmetic, and quantization/AD provenance contracts. |
| `linalg.zed` | `LinalgError`, `Diagonal`, `UpperTriangular`, `LowerTriangular`, `Symmetric`, `Hermitian`, `Orthogonal`, `Unitary`, `Banded`, `Spd`, `dot`, `outer`, `matmul`, `matvec`, `cross3`/`cross7`, `norm2`, `frobeniusNorm`, `transpose`, `trace`, `det`, `cholesky`, `solve`, `inv` | Tensor shape/stride/broadcasting and AD provenance descriptors in `src/math/num.zed` complement `linalg.zed` without duplicating dense matrix kernels. |

---

## 2. Exhaustive 22-Crate Layer-0..Layer-5 Inventory (`crates/*` -> `libzed` Modules)

Every Rust crate across Layers 0–5 of the host `zedc` workspace has been audited
to separate **reusable standard-library primitives** (placed in `libzed` now for
`R8-00`, or scheduled for `R9-00` post-bootstrap push-down) from
**compiler-specific logic** (retained in `zed/compiler/` during `R8-01`).

| # | Layer | Rust Crate | Reusable Primitives Identified | Target `libzed` Module(s) | Compiler-Only (Stays in `zed/compiler/` for `R8-01`) |
|---:|---:|---|---|---|---|
| 1 | L0 | `zed-span` | `FileId`, `BytePos`, `Span`, `LineCol`, `LineIndex` (`O(log L)` binary-search lookup), `SourceFile`, `SourceMap`, UTF-8 char-boundary floor/ceil, newline normalization (`CRLF` -> `LF`) | `src/text/text.zed`, `src/core/brand.zed` | None (100% general text/source infrastructure). |
| 2 | L0 | `zed-ds` | Typed `u32` `Id`/`NodeId` handles, flat `Arena`, `DenseMap`, word-packed `BitSet` (64 bits/word, deterministic ascending scan), iterative `UnionFind` (path compression + union by rank), CSR `DiGraph` + `DiGraphBuilder`, deterministic Kahn `topo_sort`, iterative Tarjan `tarjan_scc`, Bourdoncle `bourdoncle_wto`, Lengauer-Tarjan `Dominators` + dominance frontiers, stable 8-bit LSD radix sort | `src/core/ds.zed`, `src/algo/graph.zed`, `src/core/brand.zed` | None (100% general algorithms & containers). |
| 3 | L0 | `zed-num` | Exact unbounded `int` number theory (`egcd`, `mod_inv`, refusal-safe `crt`, `floor_div`, `ceil_div`, `pow_mod`), canonical exact `Rat` (`den > 0`, reduced by `gcd`), canonical total-order `f64`/`f32`/`f16`/`bf16` helpers, `Fixed(m, n)` & `Quant` metadata, radix-sort helpers | `src/math/num.zed`, `src/core/ds.zed` | Host Rust `BigInt` wrapper glue (Zed `int` is natively unbounded). |
| 4 | L0 | `zed-hash` | Typed `Domain` separation tags, length-framed BLAKE3-256 `FramedHasher`, 256-bit `Digest` with hex formatting/parsing, deterministic FNV-1a 64-bit, SplitMix64 keyed PRNG (`seeded_next`, `seeded_range`), deterministic lookup table hashing | `src/core/hash.zed`, `src/core/brand.zed` | None (100% general content addressing & deterministic hashing). |
| 5 | L0 | `zed-intern` | Contiguous arena `StringInterner` (`SymId` handles, dedup map, resolve), dense `SymMap`/`SymSet`, `O(L)` Mersenne-prime (`2^61 - 1`) rolling prefix hash, single-edit delete-neighborhood SymSpell `SpellingIndex` with deterministic rank/tie-breaking | `src/core/intern.zed`, `src/core/ds.zed`, `src/core/brand.zed` | None (100% general interning & typo suggestion). |
| 6 | L0 | `zed-diag` | Immutable `DiagDoc`, `Severity` (`Error`/`Warning`/`Note`/`Remark`), `Label`, `DiagnosticNote`, `TextEdit`, `RepairSafety`, `RepairOption`, `Repair`, `DiagnosticFixPlan`, `DiagBag`, deterministic plain/ANSI/JSON renderers, Unicode display width & control-char sanitization, rule catalog explain lookup | `src/text/diag.zed`, `src/text/text.zed`, `src/codec/base.zed` | Compiler-specific diagnostic code catalog (`E_*` messages). |
| 7 | L0 | `zed-rt` | Capability-checked `PortCaps` & `PathGrant` normalization, `MemoryPortHost` deterministic virtual filesystem/stdio/clock model, binary `ReplayLog` framing, deterministic parallel chunk/worklist reducer (`par_chunks`, `par_reduce`), `CancelGroup` cooperative cancellation, `ffi_arena` symmetric `O(N)` DAG framing, `LimitTracker` | `src/sys/fs.zed`, `src/sys/proc.zed`, `src/text/log.zed`, `src/sys/parallel.zed`, `src/codec/base.zed` | C ABI `zed_rt_*` shims, Perceus RC heap & Cranelift runtime archive (`zed/rt/libzed.zed`). |
| 8 | L1 | `zed-syntax` | Flat arena node indexing, token span helpers, ASCII/UTF-8 character class predicates, string literal escape/unescape, line/column formatting buffers; (general PEG grammar engine slated for `R9-00` push-down) | `src/text/text.zed`, `src/core/ds.zed`, `src/codec/base.zed` | Zed concrete lexer, surface PEG parser, AST schema, canonical formatter (`zed/compiler/syntax.zed`). |
| 9 | L1 | `zed-kernel` | Fuel-bounded step counters, deterministic reduction tree plans, canonical keypath segments, pure port-trace record schemas | `src/core/ds.zed`, `src/sys/parallel.zed`, `src/codec/base.zed` | 7-generator kernel semantics & reference evaluator (`zed/compiler/kernel.zed`). |
| 10 | L1 | `zed-domains` | `Bound` (`NegInf`/`Finite`/`PosInf`), exact `IntInterval`, `Congruence` (`a mod m`), `FiniteSet`, tensor `Shape`/`Stride`/broadcasting/view descriptors, Bourdoncle WTO fixpoint loop driver; (`DiffGraph`/`UTVPI`/`AcyclicLinearSolver` slated for `R9-00` push-down) | `src/math/num.zed`, `src/algo/graph.zed` | Refinement type preimage narrowing & unit affine polynomial solver (`zed/compiler/domains.zed`). |
| 11 | L1 | `zed-zir` | Flat RVSDG arena patterns, alpha-invariant Merkle/BLAKE3 framing, binary/text IR codec primitives, AD tangent/cotangent & Revolve binomial checkpoint schedule descriptors (`revolve_max_steps`), layout stride/swizzle descriptors, DDG topological rank | `src/core/hash.zed`, `src/codec/base.zed`, `src/math/num.zed`, `src/algo/graph.zed` | RVSDG node/region IR, Perceus RC planner, ZIR validator (`zed/compiler/zir.zed`). |
| 12 | L2 | `zed-types` | Zero-byte `#semantic brand(#tag)` nominal facet module, hash-consing table patterns over flat arenas, bitmask carrier sets, deterministic structural key ordering | `src/core/brand.zed`, `src/core/ds.zed`, `src/core/hash.zed` | Set-theoretic DNF/emptiness/subtyping solver (`zed/compiler/types.zed`). |
| 13 | L2 | `zed-resolve` | Undo-trail lexical scope stack (`ScopeStack`), dotted path parser & validator, Tarjan SCC shortest-cycle reporter, manifest key-value parser, BLAKE3 pin lockfile codec, capability grant lattice (`Capability`, `GrantSet`) | `src/core/ds.zed`, `src/algo/graph.zed`, `src/text/text.zed`, `src/codec/base.zed`, `src/sys/fs.zed` | Multi-unit name/overload/UFCS resolver & export hash (`zed/compiler/resolve.zed`). |
| 14 | L2 | `zed-verify` | Sealed certificate envelope framing (magic/version/digest), independent linear/rational arithmetic checks, topological acyclicity verifier | `src/codec/base.zed`, `src/core/hash.zed`, `src/math/num.zed`, `src/algo/graph.zed` | Independent proof/rewrite/Farkas/FPTaylor/TraceOrderCert replay checker (`zed/compiler/verify.zed`). |
| 15 | L2 | `zed-check` | `O(edits)` transactional undo-log (`UndoLog` / `TxMark`), uniform 4-form block classification helpers, worklist traversal scaffolding, structured diagnostic emission | `src/core/ds.zed`, `src/text/diag.zed` | Bidirectional type inference, narrowing, effect/descent/cost/AD/FFI checking (`zed/compiler/check.zed`). |
| 16 | L3 | `zed-stage` | Explicit resource budget tracker (`WorkBudget`: `W` work units & `M` memory bytes), memoization key/table framing, topological dependency barrier scheduler, specialization dedup keys | `src/sys/parallel.zed`, `src/core/hash.zed`, `src/core/ds.zed` | Interleaved `CompileDag`, BTA, `mix` / Futamura partial evaluator (`zed/compiler/stage.zed`). |
| 17 | L3 | `zed-opt` | Disjoint-set e-class merging (`UnionFind`), canonical reduction tree combiner plans, cost-guarded chunk split heuristics (`WorkQuantum`, `ForkMode`) | `src/core/ds.zed`, `src/sys/parallel.zed` | Congruence-closure e-graph rewrite engine, fusion, SIMD/placement passes (`zed/compiler/opt.zed`). |
| 18 | L3 | `zed-codegen` | Little/big-endian binary writers, LEB128/ULEB128/SLEB128 encoders, alignment & section-offset calculators, C11 ABI framing / native-bundle pin verification, target triple descriptors | `src/codec/base.zed`, `src/math/num.zed`, `src/sys/proc.zed` | Cranelift SSA lowering, DWARF5 emission, C ABI export/call shims, LLD linking (`zed/compiler/clif_shim.zed`). |
| 19 | L4 | `zed-driver` | Streaming `JsonWriter` (escaped strings, arrays, objects), atomic workspace staging transactions (`AtomicStage`, temp-write + rename + rollback plan), deterministic file discovery & path normalization, structured event logging, level-synchronized DAG wave scheduling (`DirtyConeEngine` slated for `R9-00` push-down) | `src/codec/base.zed`, `src/sys/fs.zed`, `src/text/log.zed`, `src/sys/parallel.zed` | Compiler pipeline orchestration, `rt_compile_jit`, agent commands, differential oracle (`zed/compiler/driver.zed`). |
| 20 | L4 | `zedc` | Pure deterministic CLI flag/option/subcommand parser (`CliSpec`, `FlagDef`, `ParsedCli`, unknown-flag typo hints via `src/core/intern.zed`, structured error rendering via `src/text/diag.zed`), process exit-code conventions | `src/sys/cli.zed`, `src/sys/proc.zed`, `src/text/diag.zed` | `zedc` subcommand definitions & command dispatch (`zed/compiler/zedc.zed`). |
| 21 | L5 | `zed-benchkit` | Scaling ratio verification (`ratio_le`, `1x -> 8x` threshold predicates: `<= 9.0x` preferred, `< 10.5x` hard cap, `<= 1.5x` `O(1)`, `<= 2.0x` `O(log n)`), deterministic sample statistics | `src/math/num.zed`, `src/text/log.zed` | Linux `perf_event_open` PMU harness & Rust Cargo test runner. |
| 22 | L5 | `xtask` | Acyclic DAG validator, transitive-reduction checker (built on `src/algo/graph.zed`), source/prose hygiene lexical scanner, structured report aggregation | `src/algo/graph.zed`, `src/text/text.zed`, `src/sys/cli.zed` | Workspace Cargo metadata & `llvm-cov` CLI driver. |

---

## 3. External Reference Software Integration (`docs/reference_software.md`)

Consulting **FrankenTorch** informs the API ergonomics and abstractions included
in the `libzed` bootstrap core so ecosystem numerical/ML libraries layer cleanly
without reinventing foundational contracts:

1. **Tensor Shape, Stride, View & Broadcasting Descriptors (`src/math/num.zed`):**
   - `TensorShape`, row-major contiguous stride computation (`contiguous_strides`),
     `numel`, zero-copy `slice_offset` / `transpose_strides`, and NumPy/PyTorch-class
     right-aligned broadcasting (`broadcast_shapes`) with explicit `#shapeMismatch`
     error atoms.
   - Complements Zed's dependent shapes (`[T; d1, ..., dk]`) and `ZirLayout`.
2. **Deterministic Autograd Contract (DAC) & Checkpointing Ergonomics (`src/math/num.zed`, `src/core/hash.zed`, `src/sys/parallel.zed`):**
   - `AdMode` (`#jvp` forward-mode, `#vjp` reverse-mode, `#hvp` forward-over-reverse
     Hessian-vector product), `GradProvenance` (BLAKE3 graph digest + seeded PRNG
     key + kink flag `#notDifferentiable`), and Griewank-Walther binomial Revolve
     checkpointing budget helpers (`revolve_max_steps(snaps, reps)`).
   - Reproducible keyed PRNG (`SplitMix64` in `src/core/hash.zed`) with domain-separated
     stream splitting (`split_seed`) so 1-core and N-core evaluations produce
     bit-identical random streams and gradients.
3. **Numerical Precision & Quantization Descriptors (`src/math/num.zed`):**
   - Explicit `QuantFormat` (`#i1`, `#t1_58`, `#i2`, `#i4`, `#i8`, `#fp4`, `#fp6`,
     `#fp8`, `#mxfp`, `#nvfp4`, `#fixed(m, n)`), bit-width/packing stride helpers
     (`quant_bits`, `quant_packed_bytes`), and affine dequantization helpers
     (`dequant_affine`).
4. **Lossless Framed Binary Codecs (`src/codec/base.zed`):**
   - Length-prefixed and magic/version-tagged binary framing (`BinWriter` / `BinReader`)
     designed to carry both compiler IR/replay logs and tensor/checkpoint blobs
     losslessly with exact byte-offset error reporting.

---

## 4. `libzed` Module Catalog & Complexity/Memory Contracts

Every module in `libzed` obeys Zed's strict determinism and scaling discipline:
zero ambient global state, iterative/bounded algorithms (no unbounded recursion
blowup on deep inputs), deterministic ordering across all collections, zero
leaked heap objects (`live_objects() == 0`), and verified asymptotic scaling
(`<= 9.0x` preferred, `< 10.5x` hard cap at `8x` input scale).

### Phase 1: `R8-00/libzed-ds-math` (Pure, Zero Capabilities)

| Module | File | Core Exports | Time Complexity | Memory / Heap Contract |
|---|---|---|---|---|
| **Brand** | `src/core/brand.zed` | Zero-byte `#semantic brand(#tag)` nominal type aliases (`ArenaIdx`, `NodeIdx`, `SymIdx`, `FileIdx`, `ByteOff`, `DiagIdx`, `WorkId`, `TxMark`, `SeedKey`, `FrameTag`), `BrandTag` descriptor, checked nominal wrap/unwrap/compare/offset helpers | `O(1)` per op; `0` runtime wrapper bytes (`with brand(#tag)` erased before codegen) | `0` extra heap allocation; purely unboxed scalar carriers. |
| **Data Structures** | `src/core/ds.zed` | `IntArena` (flat owning arena with typed `ArenaIdx`), `DenseIntMap` (direct-indexed `O(1)` side table), `BitSet` (60-bit unboxed word-packed dense set with `set`/`clear`/`test`/`union`/`inter`/`diff`/`popcount`/`ones`), `UnionFind` (path compression + union by rank), `UndoLog` (`TxMark` checkpoint & `O(edits)` rollback), `radix_sort_nonneg` (stable 8-bit LSD radix sort) | Arena push/get `O(1)`; DenseMap get/set `O(1)`; BitSet point `O(1)`, set ops `O(W)` (`W = ceil(N/60)`); UnionFind `O(alpha(N))` amortized; UndoLog rollback `O(edits)`; Radix sort `O(N * passes)` | Flat contiguous arrays; zero node-pointer chasing; deterministic ascending iteration. |
| **Graphs** | `src/algo/graph.zed` | `DiGraph` (flat Compressed Sparse Row: `offsets`, `targets`, `node_count`), `GraphBuilder`, `topo_sort` (deterministic Kahn min-order sort + cycle detection), `tarjan_scc` (iterative `O(V + E)` SCC in reverse topological order), `bourdoncle_wto` (Weak Topological Ordering component/head hierarchy), `compute_dominators` (iterative Cooper-Harvey-Kennedy / Lengauer-Tarjan immediate dominators `idom` + dominance frontiers), `shortest_cycle` (canonical cycle extraction for diagnostics) | CSR build `O(V + E)`; `topo_sort` `O((V + E) log V)` or `O(V + E)` dense; `tarjan_scc` `O(V + E)`; `bourdoncle_wto` `O((V + E) * d)`; `compute_dominators` `O(V + E)` per pass (strictly iterative, zero native recursion) | Flat integer arrays sized `O(V + E)`; zero recursive stack growth. |
| **Exact Math & Tensors** | `src/math/num.zed` | `EgcdResult` (`egcd`, `mod_inv`), `CrtResult` (refusal-safe `crt`), `floor_div`, `ceil_div`, `pow_mod`, canonical `Rat` (`rat_new`, `rat_add`, `rat_sub`, `rat_mul`, `rat_div`, `rat_cmp`), `IntInterval` (`iv_join`, `iv_meet`, `iv_add`, `iv_sub`, `iv_contains`), `Congruence` (`cong_meet`), IEEE canonical total-order `f64_total_cmp`, `TensorShape` (`contiguous_strides`, `broadcast_shapes`, `numel`, `flat_index`), `QuantFormat` (`quant_bits`, `quant_packed_bytes`, `dequant_affine`), `AdMode` / `revolve_max_steps`, scaling-ratio predicates (`scaling_within_preferred`, `scaling_within_hard_cap`) | `egcd`/`mod_inv`/`crt` `O(log min(a, b))`; `pow_mod` `O(log e)`; `Rat`/`IntInterval`/`Congruence` `O(1)` (plus `gcd`); `broadcast_shapes` `O(rank)`; `revolve_max_steps` `O(snaps * reps)` | Pure immutable value structs; exact unbounded `int` numerators/denominators without overflow. |
| **Hashing & PRNG** | `src/core/hash.zed` | `HashDomain` (`#source`, `#ast`, `#type`, `#value`, `#kernelTerm`, `#zir`, `#module`, `#cert`, `#tensor`), `Digest256` (8 x 32-bit words + canonical lowercase hex formatting), `FramedHasher` (domain-separated length-framed BLAKE3-style compression + streaming `write_int`/`write_bytes`/`write_str`/`write_list_len`/`finalize`), `fnv1a_64` (exact 64-bit FNV-1a), `SplitMix64` (`prng_new`, `prng_next`, `prng_range`, `prng_split`) | Compression `O(bytes / 64)` linear in input; `fnv1a_64` `O(N)`; `SplitMix64` `O(1)` per word; hex format `O(1)` (64 chars) | Fixed 8-word chaining state + bounded 64-byte block buffer; zero global state. |

### Phase 2: `R8-00/libzed-text-diag` (Pure, Zero Capabilities)

| Module | File | Core Exports | Time Complexity | Memory / Heap Contract |
|---|---|---|---|---|
| **Text & Spans** | `src/text/text.zed` | `Span`, `LineCol`, `LineIndex` (`line_index_build`, `line_col_at` via binary search), `SourceFile`, `SourceMap`, UTF-8 validation & codepoint helpers (`utf8_is_cont`, `utf8_seq_len`, `utf8_floor_boundary`, `utf8_ceil_boundary`), ASCII predicates (`is_ascii_digit`, `is_ascii_alpha`, `is_ascii_ident`), `normalize_newlines`, pure integer/hex formatting (`int_to_dec`, `int_to_hex`), `split_byte`, `join_str`, `starts_with_bytes`, `trim_ascii_bytes` | `line_index_build` `O(N)`; `line_col_at` `O(log L)`; UTF-8 boundary scan `O(1)` (`<= 4` bytes); `int_to_dec`/`hex` `O(log N)` | Flat line-start offset array `O(L)`; pure slice/byte views without mutation. |
| **Interner & SymSpell** | `src/core/intern.zed` | `StringInterner` (contiguous string table + lookup map returning branded `SymIdx`), `SymMap`, `SymSet` (backed by `BitSet`), Mersenne-prime `2^61 - 1` rolling prefix hash (`rolling_hash_bytes`, `rolling_prefix_table`, `rolling_slice_hash`), `SpellingIndex` (SymSpell 1-delete dictionary + bounded Damerau-Levenshtein verification + deterministic lexical tie-breaking `suggest_typos`) | `intern` `O(L)` amortized; `resolve` `O(1)`; `SymMap`/`SymSet` `O(1)`; rolling hash build `O(L)`, slice query `O(1)`; `suggest_typos` `O(L + candidates)` | Single deduplicated string array + flat delete-bucket map; deterministic `SymIdx` order. |
| **Diagnostics & Repairs** | `src/text/diag.zed` | `Severity` (`#error`, `#warning`, `#note`, `#remark`), `RepairSafety` (`#machineSafe`, `#behaviorChanging`, `#apiChanging`), `TextEdit`, `RepairOption`, `DiagLabel`, `DiagDoc`, `DiagBag` (`diag_push`, `diag_error_count`, `diag_has_errors`, `diag_sort_deterministic`), `FixPlan` (`build_fix_plan` with per-file radix-sorted overlap filtering & safety cap), control-char sanitizer (`sanitize_diag_text`), deterministic `render_diag_plain`, `render_diag_ansi`, `render_diag_json` | `diag_push` `O(1)`; `build_fix_plan` `O(K + E)`; rendering `O(len(msg) + labels + repairs)` | Immutable value records; zero Unicode sentinel protocols. |
| **Codecs** | `src/codec/base.zed` | `BinWriter` / `BinReader` (u8, u16/u32/u64 big & little endian, ULEB128, SLEB128 via prelude zigzag, length-prefixed `Bytes`/`Utf8String`, magic+version framed envelopes), `hex_encode`/`hex_decode`, `base64_encode`/`base64_decode`, `JsonWriter` (objects, arrays, escaped strings, ints, bools, null), `csv_quote_field` (built atop prelude `CodecLayer`, `Endian`, `BadEncoding`, `text_escape_needed`, `text_csv_needs_quote`) | All encoders/decoders strictly `O(N)` single-pass with exact base-byte `BadEncoding(at, layer, why)` positions | Linear output byte/string buffers; zero quadratic string-concat loops in binary framing. |
| **CLI Parser** | `src/sys/cli.zed` | `FlagKind` (`#boolFlag`, `#valueFlag`, `#multiFlag`), `FlagSpec`, `CommandSpec`, `ParsedCli`, `CliError` (`#unknownFlag`, `#missingValue`, `#unexpectedArg`, `#unknownCommand`), deterministic `parse_cli(spec, argv)` with `--`, `--flag=val`, `-f val`, subcommand dispatch, `suggest_flag` typo hints, and formatted usage help renderer | `O(len(argv) + len(specs))` linear scan with `O(1)` map lookup per flag | Pure argv array in -> immutable `ParsedCli` record out; zero ambient `env::args` reads. |

### Phase 3: `R8-00/libzed-io-sys` (Explicit Least-Privilege Capabilities)

| Module | File | Capability Grant (`zed.manifest`) | Core Exports | Time & Memory Contract |
|---|---|---|---|---|
| **Filesystem & Atomic Staging** | `src/sys/fs.zed` | `src.sys.fs: fs` | `PathBuf` / `normalize_path` (lexical `.` / `..` collapse, traversal guard `#pathTraversal`), `path_join`, `path_parent`, `path_extension`, `FsCap` (explicit path-prefix grant allowlist), `VirtualFs` (100% deterministic in-memory filesystem mirroring `MemoryPortHost` for pure tests and staging), `StageOp` / `AtomicStage` (transactional multi-file write/delete plan with content-digest verification, atomic commit, and rollback on failure) | Path ops `O(len(path))`; capability check `O(grants)`; atomic stage commit `O(files + total_bytes)` with zero partial-write states on rollback. |
| **Process & Environment** | `src/sys/proc.zed` | `src.sys.proc: proc, env` | `ExitCode` (`EXIT_OK`, `EXIT_ERR`, `EXIT_USAGE`), `EnvFilter` (explicit allowlist for hermetic builds such as `PATH=/nonexistent` invariance), `ProcSpec` (`program`, `args`, `cwd`, `env`, `timeout_ms`, `allow_network: false`), `ProcOutput`, `ProcCap` (capability allowlist of permitted executables), `ProcPlan` / deterministic `MockProcRunner` for hermetic testing | `O(args + env)` construction and allowlist validation; zero ambient `PATH` or environment leakage. |
| **Structured Logging** | `src/text/log.zed` | `src.text.log: stdio, clock` | `LogLevel` (`#trace`, `#debug`, `#info`, `#warn`, `#error`, `#off`), `LogField`, `LogRecord` (timestamp ns, monotonic seq, level, target, message, sorted key-value fields), `LogSink` (level-filtered deterministic ring/buffer sink), `format_log_plain`, `format_log_json` (delegating JSON escaping to `src/codec/base.zed`), deterministic clock-stepped `LogContext` | `O(fields)` per emitted record; `O(1)` fast-path reject when `level < min_level`; zero hidden global logger singleton. |
| **Deterministic Parallel Worklists** | `src/sys/parallel.zed` | Pure (zero capabilities) | `WorkQuantum` / `ForkMode` (`#inline`, `#guarded`, `#always`), `ChunkSpan`, `partition_chunks` (balanced deterministic `0..<n` chunking for `W` workers), `Worklist` (FIFO/priority deterministic work queue), `DagTask` / `schedule_dag_waves` (Kahn level-synchronized deterministic parallel waves built on `src/algo/graph.zed`), `reduce_tree_int` (canonical balanced-tree associative reduction guaranteeing 1-core == N-core bit-identical outputs), `WorkBudget` (`W` work / `M` memory accounting) | Chunk partitioning `O(W)`; wave scheduling `O(V + E)`; tree reduction `O(N)` work / `O(log N)` span; strictly deterministic independent of thread count. |

---

## 5. Verification & Push-Down Roadmap

1. **`R8-00` Verification (this milestone):**
   - Every module in `src/**/*.zed` and suite in `tests/*.zed` parses and checks cleanly under `zedc check --deny-warnings` (0 errors, 0 warnings) against `zed.manifest`.
   - Every module carries inline `test { ... }` tables and/or dedicated `tests/*_test.zed` suites executed natively through `zedc test` (Cranelift JIT) with verified `live_objects() == 0`.
2. **`R8-01` Compiler Self-Hosting Consumption:**
   - `zed/compiler/` imports `libzed` bootstrap modules directly for arenas, graphs, exact math, framed BLAKE3 hashing, spans, interning, diagnostics, codecs, CLI parsing, atomic filesystem staging, process specs, logging, and deterministic parallel waves.
3. **`R9-00` Post-Bootstrap Push-Down:**
   - After hermetic `stage2 == stage3` bootstrap convergence (`R8-02`), higher-level reusable compiler subsystems (`CompileDag` dirty-cone incremental engine, PEG grammar runtime, `DiffGraph`/UTVPI relational solvers, congruence-closure e-graph library, content-addressed cache, and diff/patch engines) are extracted cleanly down into `libzed` atop this `R8-00` bootstrap core.
