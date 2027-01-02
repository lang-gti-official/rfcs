# RFC 0026: Incremental compilation across environments, generated declarations and tracked outputs

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official (with Codex) |
| Created | 2027-01-02 |
| Updated | 2027-01-02 |
| Area | compiler |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/28 |
| Decision | pending |
| Implementation | none |
| Supersedes | none |
| Superseded by | none |

## Summary

Make incremental behavior part of the design of [compilation environments][r22],
[function contracts][r23], [declaration generation][r24] and [tracked outputs][r25].
A change to a service implementation should leave the desktop binding alone.
Changing an exported layout should reuse the checked executable. Changing an
action's contract must reach every affected consumer, including the editor.

**Proposed merge condition.** Before enabling these paths by default, require each
to identify its inputs, the answers its consumers use, the conditions for safe
reuse and a fresh comparison that measures work skipped. Keep the compiler
experiment on [GTI #1765][experiment] pending separate owner approval.

For a quick review, start with the [edit examples](#guide-level-design),
[precedents](#precedents-and-choices), [delivery phases](#implementation-plan)
and [acceptance tests](#validation-and-release-criteria).

This extends the [accepted input-addressed function design][functions] and the
[shared frontend proposal][shared]. It adds no language syntax. The unit of
reuse can be a checked interface, a generator invocation, a verified body, an
object, an executable or a set of files. It depends on the question being asked.

## Motivation and goals

### Where the experiment spends time

At [2ee71b723][head] a valid whole-target hit can skip generation after tracked
input discovery. An edit can lose much more work than it changes.

| Existing path | Why it matters |
| --- | --- |
| [Compilation input preparation][prepare] calls [project generation planning][plan] before target lookup. | Destination and peer interface analysis can run even on a whole-target hit. The driver combines code and output registrations into one generation identity. |
| [The application reuse check][admission] requires an empty generation identity. [The object relink path][relink] excludes tracked outputs. | A target with a generator loses checked application reuse. A change to data alone can send it through compilation and linking again. |
| [Discovery][contracts] has a semantic key separate from display origins. [Declaration invocation][invoke] builds a synthetic call and enters an isolated frontend. | A stable interface is available, but an application edit can still incur the isolated call. The invocation includes more than a function name or signature. |
| [Tracked producers][outputs] run after checking. [Restoration][receipt] couples a cache hit to the current publication. | That coupling protects readers from mixed products. It also makes a missing export a reason to miss an otherwise usable executable. |

A local run of the [sensor benchmark][bdecl] on that revision used a Release
compiler on macOS arm64, dev target, three alternating trials per variant,
fresh project directories, shared compiler caches and a discovery build before
the warm sample. Times below are rounded medians in milliseconds.

| Simulator | Fresh | Warm | Edit excluded driver body | Edit signature | Fresh peak RSS |
| --- | ---: | ---: | ---: | ---: | ---: |
| Handwritten | 162 | 59 | 100 | 101 | 109 MiB |
| Generated | 1,007 | 89 | 474 | 587 | 302 MiB |
| Isolated invocation within generated build | 840 | 0 | 321 | 430 | — |

Changing `return 31` to `return 32` in the hardware-only function still ran the
simulator generator. The interval includes the isolated frontend. It does not
identify time in the macro body alone. The [separate export measurements on
the PR][experiment] recorded 391 and 455 ms for one and 64 tracked files on
an input edit, versus 122 and 117 ms with a standalone step. That run had
concurrent validation and different publication guarantees. These small
samples motivate work-count tests. They establish neither a speedup nor a
production budget.

### What success looks like

1. Ask whether previous work is valid **before** doing the expensive work.
   Stop at an unchanged answer even after its producer ran again.
2. Keep policy enforcement, diagnostics, proof coverage and output publication
   equivalent to a fresh request for the same inputs.
3. Make ordinary targets pay no generation discovery or graph persistence cost.
   Share validation rules across commands, processes and editor snapshots.
4. Make the cost of adding a new feature visible in review. Require a preserving
   edit, an invalidating edit, a failure and recovery, and counters at its most
   expensive consumer.

## Non-goals

No built-in client, server, device or transport concepts. The desktop runs its
own UI and calls generated bindings. Libraries define exposure, payloads,
authorization and compatibility. No server rendering requirement. No global
build daemon, remote cache, new package format, generator purity annotations
or permission for arbitrary filesystem access. No change to which code GTI
accepts or to the default borrow checker.

## Guide-level design

Use the [existing service and desktop][remote] or [hardware and simulator][device]
application. In each application's `app/` directory the experiment already
accepts the corresponding commands.

```sh
gti build --environment service --verbose
gti build --environment desktop --verbose

gti build --environment hardware --verbose
gti build --environment simulator --verbose
```

The following work bounds are proposed for settled development builds. Each
example assumes unchanged other inputs, valid local records and a cacheable
link. The [export tests][pairs] add the optional data producers to copies of
these projects.

| Edit | Required work | Work to retain |
| --- | --- | --- |
| Change `private_lookup` arithmetic in the service | Check the edited body for service, update affected code and link if needed. Validate the shared file's syntax and interface for desktop. | Desktop binding and executable, service dispatcher generation when its inputs match, and unrelated bodies. |
| Change the route on `get_user` | Refresh membership and the changed row, run affected batches and exporters, check the resulting providers and calls. | Independent registrations and unrelated instances. A duplicate route is an error even after a warm success. |
| Edit hardware-only `sample_driver` in `sensors.gti` | Revalidate the outline. Check the changed implementation on hardware. | Zero simulator generator or producer executions, application body checks, LLVM emissions or links when the visible inputs are unchanged. |
| Change `temperature.txt` from `19` to `20` | Run its simulator reader, check the changed provider, update the executable and observe 20. | Hardware, unrelated bindings and the channel inventory if its actual input is unchanged. |
| Change only `layout.txt` from `compact` to `wide` | Run the reading inventory producer and validate its entire file set. Publish the new set with the verified binary. | Zero destination body checks, declaration invocations, LLVM emissions or links. Unchanged API bytes can be reused. |
| Break the layout then repair it | Report the producer error, keep the old successful publication, clear the error on a valid repair. | The last good binary stays available for the repaired build. The failed request cannot report success. |

A file can serve two roles. If an exporter input is also embedded by application
code, both consumers must update. A private body used in constant evaluation
can change the public interface. The compiler decides from actual dependencies.

## Semantic rules

### Equivalence and authority

For the same frozen inputs and request, reuse must preserve success or failure,
diagnostic codes, order, severity, notes, fixes and current locations, bindings,
enabled declarations, effects, ownership, lifetimes, required analyses,
generated operations, observable execution and exported file bytes. Preserve
evaluation order, destruction, async cancellation and the first resource
failure. Build identifiers, timings and unique staging paths may vary. Compare
debug mappings and native behavior independently of incidental binary metadata.

A build, a read-only contract query, an editor preview and an executable request
can have different obligations. Each record states which obligations it covers.
Only its owning phase may certify that coverage. No replay of a generator proves
that a generated declaration still type-checks. No executable hit authorizes a
forbidden dependency. A cache miss is a cost, never a language error.

### The rule for extending the compiler

For every new fact or phase, require this table in its design and tests before
enabling reuse. A conservative read of a complete unit is valid when explicit.
A partial dependency list is unsafe.

| Question | Evidence required |
| --- | --- |
| Who computes and consumes the fact? | Owning phase, stable request identity, observable result fields, legal modes and lifetime. |
| What can change it? | Direct inputs, ordered reads, absent values and lookup sets, implicit inputs, transitive dependencies and completeness proof. |
| What can survive a change? | Equality per consumer, demand replay, identity and span rebinding, diagnostics, resource charges and required checks. |
| What if evidence is incomplete? | Smallest safe recomputation, cancellation and publication rules, schema version and eviction behavior. |
| How do we know? | A cold reference, edit and reverse edit, injected stale evidence, work counts and measured cost at the consumer. |

Add the reads and tests with the feature. A new untracked input makes its
owner ineligible until represented or covered by a coarser dependency. New
fields in result and input schemas must force an explicit comparison and
versioning decision. Use exhaustive field visitors and tests that perturb each
field. A feature cannot claim incremental support by always falling back.

## Compiler and tooling design

### Ownership and demand

Follow GTI's [four reuse systems][four]. Extend private incremental records
for edits within a target. The driver owns target freshness, storage and
publication. Separate compilation owns `.gtilib` imports and their local
verification. Metadata-only consumers use that same schema where supported.
Do not invent a generation bundle or let a private cache act as an imported
interface. Where compiled metadata loses markers, retain source analysis or
the existing explicit-export diagnostic as [documented][discovery].

```text
resolved plan and frozen inputs
  ├─ selected and peer outlines → checked public contracts ──────────┐
  │                                  │                              │
  │     verified generator program → declaration batch               │
  │                                  ↓                              │
  ├─ authored declarations ──────→ destination checks → proof of success
  │                                  │                              │
  │                                  ↓                              ↓
  │                          HIR → MIR → objects            requested export rows
  │                                  │                              │
  ├─ native inputs ──────────────→ link               producer program + data
  │                                  │                              │
  └─ publication requirements ───────┴──→ one verified generation ←──┘
```

Each invocation also reads its own tracked inputs. The success requirement
orders exports after semantic checks. A producer sees only its specified
records. A changed implementation can require a fresh proof of success
without changing any export rows. There is no path from a published file to
the same build's source graph. Commands demand only their own roots.

### One validation contract

Use the compiler's existing frontend request boundary, [persistent declaration
recipes][recipes], [instance identities][instances], [application records][app]
and verified macro stores. Add typed reads and results to those owners.
The same validation routine accepts immutable candidates from a request,
an editor generation or a driver store. Implement the missing parts of
[shared validation][shared] here if needed. The [existing prediction probe][probe]
is a good comparison harness, never sufficient evidence for a hit.

```text
Request  = kind, logical owner, subject, selection domain, demanded result
Record   = version, producer, request, direct inputs, coverage,
           ordered reads [(request, observed result, digest)],
           answers [(result, digest, optional value or artifact reference)],
           demands, diagnostics and origins, resource charges, verification
```

* **Identity locates a candidate.** Use the resolved package instance and
  provenance, module and unit, declaration kind, qualified owner, overload
  recipe and concrete type and value arguments. A generated provider also
  names the registration, destination, role and original contract. An added
  helper uses its resolved declaration identity within the emitting registration
  and module. Reject ambiguous matches. Batch indices, offsets, addresses,
  session IDs and the position in a list of siblings cannot identify a
  persistent declaration.
* **Inputs decide whether the work can be skipped.** Bind each record to its
  actual compiler build and rules, schema, phase options, trust domain and
  relevant host or target context. Use versioned, domain-separated, typed,
  length-delimited encodings with explicit absence, sorted unordered sets and
  preserved observable order. Use GTI's content digest infrastructure. Rebind
  logical names to current owners. Validate full identity on lookup and miss
  on ambiguity. An exact content match alone grants no authority.
* **Answer equality decides where propagation stops.** Consumers name a
  result such as membership, checked signature, template bytes, origin map,
  borrow summary, demanded instances or linked bytes. Compare the complete
  result by default. Narrow only through a versioned, audited projection.
  Equality of an emitted result never excuses updating its dependencies,
  provenance, resource charges or diagnostics.
* **Storage is optional.** A validated fingerprint can answer a comparison.
  It cannot supply a missing body, diagnostic, operation or object. Demand the
  value from its owner when needed. Carry forward validated dependencies and
  references, even through repeated hits, so the third build retains the
  evidence of the first. A lost value is a local miss.

### Find a result before computing it

Use two steps in each existing store. A stable locator built from request
identity and cheap direct settings points to a bounded set of candidate
records. It excludes facts known only after execution. Validate the record's
input manifest against the current revision before accepting any value.
Store the complete validated input identity and payload reference together.
A locator collision or a missing record is harmless. For a new observation
such as the first read of a data file, finish the manifest after execution
and install its reference under the original locator on successful commit.
The next process can find it without a second learning build.

For example, look up the simulator generator by the resolved registration
and destination. Validate the module's checked rows and the program closure,
then the recorded read of `temperature.txt`. On a hit restore the operations.
If the file changed, the invocation runs. A changed operation then demands
normal checking. No step requires running the generator to derive its own
lookup key.

### Algorithm for each immutable request

1. Resolve the selected plan and validate current permissions, paths, lock
   and dependency policy before shortcuts. Freeze source, overlay, manifest,
   generated input, embedded and file observations under one revision. Read
   lazily, but pin the first observation. Recheck changed inputs before
   committing. Restart from a new snapshot or report instability on conflict.
2. Enumerate current roots. Include the complete required declaration and
   diagnostic inventory, empty selections, changed registrations, uncalled
   checked functions, initializers, implicit cleanup, tests and exports.
   A previous demand list alone cannot discover a new entry.
3. Ask each owner for a candidate before preparing a generator, checking
   a body or emitting code. Memoize decisions per revision and demand. Reject
   incompatible mode, missing authentication, insufficient coverage, stale
   direct inputs and unrepresentable identities.
4. Validate the old reads in their original order. When a child recomputes
   to the same observed answer, continue. At the **first changed or unprovable
   read**, stop following that old path and execute the parent with fresh
   reads. A different branch may no longer permit the old lookup or file read.
5. On a hit, rebind references, validate result integrity and replay required
   diagnostics, charges and demands exactly once at their logical positions.
   Validate new demands before completion. A failed speculative attempt must
   roll back all provisional state, including observations and budget charges.
6. On execution, replace old edges with the actual ordered reads, even on
   equal output. Propagate only changed answers. Reconcile additions,
   deletions and global obligations before allowing a result to commit.
   Completely discarded work cannot contribute warnings or products.

```text
validate(request, revision)
    candidate = lookup_compatible(request, revision)
    if candidate is usable
        for read in candidate.ordered_reads
            now = validate(read.request, revision)
            if now cannot prove equality for read.result
                return execute_and_record(request, revision)
        if restore_and_replay(candidate, request, revision) succeeds
            return validated answers and current evidence
    return execute_and_record(request, revision)
```

The sketch omits scheduling. Identify strongly connected components of
recursive semantic demands. Validate all members and external reads together
or run the existing fixed-point solver for the whole affected component.
Regroup on changed edges. An in-progress entry cannot prove itself. Cycles
that require a generated declaration to compute its own input, or read a
current output, retain their rejection. Deduplicate equivalent in-flight
work per revision, release cancelled waiters, and commit diagnostics and
resource charges in deterministic source and registration order.

### 1. Plans, source outlines and contracts

Split the effective **selection**, **code inputs** and **output requirements**
currently bundled in [driver preparation][plan]. Keep the canonical project
resolver. Equivalent preset and explicit commands select the same work.
Include target identity, effective environment, selected features and flag
values, platform, profile, active dependency edges, resolved package and
lock identities, capability policy, host approvals and applicable toolchain
options. Distinguish absent policy from an empty allow list. Inactive optional
edges cannot introduce reads or scripts. A plan digest locates a namespace.
It cannot replace checking the current graph. Preserve each preset's reporting
and validate all selected plans before launching children.

Keep the destination plan and each independently resolved peer plan distinct.
A peer supplies checked interface facts only. Allow sharing an immutable
parse, checked public snapshot or verified host program across consumers
only if its own complete inputs and authority match. Do not pass private
peer bodies, destination semantic IDs or a host executable across this boundary.

Use the loader and parser to validate actual syntax, directives, imports,
interface and implementation partners, prelude, environment availability
and declaration outlines. Split bodies only when the parser can prove the
boundary. A syntax error in a disabled branch still receives the diagnostic
required by a fresh request. An unchanged outline may survive a private
body edit. A constexpr body, default, inferred effect or return type used
by the interface is a real dependency. Fall back to the full unit where
the split cannot be proved. A no-change lookup must not reanalyze both peer
frontends just to construct its key.

For each explicit module and resolved marker query, store the **complete
eligible set**, including zero matches, and the ordered rows it produced.
Observe visibility, re-exports as allowed by discovery, overload candidates,
failed lookups, constraints, specializations and relevant type and marker
definitions. Track additions and removals. Each checked row includes nominal
type closure, marker arguments and their evaluation inputs, signature, async,
effects, borrowing and lifetimes. Validate destination compatibility separately.
Preserve the [current split][contracts] between semantic data and origins.
Where the consumer reads parameter names, type spellings, signature source
or ordered tokens, track those too. A semantic key alone is insufficient.

### 2. Verified programs and invocation results

Separate three decisions. Can we reuse the procedural program? Can we replay
this invocation? Can the destination still use its result?

* **Program.** Extend [GTI's authenticated program reuse][programs]. Track the
  selected entry and specialization, definition-site resolution including
  negative lookups, imported helpers and implementations, prelude, embedded
  inputs, observed compile-time reads, applicable options, checked contracts,
  verified MIR, engine, host ABI, target facts and limits. Preserve the existing
  verification and local stamps. A changed argument should not recompile an
  unchanged program. A program hit can still require a fresh execution.
* **Invocation.** Look up a candidate by registration, program identity,
  invocation kind and destination context **before** building the synthetic
  frontend. Validate its program evidence and previously observed inputs. For
  declarations include module, exact ordered input group, role, required
  providers, checked JSON, spellings, row mapping, type evidence and protocol
  version. For exports include the [actual request][outrequest], including
  target, environment, platform, flags, file order, rows, marker identities,
  shapes and profile. Preserve any observable location, hygiene, token
  spelling and limits. A formatter or a human-readable listing is no key.
* **Result.** Persist an owned, bounded representation of the ordered
  operations and their origins, or a complete producer file set. Rebuild
  current token arenas and mappings. A `provide` index must resolve against
  the exact validated batch to the same logical contract. Never persist raw
  AST objects. A changed program yielding identical operations can leave
  downstream code untouched after validation.

An RFC 0024 batch is **one registration, selected module and destination**.
An RFC 0025 invocation owns its entire declared set. Both can inspect all
rows, their order and their absence. Preserve the existing invocation boundaries,
including the rules for an empty selection. Do not cache a row independently
because it happens to produce a separate function or file. Compare individual
results *after* execution to avoid unnecessary downstream work. Splitting a
batch would require a protocol that restricts what each invocation can observe.

Use [RFC 0018][reads] for package-relative reads. Record package owner,
resolved relative path, presence or absence and content, with ordered first
observations and the original charge trace. Include transitively observed
helper and nested expansion inputs or execute again. Revalidate absence,
same-size replacements, path rules, file limits and shared byte budgets
under the current snapshot. An access error is distinct from absence. A
hit registers its observations with all consumers that used it. Keep the
union for reports, never as the sole invalidation key for every reader.
If a flag switches a reader from file A to B with identical bytes, replace
the dependency on A with B immediately. A later B edit must invalidate it.

Reuse the existing staged macro store and its authority boundaries. Give
the two invocation kinds distinct typed entries. Scope isolated program
records to the generator's graph. Do not reuse the destination's dense-ID
expansion table. Only complete, validated successes can be persisted. Preserve
the stricter diagnostic-free restriction wherever the current store requires
it. If exact accounting or replay of diagnostics is unavailable, execute.
Charge in logical order against current remaining budgets, including nested
work. A lower limit cannot turn yesterday's success into today's bypass.

### 3. Generated declarations through LLVM

Replay operations into the same parser and registration logic as fresh
generation. Reconcile the union of old and new definitions. A removed
provider, a newly visible handwritten overload or a second helper can
invalidate a previously unchanged call. Recheck provider coverage, uniqueness,
visibility, absence of recursive imports and correspondence with the original
signature and named type shapes. No helper can bypass environment restrictions.

Extend the [application record path][rebuild] to identify authored and
generated declarations uniformly. Keep the written declaration, selected body
and provenance as separate inputs. Replace the blanket generation exclusion
only for requests with complete evidence. Preserve its other eligibility
conditions. Start with the supported incremental LLVM dev path at `-O0`.

| Owner | Revalidate or replay | Invalidate consumers when |
| --- | --- | --- |
| Semantics | Body and implicit operations, lookup sets, selected overloads, constants, storage and capture paths, retention, borrow and lifetime relations, effects, failure and return behavior. | A consumed fact changes. Always judge the edited eligible body itself, including an otherwise uncalled body. |
| HIR | Concrete instances, substitutions, root and callee demands, dispatch sets, implicit constructors and destructors, generated lambdas and async machinery. | Demands appear or disappear, or an instance no longer binds uniquely. Recompute reachability even on unchanged callable summaries. |
| MIR | Verified recipes or proofs tied to current bodies, types, call contracts, layout, ownership, cleanup and failure metadata. | Evidence no longer matches. Reverify affected bodies and required global checks. A semantic hit alone grants no MIR verdict. |
| LLVM and native compilation | Existing partitions or replacement objects, linkage, storage, ABI, instantiation set, optimization and instrumentation, target CPU and features, debug origins, native headers and flags. | Any consumed code input changes, including a body read for inlining. Re-emit the smallest sound existing unit. |
| Linker | Ordered object, archive and library content, imported package objects, search resolution, native flags, runtime, linker and SDK identity. | A consumed link input changes. Identical validated inputs permit restoring the executable. Keep existing [opaque-input bypasses][cache]. |

Changing a callee body with an equal summary can spare its callers' semantic
checks while requiring code generation. Changed layout or inlining can reach
code whose signature did not change. Validate the whole partition when
per-member proof is unavailable. Never overlay an obsolete symbol after a
removal, changed storage or incompatible ABI. Fall back to ordinary compilation
and linking if the replacement strategy cannot express the change.

### 4. Independent executable reuse and atomic publication

Separate the *proof of a successful current check* from the *identity of the
code and link products*. A changed policy, warning rule or diagnostic can
require validation even if the generated instructions stay identical.
Keep three independently verifiable records in the existing driver stores.

| Record | Required evidence |
| --- | --- |
| Executable | Effective code plan, complete current check coverage, consumed declaration and runtime inputs, object and link identities, toolchain, executable digest and required sidecars. Bind new check evidence to reused code only after validating those dependencies. |
| Producer result | Registration, selected public records or plain input, validated invocation with observations, complete set of paths, owners, lengths and content digests, backed by verified bytes. |
| Publication | Current full plan, executable receipt, all producer receipts, input provenance, verified generation and report identity. |

A producer may read the declaration generator's producer-side contracts,
a direct local query, or no contracts. Use the requested source even when a
destination substitutes a provider. Include an output input in the executable
record only if code or a required check also reads it. Separate semantic
success from producer diagnostics so a data edit can validate the first and
refresh the second. Preserve the total limits across producers.

1. Resolve and check current registrations, path ownership and policy. Try
   the complete target hit first with current input evidence. A valid hit
   needs neither a peer frontend nor a producer. If the publication alone
   fails validation, look up the independent code and producer records.
2. Require current semantic success before running a producer. Reuse or
   compute each missing result. A valid executable can be restored from a
   verified immutable copy without codegen or link. A native-only edit may
   relink verified objects without repeating generation. A missing or
   corrupt data file can be restored from a verified payload or regenerated.
   Missing code evidence cannot be reconstructed from the file manifest.
3. Reconcile the entire declared file set, including removals. Validate the
   [existing path, byte, count and access limits][outdoc] on fresh and restored
   bytes. Reuse a current publication only when **all** identities and bytes
   match. Identical bytes with changed provenance require a new receipt.
4. Use [the existing transaction][publication]. Take the per-plan writer lock,
   revalidate the snapshot and any winner, and stage a complete immutable
   generation from private verified inputs. Never read the conventional alias
   as evidence. Verify executable and data together. Complete fallible report
   preparation before the single atomic replacement of `current`. Readers
   resolve one record for the entire operation.
5. On cancellation, stale inputs, compilation, producer, link, report or
   staging failure, leave the previous publication intact. Do not refresh
   successful request evidence. A subsequent writer cleans abandoned staging.
   Distinct plans commit independently. Report partial success accurately.
   Replaying a build report verifies the named products without publishing.

**Example.** A desktop build has executable E1 and data D1. A change only
to `layout.txt` yields E1 and D2. A concurrent service change produces its
own plan's generation independently. If desktop publication fails, a reader
must still get the complete E1 and D1. A later request for the new layout
must retry. Merely finding E1 is insufficient to report a hit.

### 5. Storage, concurrency and tooling

* **Persistent builds.** Store versioned, bounded rows through existing private
  stores, with independent namespaces for program, invocation, application,
  object and producer records. Bind a local attestation to the exact owner,
  producer, input key and payload wherever it can authorize skipping checks
  or executing code. Use immutable payloads and atomic catalog updates. Merge
  concurrent additions under the storage owner's lock. Avoid a shared mutable
  stamp slot for unrelated writers. Never hold a cache lock over another
  query, macro execution or linking.
* **Lifetime.** Bound candidate count, serialized bytes, decoded work, edges
  and resident snapshots per owning store. Charge before allocation, reject
  malformed lengths and references and stop validating over-budget records.
  Pin in-use entries. Evict least recently used unpinned entries, or skip
  storing a large result. Keep the last complete catalog until replacement.
  Cache eviction cannot remove a published generation. Preserve RFC 0025's
  reader lifetime through explicit clean with quiescent readers. Automatic
  reclamation of already published generations requires a separate reader
  lifetime design.
* **Editor.** Use the same validation decisions in bounded in-memory
  generations for the full workspace snapshot, including unsaved peers,
  manifest changes, generated inputs, tracked file creation and deletion
  and environment switches. Keep overlay values out of persistent build
  stores. Commit only if revision, selection and cancellation token still
  match. Retire diagnostics when a declaration disappears. Partial errors
  elsewhere must not leave stale diagnostics on a repaired function.
* **Locations.** Rebind a logical declaration plus token-relative anchors
  to current primary, related, expansion, definition, fix and debug ranges.
  Refresh [hover, definition, completion and preview][lsp] on the exact
  overload. If a generator observes a position or filename, include that
  observation in its inputs. Otherwise a line insertion updates locations
  without changing semantic equality. A failed mapping requires recomputing
  the affected answer. Format authored source only.
* **Command scope.** `gti contracts` remains interface-only. `gti check` and
  LSP can validate producers without publishing files, running a link or
  launching a build. Direct compilation and project check retain their
  existing disk-cache behavior. Preserve `--no-cache` for disabling project
  cache reads and writes and `--no-incremental` for whole-target codegen.
  A requested successful build still produces its required deliverables.

## Compatibility and migration

Keep existing GTI code, manifests, plan selection, invocation ordering, file
formats exposed to generators and output lookup behavior. No authored syntax,
GSX or Tree-sitter change. Introduce new internal schema versions where older
records cannot prove coverage. Treat old private entries as cold. Keep existing
successful published outputs readable. If a new receipt is required, write a
versioned sidecar and commit its reference with the next successful generation.
Older tools must miss safely on private records they cannot validate.

Start in comparison mode behind an internal opt-in. Enable each supported
request class only after its gates pass. Keep a switch back to full work.
Unsupported shapes, optimization profiles, debugging, instrumentation, audit
and report modes keep their existing conservative path until separately proven.
The tests below still require correct results in those modes. Preserve the
[compiled-library decision][adr32] and [source-module boundaries][adr24].
LLVM is the development backend. No runtime or ABI change is proposed.

## Safety and correctness

### Borrow checking across compiler revisions

The experiment uses [`regionCheckRequested()`][region] to require fresh
analysis for reports. On [main at 3f93736e0][mainregion] that responsibility
belongs to [`BorrowCheckOptions`][bopts]. Use the owning revision's policy
before every shortcut, from staged macros through checked libraries to
executable restoration. Thread the same options through both isolated
frontends and include mode, compiler and rules version in eligibility.

| Current request | Reuse constraint |
| --- | --- |
| Ordinary | Require ordinary matching evidence. Never import a verdict from another mode. |
| Report or additive qualification requiring fresh analysis | Honor `needsFreshAnalysis()`. Analyze the full required inventory, including uncalled and compile-time bodies. A cache hit cannot hide a missing judgment. |
| Native enforcement | Require the compiler's native authority on every path where `needsProof()` applies. Only reuse artifacts that this mode already admits with matching evidence. Keep native staged proofs private and nonpersistent. Honor any simultaneous fresh-analysis requirement. |

Never issue proof from a comparison, a fingerprint or a reported row.
Preserve the [native editor restriction][nativeeditor] on early borrow
diagnostics and withdrawals. Verify ordinary → reporting → qualification →
enforcement → ordinary on the same project, including a failed check between
successes. Require distinct evidence and a fresh comparison in each mode.

### Failure boundaries

- Never infer a borrow, lifetime or storage result from absence of evidence.
  Preserve uncalled-body diagnostics, failed lookups and indirect callees.
  Preserve the required checking inventory even when no executable code
  needs to change.
- Reject stale, unauthenticated, corrupt, mismatched or partial records.
  Recompute with the normal implementation. If a required input is unavailable
  or forbidden, issue the ordinary diagnostic. Never substitute an older
  successful result. Distinguish missing cache state from invalid source.
- Keep read permissions, package ownership, path containment, host execution
  isolation and compiler resource limits on every path. Do not store editor
  overlays, private peer bodies or environment secrets in exported metadata.
  Imported artifacts cannot grant local verification authority.
- Publish no failed or provisional proof. Failed incremental attempts fall
  back to a clean analysis for user diagnostics. In validation mode, report
  any divergent prediction as a failure even if that fallback would hide it.

## Performance and resource costs

The design adds indexing, hashing, dependency validation, rebinding, local
I/O and retained records. Keep validation proportional to the demanded graph,
memoize repeated reads within a request and count bytes read even on hits.
Do not perform two frontends on ordinary builds. A cold build should capture
facts during normal work. Only explicit comparison runs may pay for both
pipelines. No new runtime code, allocations or binary metadata are required.

### What to measure

Extend [the existing work counters][work] under `--verbose` and add a versioned
structured form for regression tests. For each owning phase report requested, validated without running,
executed with equal answer, executed with changed answer, restored, and
fallback counts. Separate time validating from time computing. Separate
host-program preparation, generator execution, producer execution and target
work. Report bodies by origin, HIR demands, verified MIR, LLVM functions,
objects, links, files, bytes read/written, publication commits, evictions and
peak memory. On request, explain the first changed edge with stable identifiers
and a bounded reason chain. Never log source text or input contents by default.

Illustrative trace for a data-only edit, proposed rather than existing output.

```text
desktop  inventory  execute     tracked input changed  layout.txt
desktop  bindings   reuse       ordered contracts equal
desktop  executable restore     code and link evidence current
desktop  publish    commit      ui/components.json changed
work     target-bodies=0  declaration-invocations=0  producers=1  llvm=0  links=0
```

### Proposed performance gates

These are review targets. The measurements above do not establish that any
target has passed.

- **Ordinary code.** Require zero new generation requests and no increase in
  established work bounds. Aim for at most 2% median wall-time regression
  in clean and incremental builds and at most 5% peak RSS growth versus the
  matched parent. Report absolute deltas and repeat noisy comparisons before
  deciding. Investigate increases by phase.
- **Generated code.** On an immediate second process after a successful cold
  build, require zero peer semantic passes, generator preparations or executions,
  new application checks, LLVM work and links for unchanged eligible targets,
  including first-discovered reads. Enforce the guide's bounds on edits. An
  independent module's generator must stay idle as the project grows.
- **Practical benefit.** Require repeatably lower median and p95 elapsed time
  for excluded-body and data-only edits versus the experimental parent and
  no regression in affected error or repair latency. Report absolute overhead
  versus equivalent handwritten code and a standalone export. Keep fresh build
  cost, peak RSS, disk growth, executable size and allocations visible. A high
  hit rate alone cannot pass.
- **Editor.** Measure from change to first correct error, removal after repair,
  and complete diagnostics separately. Include cancellation and environment
  switching. Bound memory across repeated revisions and show recovery after
  eviction.

Use optimized compilers, matched SDKs, targets and flags, alternating order and
at least 30 settled observations per reported edit class. Record all revisions,
hardware, parallelism, cache state and raw samples. Separate completely cold,
new-workspace with shared caches, immediate second build, steady state and
contention. Compare the parent, candidate, candidate with reuse disabled and
handwritten controls. Keep a normal project, Glazier Notes and Prism as scale
controls where buildable, in addition to both generated pairs. Scale selected
modules and contracts independently, including 1, 16 and 128 modules and
1 and 64 output files. Vary a single row and then a shared type. Report which
phases grow with total size and which grow only with the changed set.

## Alternatives and tradeoffs

### Precedents and choices

| Precedent | What GTI should adopt | Limit of the analogy |
| --- | --- | --- |
| [rustc incremental queries][rust] and [persistence][rustdetail] | Validate reads in order, recompute a dirty dependency, stop when its observed answer is equal. Remap stable identities and carry forward green records. | GTI can wrap existing phase boundaries and retain selected values. Rewriting every compiler operation as a query is unnecessary. |
| [Cargo build scripts][cargo] | Keep driver input discovery separate from compiler semantic decisions. | File modification times alone cannot distinguish replacements with identical timestamps. Use GTI's tracked contents and absences. |
| [Roslyn incremental generators][roslyn] | Compare small values between stages. Delay collection until the operation needs a complete set. | GTI owns equality for facts that authorize skipping compiler checks. A library cannot declare away dependencies. |
| [Kotlin symbol processing][ksp] | Distinguish isolated products from aggregates affected by new members. | The current positional protocol exposes the entire batch. No assumption of isolation per emitted file. |
| [Swift dependency analysis][swift] | Model lookup dependencies and reconcile provided names after edits and interruptions. | GTI must also track proof, ownership, failed lookups and cross-environment obligations. |
| [Go build cache][go] and [verification mode][goverify] | Separate the identity of an action from the bytes it yields. Support a fresh comparison mode. | Equal bytes alone cannot identify a checked current GTI program. |
| [Bazel Skyframe][sky] | Require dependency-mediated reads and prune propagation after equal results. | Use demand-driven validation over GTI's current owners. No persistent external build service. |

### Alternatives within GTI

1. **Retain one target key.** Simple and sound with complete inputs. It cannot
   distinguish a layout edit from a changed provider and repeats peer analysis.
2. **Cache only procedural binaries.** Useful on a changed invocation, but it
   still pays for isolating the call, executing it and checking unrelated code.
3. **Persist the entire frontend or build a second generator database.**
   Fast exact restoration is possible at the cost of large records, competing
   semantic rules and fragile pointer and location lifetimes. The proposed
   typed boundaries require more deliberate dependency accounting instead.
4. **Split every batch into one call per function.** This changes observable
   order and breaks aggregate validation such as duplicate route detection.
   A future isolated invocation API needs independent design and evidence.

## Unresolved questions

- Are the proposed time and memory budgets appropriate for each supported
  runner? Agree on measurement noise and escalation before default enablement.
- How much space should each existing store reserve for these rows? Choose
  caps from cold, steady-state and eviction traces. The requirement to bound
  storage is independent of the precise caps.
- Is a restricted per-contract invocation worth adding after aggregate
  benchmarks? The initial design preserves current batch semantics.

These questions do not change correctness. The prerequisites are complete
coverage of the inputs each shortcut claims, replayable identities, current
authority checks and an independent fresh comparison for every enabled path.

## Implementation plan

Deliver each phase with its own bypass, work evidence and fresh comparison in
GTI. Each phase must pass on both project pairs before the next relies on it.
The whole design remains experimental through owner review.

| Phase | Deliverable | Exit evidence |
| --- | --- | --- |
| 26.0 | Freeze baseline commands and inputs. Add work counters, reason traces and a comparison harness that cannot publish its reference run. | Reproduce current misses. Deliberately inject a wrong answer, missing edge and stale location and show that comparison fails. |
| 26.1 | Implement shared typed reads, snapshot and transaction boundaries, stable IDs, schema checks and bounded stores. Run as predictions only. | Forward, reverse, cancelled, concurrent and evicted predictions agree with a fresh run. No speculative evidence reaches a build. |
| 26.2 | Split selection and code from output requirements. Reuse outlines and complete checked contract sets, including empty sets and current origins. | Equivalent selections share. Policy changes still reject. No redundant peer frontend on a warm hit. A marker insertion changes membership. |
| 26.3 | Validate procedural program and invocation records independently. Replay full declaration batches with current provenance, budgets and registered reads. | An excluded edit executes no generator. A changed temperature runs its reader. A generator edit producing the same operations replaces its input evidence. |
| 26.4 | Carry generated declarations through normal incremental semantic, HIR, MIR, object and link decisions. Remove the coarse exclusion only for proved modes. | Unaffected bodies and partitions survive. Changed borrow, demand, overload and layout facts reach callers. Deleted definitions leave no callable remnants. |
| 26.5 | Split producer, executable and publication receipts, including local tracked inputs, private link staging and repair. | Data-only edit has zero code work. Native-only edit can relink. Interruption and competing writers never mix products. |
| 26.6 | Exercise all editor and CLI consumers, scale tests and integration gates. Ship explanations, migration notes and architecture updates alongside the implemented behavior. | Publish independent results for both pairs, normal builds and editor workloads. Obtain separate owner approval before changing defaults or integrating. |

The editor and cross-process comparisons start in 26.0. They are required
in every affected phase. Phase 26.6 tests the combined behavior.

## Validation and release criteria

### Fresh comparison

Run each sequence from a clean project through A → B → C → A. Include a
different valid repair after an invalid B. For each final state compare a
successive LSP snapshot and a separate-process warm build with the matching
fresh request in isolation. Use the same logical paths, effective flags and
toolchain. Isolate all private caches and stamps. For eligible dev comparisons
use `--no-cache --incremental` to retain partition policy, plus a test-only
bypass for any other reused state. Also test whole-target codegen separately.

The reference may not reuse the candidate's graph, planner answers, stamps or
outputs. Capture intermediate results in the same canonical representation
but compute them afresh. Compare obligations and decisions as well as the final
observable outputs. Ignore only documented incidental differences. Fail at
the first divergence and report the owner, dependency chain and reproducer.
An all-miss implementation must fail the work tests.

### Required suites

| Area | Positive and negative controls |
| --- | --- |
| Plans and snapshots | Named versus explicit selection, same platform with distinct roles, optional packages added and removed, policy tightening, lock changes, overlays, flags and toolchain mismatch. Reject before side effects. |
| Interfaces and batches | Empty to nonempty, removal of last row, rename, reorder, new ambiguous overload, shadowing, dependency visibility, type shape drift, signature spelling, shifted origin, marker value and constexpr helper edit. Check exact membership and navigation. |
| Dynamic reads | Missing file appears, deletion, same length and mtime with different bytes, nested helper reads, changed branch with equal output then edit the new input. Change shared and independent inputs. Lower a limit and verify the same failure site. |
| Body and safety | Edited uncalled invalid borrow, alias and retention changes, implicit cleanup, recursive calls, new generic instance and changed indirect target, macro-generated lambda and failed recovery. Compare accepted and rejected programs and actual destruction order. |
| Code and native artifacts | Exercise incremental dev, whole-target, debug line maps, optimization at `-O3`, instrumentation, report and checker modes. Mutate a native header or library. Remove an object, change a receipt and force fallback. Check execution and code exclusion. |
| Output and storage | Reject duplicates, escapes and budget overflows. Corrupt one file, executable, catalog or stamp. Race two same-plan writers with different code and data at a barrier around link. Test competing plans, pinned readers, interrupted staging, disk failure, clean and repeated warm hits. |
| Editor | Unsaved change in a peer, target switch during analysis, cancellation, invalid producer, alternate repair and file removal. Compare diagnostics, preview, definitions, completion and locations. Assert no publications or persisted overlay records. |

Extend [project regressions][projects], [output failure tests][failures],
[transaction tests][transactions] and [LSP tests][editor]. Run macOS and Linux
for publication. Other platforms retain their existing capability checks.
Run both procedural engines where supported. Keep permanent work gates for
ordinary targets. Use [environment][benv], [contract][bcontract],
[declaration][bdecl] and [output][bout] benchmarks with the controls above.

### Two separate acceptance reports

- **Service and desktop.** Execute both processes, including successful,
  denied, invalid and disconnected calls. Compare API manifests and test
  stale-pair rejection. Check the private service implementation stays out
  of the desktop product. Prove independent layout publication and recovery.
- **Hardware and simulator.** Run the host driver and simulator. Verify the
  independent sensor library, fixture reads and matching channel inventories.
  Reject unsupported or duplicate channels and detect a stale pair. Check
  each executable excludes the other implementation.

The existing fixtures exercise pipes and a host driver. They do not establish
GUI behavior, production transport security or physical hardware operation.
Keep those claims separate. Document all fallbacks, measured costs and
remaining unsupported shapes. Update the canonical compiler, driver,
semantic, tooling and output documentation with implementation evidence
under [GTI's engineering policy][adr12]. Document CI alone cannot approve a
compiler change.

## Decision record

Draft for discussion. No acceptance, implementation, integration or release
decision. This proposal adds incremental requirements to the experiment and
does not supersede the earlier designs.

## References

- [Input-addressed functions][functions] supplies the function and instance
  model. [Shared incremental frontend][shared] supplies the common validation
  and editor contract. The first link identifies the incremental RFC 0016
  by proposal PR to disambiguate it from another draft with the same number.
- [Authenticated macro program reuse][macropr], [native macro reuse][native]
  and [host libraries][aot] distinguish preparation and execution.
  [Tracked file reads][reads] govern observed package inputs.
- [Missed uncalled borrow diagnostics][borrowissue] and [competing cache
  stamps][stampissue] motivate negative and concurrent controls. The
  [historical build plan][history] records the whole-program cache rationale.
- [Experimental compiler][experiment] contains the baseline for [0022][r22],
  [0023][r23], [0024][r24] and [0025][r25]. Source and test links above pin
  that revision unless explicitly identified as main. External designs are linked with their tradeoffs above.

[r22]: https://github.com/lang-gti-official/rfcs/pull/24
[r23]: https://github.com/lang-gti-official/rfcs/pull/25
[r24]: https://github.com/lang-gti-official/rfcs/pull/26
[r25]: https://github.com/lang-gti-official/rfcs/pull/27
[experiment]: https://github.com/lang-gti-official/gti/pull/1765
[functions]: https://github.com/lang-gti-official/rfcs/pull/17
[shared]: https://github.com/lang-gti-official/rfcs/pull/18
[head]: https://github.com/lang-gti-official/gti/commit/2ee71b72337fc8c4cb7699c57e44ac703d889030
[prepare]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/compilation.cpp#L688-L727
[plan]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/declaration_generation.cpp#L920-L1218
[admission]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/build.cpp#L5465-L5480
[relink]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/build.cpp#L5835-L5855
[contracts]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/compiler/function_contracts.cpp#L1447-L1459
[invoke]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/compiler/declaration_generation.cpp#L565-L649
[outputs]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/declaration_generation.cpp#L804-L878
[receipt]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/build.cpp#L5641-L5668
[bdecl]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/benchmarks/declarations/measure.py
[remote]: https://github.com/lang-gti-official/gti/tree/2ee71b72337fc8c4cb7699c57e44ac703d889030/tests/project/declaration_pairs/remote
[device]: https://github.com/lang-gti-official/gti/tree/2ee71b72337fc8c4cb7699c57e44ac703d889030/tests/project/declaration_pairs/device
[pairs]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/tests/tracked_output_pairs.py
[four]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/build-and-driver.md#four-reuse-systems
[adr32]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/decisions/032-compiled-library-bundles.md
[adr24]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/decisions/024-source-module-interfaces.md
[adr12]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/decisions/012-outcome-first-systems-readiness.md
[discovery]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/function-contracts.md
[recipes]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/include/gti/persistent_declaration.h
[instances]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/include/gti/instance_identities.h
[app]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/application_records.h
[probe]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/frontend.md#checking-incremental-function-predictions
[programs]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/build-and-driver.md#L1299-L1394
[outrequest]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/declaration_generation.cpp#L527-L618
[reads]: 0018-macro-file-input.md
[rebuild]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/build-and-driver.md#rebuilding-edited-functions
[cache]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/build-and-driver.md#whole-program-project-cache
[outdoc]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/tracked-outputs.md
[publication]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/src/driver/output_publication.cpp#L810-L885
[lsp]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/lsp.md#generated-declarations
[region]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/architecture/build-and-driver.md#reuse-and-the-borrow-check-of-rfc-0021
[work]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/tests/project/rebuild_work_counts/test.transcript
[rust]: https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation.html
[rustdetail]: https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation-in-detail.html
[cargo]: https://doc.rust-lang.org/cargo/reference/build-scripts.html#change-detection
[roslyn]: https://github.com/dotnet/roslyn/blob/main/docs/features/incremental-generators.md
[ksp]: https://kotlinlang.org/docs/ksp-incremental.html
[swift]: https://github.com/swiftlang/swift/blob/main/docs/DependencyAnalysis.md
[go]: https://go.dev/src/cmd/go/internal/cache/cache.go
[goverify]: https://pkg.go.dev/cmd/go#hdr-Build_and_test_caching
[sky]: https://bazel.build/reference/skyframe
[projects]: https://github.com/lang-gti-official/gti/tree/2ee71b72337fc8c4cb7699c57e44ac703d889030/tests/project
[failures]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/tests/tracked_output_failures.py
[transactions]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/tests/output_publication_tests.cpp
[editor]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/tests/lsp_project_facts_test.py
[benv]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/benchmarks/environments/baseline.py
[bcontract]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/benchmarks/contracts/measure.py
[bout]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/benchmarks/outputs/measure.py
[macropr]: https://github.com/lang-gti-official/gti/pull/1647
[native]: https://github.com/lang-gti-official/rfcs/pull/21
[aot]: https://github.com/lang-gti-official/rfcs/pull/22
[borrowissue]: https://github.com/lang-gti-official/gti/issues/1251
[stampissue]: https://github.com/lang-gti-official/gti/issues/1450
[history]: https://github.com/lang-gti-official/gti/blob/2ee71b72337fc8c4cb7699c57e44ac703d889030/docs/plans/archive/build-system.md#milestone-4-whole-program-incremental-cache
[mainregion]: https://github.com/lang-gti-official/gti/blob/3f93736e08d62fa54bd60d2396cf8cdc0a75f541/docs/architecture/build-and-driver.md#reuse-and-the-borrow-check-of-rfc-0021
[bopts]: https://github.com/lang-gti-official/gti/blob/3f93736e08d62fa54bd60d2396cf8cdc0a75f541/include/gti/borrow_check_options.h
[nativeeditor]: https://github.com/lang-gti-official/gti/blob/3f93736e08d62fa54bd60d2396cf8cdc0a75f541/docs/architecture/lsp.md#L404-L412
