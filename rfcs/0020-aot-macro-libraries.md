# RFC 0020: Ahead-of-time host libraries for procedural macros

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official (owner request, drafted with Codex) |
| Created | 2026-12-15 |
| Updated | 2026-12-15 |
| Area | compiler |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/22 |
| Decision | pending |
| Implementation | none |
| Supersedes | none |
| Superseded by | none |

## Summary

Compile each needed procedural macro and its reachable helpers into a
private native library for the machine running GTI. The compiler creates
the compilation unit automatically from verified program facts. Authors
keep writing `#macro(proc)` in ordinary GTI modules. They add no package,
build target, host entry point or export list.

Use the production LLVM backend for both application and procedural code.
A restricted profile controls which operations are legal, how the macro
receives compiler services and how failures reach the caller. Emit an object
and link the library before its first execution. A worker can then call the
same entry with many inputs, including in later builds.

[Draft RFC 0019][prior] describes native execution and reuse. This companion
proposal asks for a specific implementation decision. Make the production
object pipeline the sole native code generator for macros, define the
internal host unit below, and retire the experimental ORC emitter once
parity is proven. Keep the interpreter as the reference and initial default.
The proposals remain independently reviewable.

## Motivation and goals

A library such as Glazier has a parser in ordinary GTI code. Editing a
class list changes what the parser should read. Ideally the compiler can
load the parser it already built and run it on that new input.

The [earlier ORC experiment][prototype] demonstrates native control flow.
Its [emitter][jit] creates a fresh LLVM ORC JIT for each execution and
binds live MIR descriptors and evaluator functions into the generated
code. Even a branch asks the evaluator which successor to take. On a
cache miss, that design pays both compilation and per-operation costs.

There are two independent problems to solve.

| Cost | Evidence from the prototype | Design response |
| --- | --- | --- |
| Repeated compilation | In a Glazier Tailwind test build, LLVM spent 490.17 s generating 522 images. The trace counts executions, not distinct implementations. | Build a library once per verified identity and reuse it across inputs and eligible builds. |
| Execution through evaluator services | In [three sampled workloads][measurements], the median share of execution inside evaluator callbacks ranged from 89.5% to 95.5%, excluding compilation. | Keep ordinary computation in production-generated machine code. Cross the service boundary for operations that require it. |

Caching the current instruction callbacks would address only the first
cost. Growing a second emitter to optimize those callbacks would duplicate
GTI arithmetic, calls, storage and control flow. New language work should
have one production LLVM implementation for each ordinary operation.

### What to adopt from Rust

Rust builds a [proc-macro crate for the compiler host][rust-linkage].
[Cargo][cargo] distinguishes host and target builds. The current compiler
[loads a host library][rust-load] and calls a registered macro through
[a compiler bridge][rust-expand]. Adopt that division of work. Keep the
library format private to the toolchain.

The [Rust Reference][rust-macros] also describes separate macro crates,
access to compiler resources including files, and the possibility of an
endless loop hanging compilation. GTI can infer the producer boundary
itself. Retain GTI's source capture, caller and definition contexts, work
limits and [tracked input contract][files].

## Non-goals

- New user-declared macro packages, source syntax, public plugin APIs or
  changes to when a macro definition is visible.
- Host execution of arbitrary application code, user-selected native
  libraries, or native compilation of ordinary `constexpr` requests.
- A persistent cache of address-bound ORC modules, remote executable
  caches or distribution of host binaries in GTI packages.
- Reusing mutable parser state, invocation handles or parsed themes.
  Reusing a program still requires it to process changed inputs.
- A default engine change, a guaranteed speedup, or special handling of
  CSS, Glazier or any other client.

## Guide-level design

This reduced example uses the existing [procedural test fixture][fixture].

```cpp
// library.gti
export module library;
import std.syntax;

constexpr int shift(int input) {
    mut int value = -3;
    for (mut int i = 0; i < input; i++) value = value + 2;
    return value * 3 - 4;
}

export #macro(proc) std::syntax::expr choose(std::syntax::tokens input) {
    auto span = std::syntax::location(input, 1u64, 2u64);
    if (shift(3) != 5) return std::syntax::fail(span, "bad arithmetic");
    if (std::syntax::size(input) != 3u64)
        return std::syntax::fail(span, "expected one token");
    return std::syntax::parse(std::syntax::slice(input, 1u64, 2u64));
}
```

```cpp
// main.gti
import "library.gti";

int main() {
    int local = 13;
    return choose!({local}) + choose!({7});
}
```

On a cold native build, compile `choose`, the private `shift` helper and
their required support into one host unit. Run the entry twice with fresh
inputs. The application returns 20. Changing the second argument to `{8}`
uses the same library and returns 21. Changing it to `{missing}` still
reports an undefined name in the caller. Editing `shift` invalidates the
library even though its signature and both invocations are unchanged.

Macros accepting `std::syntax::source` still receive raw source and the
current interpolation information. Their authors retain ownership of the
input grammar. The compiler validates and checks every returned expression
in the current caller.

## Semantic rules

1. **One checked program.** Name resolution, access, generic selection,
   effects, ownership and macro eligibility remain frontend decisions.
   HIR selects the concrete implementations. Verified MIR supplies control
   flow, calls, borrows, failure sites, moves and cleanup. Every engine
   consumes those decisions. No body is reconstructed from source text.
2. **Same target semantics.** Execute on the compiler host. Preserve the
   application's selected configuration, integer widths, layout queries,
   alignment, floating-point behavior and defined failures. An incompatible
   representation needs checked emulation or an explicit native eligibility
   failure. Never answer a target query from the host's pointer size.
3. **Same evaluation order.** Preserve declaration availability, pending
   helper retries, lazy branches and diagnostics. An unexecuted path must
   not acquire a new user-visible failure. A disallowed call on a lazy
   path may lower to a located failure if reached. It cannot become an
   executable import.
4. **Fresh request.** Each invocation owns its syntax, identities, temporary
   storage and observations. Only immutable code and verified constants
   can be shared. Preserve the caller's remaining logical budget, including
   nested expansion and work already performed during staging.
5. **Same result.** Return one sealable expression or a located failure.
   Preserve source spelling, lookup contexts, hygiene and related locations.
   Validate and rebind the result, then apply the ordinary semantic checks
   in the caller, including on an expansion cache hit.

## Compiler and tooling design

### Extract an internal unit on demand

```text
Resolve invocation and capture input
  ├─ Valid expansion → rebind, charge and check in caller
  └─ Expansion miss
       ├─ Current producer proof and valid library → load or use resident entry
       └─ Insufficient evidence → stage and verify the required closure
            ├─ Matching verified library → load or use resident entry
            └─ Library miss → production LLVM → host object → private library
       → execute with fresh request → validate result → check in caller
```

Ahead-of-time (AOT) here means the host library is complete before its
first invocation. Compilation can wait until an expansion actually needs
it. An unused macro or a valid expansion replay should require no native
code generation, linker invocation or worker startup.

Start at [the existing staging request][staging]. It already supplies a
concrete function, substitution, storage dependencies and pending body
needs. Preserve the frontend's retry and cycle handling. Do not recursively
run a package build while the consumer is being analyzed.

After [whole-program staging verification][verified], produce an immutable
internal unit with the following information.

- The concrete entry and input grammar, resolved helper instances,
  constructors, destructors, lambdas, constants, storage and cleanup plans.
- All possible call targets, including branches the first input skips.
  A target with no closed, permitted representation blocks native admission.
- The verified pre-optimization MIR, source and failure mappings, logical
  charge points, effects and allowed service inventory.
- Stable producer identities and dependency evidence, application target
  facts, host execution requirements and the profile version.

Start with one concrete entry and its transitive closure. Recursive helpers
belong in the same unit. A helper used at runtime can also be compiled into
the application under the application ABI. No host entry, support code or
library dependency may leak into the application. Defer grouping unrelated
entries until measurements justify coupling their invalidation.

### One production LLVM pipeline

Extend the [sealed lowering contract][builder] with a procedural profile.
The application still requires its completed `LoweredProgram`. During
macro expansion the consumer is incomplete. The procedural builder seals
only its verified closure and supplies all facts needed by that profile.
LLVM receives exactly one verified input per emission, with no AST,
mutable semantic model or assumed application startup plan. A restored
interpreter program lacking current failure metadata must be restaged or
covered by an equivalent complete proof.

| Component | Reuse | Required change |
| --- | --- | --- |
| [Reachability][roots] and [admission][admission] | Existing concrete MIR edges, cleanup requirements and coverage machinery | Root at the macro entry, omit application startup and classify permitted services. Keep the application rejection of procedural operations. |
| [Body emission][body] and [scalar operations][scalar] | Blocks, SSA values, conversions, checked arithmetic, comparisons, loops, direct calls and compatible optimization passes | Supply the request context, ordered checks and a located failure continuation. Keep ordinary intermediates in generated code. |
| [Storage][places], calls and lifetimes | Verified projections, constructor selection, cleanup edges and physical layouts where equivalent | Use checked handles and temporary storage wherever native addresses would lose provenance, bounds or lifetime information. |
| [Target machine][machine] and [object writer][object] | LLVM initialization, position-independent machine code, module verification and object emission | Select the compiler host explicitly. Carry the requested GTI target separately. |
| [Linking and publication][link] | Object staging, platform linker invocation, export controls and immutable generations | Use a private link plan and approved support code. Exclude application dependencies, manifest exports and project linker flags. |

The [test-only selected-body emitter][subset] shows how a chosen set of
bodies can use the ordinary emitter. It assumes a complete application
session. Extract the reusable mechanism without enabling that test path
in shipped tools.

The existing [public embedding contract][embedding] requires infallible
exports. A macro needs a failure channel for overflow, invalid syntax,
exhaustion and other defined outcomes. Give the internal unit its own
entry and failure contract. A unit with no module storage must work
without synthetic globals or a dummy application entry point.

### Private interface and worker

Export a versioned entry table keyed by stable macro identity. The driver
checks the library's identity and interface version before admitting it.
An entry takes a request context and a typed input handle. It returns a
status and a typed result or failure record. No C++ object layout, raw
frontend pointer, cross-library exception or public ABI is promised.

Use the existing [syntax API][syntax] and [arena semantics][arena].
Handles carry a request identity, generation, category and checked index.
Transfer tokens or source, spans and context mappings to the worker in a
batch. Keep local token traversal, builders, parsing, text operations and
temporary allocations inside the worker. An ordinary GTI helper call
uses a direct call or inlining. Neither instructions nor individual tokens
require an interprocess round trip.

The parent answers queries requiring the current source graph, target or
tracked input snapshot. The worker returns a bounded syntax graph with
source mappings and binding information, observed dependencies, charges
and diagnostics. The parent validates all references and assigns fresh
identities before publication. Nested expansions share the parent's
budget. Schedule them after the worker returns or suspend the request
explicitly. Never wait on a worker already occupied by the waiting request.

The CLI and language server supply the same compiler-owned execution
interface. Use the editor's unsaved overlay and generation for observations.
A cancelled or obsolete request cannot publish artifacts, results or
diagnostics into the next generation. Formatting and highlighting require
no host library. Preserve application debug locations and macro expansion
traces independently of the execution engine.

### What is cached

Keep three kinds of evidence separate. The compiler must explain which
work each hit saved.

| Record | Identity and validity | Work avoided |
| --- | --- | --- |
| Producer proof | Stable declaration and package identity, concrete instances, transitive helpers, constants, source and import resolution, grammar, configuration, intrinsic contracts, target facts, verified program digest, costs and failure sites | Full staging when the current dependency proof is complete |
| Native library | Producer digest, host triple, CPU features and ABI, target profile, compiler and LLVM builds, codegen options, support library, worker protocol and cost model | Emission and linking. A resident hit also avoids loading |
| Expansion | Producer, current input, relevant limits, portable origin and binding information and all validated observations | Execution, with logical charges replayed and caller checks retained |

Revalidate the complete producer before a fast hit. If proof is incomplete,
restage and try the library key again. A session-local symbol number or a
matching signature cannot identify the program. Baked-in inputs belong to
the producer. Runtime arguments and caller-specific handles must stay out
of the library. A new limit is enforced on every request and invalidates
code only if that code specialized on it.

For example, changing a class list runs the old parser on new tokens.
Editing a theme read during expansion invalidates results observing it.
Changing an imported file used to specialize a helper invalidates the
producer too. Under [RFC 0018][files], validate package identity, relative
path and the observed content, absence, error or listing against one
snapshot. Propagate nested observations. Reading cached bytes still costs
the specified work.

Use a bounded resident cache with one compilation in flight per identity
per process. A private, versioned driver cache can hold libraries across
builds. Publish complete generations atomically after verification and
normal build publication checks. Concurrent writers may duplicate work
but cannot expose partial generations. Evict only inactive entries. Honor
`--no-cache` for persistent storage and provide a validation mode that
also starts with empty resident state.

## Compatibility and migration

[RFC 0001][macros] describes the interpreter-first approach. Keep that
engine for bootstrap, differential testing, unsupported hosts and normal
fallback. Preserve the source and package contracts of existing macros.
No programmer chooses a host ABI or names an implementation library.

Validate three policies independently. Interpretation uses the reference
engine. Prefer-native may interpret before execution when support is
unavailable. Forced native must diagnose any unavailable or unsupported
path and must never silently interpret. Tests measuring execution must
disable expansion replay separately. After execution starts, report its
outcome once. A failed native execution cannot be retried as an interpreted
success.

Keep the ORC prototype only as a temporary comparison point. Its live
descriptor addresses have no persistent representation. Avoid introducing
an ORC-specific cache or promising compatibility with prototype images.
Retiring ORC and enabling native execution by default are separate decisions.

## Safety and correctness

### Preserve the first failure

Derive step charges, source sites and depth changes from verified MIR
before optimization. Native code can use inline counters. It must account
for calls, recursion, allocations, bulk operations, syntax, tracked reads
and cleanup, including after inlining. Keep cancellation responsive.
Physical timeouts can contain a stuck worker but cannot define a language
step limit.

Suppose a block costs eight steps, five remain and step three overflows.
A single check that rejects the block at entry reports the wrong failure.
Batch only when the remaining work and all observable exits are proven
equivalent. Otherwise execute precise checks. Validate this at every
supported optimization level. Prevent LLVM poison, invalid host accesses
and unchecked assumptions from preceding GTI failure checks.

### Bound authority and lifetime

- Admit only the verified operation set. Reject ambient filesystem access,
  clocks, environment, network, threads, foreign calls and unapproved
  imports. An unsafe block cannot add compile-time capabilities.
- Preserve initialization, movement, borrow origins, liveness, alignment,
  bounds, destruction and cleanup order. A pointer into the target program
  or an expired request is never a host address. Reject stale or mistyped
  handles. Release all temporary storage on cancellation or worker loss.
- Check external references after optimization and linking, including
  compiler-generated support calls, initialization and cleanup. Load
  only authenticated, compiler-produced artifacts. Bind the manifest,
  producer, entry table and exact executable bytes together. Prevent
  substitution between verification and loading. A project-supplied file
  or digest alone grants no execution authority.
- Treat corrupt, incomplete or incompatible records as misses before
  loading. A crash, invalid response or engine disagreement is a compiler
  failure. Discard the result, quarantine the implicated generation and
  report the macro and failing stage. Worker isolation contains faults.
  The operation inventory and checked services enforce the language rules.

## Performance and resource costs

The [prototype benchmark][prototype] used Glazier `553ed1e` and GTI
`e1983e66b` on macOS arm64. Both uncached Tailwind utilities builds passed
90 tests. The interpreter took 15.50 s including 1.83 s of execution.
Forced native took 508.14 s including 490.17 s of compilation and 2.45 s
of execution. These are single test-target runs. The [callback samples][measurements]
used a later revision and different inputs. They include required work
inside services. Neither experiment predicts an AOT speedup.

A separate local feasibility check at [GTI a36fd4c66][head] found that
the application backend emitted checked integer operations for the
arithmetic helper above with a runtime argument. A public library wrapper
around it was rejected with `GTI-B0003`. An infallible selector in a
library with initialized module storage built and returned correct values
across two host processes. The storage-free variant failed a planned-body
definition check. Its cause remains open. These experiments tested ordinary
application and [embedding machinery][embedding-test] only.

Track host compilation, optimization, linking, loading, worker startup,
transport, execution, sealing and caller checking separately. Count
distinct producer identities, actual compilations, executions, service
calls, allocations, compiler and worker peak memory, resident and disk
bytes, output size and application runtime. Include time to first correct
editor diagnostic. A cold command can lose to interpretation even when the
library runs faster.

Compare paired, interleaved trials at the same revision, inputs, targets,
limits and cache seeds. Publish raw trials and variability. Run once with
expansion replay disabled to isolate execution and again with normal reuse
to measure user-visible build and edit times. Include tiny macros, no
macros, an allocation-heavy generator, an unrelated source grammar and
Glazier. Report cold break-even and regressions. Require reproducible
end-to-end improvement on many-input builds and changed-input rebuilds
before recommending a new default.

## Alternatives and tradeoffs

| Approach | Benefit | Cost |
| --- | --- | --- |
| Keep interpretation and improve prepared program reuse | Low startup cost and mature diagnostics | Distinct inputs still pay interpreter dispatch |
| Cache the prototype's generated code | Avoids repeated generation after addresses are rebound | Preserves per-instruction callbacks and couples reuse to a temporary representation |
| Expand the specialized emitter | Can optimize individual hot operations | Duplicates LLVM lowering, failure handling and regression work |
| Feed production-generated IR to a JIT | Shares lowering and can avoid a system link | Requires a JIT lifecycle, relocation and persistent object loading policy |
| Require Rust-style macro packages | Gives the build system an explicit producer boundary | Changes GTI package organization and forces authors to separate helpers |
| Extract host libraries automatically | Existing ergonomics, ordinary native code and reusable artifacts | Requires verified closure extraction, host linking, a restricted ABI and worker deployment |

## Unresolved questions

- Which representation proofs allow direct storage and calls for aggregates
  and borrowed values, and where are checked handles necessary?
- When should multiple entries share helpers in one library, given the
  resulting broader invalidation and longer cold build?
- Which loader and authentication mechanism can verify the exact library
  used on each supported platform? What restrictions and restart policy
  should apply to a long-lived editor worker?
- How much resident code, disk space and compilation concurrency should
  each host allow? When should a cold invocation stay interpreted?

## Implementation plan

The phases below cover GTI's Rust-style host libraries. The earlier ORC
experiment supplies a baseline. It does not count as an implementation
phase of this proposal. Track progress and evidence in the GTI repository
alongside [verified program reuse][reuse-pr], [tracked file input][files-pr]
and the [compile-time roadmap][plan].

Each phase builds on the preceding exit checks. Publish implementation
checkpoints and keep the implementation PR in draft during development.
If a later change invalidates an earlier result, repeat the affected
checks. [Phase 8](#phase-8-acceptance-for-integration) is the decision
to submit the complete implementation for integration.

### Phase 1. Extract a verified host unit

Have the existing staging path produce an immutable unit for a demanded
macro. Include concrete helpers, constants, cleanup, source mappings,
failure sites, charges and dependency evidence. Use the interpreter as
the first consumer. Record the selected entry and closure so tests can
distinguish identical producers from different invocations.

**Exit when** the [two-file example](#guide-level-design) works without
manifest changes and yields the same unit for different arguments.
A private helper edit must change its identity. Cover generic instances,
recursion, deferred definitions, cycles and untaken paths. Unused macros
must cause no host compilation.

### Phase 2. Emit a host library through production LLVM

Add procedural admission and explicit host roots to the existing lowering
pipeline. Use shared body, scalar and cleanup emission, a private calling
convention and a restricted link plan. Start with a scalar helper whose
argument varies at runtime so constant folding cannot hide the work.

**Exit when** a controlled host loads the library and calls that helper
with multiple inputs, including a checked failure. Prove it works without
module storage, synthetic globals, an application entry or user exports.
Inspect IR and execution traces for native scalar operations, direct calls
or inlining, and zero per-instruction evaluator dispatch in the helper loop.
The application profile must still reject procedural operations.

### Phase 3. Run a complete macro through the worker

Connect the host entry to a compiler-owned worker, a versioned service
interface and the existing syntax arena. Carry fresh typed handles, spans,
bindings, budgets and diagnostics across the boundary. Validate and seal
the returned syntax before checking it in the caller. Enable forced AOT
for this first end-to-end test with expansion replay disabled.

**Exit when** the worker executes both calls in the example and the
application returns 20. Changing `{7}` to `{8}` must produce 21. Replacing
it with `{missing}` must report the caller's undefined name. Verify actual
library entry, distinct request identities and zero interpreter or ORC
fallbacks. Reject stale handles and malformed replies. Kill a worker
during a request and confirm that no partial result is published.

### Phase 4. Establish semantic and safety parity

Extend the production profile across the interpreter-compatible operation
set. Exercise raw source, syntax construction, nested calls, checked
storage, allocation, moves, destruction, tracked reads and cancellation.
Preserve the first failure and all logical charges through optimization.
Keep the existing interpreter as the independent comparison engine.

**Exit when** the language and resource cases in the
[validation criteria](#validation-and-release-criteria) pass under forced
AOT with replay disabled. Include the procedural corpus, an unrelated
parser and the [complete Agency and Glazier validation](#agency-and-glazier).
Check diagnostics, observations and cleanup against explicit expectations
as well as the interpreter.
An unexplained mismatch, skipped native entry or silent fallback blocks
progress.

### Phase 5. Reuse resident libraries

Keep immutable libraries resident under a bounded policy. Coordinate
concurrent requests for the same identity, isolate all per-call state
and evict only inactive generations. Instrument compilations, loads,
resident hits, executions and evictions separately.

**Exit when** distinct inputs for one producer compile once while
resident, even with concurrent callers. Every expansion miss must enter
the correct library with fresh state. Repeat the Glazier workload with
replay disabled and compare the compilation count with the independently
recorded producer identities and evictions. A valid expansion hit must
start no worker and execute no macro.

### Phase 6. Reuse authenticated artifacts across builds

Persist the verified producer proof and private host library. Validate
both before loading, publish generations atomically and keep expansion
observations separate. Exercise independent compiler processes, cold
starts, concurrent writers and disabled caches.

**Exit when** the following cases have observable, reproducible outcomes.
Assume unchanged dependencies and available records except for the edit
specified in each row.

| Scenario | Required evidence |
| --- | --- |
| New process, changed tokens, complete producer proof | Load the existing library, execute with fresh input, no recompilation or redundant full staging |
| Unchanged invocation and observations | Rebind and charge the expansion, zero host compilations, loads or executions |
| Theme read during expansion changes | Rerun affected expansions with the same library |
| Helper body or baked input changes | Reject the old producer and rebuild affected code |
| Incompatible host, compiler or service ABI | Reject the incompatible artifact before loading |
| Damaged or swapped library, interrupted publication | Never execute unverified bytes. Preserve any previous valid generation |
| Persistent caching disabled | No persistent reads or writes. Repeated calls may still share resident code |

### Phase 7. Validate the replacement and retire the JIT

Collect the [paired performance evidence](#performance-and-resource-costs)
and check installed CLI and editor behavior on both supported hosts.
Compare with the pinned prototype before removing the specialized emitter.
Once parity holds, remove its address-bound interface and any ORC linkage
used solely by that path. Keep the interpreter available and selected by
default.

**Exit when** the final candidate passes the applicable validation matrix
again without the prototype. Prove that forced AOT cannot reach the old
JIT and that interpreter-only bootstrap still works. Document measured
cold and warm costs, regressions, remaining limitations and the rollback
path. Update compiler, driver, diagnostic and editor documentation.

### Phase 8. Acceptance for integration

Review the **complete Rust-style procedural macro implementation** at the
exact GTI commit proposed for integration. This is a go/no-go decision
on the implementation PR. Link the evidence for each item in that PR.

- [ ] **Architecture.** Existing macro sources and manifests work unchanged.
  Production LLVM emits the host libraries. The specialized JIT is retired,
  and the application carries no macro-only entry or runtime dependency.
- [ ] **Agency and Glazier.** Repeat the [full workload checks](#agency-and-glazier)
  on the exact candidate. Link the Agency build result, Glazier test
  inventory and results, and reconciled native execution traces.
- [ ] **Correctness.** The forced AOT corpus proves native entry with
  zero fallbacks. No outstanding discrepancy remains in
  expansions, diagnostics, cleanup, safety, budgets or tracked dependencies.
- [ ] **Reuse and isolation.** All resident and cross-process reuse checks
  from phases 5 and 6 pass. Corruption, worker loss, cancellation and stale
  editor generations cannot publish invalid results.
- [ ] **Delivery.** Record the source and toolchain revisions, focused
  validation commands and results, platform evidence, installed-tool checks
  and documentation changes. Record the applicable system-level checks
  with `verify` and identify the checks owned by integration CI.
- [ ] **Performance.** Publish the paired measurements and explain any
  regressions. Confirm the interpreter remains the default. Changing the
  default requires the separate performance decision described above.

**If any item fails or lacks evidence**, keep the implementation PR in
draft, name the failed criterion and return to the responsible phase.
Revalidate the corrected candidate before reconsidering submission.

**When every item passes**, record acceptance for submission on the GTI
implementation PR and use the [GTI integration workflow][integration] to
submit the verified revision with `finish`. Record the PR, commit and
handoff state. Required CI and merge-queue checks still
govern landing. Submission does not mark this RFC accepted, change the
default engine or certify a release.

## Validation and release criteria

Use these checks throughout the phases and link the results from the
[acceptance checklist](#phase-8-acceptance-for-integration). Run the
focused checks required for submission under the GTI repository's policy.
The merge queue validates the integration candidate and post-integration
CI runs full validation.

- Run every interpreter-compatible procedural fixture through forced AOT
  with expansion replay disabled and no fallback. Record the engine and
  entry actually used. Include token and raw-source inputs, nested calls,
  private helpers, repeated bindings, moves, destructors and malformed
  output. Compare against explicit expectations and the interpreter.
- Compare syntax, source mapping, binding relationships modulo fresh IDs,
  exact diagnostics and related locations, observations, charges, cleanup,
  application MIR and runtime results. Test limits just below, at and
  above the boundary, including overflow before exhaustion and recursion
  after inlining. Measure absolute evaluator service time and call counts
  against the prototype on the same scalar and parser workloads.
- Exercise a cold build, changed arguments within one process, changed
  arguments in a second process, unchanged replay and disabled caches.
  Require no redundant full staging on a complete producer hit. Change
  helper bodies, imports, baked constants, compiler, host ABI, application
  target, budget and service versions independently. Test transitive file
  edits, missing files appearing, listings and unsaved overlays.
- Test corrupt and swapped artifacts, interrupted and concurrent writers,
  eviction during live calls, stale handles, obsolete editor requests and
  a terminated worker. Verify that none publishes stale results.
- Validate installed tools on macOS arm64 and Linux x64. Include a
  host/target mismatch, missing host tooling and interpreter-only bootstrap.
  Check that target executables contain no macro entry, host support
  dependency or macro-only initialization. Update the architecture,
  driver, tooling and diagnostic documentation before rollout.

### Agency and Glazier

Phase 4 and final integration acceptance both require the following proof.
Record the compiler, application, framework and dependency revisions, host,
target, commands and logs. Use unmodified sources and manifests. Start from
clean project outputs, force AOT in every compiler process and disable
expansion replay throughout the build, including dependencies.

- Build Agency through route generation, compilation and linking. Verify
  that the build produces the application executable. A semantic check or
  a reduced example cannot establish this.
- Discover, build and run the entire applicable Glazier test suite, including
  the framework, UI, packages and separately registered integration tests.
  Every applicable test must pass. Match results to the test inventory.
  Run platform-specific tests on their supported hosts and document any
  platform exclusions. Missing prerequisites, unsupported macro operations,
  omitted tests and unexplained skips block acceptance.
- Cover `tw!`, `themed!`, `ui!`, `view!` and `eager_view!`. Supplement
  the full workloads with focused cases if a named macro is absent. Keep
  the evidence for those cases separate from the full runs.

Record each procedural invocation at the caller, including nested calls,
and match its request identity and producer to an actual native library
entry and outcome in the worker. Report counts by workload and macro.
Every dispatched invocation must be accounted for, with zero expansion
replays, interpreter executions, ORC executions or fallbacks. Missing
traces or unmatched requests block acceptance. A helper running natively
while the interpreter runs the macro body fails this check.

Run the interpreter comparison separately on the same inputs. Ordinary
`constexpr` evaluation remains permitted. Measure normal cache reuse in
separate runs so a cache hit cannot stand in for proof of native execution.

## Decision record

Draft requested on 2026-12-15 following review of the ORC experiment.
No design decision has been made. [RFC 0019][prior] remains a separate
draft. This proposal makes the AOT route and JIT retirement explicit
without changing that proposal's status.

## References

- [RFC 0001][macros] defines the procedural macro model. [RFC 0018][files]
  specifies the file observation contract. [RFC 0019][prior] records the
  earlier execution and reuse design and [profiling methodology][measurements].
- [ADR 016][adr16] and [ADR 031][adr31] establish the single verified input
  and LLVM boundaries. [ADR 012][adr12] describes performance expectations.
- [GTI PR 1074][prototype] contains the experimental emitter and benchmark
  report. [The differential fixture][comparison] compares MIR, errors and
  logical steps. [GTI PR 1059][reuse-pr] and [GTI PR 1051][files-pr] cover
  related work with separate implementation status.
- [Rust procedural macros][rust-macros], [linkage][rust-linkage],
  [Cargo's cache][cargo], [rustc loading][rust-load] and
  [the expansion bridge][rust-expand] provide the comparison with Rust.

[macros]: 0001-procedural-macros.md
[files]: 0018-macro-file-input.md
[prior]: https://github.com/lang-gti-official/rfcs/pull/21
[measurements]: https://github.com/lang-gti-official/rfcs/blob/02c06e88143bd730db144be167ae3754a43d863d/rfcs/0019-native-macro-reuse.md#phase-one-evidence-and-its-limits
[prototype]: https://github.com/lang-gti-official/gti/pull/1074
[reuse-pr]: https://github.com/lang-gti-official/gti/pull/1059
[files-pr]: https://github.com/lang-gti-official/gti/pull/1051
[head]: https://github.com/lang-gti-official/gti/tree/a36fd4c66df443faa6148bae224d68497d16f689
[integration]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/docs/architecture/agent-workflow.md#integration-and-validation
[plan]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/docs/plans/implementation-sequence.md#l-const-01-remaining-bounded-compile-time-programming
[adr16]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/docs/decisions/016-single-lowered-backend-input.md
[adr31]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/docs/decisions/031-native-llvm-backend-foundation.md
[adr12]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/docs/decisions/012-outcome-first-systems-readiness.md#runtime-performance-requirement-2026-10-09
[fixture]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/tests/project/native_macros/library.gti
[comparison]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/tests/project/native_macros/compare.py
[staging]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/semantic_constexpr.cpp#L1676-L1763
[verified]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/mir_constant_evaluator.cpp#L4685-L4756
[jit]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/native_macro.cpp#L91-L193
[builder]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/lowered_program_builder.cpp#L2044-L2126
[roots]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/reachability.cpp#L213-L227
[admission]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/admission.cpp#L6815-L6896
[body]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/body.cpp#L224-L283
[scalar]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/scalar.cpp#L571-L641
[places]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/places.h#L16
[machine]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/session.cpp#L447-L489
[object]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/session.cpp#L1050-L1061
[link]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/driver/embedding_library.cpp#L125-L170
[subset]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/body.cpp#L4565-L4595
[embedding]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/embedding.cpp#L15-L45
[embedding-test]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/tests/llvm_embedding_project_test.py
[syntax]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/stdlib/std/syntax.gti
[arena]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/include/gti/procedural_syntax.h#L28-L115
[rust-linkage]: https://doc.rust-lang.org/reference/linkage.html
[cargo]: https://doc.rust-lang.org/cargo/reference/build-cache.html
[rust-macros]: https://doc.rust-lang.org/reference/procedural-macros.html
[rust-load]: https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_metadata/creader.rs.html#767-768
[rust-expand]: https://github.com/rust-lang/rust/blob/main/compiler/rustc_expand/src/proc_macro.rs#L30-L51
