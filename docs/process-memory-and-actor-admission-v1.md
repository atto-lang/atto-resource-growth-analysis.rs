# Process memory envelopes and actor admission v1

**Status:** DESIGN TARGET / PROPOSAL. No compiler, runtime, operating-system adapter, or backend support is claimed by this document.

**Scope:** Process-wide memory envelopes, actor admission, hierarchical resource budgets, and compiler analysis of unbounded persistent-state growth.

## 1. Responsibility boundaries

This design adds resource-growth analysis; it does not reimplement the borrow checker.

- **Borrow checking and ownership analysis** establish valid ownership, aliasing, and lifetime behavior.
- **Resource-growth analysis** asks whether reachable, long-lived state can grow without a proven bound or an enforced retention policy.
- **The Atto runtime** owns allocator accounting, process/supervisor/actor budgets, allocation admission, actor creation, and overload behavior.
- **The operating system or container manager** owns the actual process/container memory limit and physical-memory policy.
- **Atto Director / the host supervisor** may observe pressure, change an authorized allocation, shed work, restart actors, or recycle a process.

The analyzer in this repository consumes typed compiler information and produces resource-growth summaries and diagnostics. It MUST NOT become a second allocator, borrow checker, or actor admission implementation.

Canonical source and runtime contracts remain in their owning repositories:

- [Atto actor creation effect and spawn admission contract](https://github.com/atto-lang/atto-spec/blob/main/language/actor-spawns-effect-v1.md)
- [Atto runtime actor scheduling policy](https://github.com/atto-lang/atto-spec/blob/main/language/actor-scheduling-policy-v1.md)
- [Rust runtime hierarchical payload budget work](https://github.com/atto-lang/atto-source.rs/pull/1663)
- [Rust runtime reservation and rollback work](https://github.com/atto-lang/atto-source.rs/pull/1664)
- [Rust runtime slab-local logical charge work](https://github.com/atto-lang/atto-source.rs/pull/1645)
- [Formal actor/process memory accounting model](https://github.com/atto-lang/atto-formal-verification/pull/21)
- [LLVM actor slab pressure counterpart](https://github.com/atto-lang/atto-source.llvm/pull/1918)

This proposal complements those changes. It does not replace or supersede them.

## 2. The operating-system memory model

### 2.1 A process does not normally ask the OS for a larger RAM allowance

An ordinary process obtains memory by allocating through its allocator or requesting virtual-memory mappings. The allocator may reuse existing pages or request additional mappings from the operating system. Virtual address space can be reserved before all corresponding physical pages are resident; pages are commonly backed on demand as they are accessed.

There is no portable, unprivileged API by which an arbitrary process can increase its container or operating-system memory limit. A process can allocate within the envelope it has been given. An authorized external controller may be able to raise that envelope.

The distinction matters:

- **Virtual address space** is the process's addressable mapping range.
- **Committed/backed memory** describes memory for which the system has accepted a backing obligation, according to the operating system's model.
- **Resident memory** is the portion currently present in physical memory.
- **Container/job charge** is the memory accounted against the applicable isolation or resource-control boundary.
- **Atto-managed bytes** are the allocations and reservations the runtime can attribute to Atto actors, supervisors, tasks, and runtime services.

These quantities are related, but they are not interchangeable. A virtual-address-space limit is not automatically a physical-RAM limit, and RSS is not a complete or exact measure of all memory charged to a container.

### 2.2 Linux example: cgroup v2

When Atto runs inside a Linux cgroup v2, the runtime SHOULD discover the effective memory controller limits and accounting for the process's cgroup.

Relevant controls include:

- \`memory.max\`: hard cgroup memory limit.
- \`memory.high\`: pressure/throttling boundary; exceeding it causes reclaim pressure and throttling, not an immediate OOM kill.
- \`memory.current\`: current memory charged to the cgroup and descendants.
- \`memory.events\`: counters including high-limit events, max-limit events, OOM events, and OOM kills.
- \`memory.stat\`: breakdown of charged memory categories.

The kernel documents that reaching \`memory.max\` and failing to reclaim can put the cgroup into OOM handling; usage can temporarily exceed the limit in some circumstances. Therefore, Atto MUST NOT rely on an allocator call returning a clean error before the kernel may kill a process.

Linux overcommit policy also matters. Depending on \`vm.overcommit_memory\`, an allocation request may be accepted before the process later faults in and uses the pages. In particular, heuristic and always-overcommit modes do not provide a promise that every later page touch will succeed. Strict overcommit accounting is a different system-wide policy, not an Atto-local guarantee.

References:
- [Linux kernel: cgroup v2 memory controller](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Linux kernel: overcommit accounting](https://www.kernel.org/doc/html/latest/mm/overcommit-accounting.html)

### 2.3 Other operating systems

The runtime SHOULD use platform-specific resource adapters where a supported OS exposes a trustworthy limit and accounting scope. For example, Windows Job Objects expose process/job commit-memory limits and usage information.

If no trustworthy hard process limit is discoverable, Atto MUST use an explicit host-configured managed-memory ceiling for deterministic admission. It MAY also observe platform memory pressure, but it MUST NOT present a best-effort estimate of currently free machine RAM as a guaranteed process allowance.

The memory adapter MUST identify the scope it measured: process, job, container, cgroup, or host configuration. A limit for a group containing several processes MUST NOT be misreported as a limit owned exclusively by one Atto process.

Reference: [Microsoft: JOBOBJECT_EXTENDED_LIMIT_INFORMATION](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-jobobject_extended_limit_information).

## 3. Atto's managed-memory envelope

The OS/container limit is an outer safety boundary. Atto MUST establish a smaller internal budget so it can refuse work before the operating system reaches its failure boundary.

Let:

- \`H\` be the effective OS/container hard limit, when known.
- \`U\` be currently observed memory charge that is not already represented in Atto's own accounting (for example, native libraries, untracked FFI allocations, other processes in a shared cgroup, and other runtime overhead).
- \`S\` be safety headroom for measurement lag, allocator metadata, transient peaks, and emergency cleanup.
- \`C\` be the host-configured Atto managed-memory ceiling.

The initial managed ceiling is:

~~~text
managed_ceiling = min(C, max(0, H - U - S))
managed_available = managed_ceiling - managed_charged
~~~

When no hard limit is available, the host-configured ceiling is authoritative for Atto's own admission, but it cannot guarantee that unrelated system pressure will not cause OS allocation failure.

The runtime MUST keep the following concepts separate:

1. OS hard limit.
2. OS soft pressure boundary.
3. Observed OS/cgroup charge.
4. Atto managed-memory ceiling.
5. Atto memory currently charged.
6. Unallocated Atto headroom.
7. Emergency reserve unavailable to ordinary guest allocations.

The safety headroom and emergency reserve MUST NOT be counted as ordinary actor capacity. The runtime SHOULD refresh OS observations periodically and when the OS reports memory pressure. A decrease in available OS headroom MUST reduce new admission immediately; it MUST NOT revoke already valid references or falsify existing charges.

The runtime MUST define how shared allocations are charged. Moving an object between actors, supervisors, or ownership domains MUST update accounting atomically. A shared object MUST NOT be counted as independently reclaimable memory by every owner, and releasing one reference MUST NOT debit the charge while another valid owner still retains it.

## 4. Actor capacity is an admission calculation, not a fixed process constant

Atto actors are logical execution entities. Ordinary actors share scheduler carriers; creating an actor MUST NOT implicitly create one operating-system thread per actor. Actor count is therefore not simply process memory divided by OS thread-stack size.

An actor still consumes resources: its control block, actor state, private heap or arena metadata, mailbox capacity, task/frame state, timers, supervision metadata, and any explicitly dedicated resources.

### 4.1 Two reservation modes

An actor profile SHOULD distinguish:

- **Admission reservation:** the minimum charge required to create and start one actor, including its mandatory control/runtime state and any reserved initial mailbox/task capacity.
- **Growth ceiling:** the maximum additional Atto-managed memory the actor may consume over its lifetime.

These are deliberately different.

In an **elastic** profile, spawn reserves the admission reservation and later allocations compete for remaining supervisor/process budget. This supports high actor density, but it does not promise that every actor can grow to its full growth ceiling simultaneously.

In a **fully reserved** profile, spawn reserves the actor's entire declared memory ceiling. This consumes more budget up front, but provides a stronger guarantee that the actor can use that reserved amount later, subject to non-memory resources and allocator/platform constraints.

The runtime MUST NOT describe an elastic admission reservation as if the full growth ceiling had already been reserved.

### 4.2 Capacity calculation

For a uniform actor profile:

~~~text
available_for_admission =
  process_actor_pool_available
  - other_reserved_actor_capacity

estimated_new_actor_slots =
  floor(available_for_admission / actor_admission_reservation)
~~~

The actual admission count is the minimum of all applicable ceilings:

~~~text
admissible_new_actors = min(
  estimated_new_actor_slots,
  configured_process_actor_slots_remaining,
  supervisor_slots_remaining,
  tenant_slots_remaining,
  actor_type_slots_remaining,
  scheduler_and_mailbox_capacity_remaining
)
~~~

For fully reserved actors, use the actor's full reserved growth ceiling instead of its minimum admission reservation.

For heterogeneous actor types there is no single meaningful maximum actor count. Capacity depends on the mix of actor profiles, existing allocations, mailbox/task reservations, and future growth. The runtime SHOULD report capacity per profile, plus the configured hard live-actor limit.

### 4.3 Startup reporting

At startup, the runtime SHOULD print a capacity report. It MUST label memory-derived actor counts as estimates or reservation guarantees, not as a universal maximum.

Illustrative output:

~~~text
Atto Runtime resource envelope
  limit_source:                 cgroup-v2
  cgroup_hard_limit:             100 MiB
  cgroup_soft_limit:              88 MiB
  cgroup_current_charge:          28 MiB
  atto_managed_ceiling:            64 MiB
  atto_managed_charged:            16 MiB
  emergency_reserve:                8 MiB
  actor_pool_available:            40 MiB

  actor_profile: api_worker
    admission_reservation:        256 KiB
    elastic_estimated_slots:        160
    full_growth_reservation:         2 MiB
    fully_reserved_slots:             20

  process_live_actor_limit:       1000
  active_actors:                     12
  capacity_note: estimates assume the declared profile;
                 elastic actors compete for shared growth headroom
~~~

The example is illustrative, not a prescribed default. The report SHOULD also include the source and scope of each OS limit, unavailable/unknown measurements, the configured safety margin, and whether an actor estimate is based on minimum or full reservation.

The runtime MUST NOT promise that 160 elastic actors can all consume 2 MiB each when only 40 MiB is available. In that example, only 20 actors could have their full 2 MiB ceilings reserved simultaneously.

## 5. Actor creation and capacity exhaustion

The existing \`spawns\` contract already requires runtime authorization and resource checks, including maximum live actors, total memory, CPU allocation, mailbox slots, actor depth, and spawn rate/burst. It also specifies atomic reservation/registration and typed, catchable spawn failure. This proposal refines the process-memory accounting and capacity-reporting aspect; it does not introduce a second spawn permission or quota system.

Actor creation MUST follow an atomic admission transaction:

1. Validate the caller's spawn effect, authority, tenant, parent incarnation, and actor type.
2. Check hard live-actor and spawn-rate limits.
3. Reserve the actor's admission charge against the actor-type, supervisor, tenant, and process budgets.
4. Reserve configured mailbox/task/control-state capacity.
5. Allocate and initialize the actor's runtime state.
6. Register it with its parent/supervisor and commit the reservation.
7. Publish the ActorRef only after all required steps have succeeded.

If any step fails, all unpublished state and reservations MUST be rolled back exactly once. A partially initialized actor MUST NOT become externally visible.

### 5.1 Expected capacity exhaustion is not a panic

Atto MUST NOT panic merely because an application requested another actor after reaching a configured actor or memory budget.

The normal result MUST be a typed, catchable admission failure using the existing spawn-error contract. The error should preserve the resource domain (for example, process memory, supervisor memory, actor count, mailbox capacity, or tenant quota) without exposing another tenant's private state.

A panic is appropriate only for an internal invariant violation or unrecoverable runtime corruption, not an expected quota denial.

Default behavior when no capacity remains:

- Deny the new spawn and return the typed failure.
- Preserve all existing actors and their valid state.
- Emit a bounded diagnostic/metric and notify the configured supervisor.
- Do not enqueue unlimited spawn requests for later retry.

An application MAY select a bounded waiting/backpressure policy where the calling context can suspend safely. Any pending admission queue MUST itself have a capacity and a defined cancellation/timeout policy.

### 5.2 Supervisor overload policy

The supervisor MAY select an explicit policy for capacity pressure:

- **Reject:** return the typed denial immediately (recommended default).
- **Backpressure:** suspend or slow producers while waiting for a bounded amount of capacity.
- **Shed:** reject lower-priority work or stop admitting optional actors.
- **Evict/passivate:** retire idle actors or evict cache entries when their state can safely be discarded or persisted.
- **Scale out / request a grant:** ask an authorized external controller for more process/container capacity.
- **Recycle:** retire the process and start a replacement when memory cannot be reclaimed safely.

Automatic retries MUST be bounded and rate-limited. Restarting an actor does not create memory headroom until its prior incarnation has actually released or had its retained memory accounted as quarantined/unreclaimed. The supervisor MUST NOT count an actor as reclaimed merely because a stop request was sent.

For large keyed actor populations, the platform SHOULD prefer virtual/keyed actor identity with bounded active activation and passivation over eagerly keeping one heap and mailbox for every possible key.

## 6. Runtime allocations after actor creation

Every Atto-managed allocation MUST be charged to an accounting domain before it becomes visible to guest code.

The effective allocation limit is the minimum of the applicable actor, supervisor, tenant, and process budgets.

When a new allocation would exceed a hard budget:

1. The allocator/admission layer MUST refuse the allocation before publishing the new object.
2. The runtime MUST return a recoverable resource-exhaustion result where the operation's API permits recovery.
3. The runtime MUST preserve ownership and accounting invariants.
4. The supervisor MAY apply the configured overload policy.
5. Emergency reserve MAY be used only for bounded cleanup, shutdown, diagnostics, and required failure reporting; guest code MUST NOT treat it as ordinary heap.

If an allocation crosses an FFI/native boundary that the Atto allocator cannot account for, the host MUST either declare and charge an explicit external-allocation budget or mark the process envelope as unable to provide a complete managed-memory guarantee.

A runtime-managed ceiling is not a substitute for the OS limit. It is the layer intended to make expected capacity failures controllable before the OS reaches its OOM path.

## 7. How Atto obtains more capacity

Atto SHOULD NOT silently attempt to raise its own OS/container limit.

When pressure occurs, the runtime may:

1. Reclaim memory it owns and can safely release (bounded caches, expired entries, idle passivatable actors).
2. Apply backpressure or reject new work.
3. Ask Atto Director or another authorized host controller for a larger memory grant.
4. After the controller confirms a new OS/container limit, refresh the memory envelope and atomically increase the Atto managed ceiling within the new limit.
5. If no grant is available, continue under the existing ceiling or let the supervisor scale out/recycle the process.

On Linux cgroup v2, changing \`memory.max\` or \`memory.high\` is an operation on the cgroup control interface and requires appropriate authority; it is not a normal allocation request made by an unprivileged guest actor. A runtime MUST NOT assume that writing a larger value is permitted or that a requested grant has taken effect until it has read back the effective setting.

A process may successfully reserve virtual address space and still fail later when pages are committed, charged, or touched. It may also be killed by the OS/container OOM mechanism before a high-level allocation can return a catchable error. Therefore:

- Atto MUST enforce its own lower managed ceiling.
- Atto MUST reserve safety headroom.
- Atto MUST use fallible allocation paths for ordinary guest-controlled growth where supported.
- Atto MUST NOT claim that every OS-level OOM is catchable.
- Process recycling remains a last-resort recovery mechanism, not normal quota enforcement.

## 8. Static analysis: unbounded persistent-state growth

This repository's distinctive compiler responsibility is to detect growth that is memory-safe but potentially unbounded.

The analyzer SHOULD operate on typed control-flow/IR and interprocedural effect summaries, not on text-pattern matching. It SHOULD identify persistent roots such as actor fields, global/service state, long-lived task captures, and supervisor-owned state.

It SHOULD track at least:

- Collection cardinality growth and shrink effects.
- Retained byte-weight changes, where available.
- Nested collection/object-graph growth.
- Repeated mutation through loops, recursion, callbacks, and repeated message handlers.
- Mutation hidden behind helper functions and dynamic dispatch.
- Actor spawn and retirement effects.
- Mailbox enqueue/dequeue and outstanding task growth.
- Eviction, clear, expiration, and passivation behavior.
- Bounds derived from finite key domains, fixed capacities, bounded loops, and explicit resource contracts.

The analysis result for a resource should distinguish:

- **ProvenBound:** a static upper bound was established.
- **RuntimeBound:** a runtime-enforced limit exists, but the compiler cannot prove a static maximum.
- **MayGrowUnbounded:** a persistent growth path exists with no proven or enforced bound.
- **Unknown:** incomplete information prevents a useful conclusion.

A fixed initial collection capacity is not a bound. A time-to-live alone is not a hard capacity bound: a high insertion rate may accumulate many unexpired entries. A maximum entry count does not establish a byte bound if each value can itself retain unbounded data. A byte-budgeted cache SHOULD account for the transitive retained weight it owns, with explicit rules for shared objects.

The analyzer MUST understand operation semantics. For example, a map insertion may replace an existing key rather than increase cardinality; whether it can grow depends on the key domain and input. A finite enum key domain can establish a cardinality bound. An arbitrary string key domain generally cannot.

The analyzer SHOULD avoid warning on a temporary local collection whose lifetime ends before repeated work can retain it. It SHOULD prioritize a collection reachable from a persistent root and mutated along a path that can execute repeatedly.

### 8.1 Candidate diagnostics

| Code | Diagnostic | Meaning |
| --- | --- | --- |
| ATTO-RESOURCE-001 | Persistent collection may grow without bound | Long-lived map/list/set/heap collection has a repeated growth path and no bound |
| ATTO-RESOURCE-002 | Persistent byte weight is unbounded | Entry count may be bounded, but retained values/nested state have no byte bound |
| ATTO-RESOURCE-003 | Mailbox may grow without bound | Message production can outpace consumption with no capacity/backpressure contract |
| ATTO-RESOURCE-004 | Outstanding tasks may accumulate | Repeated task creation lacks bounded admission or structured completion |
| ATTO-RESOURCE-005 | Live actor population may grow without bound | Repeated spawn has no proven or runtime-enforced live-actor ceiling |
| ATTO-RESOURCE-006 | Persistent resource has unknown growth effect | A called function/external operation can mutate retained state but has no usable effect summary |
| ATTO-RESOURCE-007 | Runtime budget is inconsistent with declared profile | Static profile requirements exceed an enclosing actor/supervisor/process budget |

A warning SHOULD show the persistent root, growth operation, repeated call path, missing bound/policy, and a suggested remedy. Diagnostics MUST distinguish a proven violation of an enforced budget from a possible unbounded-growth risk.

### 8.2 Correctness by construction

The preferred remediation is a bounded abstraction whose runtime semantics enforce the declared policy:

- Bounded map/set/list/queue with maximum cardinality.
- Cache with both maximum entry count and maximum retained byte weight.
- Mailbox with explicit capacity and rejection/backpressure policy.
- Bounded task admission.
- Actor group/process live-actor quotas.
- Virtual actors with bounded active activation and safe passivation.

Compiler inference SHOULD eliminate warnings when a bound is proven, including finite key domains and statically bounded loops. An explicit unbounded declaration MAY be allowed in permissive profiles, but strict server/long-lived-process profiles SHOULD require an explicit justification or an enforced runtime bound for persistent mutable state.

Expiry/TTL, initial capacity, and average observed size MUST NOT be treated as hard bounds by themselves.

## 9. Analysis integration contract

The analyzer SHOULD consume a compiler-produced representation containing:

- Typed places/roots and their lifetime classes.
- Collection and resource operation identities.
- Interprocedural call/effect summaries.
- Loop/recursion/control-flow structure.
- Actor spawn/retire and mailbox/task effects.
- Static bounds and runtime-enforced resource contracts.
- Ownership/alias facts supplied by the existing compiler analyses.

It SHOULD produce machine-readable summaries for resource roots and source diagnostics with stable codes.

The analyzer MUST reuse ownership/alias facts from the compiler; it MUST NOT reimplement borrow checking or infer unsound ownership claims from source syntax.

The initial implementation can support conservative abstract bounds and a monotone data-flow/fixpoint analysis. It MUST report \`Unknown\` rather than fabricate a finite bound when external inputs, dynamic dispatch, or unmodelled native code prevent proof.

## 10. Verification and evidence

The conformance plan SHOULD test:

- Repeated map insertion with unbounded versus finite key domains.
- Replacement of an existing key without cardinality growth.
- Temporary local collections versus actor-persistent collections.
- Growth hidden in helper functions and callbacks.
- Bounded entry count with unbounded nested values.
- TTL without a maximum capacity.
- Bounded cache eviction by entry count and byte weight.
- Mailbox production faster than consumption.
- Unbounded task/actor creation and bounded admission.
- Supervisor/process/tenant budget exhaustion.
- Atomic spawn reservation rollback and no published reference on denial.
- Exact accounting through send/receive transfer, actor stop, retirement, and failed reclamation.
- Startup capacity estimates for elastic versus fully reserved actor profiles.
- OS limit discovery unavailable, changing, or shared with sibling processes.

The existing [formal actor/process accounting model](https://github.com/atto-lang/atto-formal-verification/pull/21) is the appropriate starting point for conservation and denial-stutter verification. Runtime allocator integration and OS adapter tests belong in their owning runtime repositories. This analyzer repository SHOULD test static growth summaries and diagnostic quality independently.

No source-only fixture, model-only result, or parser acceptance may be described as proof that a production runtime stays below an OS memory limit.

## 11. Non-goals and guarantees

This design does not claim that a general-purpose compiler can prove arbitrary programs have bounded memory consumption.

A compiler warning is not a replacement for runtime enforcement. Runtime budgets are not a replacement for the OS/container limit. An OS/container limit is not a substitute for predictable application-level overload behavior.

Atto's target is layered containment:

1. Compiler analysis identifies risky persistent growth.
2. Bounded data structures make common retention policies explicit.
3. Runtime budgets enforce actor, supervisor, tenant, and process ceilings.
4. Actor admission refuses new work before exhausting the process budget.
5. OS/container limits provide the final outer boundary.
6. The external supervisor can grant more capacity, scale out, or recycle the process if safe reclamation is not possible.
