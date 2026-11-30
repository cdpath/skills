---
name: state-machine-audit
description: "Audits a codebase using Tobi Lütke's verification-engineering workflow: uncovers implicit state machines, models critical ones in TLA+ to find edge-case bugs, flags security vulnerabilities, and produces a structured architectural report. Use when the user wants to audit a codebase for implicit state machines, verify a workflow with TLA+, or asks for a state-machine, formal-verification, or edge-case bug review."
---

# Codebase State Machine & Formal Verification Audit

Perform a read-only architectural investigation of the target codebase to uncover implicit state machines, formally model them in TLA+, identify unhandled edge cases and security vulnerabilities, and output a structured report.

Do NOT modify production source files unless the user explicitly asks to apply fixes after reviewing the report.

## Phase 1: Implicit State Machine Discovery

Scan the codebase for ad-hoc, scattered, or implicit state machines. Look specifically for:
- **Boolean flag clusters**: Multiple booleans on a model/struct that encode mutually exclusive or ordered states (e.g., `is_loading`, `is_submitted`, `is_cancelled`, `has_failed`).
- **Status/phase fields**: String or enum columns (`status`, `state`, `stage`, `phase`) mutated across multiple files without a centralized transition table.
- **Multi-step workflows**: Checkout flows, auth/session lifecycles, job queues, retry loops, connection/socket lifecycles, or async orchestration where order of operations matters.
- **Guard-heavy conditionals**: Repeated `if/else` or `switch` blocks checking combinations of fields to infer what state an entity is in.

For each discovered implicit state machine, document:
1. **Name & Domain** (e.g., `OrderFulfillment`, `WorkerJobLifecycle`).
2. **Locations** (exact file paths and line numbers where state is read or mutated).
3. **Implicit States & Transitions** (the inferred state graph, including illegal states currently representable in memory or the database).

## Phase 2: TLA+ Modeling & Edge-Case Verification

Select the top 3–5 highest-risk or most complex state machines from Phase 1. For each one:
1. Write a concise **TLA+ specification** (`Init`, `Next`, state variables, and transitions) that faithfully reflects the *actual* current implementation (including its flaws).
2. Define **Safety Invariants** (e.g., "an order cannot be both refunded and shipped", "no deadlock/stuck state") and **Liveness Properties** (e.g., "every pending job eventually reaches a terminal state").
3. **Verify the model**:
   - If `tlc` (TLA+ model checker) is available in the environment, run it against the generated `.tla` and `.cfg` files in a temporary directory and capture any counterexample traces.
   - If `tlc` is not installed, perform a rigorous symbolic state-space walkthrough of the TLA+ spec to find concrete counterexamples:
     - Unhandled or invalid transitions
     - Race conditions / concurrent mutation bugs (TOCTOU)
     - Stuck / terminal-less states (deadlocks or infinite retries)
     - Impossible states that are still representable by the data schema

## Phase 3: Security & Constraint Audit

Inspect the state machines and surrounding boundaries for:
1. **State-machine security flaws**: Auth/authorization bypasses via out-of-order requests, replayable transitions, missing idempotency keys, or privilege escalation across states.
2. **Boundary & input vulnerabilities**: Injection risks, unsafe deserialization, or missing validation at state entry points.
3. **Abstraction vs. Guardrail debt**: Flag areas where deep, opaque abstraction layers hide state mutations, and recommend specific strict linter rules, static types, or schema constraints that would make illegal states unrepresentable.

## Phase 4: Report Format

Output a Markdown report (and optionally save it to `docs/state-machine-audit-report.md` if requested) with the following structure:

1. **Executive Summary**
   - Total implicit state machines found, critical bugs/counterexamples uncovered, and top security risks.
2. **Discovered Implicit State Machines**
   - For each: locations, inferred state diagram (Mermaid `stateDiagram-v2`), and why the current implicit design is fragile.
3. **TLA+ Models & Verified Bugs**
   - For each modeled system: the TLA+ spec, invariants tested, and exact counterexample traces (step-by-step reproduction of how the system enters a broken state).
4. **Security Findings**
   - Severity-ranked list with file/line references and exploit scenarios.
5. **Remediation Roadmap**
   - Prioritized actions: (a) making state machines explicit, (b) adding strict linter/type/DB constraints, and (c) candidate subsystems for clean-room rewrites backed by the formal spec.
