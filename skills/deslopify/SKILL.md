---
name: deslopify
description: Run a read-only simplification survey of a codebase to surface accidental complexity, patchwork states, and redundant glue, ranked with exact citations, or implement the findings a maintainer selected from a previous round as one reviewable commit per item. Use when asked to simplify a codebase, find complexity to remove, do another simplification round, or look for a stronger underlying model.
---

<!--
Derived from apache/asyncband .agents/skills/deslopify/SKILL.md at b6b8adff
(Apache License 2.0; original copyright the Apache Software Foundation),
generalized for any codebase.
-->

# Deslopify

## Survey

Default to a read-only survey for simplification requests (including "another round") without modifying the working tree or creating report files. Inspect the latest upstream default-branch commit (fetching when remote access is available) or the caller-specified target, reading the target tree via git without switching branches when it differs from the current checkout, and record the exact inspected short SHA. Check recent merges, relevant open PRs, and any review decisions the user supplied before reviving a proposal. Look beyond the last round's modules when the evidence points elsewhere.

Step back from the local history that produced the code and read the codebase as a whole against its stated design (`DESIGN.md`, `ARCHITECTURE.md`, or whichever docs the repo keeps for that purpose; failing that, the public contracts in its README and top-level module docs). Incremental changes often leave behind patchwork states, redundant glue, or shortsighted abstractions that only look awkward from a global view. Aim for a cleaner mental model and less accidental complexity: both targeted cleanups and deeper redesigns are in scope when they remove real friction or reveal a stronger underlying invariant. Unify code around shared intent rather than superficial likeness, trace each candidate through real callers and observable tests, and skip purely cosmetic churn.

Useful starting lenses (not an exhaustive checklist):

- Look for cleaner state representations, ownership models, or cross-module abstractions that dissolve whole classes of glue code or edge cases, including design slop at abstraction boundaries or public APIs when the contract itself is the root cause.
- Trace ownership of shared runtime resources (tasks, handles, connections, locks, buffers) across acquisition, polling, cancellation, handoff, and release, and check cleanup boundaries against the invariants the project documents in its agent or contributor guidelines.
- Read APIs and internal helpers from the caller's perspective, watching for hidden state transitions or side effects. Evaluate any public API or trait change against its documented contract, real implementations, and compatibility (semver) impact.
- For `unsafe`, FFI, or raw-pointer code and the guard types around it (RAII wrappers, projected guards, handle types), inspect the commit and PR history of the exact type before simplifying, tracing the lifetime, aliasing, and ownership invariants it upholds so guardrails are not removed as boilerplate.
- In tests and benchmarks, check what fixtures keep alive, what runs inside timed intervals, and whether each workload still exercises the path it claims to cover.

Open the report in the conversation with the inspected short SHA, scope, and any round-specific focus or constraints. Rank the worthwhile findings, separating straightforward internal simplifications from broader design or public API proposals. For each, give the current code and call sites, concrete maintenance cost, proposed simplification or redesign, any public API or behavior impact, and the behavior or test that distinguishes a correct change. Cite exact file paths, line ranges, symbols, and relevant PRs or commits. Surface suspected correctness bugs separately and label what has been verified. An empty or short list is a valid result. End the survey after reporting it.

## Implement selected findings

When the maintainer selects items for a PR, carry those items and their review constraints forward. Use one reviewable commit per item in one PR by default. Follow the repository's documented contributor workflow and guidelines (its `AGENTS.md` or `CLAUDE.md`, `CONTRIBUTING`, and task runner), updating the changelog only for user-visible changes relative to the latest release when the project keeps one. Confirm a suspected bug with a focused regression test before presenting it as a fix, and follow the maintainer's direction on a separate PR.

Choose extra verification for the claim at hand, picking the strongest checker the toolchain offers: a memory or aliasing checker (Miri, sanitizers) for exercised ownership paths, compile-fail or type-level tests for type constraints, an API-surface or semver check when public interfaces change. For layout or benchmark claims, compare immediately before and after the relevant commit with the same target, toolchain, features, and workload. Record measurements, their limits, and any skipped checks in the PR. Return the PR, commit list, and validation results for review.
