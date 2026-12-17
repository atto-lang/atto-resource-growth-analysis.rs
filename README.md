# Atto Resource Growth Analysis

Rust analysis component for identifying unbounded growth of persistent application state and reasoning about resource budgets.

This repository is distinct from Atto's borrow checker and ownership/lifetime analysis. It focuses on memory-safe programs that nevertheless retain ever-growing maps, lists, caches, mailboxes, tasks, actors, and other long-lived state.

## Design

- [Process memory envelopes and actor admission v1](docs/process-memory-and-actor-admission-v1.md) — OS/container limits, Atto-managed budgets, actor capacity estimates, recoverable admission denial, supervisor overload policies, and static persistent-state growth analysis.

## Responsibility boundaries

- [atto-spec](https://github.com/atto-lang/atto-spec) owns normative language and runtime contracts.
- Atto compiler repositories own parsing, typing, ownership analysis, typed IR, and compiler integration.
- Atto runtime repositories own allocators, hierarchical memory accounting, actor admission, and enforcement.
- This repository owns the resource-growth analysis component and its analysis contracts.

The analyzer MUST consume ownership/alias facts from existing compiler analyses rather than reimplementing the borrow checker. Runtime enforcement MUST remain in the runtime; this repository does not implement a second allocator or actor manager.

## Related contracts and implementation work

- [Actor creation effect and spawn admission](https://github.com/atto-lang/atto-spec/blob/main/language/actor-spawns-effect-v1.md)
- [Rust runtime hierarchical payload budgets](https://github.com/atto-lang/atto-source.rs/pull/1663)
- [Rust runtime reservation and rollback](https://github.com/atto-lang/atto-source.rs/pull/1664)
- [Formal actor/process accounting model](https://github.com/atto-lang/atto-formal-verification/pull/21)

## Status

**Design target only.** No compiler integration, static analysis execution, runtime enforcement, or OS memory-adapter support is claimed yet.

Tracked by [issue #1](https://github.com/atto-lang/atto-resource-growth-analysis.rs/issues/1).
