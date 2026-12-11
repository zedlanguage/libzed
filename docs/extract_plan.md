# `libzed` Post-Bootstrap Push-Down Extraction Plan (`R9-00`)

This document is the authoritative post-bootstrap audit and extraction architecture
plan for **`R9-00/stdlib-extract-audit`**. It audits every self-hosted compiler
module in `zed/compiler/` (17 modules, `10,301` LOC), the runtime layout module
`zed/rt/libzed.zed` (`495` LOC), active `zed/tooling/` and `zed/backend/`
modules (`36` modules, `11,516` LOC), the external reference software list
(`docs/reference_software.md`), and the 14 existing `R8-00` bootstrap standard
library modules (`libzed/docs/bootstrap_manifest.md`, tag `bootstrap-core-v0.1`,
`6,101` LOC).

Its goal is twofold:
1. **Enrich `libzed`** with 8 cohesive, zero-compiler-dependency, pure (`PortCaps = []`)
   standard-library packages extracted atop the 14 `R8-00` bootstrap core modules
   (zero overlap with existing `libzed/src/**/*.zed` files or `zed/prelude/*.zed`).
2. **Shrink self-hosted `zedc`** during `R9-00/zedc-rebind` by deleting duplicated
   compiler-internal data structures, solvers, caches, and protocol framers —
   preserving hermetic `stage2 == stage3` equivalence and 1-to-16 core compilation
   scaling in `R9-00/post-extract-reverify`.

---

## 1. Non-Overlap Boundary with `R8-00` (`bootstrap-core-v0.1`) & `zed/prelude/`

Every proposed `R9-00` push-down package builds strictly **atop** `zed/prelude/`
and the 14 existing `R8-00` modules in `libzed/src/` with zero duplicate symbol
ownership:

| Layer | Existing Modules (Never Duplicated by `R9-00`) | How `R9-00` Push-Down Packages Layer Atop Them |
|---|---|---|
| `zed/prelude/` | `core.zed`, `math.zed`, `codec.zed`, `codec_bin.zed`, `codec_text.zed`, `algebras.zed`, `linalg.zed` | Reuses `Ordering`, `Pair`, `CodecLayer`, `BadEncoding`, `Endian`, `LinalgError`, and matrix/algebra primitives directly. |
| `R8-00` Pure Core (`11` modules) | `src/core/brand.zed`, `src/core/ds.zed`, `src/algo/graph.zed`, `src/math/num.zed`, `src/core/hash.zed`, `src/text/text.zed`, `src/core/intern.zed`, `src/text/diag.zed`, `src/codec/base.zed`, `src/sys/cli.zed`, `src/sys/parallel.zed` | Reuses branded IDs, `IntArena`, `BitSet`, `UnionFind`, `UndoLog`, CSR `DiGraph`, `tarjan_scc`, `bourdoncle_wto`, `IntInterval`, `Congruence`, `TensorShape`, `FramedHasher`/`Digest256`, `SplitMix64`, `LineIndex`, `DiagBag`/`FixPlan`, `BinWriter`/`JsonWriter`, and `WorkBudget`. |
| `R8-00` Capability I/O (`4` modules) | `src/sys/fs.zed` (`fs`), `src/sys/proc.zed` (`proc, env`), `src/text/log.zed` (`stdio, clock, log`), `src/sys/pmu.zed` (`pmu`) | Remains isolated to explicit least-privilege `zed.manifest` grants; all 8 `R9-00` push-down packages are 100% pure (`PortCaps = []`) and require zero new capability grants. |

---

## 2. Exhaustive Audit of All 17 `zed/compiler/*.zed` Modules & `zed/rt/libzed.zed`

Every self-hosted compiler and runtime file (`10,796` LOC total) is classified
into: (a) already covered by `R8-00` `bootstrap-core-v0.1` (ready for direct
import & deletion in `zedc-rebind`), (b) extractable into one of the 8 new
`R9-00` push-down packages, and (c) compiler-only semantics retained in
`zed/compiler/` or `zed/rt/`.

| # | Source Module | Current LOC | Reusable Subsystems Identified | Target `libzed` Destination | Compiler-Only Core Retained | Est. Rebind LOC Saved |
|---:|---|---:|---|---|---|---:|
| 1 | `zed/compiler/span.zed` | 302 | `FileId`, `BytePos`, `LineNo`, `Span`, `LineIndex`, `SourceMap` | `R8-00`: `src/text/text.zed`, `src/core/brand.zed` | Thin compiler `FileId` alias wrapper (~30 LOC) | 272 |
| 2 | `zed/compiler/ds.zed` | 1,056 | `IntArena`, `StrArena`, `BitSet`, `UnionFind`, CSR `DiGraph`, Kahn `topoSort`, Tarjan SCC, Bourdoncle WTO, dominators | `R8-00`: `src/core/ds.zed`, `src/algo/graph.zed`, `src/core/brand.zed` | Compiler-specific index aliases (~45 LOC) | 1,011 |
| 3 | `zed/compiler/num.zed` | 315 | `floor_div`, `ceil_div`, `egcd`, `mod_inv`, refusal-safe `crt`, `pow_mod`, canonical `Rat` | `R8-00`: `src/math/num.zed` | Compiler numeric constant folds (~25 LOC) | 290 |
| 4 | `zed/compiler/diag.zed` | 691 | `DiagSpan`, `Severity`, `RepairSafety`, `TextEdit`, `Repair`, `DiagDoc`, `DiagBag`, plain/ANSI/JSON renderers, `sanitize_diag_u8`, `json_escape_u8` | `R8-00`: `src/text/diag.zed`, `src/codec/base.zed`; `R9-00`: `src/proto/json_rpc.zed` | Compiler error-code registry `E_*` (~110 LOC) | 581 |
| 5 | `zed/compiler/intern.zed` | 504 | `SymId`, `StringInterner`, `SymMap`, `SymSet`, rolling prefix hash, SymSpell typo index | `R8-00`: `src/core/intern.zed`, `src/core/brand.zed` | Reserved keyword table (~65 LOC) | 439 |
| 6 | `zed/compiler/hash.zed` | 473 | `Digest256`, `blake3_u8`, `HashDomain`, `FramedHasher`, `fnv1a_64_u8`, deterministic hash seeds | `R8-00`: `src/core/hash.zed` | Compiler-specific domain tags (~35 LOC) | 438 |
| 7 | `zed/compiler/syntax.zed` | 482 | Packrat memo table scaffolding, left-recursive seed-growing loop, token span/delimiter helpers, bijective formatting buffer | `R9-00`: `src/algo/peg.zed`; `R8-00`: `src/text/text.zed` | Zed concrete token table, Pratt operator precedence, Zed AST schema (~320 LOC) | 162 |
| 8 | `zed/compiler/kernel.zed` | 336 | Fuel-bounded iterative reduction worklist, generic keypath/closure framing | `R8-00`: `src/sys/parallel.zed`, `src/core/ds.zed` | 7-generator core kernel semantics (`Fam..Port`, `Fix`, `Gen`) (~290 LOC) | 46 |
| 9 | `zed/compiler/domains.zed` | 394 | `Interval` (`iv_join`/`iv_meet`/`iv_widen`), `Congruence`, Granger reduced product, difference/UTVPI constraints, WTO chaotic fixpoint driver | `R9-00`: `src/algo/fixpoint.zed`; `R8-00`: `src/math/num.zed`, `src/algo/graph.zed` | Zed refinement preimage narrowing & unit affine checks (~130 LOC) | 264 |
| 10 | `zed/compiler/zir.zed` | 476 | Alpha-invariant structural hashing, hierarchical `(Shape, Stride)` + GF(2) swizzle layout metadata, JVP/VJP/Revolve schedule helpers | `R9-00`: `src/math/tensor_ad.zed`, `src/algo/diff_patch.zed`, `src/sys/cache.zed` | RVSDG region/node IR opcodes, Perceus RC planner, ZIR validator (~350 LOC) | 126 |
| 11 | `zed/compiler/types.zed` | 817 | Hash-consed interning cache for canonical structural terms, bitmask carrier lattice algebra | `R9-00`: `src/sys/cache.zed`; `R8-00`: `src/core/ds.zed`, `src/core/hash.zed` | Set-theoretic DNF/BDD subtyping, emptiness & physical unit/quantization types (~680 LOC) | 137 |
| 12 | `zed/compiler/resolve.zed` | 487 | `LexEnv` scoped undo-stack, import DAG cycle witness builder, export-surface diffing | `R8-00`: `src/core/ds.zed`, `src/algo/graph.zed`; `R9-00`: `src/algo/diff_patch.zed` | Multi-unit Zed name/overload/UFCS resolution & `zed.manifest` semantics (~330 LOC) | 157 |
| 13 | `zed/compiler/check.zed` | 675 | Transactional `UndoLog` rollback scaffolding, monotone dataflow lattice propagation | `R9-00`: `src/algo/fixpoint.zed`; `R8-00`: `src/core/ds.zed`, `src/text/diag.zed` | Bidirectional Zed type inference, uniform 4-form blocks, effect/descent/cost/AD checking (~560 LOC) | 115 |
| 14 | `zed/compiler/stage.zed` | 989 | `CompileDag` dirty-cone scheduler, Tarjan wait-SCC, Adapton early-cutoff memo table, `ChangeStratum` / 4-axis budget planner, `StageLimits` | `R9-00`: `src/algo/incremental.zed`, `src/sys/cache.zed` | Zed-specific BTA, `mix` / Futamura specialization & call-site polyvariance (~480 LOC) | 509 |
| 15 | `zed/compiler/opt.zed` | 649 | Flat-arena `EGraph` (`egraph_new`, `egraph_add`, `egraph_merge`, `egraph_rebuild`, `egraph_saturate`), bytecode e-matcher, Knuth-Dijkstra `egraph_extract` | `R9-00`: `src/algo/egraph.zed`; `R8-00`: `src/core/ds.zed` | Zed algebraic/builder-fusion/SIMD rewrite rule tables & cost model (~210 LOC) | 439 |
| 16 | `zed/compiler/verify.zed` | 1,222 | Generic e-graph proof-forest congruence replay, linear inequality / rational Farkas checker helpers, graph acyclicity/rank verifier | `R9-00`: `src/algo/egraph.zed`, `src/algo/fixpoint.zed`; `R8-00`: `src/math/num.zed` | Sealed TCB `TraceOrderCert`, `BilinearCert`, `FPTaylor` & `zed.proof` replay kernel (~910 LOC — TCB remains self-contained!) | 312 |
| 17 | `zed/compiler/clif_shim.zed` | 433 | Binary instruction/object framing, LEB128/endian writers, target ABI tables | `R8-00`: `src/codec/base.zed`, `src/math/num.zed` | Cranelift SSA opcode/type shim, C ABI export/call bridge (~385 LOC) | 48 |
| 18 | `zed/rt/libzed.zed` | 495 | Pure bit-layout/alignment arithmetic helpers (`word_size_bytes`, tag layout constants) | None (`zed/rt/` stays standalone zero-dep runtime!) | `Word` 16-byte ABI, `RcHeader`, Perceus RC heap, AVL rope, persistent `Vec`/HAMT runtime (~495 LOC — **0 LOC removed**; runtime must never depend on high-level `libzed`) | 0 |

**Total `zed/compiler/` + `zed/rt/` audit summary:**
- Current `zed/compiler/*.zed` footprint: **`10,301` LOC** (`10,796` LOC including `zed/rt/libzed.zed`).
- Estimated `zed/compiler/` deletion from `R8-00` bootstrap rebind (`span`, `ds`, `num`, `diag`, `intern`, `hash`, `clif_shim`, `kernel`): **`~3,125` LOC** (`30.3%`).
- Estimated `zed/compiler/` deletion from `R9-00` push-down rebind (`incremental`, `peg`, `fixpoint`, `egraph`, `tensor_ad`, `cache`, `diff_patch`, `json_rpc`): **`~2,221` LOC** (`21.6%`).
- **Combined projected `zed/compiler/` footprint reduction:** **`~5,346` LOC (`51.9%`)**, shrinking `zed/compiler/` from `10,301` LOC down to **`~4,955` LOC** of pure Zed-specific compiler logic!

### Cross-Tooling & Backend Reuse Multiplier (`zed/tooling/` & `zed/backend/`)

Auditing the `36` tooling and backend modules (`11,516` LOC) on `main` confirms
that the same 8 push-down packages eliminate widespread duplication outside
`zed/compiler/` as well:

| Tooling / Backend Modules Audited | Duplicated Reusable Logic | Target `R9-00` Package | Est. Downstream LOC Saved |
|---|---|---|---:|
| `zed/tooling/lsp_core/dag.zed` (482), `zed/tooling/repl/session.zed`, reactive playground | Dirty-cone CSR invalidation, topological wave scheduling, Adapton early cutoff, `ChangeStratum` | `libzed/src/algo/incremental.zed` | ~520 |
| `zed/tooling/lsp_core.zed` (414), `zed/tooling/agent_api/mcp_stdio.zed` (270), `repair_rpc.zed` (313) | Strict RFC-8259 JSON parsing/escaping, `Content-Length` & NDJSON JSON-RPC 2.0 framing | `libzed/src/proto/json_rpc.zed` | ~480 |
| `zed/tooling/agent_api/semantic_diff.zed` (353), `repair_rpc.zed` (313) | Alpha-invariant IR hashing, semantic diff, CSR `--impact` BFS worklist, atomic verified patch apply | `libzed/src/algo/diff_patch.zed` | ~360 |
| `zed/tooling/doc_cover/verdict_cache.zed` (407), `zed/tooling/lsp_core/unit_image.zed` (444) | Content-addressed BLAKE3 open-addressed / LRU / refcount-GC caches | `libzed/src/sys/cache.zed` | ~340 |
| `zed/backend/mlir_llvm/layout_gpu.zed` (366), `zed/backend/mcu/layout.zed` (234) | Hierarchical `(Shape, Stride)` algebra, `swizzle_xor_bits` involution, bank-conflict analysis | `libzed/src/math/tensor_ad.zed` | ~280 |

---

## 3. External Reference Software Coverage (`docs/reference_software.md`)

Every category and reference system in `docs/reference_software.md` maps directly
onto `libzed` bootstrap (`R8-00`) and push-down (`R9-00`) packages:

| `docs/reference_software.md` Category | Reference System | Architectural Requirements Covered | Target `libzed` Package(s) |
|---|---|---|---|
| **Numerical Computing, Tensors & Automatic Differentiation** | **FrankenTorch** (`https://frankentorch.com/`) | Core tensor metadata, hierarchical `(Shape, Stride)` views, right-aligned broadcasting, GF(2) bank-conflict-free swizzles, zero-copy slicing, Deterministic Autograd Contract (DAC) with `jvp`/`vjp`/`hvp`, Griewank-Walther binomial Revolve & online `Theta` checkpointing, `#notDifferentiable` kink propagation, reproducible keyed PRNG (`SplitMix64`), opt-in quantization/precision descriptors, and lossless framed binary tensor/checkpoint codecs | `R9-00`: `src/math/tensor_ad.zed`, `src/sys/cache.zed`; `R8-00`: `src/math/num.zed`, `src/core/hash.zed`, `src/codec/base.zed`, `src/sys/parallel.zed` |
| **Graph Algorithms & Network Analysis** | **FrankenNetworkX** (`https://franken-networkx.com/`) | Flat CSR and persistent adjacency graphs, deterministic traversal and tie-break ordering (`PMap`/`PSet`), Dijkstra/Bellman-Ford shortest paths, Tarjan SCC, Bourdoncle WTO, PageRank/centrality, max-flow/matching, typed `#atom` failure semantics, deterministic multi-core parallelism, and lossless graph serialization | `R8-00`: `src/algo/graph.zed`, `src/core/ds.zed`, `src/core/hash.zed`, `src/sys/parallel.zed`, `src/codec/base.zed`; `R9-00`: `src/algo/fixpoint.zed`, `src/algo/diff_patch.zed` |
| **Native Backend Lowering, Encoders & Machine-Code Verification** | **NoCompiler ("Not Only Compilers")** (`https://github.com/h5i-dev/NoCompiler`) | ISA-generic `MOp` micro-operation verification, computed algorithmic x86-64/AArch64/RV64 machine-code encoding (`decode(encode(i)) == i`), cutting-plane Presburger and relational equivalence checking over linked ELF `.text` words, and deterministic footprint accounting | `R8-00`: `src/codec/base.zed`, `src/math/num.zed`, `src/algo/graph.zed`, `src/core/hash.zed`, `src/sys/pmu.zed`; `R9-00`: `src/algo/fixpoint.zed`, `src/algo/egraph.zed`, `src/algo/diff_patch.zed` (plus pure-Zed backend lowering and verification in `zed/backend/` and `zed/verify/`) |

---

## 4. Detailed Specification of the 8 `R9-00` Push-Down Packages

Every package below obeys strict architectural invariants:
- **Zero compiler dependencies:** Imports ONLY `zed/prelude/*` and `libzed/src/*` (`R8-00` bootstrap core); ZERO imports from `zed/compiler/`, `zed/tooling/`, or `zed/backend/`.
- **Least-privilege capability boundary:** All 8 packages are 100% pure (`PortCaps = []`, zero entries added to `libzed/zed.manifest` `grants`). Any filesystem/stdio transport lives strictly in caller adapters using `libzed/src/sys/fs.zed` or `libzed/src/sys/proc.zed`.
- **Module size & safety:** Each file `<= 500` LOC (split into submodules under `libzed/src/<pkg>/` when needed), strictly iterative (`O(V + E)` / zero unbounded recursion), zero global mutable state, `live_objects() == 0`, and `@cost(#required)` complexity contracts verified by pinned hardware-PMU `1x -> 8x` scaling.

### Package 1: `libzed/src/algo/incremental.zed`
- **Purpose:** Generic incremental dependency DAG (`CompileDag`), dirty-cone topological invalidation, Adapton early-cutoff memoization, and 5-tier `ChangeStratum` (`Static < InitOnce < LoopInvariant < WaveReactive < HotTransient`) + 4-axis budget planner (`#tiny`, `#balanced`, `#throughput`, `#playground`).
- **Extracted From:** `zed/compiler/stage.zed` (`compile_dag_schedule`, `tarjan_wait_scc`, `StageLimits`), `zed/tooling/lsp_core/dag.zed`, reactive playground planner.
- **Dependencies:** `src/core/brand.zed`, `src/core/ds.zed`, `src/algo/graph.zed`, `src/core/hash.zed`, `src/sys/parallel.zed`.
- **Capabilities:** Pure (`PortCaps = []`).
- **Exported APIs:** `IncDag`, `IncNode`, `ChangeStratum`, `BudgetProfile`, `DirtyCone`, `WaveStats`, `inc_dag_new`, `inc_dag_add_node`, `inc_dag_add_edge`, `inc_dag_validate_acyclic`, `inc_mark_dirty`, `inc_eval_wave_cutoff`, `inc_eval_batch`, `inc_plan_strata`, `inc_o1_stratum_lookup`.
- **`@cost(#required)` Contract:** `inc_dag_validate_acyclic` & `inc_plan_strata` `O(V + E)` (`<= 9.0x` at `8x`, `MustAllocate`); `inc_eval_wave_cutoff` `O(|cone| log |cone|)` (sublinear `<= 1.5x` on `8x` graph with constant dirty cone); `inc_o1_stratum_lookup` `O(1)` (`<= 1.5x`, `0 -> 0 B` `ExpectZero`).
- **Est. Compiler Footprint Reduction:** `~430` LOC in `zed/compiler/stage.zed` (+ `~520` LOC across tooling).

### Package 2: `libzed/src/algo/peg.zed`
- **Purpose:** Verified Packrat / Squirrel left-recursive PEG grammar compiler & runtime plus bijective pretty-printer combinators (grammar-as-value, zero regex backtracking blowup, exact byte-offset diagnostics).
- **Extracted From:** `zed/compiler/syntax.zed` (memoized parsing & delimiter/formatter helpers) and generalized from host `crates/zed-syntax/src/peg/`.
- **Dependencies:** `src/core/brand.zed`, `src/core/ds.zed`, `src/text/text.zed`, `src/codec/base.zed`, `src/core/hash.zed`.
- **Capabilities:** Pure (`PortCaps = []`).
- **Exported APIs:** `PegGrammar`, `PegRule`, `PegOp`, `PegMemoTable`, `PegParseResult`, `PegPrintResult`, `peg_compile_rules`, `peg_check_well_formed`, `peg_parse_packrat`, `peg_parse_left_rec`, `peg_print_bijective`, `peg_verify_roundtrip`, `peg_rule_lookup_o1`.
- **`@cost(#required)` Contract:** `peg_compile_rules` `O(|G|)`, `peg_parse_packrat` `O(|G| * N)` linear in input bytes `N` (`<= 9.0x` at `8x`, `MustAllocate`), `peg_print_bijective` `O(N)`, `peg_rule_lookup_o1` `O(1)` (`<= 1.5x`, `0 -> 0 B` `ExpectZero`).
- **Est. Compiler Footprint Reduction:** `~162` LOC in `zed/compiler/syntax.zed` (plus reusable user-grammar execution across `R7-03b` workloads).

### Package 3: `libzed/src/algo/fixpoint.zed`
- **Purpose:** Iterative Bourdoncle Weak Topological Ordering (WTO) chaotic fixpoint solver parameterized by abstract domains: exact `Interval`, `Congruence` (`a mod m`), Granger reduced product (`Interval x Congruence`), difference-bound / UTVPI relational graphs (`x - y <= c`, `±x ± y <= c`), and finite-height widening/narrowing operators.
- **Extracted From:** `zed/compiler/domains.zed` (`Interval`, `Congruence`, reduced product, widening), `zed/compiler/check.zed` (monotone flow lattices), `zed/compiler/verify.zed` (linear/rank inequalities).
- **Dependencies:** `src/core/brand.zed`, `src/core/ds.zed`, `src/algo/graph.zed`, `src/math/num.zed`.
- **Capabilities:** Pure (`PortCaps = []`).
- **Exported APIs:** `AbsInterval`, `AbsCongruence`, `ReducedScalar`, `UtvpiEdge`, `UtvpiGraph`, `WtoFixpointCfg`, `FixpointResult`, `scalar_join`, `scalar_meet`, `scalar_reduce_granger`, `scalar_widen`, `utvpi_add_constraint`, `utvpi_close_bellman`, `utvpi_check_feasible`, `wto_solve_fixpoint`, `scalar_contains_o1`.
- **`@cost(#required)` Contract:** `wto_solve_fixpoint` `O((V + E) * max_iters)` linear in CFG size (`<= 9.0x` at `8x`, `MustAllocate`); `utvpi_close_bellman` bounded `O(V * E)` with explicit `#fuelExhausted` cap; `scalar_contains_o1` `O(1)` (`<= 1.5x`, `0 -> 0 B` `ExpectZero`).
- **Est. Compiler Footprint Reduction:** `~450` LOC across `zed/compiler/{domains,check,verify}.zed`.

### Package 4: `libzed/src/algo/egraph.zed`
- **Purpose:** Generic flat-arena congruence-closure equality-saturation e-graph with canonical union-find e-classes, deterministic bytecode e-matcher, Knuth-Dijkstra acyclic minimum-cost extractor, and independent proof-forest congruence certificate generator/verifier.
- **Extracted From:** `zed/compiler/opt.zed` (`EGraph`, `egraph_new`, `egraph_add`, `egraph_merge`, `egraph_rebuild`, `egraph_saturate`, `egraph_extract`) and `zed/compiler/verify.zed` (`verify_egraph_cert`).
- **Dependencies:** `src/core/brand.zed`, `src/core/ds.zed`, `src/core/hash.zed`, `src/sys/parallel.zed`.
- **Capabilities:** Pure (`PortCaps = []`).
- **Exported APIs:** `EGraph`, `EClassId`, `ENode`, `RewriteRule`, `ExtractPlan`, `ProofForestCert`, `eg_new`, `eg_add_node`, `eg_union`, `eg_rebuild`, `eg_saturate_bounded`, `eg_extract_acyclic`, `eg_emit_proof_cert`, `eg_verify_proof_cert`, `eg_find_root_o1`.
- **`@cost(#required)` Contract:** `eg_add_node` / `eg_union` `O(alpha(N))` amortized; `eg_rebuild` + `eg_saturate_bounded` + `eg_extract_acyclic` `O(N log N)` within explicit `WorkBudget` (`<= 9.0x` preferred at `8x`, `MustAllocate`); `eg_verify_proof_cert` strictly `O(|cert|)` linear; `eg_find_root_o1` `O(1)` (`<= 1.5x`, `0 -> 0 B` `ExpectZero`).
- **Est. Compiler Footprint Reduction:** `~570` LOC across `zed/compiler/{opt,verify}.zed`.

### Package 5: `libzed/src/math/tensor_ad.zed`
- **Purpose:** Hierarchical mixed static/dynamic `(Shape, Stride)` layout combinators (`coalesce`, `compose`, `tile`, `blocked_product`), GF(2) bank-conflict-free XOR swizzle algebra (`swizzle_xor_bits`, bijectivity involution verifier), and Deterministic Autograd Contract (DAC) helpers: forward-mode `jvp` dual algebra, reverse-mode `vjp` tape/unzip graph builder, forward-over-reverse `hvp`, `#notDifferentiable` kink propagation, and Griewank-Walther binomial Revolve checkpoint scheduler (aligned 1-to-1 with FrankenTorch in `docs/reference_software.md`).
- **Extracted From:** `zed/compiler/zir.zed` (layout & AD graph descriptors), `zed/backend/mlir_llvm/layout_gpu.zed` (`swizzle_xor_bits`, `swizzle_verify_involution`, `smem_col_bank_conflicts`), `zed/backend/mcu/layout.zed`.
- **Dependencies:** `src/core/brand.zed`, `src/core/ds.zed`, `src/math/num.zed`, `src/core/hash.zed`, `src/sys/parallel.zed`.
- **Capabilities:** Pure (`PortCaps = []`).
- **Exported APIs:** `HierLayout`, `SwizzleSpec`, `DualF64`, `AdTape`, `AdTapeOp`, `RevolveAction`, `layout_coalesce`, `layout_compose`, `layout_is_affine`, `swizzle_eval`, `swizzle_verify_bijective`, `dual_add`, `dual_mul`, `dual_checked_abs`, `ad_tape_vjp_reverse`, `revolve_plan_schedule`, `swizzle_eval_o1`.
- **`@cost(#required)` Contract:** `layout_coalesce` / `layout_compose` `O(rank)`; `ad_tape_vjp_reverse` `O(|tape|)` linear (`<= 9.0x` at `8x`, `MustAllocate`); `revolve_plan_schedule` `O(steps)` work with `O(snaps)` peak checkpoints; `swizzle_eval_o1` `O(1)` (`<= 1.5x`, `0 -> 0 B` `ExpectZero`).
- **Est. Compiler Footprint Reduction:** `~126` LOC in `zed/compiler/zir.zed` (+ `~280` LOC across `zed/backend/{mlir_llvm,mcu}/`).

### Package 6: `libzed/src/sys/cache.zed`
- **Purpose:** Deterministic content-addressed BLAKE3 caches: flat open-addressed power-of-2 probe table, bounded capacity LRU cache (flat doubly-linked index arrays — zero pointer chasing), and zero-threshold refcount-GC eviction cache with exact memory-byte accounting.
- **Extracted From:** `zed/compiler/stage.zed` (memoization table), `zed/compiler/types.zed` (hash-consing table), `zed/tooling/doc_cover/verdict_cache.zed`, `zed/tooling/lsp_core/unit_image.zed`.
- **Dependencies:** `src/core/brand.zed`, `src/core/ds.zed`, `src/core/hash.zed`.
- **Capabilities:** Pure (`PortCaps = []`).
- **Exported APIs:** `FlatCache`, `LruCache`, `RcCache`, `CacheLookup`, `CacheStats`, `flat_cache_new`, `flat_cache_insert`, `flat_cache_get_o1`, `lru_cache_new`, `lru_cache_put`, `lru_cache_get`, `lru_cache_evict_to_budget`, `rc_cache_retain`, `rc_cache_release`, `rc_cache_sweep_zero`.
- **`@cost(#required)` Contract:** `flat_cache_get_o1` `O(1)` (`<= 1.5x`, `0 -> 0 B` `ExpectZero`); `lru_cache_put`/`get` `O(1)` amortized; `flat_cache_insert` batch & `rc_cache_sweep_zero` `O(N)` (`<= 9.0x` at `8x`, `MustAllocate`).
- **Est. Compiler Footprint Reduction:** `~216` LOC across `zed/compiler/{stage,types}.zed` (+ `~340` LOC across tooling).

### Package 7: `libzed/src/algo/diff_patch.zed`
- **Purpose:** Alpha-invariant structural tree/DAG diffing, topological CSR `--impact` worklist computation (finding minimal affected downstream cone with cycle rejection), and atomic hash-checked multi-edit patch application with fail-closed `#staleHash` / `#overlapConflict` rollback.
- **Extracted From:** `zed/compiler/resolve.zed` (export-surface diffing), `zed/compiler/zir.zed` (alpha-invariant structural hashing), `zed/tooling/agent_api/semantic_diff.zed`, `zed/tooling/agent_api/repair_rpc.zed`.
- **Dependencies:** `src/core/brand.zed`, `src/core/ds.zed`, `src/algo/graph.zed`, `src/core/hash.zed`, `src/text/diag.zed`.
- **Capabilities:** Pure (`PortCaps = []`).
- **Exported APIs:** `AlphaGraph`, `DiffEntry`, `SemanticDiff`, `ImpactReport`, `PatchHunk`, `PatchResult`, `alpha_graph_hash`, `semantic_diff_snapshots`, `compute_impact_cone`, `verify_patch_base_hash`, `apply_patch_atomic`, `diff_digest_eq_o1`.
- **`@cost(#required)` Contract:** `alpha_graph_hash`, `semantic_diff_snapshots`, `compute_impact_cone`, and `apply_patch_atomic` strictly `O(V + E + |patch|)` linear (`<= 9.0x` at `8x`, `MustAllocate`); `diff_digest_eq_o1` `O(1)` (`<= 1.5x`, `0 -> 0 B` `ExpectZero`).
- **Est. Compiler Footprint Reduction:** `~157` LOC in `zed/compiler/resolve.zed` (+ `~360` LOC across `zed/tooling/agent_api/`).

### Package 8: `libzed/src/proto/json_rpc.zed`
- **Purpose:** Strict RFC-8259 iterative JSON lexer/parser/serializer (rejecting lone surrogates, trailing garbage, duplicate/unterminated strings, and unescaped control bytes `0x00..=0x1F`) plus deterministic `Content-Length` (LSP) and NDJSON (MCP stdio) JSON-RPC 2.0 frame decoder/encoder with anti-OOM frame-size caps.
- **Extracted From:** `zed/compiler/diag.zed` (`json_escape_u8`, structured JSON emitters), `zed/tooling/lsp_core.zed`, `zed/tooling/agent_api/mcp_stdio.zed`, `zed/tooling/agent_api/repair_rpc.zed`.
- **Dependencies:** `src/core/brand.zed`, `src/core/ds.zed`, `src/text/text.zed`, `src/codec/base.zed`.
- **Capabilities:** Pure (`PortCaps = []`).
- **Exported APIs:** `JsonVal`, `JsonParseError`, `RpcRequest`, `RpcResponse`, `RpcErrorCode`, `FrameHeader`, `json_parse_strict`, `json_serialize_canon`, `json_escape_bytes`, `rpc_parse_content_length`, `rpc_decode_frame`, `rpc_encode_response`, `rpc_encode_error`, `rpc_err_code_lookup_o1`.
- **`@cost(#required)` Contract:** `json_parse_strict`, `json_serialize_canon`, `rpc_decode_frame`, and `rpc_encode_response` strictly `O(N)` linear in payload bytes (`<= 9.0x` at `8x`, `MustAllocate`); `rpc_err_code_lookup_o1` `O(1)` (`<= 1.5x`, `0 -> 0 B` `ExpectZero`).
- **Est. Compiler Footprint Reduction:** `~110` LOC in `zed/compiler/diag.zed` (+ `~480` LOC across `zed/tooling/{lsp_core,agent_api}/`).

---

## 5. Consolidation Summary & Execution Verification Matrix (`R9-00`)

| # | Package File | Dependencies (`R8-00` Only) | `PortCaps` | Primary Scaling Drivers (`1x -> 8x` PMU) | Target `O(1)` Driver (`ExpectZero`) | Compiler LOC Saved |
|---:|---|---|---|---|---|---:|
| 1 | `libzed/src/algo/incremental.zed` | `brand, ds, graph, hash, parallel` | Pure (`[]`) | `inc_plan_strata`, `inc_eval_wave_cutoff` (sublinear) | `inc_o1_stratum_lookup` | ~430 |
| 2 | `libzed/src/algo/peg.zed` | `brand, ds, text, codec, hash` | Pure (`[]`) | `peg_parse_packrat` (`256 -> 2,048` B) | `peg_rule_lookup_o1` | ~162 |
| 3 | `libzed/src/algo/fixpoint.zed` | `brand, ds, graph, num` | Pure (`[]`) | `wto_solve_fixpoint` (`64 -> 512` nodes) | `scalar_contains_o1` | ~450 |
| 4 | `libzed/src/algo/egraph.zed` | `brand, ds, hash, parallel` | Pure (`[]`) | `eg_saturate_bounded` + `eg_extract_acyclic` | `eg_find_root_o1` | ~570 |
| 5 | `libzed/src/math/tensor_ad.zed` | `brand, ds, num, hash, parallel` | Pure (`[]`) | `ad_tape_vjp_reverse` (`128 -> 1,024` ops) | `swizzle_eval_o1` | ~126 |
| 6 | `libzed/src/sys/cache.zed` | `brand, ds, hash` | Pure (`[]`) | `lru_cache_put` + `rc_cache_sweep_zero` | `flat_cache_get_o1` | ~216 |
| 7 | `libzed/src/algo/diff_patch.zed` | `brand, ds, graph, hash, diag` | Pure (`[]`) | `semantic_diff_snapshots` + `compute_impact_cone` | `diff_digest_eq_o1` | ~157 |
| 8 | `libzed/src/proto/json_rpc.zed` | `brand, ds, text, codec` | Pure (`[]`) | `json_parse_strict` + `rpc_decode_frame` | `rpc_err_code_lookup_o1` | ~110 |

### Verification Criteria for Downstream `R9-00` Milestones

1. **`R9-00/libzed-pushdown`:**
   - Every new file under `libzed/src/` is `<= 500` LOC (or modularized into `<= 500` LOC submodules), parses and checks with zero errors and zero warnings under uniform 4-form blocks, and holds `PortCaps = []` in `libzed/zed.manifest`.
   - Full 4-way differential parity (`zed-kernel == Pre-PE JIT == Post-PE JIT == stripped AOT ELF < 1 MB`, `0` compiler symbols across `defined` and `undefined`, `live_objects() == 0`) across all 8 new packages + all 14 existing `bootstrap-core-v0.1` packages (`22/22` modules green).
   - Pinned hardware-PMU `1x -> 8x` scaling (`ZED_BENCH_REQUIRE_PMU=1 --profile bench-test -- --test-threads=1`): all linear drivers `<= 9.0x` preferred (`< 10.5x` hard cap) with `MustAllocate`, all `O(1)` drivers `<= 1.5x` with `0 -> 0 B` `ExpectZero`, and quadratic + `UnexpectedAllocation` + `SublinearLimitExceeded` negative controls passing.
2. **`R9-00/zedc-rebind`:**
   - Refactors `zed/compiler/*.zed` to import both the 14 `R8-00` core modules and the 8 `R9-00` push-down modules, deleting duplicated compiler-internal code and proving measured compiler LOC reduction `>= 45%` (`10,301` LOC -> `<= 5,650` LOC) while keeping `zed/rt/libzed.zed` strictly dependency-free.
3. **`R9-00/post-extract-reverify`:**
   - Re-runs hermetic `stage1 -> stage2 -> stage3` fixpoint bootstrap (`stage2 == stage3` bit-exact SHA-256), re-proves 31/31 corpus equivalence against the `R8-02` Rust-`zedc` baseline, and re-verifies 1-to-16 core compilation-time scaling with zero regression.
