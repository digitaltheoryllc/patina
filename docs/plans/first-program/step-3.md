# Step 3: Implementation planning

> Part of the [first-program plan](./index.md). **Review gate**: this step becomes Done only after the maintainer explicitly approves the generated implementation steps.

## Objective

Turn the approved designs from [Step 2](./step-2.md) into ordered implementation steps (`step-4.md` through `step-N.md`) in this directory. Each step is small enough to complete and verify in one focused session, leaves the CI commands passing (F-6), and advances one [milestone](./index.md#milestones) through every stage it touches.

This step writes plan files only. It does not change compiler code, the grammar, fixtures, `Cargo.toml`, `Cargo.lock`, or CI.

## Prerequisites

- [Step 2](./step-2.md) is **Done**: every design it owns is Approved.
- Inputs: the approved designs and their **Decisions** sections, Step 1's answers and deferrals in the [plan index](./index.md), the [findings](./findings.md), the [work areas](./index.md#work-areas), the [milestones](./index.md#milestones), and the current status of the [comptime-reflection plan](../comptime-reflection/index.md).

## Tasks

- [ ] Re-read the approved designs. If any decision conflicts with the plan index (goals, constraints, work areas, milestones) or with comptime-reflection's constraints (F-1), stop and resolve it with the maintainer before planning.
- [ ] Recheck the source, toolchain, and comptime-reflection progress the steps will rely on. Record discrepancies in the findings file.
- [ ] Draft the ordered list of implementation steps, by milestone. Milestone 1 must reach a compiled, running program on the designed architecture (F-10) before any later milestone starts. Expected milestone-1 steps include:
  - [ ] **Toolchain and CI** (WA-1).
  - [ ] **End-to-end harness** (WA-11), with a first test that is skipped or expected to fail until the pipeline exists, as the testing design decides.
  - [ ] **Compiler core** (WA-3): session, queries, identities, compilation units, and the parallel scheduler, each in its smallest useful form.
  - [ ] **Front end, analysis, RVSDG, LLVM code generation, linking, and driver** for milestone 1 (WA-2, WA-4, WA-7, WA-8, WA-10), in whatever grouping keeps each step small and green.
  - [ ] **Docs for milestone 1** (WA-12), including resolving FP-7.
- [ ] Draft the steps for later milestones. Each widens every work area it touches and ends with end-to-end tests. Every step that needs a topic Step 1 deferred to comptime-reflection lists that plan's design as a prerequisite and stays Blocked until the design is approved. This applies especially to staged compilation (WA-6).
- [ ] For each step, create `step-<n>.md` using the [step file format](../README.md#step-file-format). Each step file must:
  - cite the finding IDs it resolves and the design sections it implements;
  - list concrete tasks naming the files and modules to change;
  - include acceptance criteria with specific tests. Depending on the step, these are end-to-end tests for accepted programs, diagnostic tests for rejected ones, incremental-equivalence tests, determinism tests under parallelism, and benchmark checks;
  - include the F-7 task of recording resolved comptime-reflection findings, and the F-8 rebase-and-recheck task when it touches a shared file;
  - state whether it is a review gate. Steps that change the language surface, the CLI, the CI toolchain, a target, or a safety analysis should be review gates.
- [ ] Update the [status table](./index.md#status) with every new step, its review-gate flag, and its prerequisites. Remove the "4+ *Created by Step 3*" row.
- [ ] Verify coverage. Map each non-deferred finding in the designs' **Findings addressed** tables to the step that first addresses it, and list as follow-ups the later milestone steps that extend the fix. Record the mapping as a table in `index.md`.
- [ ] Validate: every relative Markdown link in created or changed files resolves, tables render, and checkbox lists are well formed.
- [ ] Complete [agent review](../README.md#agent-review) of the step files and index changes with a different-model subagent. Resolve every High and Medium comment and record each round in this step's review log.
- [ ] Present the step list to the maintainer one step at a time, asking one question at a time. Record decisions, revise, and obtain explicit approval.

## Acceptance criteria

- `step-4.md` through `step-N.md` exist and follow the step file format.
- The first steps produce a compiled, running milestone-1 program on the designed architecture, with an end-to-end test that runs in CI.
- Every step cites findings and design sections, and has verifiable acceptance criteria that include tests.
- No step depends on a later step, and no work area is completed across all milestones before the next one starts.
- Steps that depend on comptime-reflection designs name them as prerequisites.
- Every non-deferred finding maps to the step that first addresses it, with later follow-up steps listed.
- The `index.md` status table lists all steps accurately.
- The maintainer has explicitly approved the step list.
- No files under `src/` or `test_cases/`, `Cargo.toml`, `Cargo.lock`, or `.github/workflows/` were changed by this step.

## Status

Not started

## Review log

- **2026-12-09 — Plan created.** Step written; not started.
- **2026-12-11 — Scope expanded and renumbered.** This was Step 2. It became Step 3 when the design step was split. Slices became milestones covering the whole compiler, and the rule for steps that depend on deferred comptime-reflection designs was added. Not started.
