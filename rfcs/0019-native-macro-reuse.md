# RFC 0019: Native compilation and reuse of procedural macros

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official (owner request, drafted with Codex) |
| Created | 2026-12-15 |
| Updated | 2026-12-15 |
| Area | compiler |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/21 |
| Decision | pending |
| Implementation | https://github.com/lang-gti-official/gti/pull/1074 |
| Supersedes | none |
| Superseded by | none |

## Summary

Compile a checked procedural macro and its reachable helpers to native code
for the machine running GTI. LLVM produces a host library, called a
**native image** here. GTI loads it into a reusable compiler worker and keeps a
private local copy for subsequent builds of the same macro program.
A developer editing a class list should pay for expanding that new input and
checking its result without rebuilding the parser that handles it.

The native image contains **the macro program**. Each execution gets fresh input,
source locations, bindings, tracked files and limits. GTI still checks the
generated expression in the caller. Existing macros keep their source and
package layout. The interpreter for GTI's verified mid-level intermediate
representation (MIR) remains the reference evaluator and handles programs
outside the native profile.

Use **one LLVM backend with two execution profiles**. Application code
and macro code should share lowering for ordinary computation. The
procedural profile supplies checked storage, resource accounting and
compiler services. [GTI PR 1074][prototype] is an opt-in experiment with
a different execution strategy. Its measurements motivate extracting shared
lowering before committing to a persistent image format.

## Motivation and goals

A procedural macro is a library program that runs while another program
compiles. A markup or stylesheet parser can do substantial work for each
invocation. There are three distinct opportunities to save time.

| What can be reused? | Example | Work saved on a hit |
| --- | --- | --- |
| A validated expansion | An unchanged invocation with valid dependencies | Running the macro |
| A prepared program | A new class list handled by the same parser | Some analysis and lowering, depending on the evidence available |
| A native image of that program, proposed here | The same parser handling distinct inputs across builds | Recompiling the parser or interpreting its body for each new input |

GTI already has the first two paths. At the [compiler baseline][baseline],
the frontend can stage a verified program, restore one across project builds,
and in eligible cases replay an imported expansion or rerun a fixed dependency
with new tokens. The [project regression][reuse-test] exercises caller and
helper edits, a damaged record and borrowing errors. A restored interpreter
program still runs through the [MIR evaluator][evaluator]. A native backend
that always reconstructed the complete program before checking its cache
would leave a major source of rebuild delay intact.

Glazier illustrates both costs. Its `tw!` and `view!` macros need the names
declared by the caller's theme and its imports. They can perform the same
parsing work on many different inputs. [RFC 0018][files] specifies a shared snapshot of
file bytes. A snapshot hit can still leave the macro parsing that CSS again.
The goal is to make each parse cheaper. A separate facility would be
needed to guarantee just one parse across invocations.

Success means faster **whole builds and edits** with equivalent expansions,
diagnostics and resource accounting. A useful implementation must also make
a fresh process cheap when the producer is unchanged.

## Non-goals

- A public plugin ABI, user-supplied host libraries or a way to call arbitrary
  host functions from a procedural macro.
- Changes to macro syntax, the default evaluation limits, ordinary
  `constexpr` evaluation or the ordering of macro expansion.
- Shared mutable state between invocations, a new memoization API, or a
  special compiler path for CSS or Glazier.
- Distribution of executable macro images through source packages, compiled
  library bundles or remote caches in the first version.

## Guide-level design

An existing token macro can run through either evaluator. This reduced
example follows [GTI's program reuse fixture][reuse-test].

```cpp
// macro.gti
export module sample_macros;
import std.syntax;

constexpr std::syntax::tokens selected(std::syntax::tokens input) {
  return std::syntax::slice(input, uint64_t(1), uint64_t(2));
}

export #macro(proc) std::syntax::expr select(std::syntax::tokens input) {
  return std::syntax::parse(selected(input));
}
```

```cpp
// main.gti
import "macro.gti";

int main() {
  int local = 13;
  return select!({local}) + 2;
}
```

The macro selects the first token inside the braces. On the first native
execution GTI compiles `select` and `selected` together. Editing the argument
to `{7}` can use the same code and produce a program returning 9. Editing it
to `{missing}` still produces a lookup error at the caller's identifier. The
artifact never stores what `local` meant in the first application.

### What a theme author would see

Suppose an application imports a component library's theme in `theme.css`.
It uses `tw!({"bg-primary"})` and `tw!({"text-primary"})`. The library
recognizes the name `primary` at compile time. The application can choose
the actual color at runtime. The following outcomes apply when other
dependencies are unchanged and the corresponding records are available.

| Edit | Native program | Expansion and caller |
| --- | --- | --- |
| Change one class list | Reuse the parser | Expand the changed invocation and check its output |
| Change an imported CSS file read during expansion | Reuse the parser | Invalidate expansions observing those bytes, even if only a value changed |
| Create an optional theme that was absent | Reuse the parser | Invalidate the recorded absence and read the new file |
| Change a parser helper or a compile-time constant baked into its code | Rebuild affected programs | Invalidate expansions that depended on the old program |
| Change a caller's binding without changing the written input | Reuse the parser if independent of that binding | Rebind and check any eligible replay in the new scope, otherwise expand again |
| Switch the running application's theme | No compiler activity | The theme provider supplies new values |

A `view!` accepting `std::syntax::source` still receives the captured source.
The library owns the markup grammar. GTI owns capture boundaries, syntax
construction and checking the returned GTI expression. Library authors
need no build script, host entry point or additional manifest entry.

## Semantic rules

1. **One language contract.** The frontend resolves the macro, determines
   its input kind and establishes which definitions are available at that
   point. Normal staging and verified dependency reuse remain authoritative.
   Native eligibility is a compiler decision made after those checks.
   Eligibility can change performance only.
2. **One closed program.** The compilation unit consists of the concrete
   entry and its required functions, constructors, destructors, lambdas,
   data and contracts. An incomplete helper follows the existing staging
   retry rules. A reachable operation without an equivalent lowering makes
   the unit ineligible. This includes unresolved indirect targets and
   unsupported representations. A runtime-only call on an untaken branch
   must keep the interpreter's lazy behavior. Use the interpreter for the
   whole unit if that distinction cannot be represented.
3. **Fresh invocation.** Each execution gets its own capture, syntax arena,
   bindings, transient storage and diagnostics. The enclosing expansion owns
   the shared budget. Multiple callers may share immutable code. A call
   cannot observe previous arguments, addresses, allocations or execution
   order through that code.
4. **Same target meaning.** Code runs on the build host. Integer widths,
   layout queries, selected configuration branches, checked arithmetic,
   text semantics and defined failures follow the requested GTI target.
   A native path must preserve the evaluator's storage identities, lifetimes,
   moves, alias checks, assignment and cleanup order. Unsupported differences
   select interpretation before execution.
5. **Same output contract.** An invocation returns either one checked syntax
   handle for sealing or a failure. The frontend validates and seals the
   expression in the current request, preserving caller and definition lookup,
   fresh bindings and source provenance. It applies normal type, access,
   ownership, borrowing and cleanup checks in the caller. A returned handle
   can never confer a successful semantic check.
6. **Same observations.** Queries for the caller, definition, dependencies,
   layouts and files go through compiler services. Each file observation,
   including an absence or directory listing, belongs to the invocation
   that made it. Nested expansion propagates observations to its parent.
   The build snapshot or editor overlay supplies the bytes. A warm image
   grants exactly the same access as a cold invocation.

### Budget and failure order

Keep the logical work of the checked program as the cost model. The existing
outer request, nested calls, staging, expansion replay, syntax construction
and materialization all consume their current charges. LLVM compilation,
artifact loading and transport consume host resources outside that logical
count. Cache warmth cannot change whether a program fits.

Derive charge points and source sites from verified MIR before native
optimization. Preserve their order relative to traps, calls, observable
operations, bulk copies and allocations. Consider a straight-line sequence
costing eight steps with five left. Rejecting the sequence at its entry
could hide an overflow at step three. A fast path may batch charges only
when it proves the same first failure and exact consumed work. Otherwise
use precise checks. Keep cancellation responsive during loops and bulk
operations, including worker requests.

A macro diagnostic, overflow, invalid borrow, panic or exhausted limit is
an evaluation outcome. Report the same code, primary location, related
locations and expansion trace as interpretation. A second attempt cannot
turn that outcome into success. Cancellation discards partial state, even
if a worker completes later.

## Compiler and tooling design

### Execution and reuse order

```text
resolve current invocation and capture its input
  ├─ valid expansion → rebind, charge and check in caller
  └─ expansion miss
       ├─ current producer proof + authenticated image → execute with fresh input
       └─ missing evidence
            └─ restore or prepare verified staged program
                 ├─ eligible → load matching image or compile once, then execute
                 └─ otherwise → interpret
       → validate result, seal syntax and check in caller
```

Here the **producer** is the macro definition and everything needed to
compile it. A **producer proof** is the validated record that these inputs
still describe the same checked program.

Use the existing expansion cache first. A build satisfied entirely by
expansion replay should start no worker and do no macro code generation.
On a miss, let the existing evidence for a fixed dependency identify a
previously admitted native program before reconstructing its bodies. This
fast path requires a current proof of the entire producer and a binding
from that proof to the exact native artifact. When the only way to establish
identity is to restage, do so and try the image cache again. The compiler
must be able to explain which work a hit actually saved.

### Ownership and backend boundary

| Owner | Responsibility |
| --- | --- |
| Frontend | Resolve the declaration and input grammar, decide availability and eligibility for semantic reuse, bind each request and publish its result |
| HIR and staged MIR | Select concrete helpers and produce verified operations, contracts, stable source identities, cleanup paths and logical costs |
| Compile-time lowering | Seal an immutable procedural program with its entry, operation inventory, target facts, diagnostics, costs and permitted service calls |
| LLVM | Lower that verified input for the host, preserve checked operations and emit a private entry point and a source-site map |
| Driver | Supply a host execution service, validate and publish artifacts, manage workers, resource bounds and cache eviction |
| CLI and LSP | Supply snapshots and cancellation, present the frontend's diagnostics and report reuse statistics |

[ADR 016][adr16] and [ADR 031][adr31] require a single verified input
for code generation. Extend that principle with a separate sealed
**procedural profile** in the lowering layer. The application backend keeps
its existing input and rejection rules. Its [coverage inventory][coverage]
currently excludes syntax operations. Only the procedural profile can lower
those operations to compiler services.

In particular, the [fixed-dependency replay path][evaluator] can restore a
private interpreter program without current failure metadata. That record
alone is insufficient for native emission. Producing an image requires
current, complete verification and sealing, including failure sites and
the transitive operation inventory. Verification includes all potential
callees, including paths the input used to create the image never exercised.
A later load can rely on authenticated evidence of that admission while
its dependencies still validate. The emitter receives no AST, live semantic model, mutable
frontend pointers or alternate source of language meaning.

The driver supplies the execution service through a compiler-owned interface
alongside the existing staged-program store. This permits expansion while the
application is still being analyzed. The frontend can run with an interpreter
alone. It never needs to link the application, load a project plugin or invoke
a second build recursively. Both `gti check` and `gti build` use this
interface. Neither needs a target executable to expand a macro.

### Shared LLVM lowering and profile boundaries

The [application path][app-entry] admits a verified `LoweredProgram` and
creates a [session][app-session] with application layouts, calling conventions
and runtime facilities. A macro can run during semantic analysis, before
that program exists. The [application body emitter][app-body] assumes those
facilities even for simple functions. Its rejection of procedural syntax
must remain in force.

The [phase-one emitter][jit] solved that ordering problem by generating
host control flow directly from staged MIR. It binds an [evaluator
callback][callbacks] for every instruction and terminator. Even a branch
asks the evaluator which edge to take. For some integer operations the
evaluator prepares operands and calls a generated overflow-checked kernel.
This preserves the reference execution machinery, but also retains its
value representation, lookup costs and [per-call frames][frames]. Extending
this emitter independently would give each new GTI operation two LLVM
implementations to maintain.

Extract shared emitters **inside the existing LLVM backend**. Each profile
admits its own verified input and supplies the facts the emitter needs.
Keep application program ownership in the application session. A procedural
session owns its sealed program for the lifetime of emission. Share code
for constructing LLVM IR, never mutable IR objects across sessions.

| Area | Common implementation | Procedural policy |
| --- | --- | --- |
| Session and emission | Target initialization, module construction, verification and compatible object emission | Generate for the build host, keep GTI target facts explicit and expose only private entries |
| Scalar operations | Typed constants, conversions, comparisons, checked arithmetic and compatible floating-point operations | Preserve GTI widths, rounding, failure order and source sites. Use a checked service when equivalence is unavailable |
| Control flow and values | Block and successor handling, scalar locals, SSA values, branches, switches and direct calls | Pass the request context, preserve charges, depth and cancellation, and use a private calling convention |
| Storage and cleanup | Projection logic, field operations, constructor and destructor calls where representations agree | Preserve abstract storage identity, bounds, liveness, loans, moves and ordered cleanup. Keep checked handles where physical addresses are insufficient |
| Optimization | Reuse passes whose preconditions hold in both profiles | Preserve observable charge points and failures. Verify the final set of external references |

Start with [checked arithmetic][app-scalar]. Give the common emitter typed
LLVM operands and the verified operation. The application routes overflow
to its failure continuation. A macro reports the same failure at the
recorded source site with the exact work consumed. On success the next
operation can consume an LLVM value directly. For an ordinary scalar loop,
keep the induction variable and accumulator in generated code and call a
known helper directly. Budget and depth checks still apply. Converting
every intermediate value to an evaluator `ConstantValue` defeats this path.

Keep syntax handles, hygiene, tracked reads, target queries, cancellation
and located diagnostics behind the procedural contract. Where explicit
checks suffice, emit them inline. Resource checks must remain observable
in the order specified under [budget and failure order](#budget-and-failure-order).
Never substitute unrestricted host memory, the application's allocator
or its ambient runtime imports for checked compile-time operations.

For each new MIR operation, record the application and procedural dispositions
in the backend coverage inventory. Require an explicit choice of shared
lowering, a justified profile-specific operation or rejection. Test the two
profiles together where semantics coincide. Retire the prototype's duplicate
arithmetic and control-flow emission as shared lowering takes over. The MIR
interpreter remains an independent reference.

### Host execution

The [prototype][jit] embeds the addresses of live MIR descriptors and
service functions in its JIT module. They expire with the evaluation or
process. Reuse requires stable descriptor indices, a versioned service table
and fresh request bindings. Never serialize those addresses or retain
pointers into a previous frontend snapshot.

Use LLVM to emit a host object on demand and link it into a private,
versioned image. Load it in a compiler-owned worker process started lazily
and reused across requests. Begin with a single worker per compiler process.
Keep the image resident within a bounded cache. Only immutable program data
can survive a request. The frontend expands any invocations produced by a
result after the worker returns it. A synchronous service query must never
wait on another request to the same occupied worker. Keep dependencies that
require reentrant evaluation on the interpreter path until the scheduler can
suspend and resume the outer request. This choice trades process and transport costs for
the ability to discard a failed worker without losing a long-lived editor.

Use a versioned request protocol with bounded lengths, request identities
and typed handles. Batch the input capture and return the result as a
bounded syntax graph with provenance. Run pure token traversal, builders,
text operations and checked temporary storage locally in the worker using
the same GTI implementations and charging rules as the interpreter. Avoid
a process round trip for every token or byte. Route operations needing
current package or target facts to the parent through a narrow service
interface. The parent resolves handles against that live request, accounts
for observations and validates the result graph before publication.

The image entry receives only a request context and typed arguments.
Its service table covers the admitted operations, including checked memory
and syntax operations, tracked reads, layout queries, limit checks,
cancellation and located failures. Compiler-supplied support code may
provide ordinary low-level operations such as copying bytes. Inventory
and validate every generated external reference, including optimizer-added
helpers, against the private support contract. Keep compilation, linking
and loading independent of the application's link flags and libraries.

### Cache identities and invalidation

Keep three records with distinct lifetimes. The following lists define the
minimum information required for reuse. An implementation can invalidate
more conservatively when evidence is unavailable.

| Record | Identity and validation |
| --- | --- |
| Producer proof | Stable package and declaration identity, input form, concrete instantiations, transitive source and helper dependencies, resolved imports and configuration, trusted intrinsic identities, checked types and effects, target facts, staged cost, failure metadata and verified program digest |
| Native image | Producer digest, procedural profile and cost-model versions, host triple, CPU features and ABI, application target profile, compiler and LLVM build identities, code generation options, worker protocol and support-library identity |
| Expansion | Current expansion identity and input, producer identity, relevant limits, syntax origins and lookup context under existing portability rules, plus the complete set of validated external observations |

For a fast producer hit, revalidate a complete dependency manifest against
the current source graph and toolchain, including implementation peers and
configuration that could alter resolution. Use a conservative source closure
when a precise dependency proof is unavailable. Bind its digest, entry and
recorded staging cost to the admitted image. A path back into editable
application code disables a fixed-dependency shortcut unless those inputs
are covered too. Session-local symbol numbers cannot serve as persistent
identities.

Invocation tokens, theme bytes read during execution and caller locations
are request data. They cannot be baked into an image reusable across those
changes. An input consumed during *staging* to specialize the program
belongs in the producer proof, even if another read of that file also
occurs at expansion time. Changing a limit rechecks the request against
the current limit. If code generation specialized on that limit, invalidate
the image too.

Store images under driver control in a private, versioned local cache.
Bind the artifact contents, manifest, entry and producer proof together
using locally authenticated provenance. An untrusted project's matching
file name, digest or package archive cannot establish that provenance.
Validate the exact bytes that become executable and prevent substitution
between verification and loading. Publish atomically only after successful
verification and the owning compilation's normal publication checks.
Concurrent requests share one build per identity within a process.
Concurrent processes may duplicate work, but readers can observe only a
complete valid record. A failed writer leaves any previous valid entry
usable. Bound resident code, disk bytes, record size and concurrent builds.
Evict inactive entries without invalidating live calls.

### Tooling and observability

Give development and verification builds four selectable policies. Names
below describe behavior, with final CLI spelling open for review.

- **Interpret** uses the reference engine for executions.
- **Prefer native** selects an eligible image and explains any fallback in
  verbose output. Start with this mode opt-in.
- **Force native** requires native execution on every expansion miss.
  Diagnose an unsupported operation or unavailable image generation
  explicitly. Disable expansion replay when testing actual execution.
- **Compare** runs both engines against the same immutable inputs in
  isolated request state. Bypass expansion hits for the comparison, compare
  the normalized results and publish the interpreter result once on
  agreement. Debit only one request against the enclosing budget.
  A mismatch fails validation. Tests that require native execution must fail
  when the native path was skipped.

Start with persistent image reuse in cache-enabled project builds, runs
and tests. Direct compilation, `gti check` and the editor may share code in
memory within their respective sessions. Keep their initial image stores
process-local. Honor `--no-cache` by bypassing persistent reads and writes.
An already prepared program may still serve multiple invocations in one
compilation. A test-only cold mode also clears process-local state.

Extend the existing [frontend counters][lsp] with native compilations,
loads, resident hits, executions, fallback reasons and phase timings.
Distinguish staging, restoring MIR, authenticating an image, loading it,
executing it and checking the emitted expression. Include peak worker and
compiler memory separately. Normal diagnostics must remain independent of
which engine ran.

The editor uses the same evaluator with its current unsaved buffers and
generation identifiers. A stale generation cannot publish syntax, cache
observations or diagnostics into a new one. Keep editor native execution
opt-in until cancellation, lifecycle and latency gates pass. Formatting,
highlighting and syntax discovery require no native execution. Debug info
for generated application code retains its existing source locations.

## Compatibility and migration

[RFC 0001][macros] chose verified interpretation for the initial procedural
profile, citing host ABI, bootstrapping, isolation, reproducibility and
failure containment. This proposal revisits the execution mechanism while
retaining its semantic boundary. It adds a compiler-private artifact format.
The application ABI, source syntax and macro authoring API stay stable.

Prior compiler caches remain subject to their existing readers. Incompatible
images cause a miss. Existing projects work with an interpreter-only
toolchain, including hosts where native loading is unavailable. During
bootstrap the interpreter can execute every macro needed to build the host
support. A package cannot require a particular execution engine.

## Safety and correctness

A verified source program is necessary but insufficient evidence for
executing a cached host binary. Compiler admission, the trusted lowering,
the image loader and the request interface each have a separate obligation.

- Admit only closed calls and compiler services available to the procedural
  profile. Preserve its restrictions on ambient filesystem access, clocks,
  environment, network, foreign calls, process creation and threads. An
  `unsafe` block cannot grant a new compile-time capability. The [tracked-input
  contract][files] determines which package files may be observed.
- Source checks alone do not establish equivalence for native pointer and
  arithmetic operations. Use checked representations or runtime helpers
  where the evaluator tracks provenance, liveness, initialization or bounds.
  LLVM assumptions must follow proven GTI facts. Preserve failures before
  an invalid host operation can occur.
- Reject stale, foreign, wrong-kind and out-of-range handles. Only the sealed
  syntax and its validated source mapping can survive. Drop transient values
  in the specified order on all language-defined exits. Release all request
  storage on cancellation or worker loss.
- Treat missing, corrupt, incompatible or unauthenticated records as
  misses **before loading**. If the worker is unavailable before a request starts,
  prefer-native mode selects the interpreter. A cache write failure may
  prevent reuse but cannot change a successful evaluation. Prefer-native
  mode interprets valid programs outside the supported native subset.
  An invalid GTI program follows the ordinary diagnostic path regardless
  of cache contents.
- After admission, a native code generation defect, worker crash, invalid
  response or engine disagreement is a compiler failure. Discard the request,
  quarantine the implicated image and report the stage and macro location.
  Never publish a partial expansion
  or silently turn a detected miscompile into a successful build.

A separate process contains many failures. It does not by itself enforce
the language's I/O restrictions. The closed operation set and support
interface enforce those rules for correctly compiled code. The compiler,
its trusted local installation and local account remain in the trust base.
Platform sandboxing is a further defense to evaluate before enabling the
worker by default in the editor.

## Performance and resource costs

An expansion hit should cost validation, rebinding and caller checking.
A resident image adds execution and request transport on an expansion miss.
A fresh process also pays for proof validation, worker startup and image
loading. A cold native build adds lowering, LLVM code generation and linking.
Those costs may outweigh the benefit for a small or rarely used macro.

For a fixed workload, native execution breaks even when the time saved over
all actual executions exceeds the extra preparation, validation, loading
and transport time. Count invocations that execute after expansion reuse.
A count of call sites alone cannot predict the saving.

### Phase-one evidence and its limits

[GTI PR 1074][prototype] reports a pair of uncached builds of Glazier
`553ed1e`'s Tailwind utilities test target at GTI `e1983e66b`. Both modes
passed all 90 tests and charged identical work for each of 522 expansions.
The interpreter build took 15.50 s, including 1.83 s executing macros.
Forced native took 508.14 s, including 490.17 s compiling 522 images and
2.45 s executing them. Those are single target builds. The image count
measures compilations, not distinct programs. Reuse addresses compilation
cost. Even eliminating it entirely would leave the execution cost to address.

A separate local profiling experiment used [GTI `a36fd4c66`][profile-head],
a Release build on a macOS arm64 Mac mini with LLVM 23.1.2. Each pair
alternated the unmodified and instrumented compilers in forced native mode.
Both produced identical application MIR, step counts, native entry counts
and arithmetic kernel counts. Times below are median execution times.
The last column is the median fraction of samples in evaluator callbacks
within a trial, with the observed range in parentheses.

| Workload | Pairs | Unmodified | Instrumented | Evaluator share |
| --- | ---: | ---: | ---: | ---: |
| Integer helper, 30,000 loop iterations | 9 | 19.38 ms | 20.03 ms | 95.5% (95.0–95.7%) |
| One Glazier `tw!` class list | 7 | 12.44 ms | 12.45 ms | 94.7% (88.8–95.1%) |
| 16 distinct Glazier `tw!` calls together | 2 | 69.34 ms | 62.73 ms | 89.5% (88.2–90.7%) |

The first two workloads follow the [PR's benchmark inputs][prototype].
The third takes every 17th `tw!` expression starting with the first of 259
in Glazier's `packages/tailwind/tests/utilities.gti`. It is a sample of
inputs, separate from the full target build.

A second thread collected 196,752 samples of the innermost active region
at randomized intervals of approximately 0.6–3.4 microseconds. The service
share includes `step` and `edge` and their callees, suspending that attribution
while generated helpers or arithmetic kernels ran. Timings exclude staging,
compilation, teardown, result sealing and caller checking. A finer
breakdown on the two Glazier workloads attributed about 24–26% of
execution to invocation and frame management and about 2.5–2.6% to
`executeSyntax` (seven trials and one trial respectively). These separate
estimates overlap the callback totals.
They exclude syntax work outside that function.

Sampling perturbs execution. The callback share includes required language
work and places no lower bound on the possible speedup. Measure absolute
time and allocations as well as the fraction of execution in services.

### Measurement plan

Use the current interpreter with all normal reuse enabled as the baseline.
Run paired, interleaved trials of the same compiler revision, target, limits,
sources and cache seeds. Distinguish an empty cache, a new process with warm
disk state, and repeated invocations in a live process. Include a run with
expansion reuse disabled in both engines to isolate execution cost, then
repeat with production settings to establish the user-visible result.

| Workload | What it tests |
| --- | --- |
| One tiny `select!`, then a project with no procedural macros | Fixed overhead and lazy startup |
| Distinct `tw!` inputs over one theme and imported themes | Parser throughput and reuse of a single image |
| Glazier `view!` body edit, class edit, theme edit, helper edit and no-op rebuild | Staging, invalidation, rebinding and edit-to-diagnostic latency |
| A source grammar unrelated to CSS and an allocation-heavy syntax generator | Generality, temporary storage, joins and service-call cost |
| The same inputs in a clean editor, a warm editor and a cancelled edit | Overlay visibility, resident memory and time to the first correct diagnostic |

Record revision, host, target, jobs, number of distinct programs, actual
executions, cache hits and their reasons. Report distributions of wall and
CPU time, allocations, compiler and worker peak memory, disk footprint,
emitted application size and runtime. Time the first expansion separately
from subsequent ones. Publish the raw trials and variability. A timing for
preparing one macro and a per-invocation estimate from another workload
cannot be combined into a speedup claim.

Default enablement requires a reproducible end-to-end improvement on both
the many-input workload and changed-input rebuilds, with a measured cold
break-even point. Report any regressions on tiny, unchanged or editor
workloads before choosing a default. If compile cost dominates, keep that
case interpreted until a measured selection policy improves it. Native
macro machinery must add no target runtime dependency, execution, allocation
or code to the application.

## Alternatives and tradeoffs

| Option | What it buys | Remaining cost or obligation |
| --- | --- | --- |
| Keep improving staged MIR and expansion reuse | Smallest change when preparation dominates | Fresh, distinct inputs still run in the interpreter |
| Optimize the interpreter or add bulk primitives | Benefits ordinary constant evaluation too | New fast operations need precise accounting and coverage, general library loops still dispatch |
| Share parsed constants across invocations | Can remove repeated theme parsing entirely | Requires stable values, tracked invalidation and a decision about logical charges. Helps less with unique work |
| Prioritize caching the phase-one code | Avoids recompilation after rebinding the services and descriptors | Retains evaluator work on every instruction and ties the cache to a temporary representation |
| Grow a separate macro LLVM backend | Isolates the initial implementation | Duplicates operation lowering, optimizer fixes and coverage as the language evolves |
| Pass staged MIR straight to the application emitter | Appears to reuse all lowering | Requires unavailable application facts and risks admitting runtime capabilities during compilation |
| Compile in memory for each process | Avoids persistent executable storage | Repeats code generation on each command-line build |
| Load arbitrary native plugins in the compiler | Familiar host toolchain and direct calls | Gives up the closed operation set and puts plugin faults inside the compiler |
| Cache compiler-produced native images in a worker | Reuses code across calls and processes while preserving a narrow interface | Adds a host backend profile, a trusted cache, packaging and process overhead |

Raising a step limit changes which evaluations fit. It saves no execution
work. The owner can decide that policy independently.

## Unresolved questions

1. **Cold selection.** On which workloads should the compiler emit an
   image immediately, wait for repeated execution, or use only a warm hit?
   Use measured break-even data before selecting a production heuristic.
2. **Image granularity.** Start with one concrete entry and its helper
   closure. Should entries such as `tw!` and `view!` share compiled helpers
   when duplication is large enough to justify coupled invalidation?
3. **Host integration.** Which private object format, loading mechanism and
   worker restrictions satisfy deployment and editor requirements on each
   supported host? Demonstrate authenticated loading from an installed
   toolchain and document the local trust assumptions before rollout.
4. **Resource policy.** What resident and disk limits, worker lifetime and
   diagnostic-latency thresholds should the CLI and editor adopt? Which
   controls and counters should be stable user-facing options?
5. **Shared lowering boundary.** Which value and storage representations
   allow direct helper calls without losing provenance, exact failure order
   or accounting? Use scalar loops and a parser with temporary allocations
   to test the boundary before stabilizing the image ABI.

These choices can be prototyped independently. None can relax the semantic,
observation or publication rules above.

## Implementation plan

### Phase 1 — Establish execution and a baseline

[GTI PR 1074][prototype] demonstrates invocation-local LLVM ORC execution
in the compiler process. It uses verified staged MIR, keeps interpretation
as the default and includes a [differential fixture][differential]. This
experiment provides the baseline above. It lacks shared application lowering,
a reusable image and worker isolation.

### Phase 2A — Share ordinary LLVM lowering

Extract the common operations described [above](#shared-llvm-lowering-and-profile-boundaries)
before stabilizing the artifact format. Begin with checked scalar operations,
locals, branches and direct helper calls. Keep the existing checked services
available for representations that need them.

**Exit criteria.** Show that a macro calls a scalar helper directly
and the helper loop keeps its values and control flow in LLVM without
per-operation evaluator dispatch. Check generated IR and actual execution. Differentially
test both profiles where applicable, including overflow versus exhaustion,
cancellation, recursion, cleanup and failure locations. Preserve the full
interpreter-compatible macro corpus under forced native execution. Rerun
the paired measurements, show fewer service calls and lower absolute time
in evaluator services on the helper and representative parser, and report
total execution time and application-code regressions. Compare against the phase-one
execution strategy with identical inputs and expansion reuse disabled.
A reduced percentage alone cannot establish improvement.

### Phase 2B — Reuse the native program

Introduce relocatable bindings and bounded in-process reuse first. Then add
driver-owned authenticated artifacts and fast producer lookup. Exercise
persistent loading in controlled validation before exposing it in production.

**Exit criteria.** With expansion reuse disabled, demonstrate one compilation
per distinct eligible program while resident, including concurrent callers.
Record producer identities on Glazier so the expected count is independently
checkable. Show zero recompilations and no redundant full staging in a new
process given a valid image and complete producer proof, even after changing
invocation tokens. With expansion reuse enabled, a valid expansion hit must
perform zero executions. Test invalidation, damaged records, publication
races, eviction and fresh bindings against the rules below.

### Phase 3 — Validate isolation, performance and deployment

Optimize remaining checked storage and service costs. Package and exercise
the worker and matching support code before enabling persistent native
execution for users. Keep token traversal and temporary work local to the
worker. Validate the installed CLI and editor separately on both supported
hosts, including worker loss, cancellation and tracked inputs. Publish
cold, resident and cross-process results against the interpreter. Retain
the interpreter default until the [measurement criteria](#measurement-plan)
are met and an explicit default decision is made.

Implementation tracking belongs in GTI after a decision. Coordinate with
[the staged evaluation roadmap][plan], [verified macro program reuse][reuse-pr]
and [tracked file input][files-pr]. This proposal can start with token
macros independently of the file-input implementation.

## Validation and release criteria

Use the same source corpus with the interpreter, forced native execution,
warm artifact loading and expansion replay where eligible. Record which
path actually ran. Compare syntax structure and spelling, source mapping,
binding relationships modulo fresh IDs, diagnostics, file observations,
logical charges and final execution. Also compare both engines against
explicit expected outcomes so agreement alone cannot bless a shared defect.

- **Language.** Cover token and raw source inputs, interpolation, nested
  expansions, same-spelled bindings in different scopes, move-only values,
  destructors, invalid borrows and malformed generated expressions. Compare
  exact evaluation counts and cleanup order on normal and failing paths.
- **Limits and failures.** Exercise one below, exactly at and one above
  each applicable limit, including a limit crossing inside a bulk operation.
  Test overflow before exhaustion, panic locations, cancellation, a failed
  worker and malformed responses. Confirm that warm executions and nested
  calls cannot reset accounting.
- **Reuse.** In separate processes change the caller, input grammar, helper,
  configuration, compiler build, host features and target independently.
  Cover corrupted, incomplete, swapped and concurrently published records,
  a reader during eviction and cache-disabled builds. Prove one native
  compilation for repeated eligible calls, zero recompilations on a valid
  persistent hit and zero executions on a valid expansion hit.
- **Files and tooling.** Exercise two packages with identically named
  themes, transitive imports, missing files becoming present, directory
  changes where supported, unsaved edits and an obsolete editor response.
  Check source spans in the relevant file and the invoking source.
- **Platforms and delivery.** Exercise the installed compiler on macOS arm64
  and Linux x64. Include a host/target mismatch with target-sensitive
  layout and arithmetic, using interpretation for unsupported pairs.
  Check that a build lacking the native service still works. Inspect the
  application for leaked macro symbols or support libraries. Meet the
  performance criteria above before default enablement.

Update GTI's procedural semantics, backend admission, driver cache,
diagnostics and LSP documentation alongside the implementation. Link
implementation and validation records here as they land. Release validation
follows the compiler repository's policy.

## Decision record

Draft for discussion. The owner requested a proposal for native compilation
and reuse on 2026-12-15. The same day's review of [the prototype][prototype]
moved shared LLVM lowering ahead of image reuse in the proposed sequence.
Design approval, production rollout and any default change remain open.

## References

- [RFC 0001, procedural macros][macros] records the initial interpreter
  choice and the host integration concerns this design revisits.
- [RFC 0018, tracked file input][files] defines snapshots, observations,
  package access and the separate question of persisting parsed values.
- [Input-addressed compilation proposal](https://github.com/lang-gti-official/rfcs/pull/17)
  and [shared incremental frontend proposal](https://github.com/lang-gti-official/rfcs/pull/18)
  discuss related invalidation and snapshot boundaries.
- [GTI issue 251](https://github.com/lang-gti-official/gti/issues/251) and
  [the compile-time roadmap][plan] provide the original macro motivation and
  the staged evaluation direction.
- [ADR 001][adr1], [ADR 016][adr16] and [ADR 031][adr31] define semantic
  authority, the sealed input rule and LLVM admission. [ADR 012][adr12]
  supplies the performance evidence policy.
- [Macro request interface][request], [staged program][staged],
  [MIR execution and replay][evaluator], [driver reuse][driver] and
  [LLVM coverage][coverage] identify the current implementation boundaries.
- [Implementation limits][limits] and [editor reuse][lsp] describe accounting
  and snapshot behavior. [Program reuse][reuse-test], [caller scope][scopes]
  and [overflow diagnostics][overflow] provide initial regression cases.
- [GTI PR 1059][reuse-pr] concerns interpreter program reuse. [GTI PR 1051][files-pr]
  tracks the file-input implementation. Each is a separate work item.

[prototype]: https://github.com/lang-gti-official/gti/pull/1074
[profile-head]: https://github.com/lang-gti-official/gti/tree/a36fd4c66df443faa6148bae224d68497d16f689
[app-entry]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm_backend.cpp#L265-L307
[app-session]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/session.h#L84-L100
[app-body]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/body.cpp#L224-L280
[app-scalar]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/scalar.cpp#L571-L640
[jit]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/llvm/native_macro.cpp#L38-L146
[callbacks]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/mir_constant_evaluator.cpp#L4059-L4107
[frames]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/src/compiler/mir_constant_evaluator.cpp#L3857-L3879
[differential]: https://github.com/lang-gti-official/gti/blob/a36fd4c66df443faa6148bae224d68497d16f689/tests/project/native_macros/compare.py
[baseline]: https://github.com/lang-gti-official/gti/tree/909c28035234a55f1e269d8ba54ba686d945d3ca
[macros]: 0001-procedural-macros.md
[files]: 0018-macro-file-input.md
[reuse-pr]: https://github.com/lang-gti-official/gti/pull/1059
[files-pr]: https://github.com/lang-gti-official/gti/pull/1051
[plan]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/docs/plans/implementation-sequence.md#l-const-01-remaining-bounded-compile-time-programming
[adr1]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/docs/decisions/001-frontend-semantic-authority.md
[adr12]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/docs/decisions/012-outcome-first-systems-readiness.md#runtime-performance-requirement-2026-10-09
[adr16]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/docs/decisions/016-single-lowered-backend-input.md
[adr31]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/docs/decisions/031-native-llvm-backend-foundation.md
[request]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/include/gti/mir_procedural.h
[staged]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/src/compiler/staged_mir_program.h
[evaluator]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/src/compiler/mir_constant_evaluator.cpp#L4490
[driver]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/docs/architecture/build-and-driver.md#L1060
[coverage]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/src/compiler/llvm/coverage.def#L386
[limits]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/docs/language/static-semantics.md#3112-implementation-limits
[lsp]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/docs/architecture/lsp.md#L1078
[reuse-test]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/tests/project/procedural_macro_program_reuse/test.transcript
[scopes]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/tests/ui/macros/procedural_syntax/portable_reuse_scopes.gti
[overflow]: https://github.com/lang-gti-official/gti/blob/909c28035234a55f1e269d8ba54ba686d945d3ca/tests/ui/macros/procedural_syntax/execution_integer_overflow.gti
