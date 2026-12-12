# Step 1: Scope, ownership, and research

> Part of the [first-program plan](./index.md). **Review gate**: this step becomes Done only after the maintainer explicitly approves the answers and the research summary.

## Objective

Before any design work, settle what the requirements mean and which plan owns what. Ask the maintainer the [scope questions](./index.md#scope-questions) (S-1 to S-5), which include ownership decision D-22. Then do the research that [Step 2](./step-2.md)'s designs need, and summarize it for the maintainer.

This step changes documentation only. It does not change compiler code, the grammar, fixtures, `Cargo.toml`, `Cargo.lock`, or CI (F-3), and it installs nothing system-wide. Research experiments may build throwaway crates outside the repository, such as in a scratch directory, and fetch crates into them. Record the crate versions, commands, and results in the research notes.

## Prerequisites

- None.
- Inputs: the [plan index](./index.md), [findings](./findings.md), the [comptime-reflection plan](../comptime-reflection/index.md) and its [findings](../comptime-reflection/findings.md), [`AGENTS.md`](../../../AGENTS.md), and the current source.

## Tasks

### 1.1 Recheck the baseline

- [ ] Rerun the [baseline probes](./findings.md#baseline-2026-12-09) and the FP-10 to FP-12 searches against the current source. Record any changed result in the findings file and this step's review log.
- [ ] Recheck the local toolchain (FP-3, FP-5) and the CI workflow (FP-4).
- [ ] Check whether comptime-reflection has produced any design in `docs/designs/` since the baseline. List where each one constrains D-1 to D-22.

### 1.2 Scope questions

- [ ] Ask the maintainer S-1 to S-5 one question at a time, with multiple-choice options and a recommended option first. S-1 includes D-22.
- [ ] Record each answer in this step's review log and in the [plan index](./index.md). Update the goals, constraints, decisions, work areas, and milestones that an answer changes. For each such edit, the review log names the answer that caused it.
- [ ] Fill in the index's [ownership table](./index.md#ownership). For every topic and shared work family, record the D-numbers it covers (each of D-1 to D-21 in exactly one row), its owner, its design document's file name, and, if it waits for comptime-reflection, the design it waits for. Step 2 designs only the decisions this plan owns, and Step 3 makes each awaited design a prerequisite of the steps that need it.
- [ ] Propose how Step 2 groups its design documents for review (for example core, backends, safety and staging), so that Step 2 can span several sessions with one group reviewed at a time.
- [ ] If S-1 approves a cross-reference in comptime-reflection's index, add only that line (F-7).

### 1.3 Research

Write the results to `docs/plans/first-program/research.md`, grouped by the decisions they inform. Record versions, sources, and dates for every claim. Prefer primary documentation and source code.

- [ ] **`rustc`** (D-3, D-11 to D-13): its query system, incremental compilation, codegen units, and parallel front end and backend. Where its compile time goes, what limits its parallelism, and how its compile time is benchmarked.
- [ ] **Staged evaluation elsewhere** (D-7 to D-10): how languages with compile-time execution order evaluation, detect cycles, and work with incremental builds. Examples include Zig `comptime`, C++ constant evaluation and reflection, Jai, and Rust procedural macros and `const fn`.
- [ ] **Concurrency safety** (D-15): how Rust's `Send` and `Sync` prevent data races, and how languages without generic trait bounds express similar guarantees.
- [ ] **LLVM from Rust** (D-16, D-17): candidate crates and the LLVM versions they support, their build-time needs on each platform S-5 chose, whether each works with the install in FP-3, and cross-compilation for x86_64 and aarch64.
- [ ] **GPU code generation** (D-18, D-20): the state of LLVM's SPIR-V and DirectX (DXIL) backends, Rust-native SPIR-V and DXIL emitters, what valid DXIL requires (including validation and signing), and the available validators.
- [ ] **Slang** (D-19), as S-3 frames it: how its core library serves several targets, how target-specific intrinsics and capabilities work, how it handles generics and interfaces, and what GPU code may not do.
- [ ] **Toolchains in CI** (D-16 to D-18, D-21): how CI can obtain each candidate component, and what GPU validation or execution CI can run.

### 1.4 Review

- [ ] Validate: every relative Markdown link in created or changed files resolves, tables render, and checkbox lists are well formed.
- [ ] Complete [agent review](../README.md#agent-review) of the research notes and index changes with a different-model subagent. Resolve every High and Medium comment, and record each round in this step's review log.
- [ ] Present the agent review results, then a short summary of the research for each decision group. Ask the maintainer to approve the step.

## Acceptance criteria

- S-1 to S-5 and D-22 have recorded answers, and the plan index reflects them.
- The ownership table lists every topic and shared work family with its D-numbers, owner, and design document, and each of D-1 to D-21 appears in exactly one row. Every deferred topic names the design it waits for.
- A grouping of Step 2's design documents is recorded.
- `research.md` covers every research task above, and every claim cites a version and source.
- Relative Markdown links in changed files resolve.
- No files under `src/` or `test_cases/`, `Cargo.toml`, `Cargo.lock`, or `.github/workflows/` were changed. Comptime-reflection's files changed only by an approved cross-reference.
- The review log records the baseline recheck, each answer, each agent review round, and the maintainer's approval.

## Status

Not started

## Review log

- **2026-12-09 — Plan created.** Step written; not started.
- **2026-12-11 — Scope expanded and step split.** The maintainer added requirements:
  - support comptime-reflection;
  - borrow checking and concurrency safety;
  - staged compilation with cycle detection;
  - a per-file backend gate and syntax-based classification;
  - incremental, parallel compilation faster than `rustc`;
  - x86_64 and aarch64 executables;
  - DXIL and SPIR-V output with a shader library, following Slang;
  - an all-Rust implementation.

  The former single design step was split. This step covers scope, ownership, and research; Step 2 covers the designs; Step 3 covers implementation planning. Not started.
