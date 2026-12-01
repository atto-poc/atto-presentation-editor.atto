# atto-presentation-editor.atto

Slide and object editing with project history and a live preview.

## Proof of concept

Undo a multi-object edit and verify slide order and preview state.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Create three slides, edit layout and replay undo/redo.

### Architecture
- slide tree
- layout engine
- command history
- renderer

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Stable slide IDs; undo restores previous model; rendering deterministic within profile.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Slide document, layout engine, command/undo log, rendering adapter. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Represent slides as stable ordered objects; implement text/image placeholders and deterministic transforms, command-based undo/redo and export fixture.

### Executable acceptance workload
Create 3 slides, rearrange, undo, redo, save/reload and compare canonical model; reject missing assets and invalid dimensions.

### Formal obligations
Round-trip equivalence, undo/redo inverse for supported edits, valid object ordering. Document bounds, assumptions and counterexamples.

### Benchmark
Render time, edit latency and document memory. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
