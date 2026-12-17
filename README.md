# Atto Resource Growth Analysis

This repository will hold the Rust implementation and design contracts for Atto's static analysis of persistent-state growth and resource consumption.

The analyzer is distinct from ownership and borrow checking. It focuses on whether long-lived collections, actor state, mailboxes, tasks, and other retained structures can grow without a proven bound or an enforced runtime policy.

Canonical language semantics remain in [atto-spec](https://github.com/atto-lang/atto-spec). Runtime allocation, actor admission, and memory accounting remain owned by the relevant Atto runtime repositories.

The first design proposal is tracked in [issue #1](https://github.com/atto-lang/atto-resource-growth-analysis.rs/issues/1).

**Status:** design work; no compiler integration or runtime enforcement is claimed by this repository yet.
