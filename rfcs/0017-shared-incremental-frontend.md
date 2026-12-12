# RFC 0017: Shared incremental frontend analysis for the LSP and compilation

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official (with Codex) |
| Created | 2026-12-12 |
| Updated | 2026-12-12 |
| Area | compiler |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/18 |
| Decision | pending |
| Implementation | none |
| Supersedes | none |
| Superseded by | none |

## Summary

After a developer edits one function, the language server should check that edit promptly and the next development build should avoid repeating analysis of unrelated functions. The compiler should decide for both clients which earlier answers are still valid given the current source and the facts the request needs.

Extend [RFC 0016](https://github.com/lang-gti-official/rfcs/blob/093d44ec813be71cbd1deb01f0fd1a77bc3ff154/rfcs/0016-input-addressed-incremental-compilation.md) to share this decision between the LSP and development builds. Keep editor data in memory and build artifacts under driver control. Allow diagnostics for one function to appear **and clear** while another file still has an error. Preserve all checks a fresh request would perform.

## Motivation and goals

### What exists today

RFC 0016 [was accepted for development builds](https://github.com/lang-gti-official/rfcs/pull/17#issuecomment-7458882344). It describes function records keyed on inputs, validation of callees before callers, and stopping propagation when a callee's summary stays equal. It explicitly leaves editor adoption for later. This proposal covers that adoption, the information editor queries need beyond a summary, and how both clients use one validator.

The implementation already has several useful pieces. These observations refer to [GTI ef43d2228](https://github.com/lang-gti-official/gti/tree/ef43d22281f9d89da64f98fd55ba62a4b3619554).

* [Frontend options](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/include/gti/frontend.h#L181-L196) and [cache selection](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/frontend.cpp#L2197-L2225) provide two ways to reuse generic instance analyses. A build can reuse eligible application instances inside one analysis. The editor can reuse eligible trusted instances between snapshots. Supplying that editor cache or adopting a preamble excludes the first mode.
* [Application records](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/driver/application_records.cpp#L866-L924) compare facts callers rely on. [The edited build](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/driver/compilation.cpp#L714-L748) can widen the affected set and replace native functions. It needs a code-generatable result and draws on facts [derived from semantics, HIR and MIR](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/application_functions.cpp#L140-L218). Selection for native replacement happens too late to avoid all repeated frontend work.
* The LSP [shares source and analysis caches](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/lsp/frontend_snapshot_state.cpp#L6-L35) and [schedules an edited-body query alongside background analysis](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/lsp/main.cpp#L4744-L4784). [Taking the baseline](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/frontend.cpp#L2952-L2963) requires an error-free result eligible for code generation. An error elsewhere can remove that fast path.

### Evidence and limits

Local observations on macOS arm64 used an optimized compiler and server at [627d8da3d](https://github.com/lang-gti-official/gti/tree/627d8da3d47d703f2e7ca49f216c91b563c084d2), before [the MIR verifier migration](https://github.com/lang-gti-official/gti/pull/971). Remeasure on the implementation base. These observations illustrate work left after reuse.

| Workload | Observation |
| --- | --- |
| [edited_functions](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/tests/project/edited_functions/test.transcript), LLVM dev build | After an unchanged build with zero body analyses, changing the price multiplier selected one edited function for replacement but still ran 222 semantic body analyses. |
| Same project, open `main.gti` after the price edit, edit `Receipt.add`, undo, repeat | The final complete analysis adopted the preamble, reused 26 parses and 138 instance analyses, and performed 282 MIR body lowerings in about 352 ms total. |
| [Library workflow](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/examples/089-library-workflow.gti) with an additional import, progressive diagnostics enabled | Change `option.starts_with` to `optioz.starts_with`, wait for completion and undo. Median first clear over three trials was 2.5 ms with a clean import and 845.9 ms with an undefined name in the added module. Preamble coverage also changed. |
| Glazier Notes at 4d2061b, repair with an existing dependency diagnostic | A complete analysis with 125 parse hits spent 10.79 s in semantics, 5.24 s in HIR and 22.07 s in MIR, including library-body confirmation. |

Counts include repeated visits. The clients have different roots. Compare each with its own fresh and existing incremental paths. The goal is to reduce work through MIR while keeping editor feedback useful during errors.

## Non-goals

* No changes to GTI syntax, inference, lifetimes, cleanup, diagnostics policy, ABI, library APIs or runtime behaviour.
* No compiler daemon, shared mutable workspace database, new `.gtilib` format, or persistent editor errors. The first version requires no persisted HIR, MIR or semantic catalogue.
* No expansion of RFC 0016's build eligibility to optimizing profiles, raw-pointer audits or `gti check`. Direct compilation keeps its current inputs and behaviour. No replacement of LLVM partitioning or linking.

## Guide-level design

Existing commands, projects and editor settings continue to work. Consider ordinary GTI code.

```cpp
int price(int quantity) { return quantity * 10; }
int total(int quantity) { return price(quantity) + 1; }
```

1. Change `10` to `20`. Recheck `price`. If the interface and every fact read by `total` still match, keep its checked result. The build still replaces the changed code. Calling `total(3)` must now return 61.
2. Type `quantitx` in `price`. Publish the current name error. The editor can keep answers for independent functions. A caller that needs an unresolved fact must wait or be checked again. A build of the erroneous source must fail.
3. Repair the name but change `20` to `21`. The editor must be able to clear the error even though this text has never been seen. A separate error in another module remains visible.
4. Add an overload or change the result's borrow contract. Revalidate resolution and every dependent answer. A caller may now need a diagnostic even if its source is unchanged.

For a compile-time call, the executed body itself is an input. Changing a multiplier can change a computed value while leaving the signature and runtime call summary unchanged.

## Semantic rules

**Equivalence is per request.** A completed response must match fresh analysis of the same immutable inputs, roots, mode and requested facts. A scoped editor query can answer less than an executable build. Neither may use a narrower answer to satisfy a broader obligation. Preserve diagnostic ordering wherever defined.

**Results have explicit scope.** A result can answer several of the following questions. Each answer identifies its owning phase, dependencies, completeness and source provenance.

| Question | Required output |
| --- | --- |
| What can a caller assume? | A checked declaration and the requested, settled facts about result types and origins, retention, storage, effects, failure, return behaviour, layout or calling convention. |
| What does this body require? | Its resolved dependencies and demands, including concrete instances, implicit operations, cleanup and dispatch. |
| What does this location mean? | Current bindings, occurrences, types, source mappings and any expansion origins needed by the query. |
| What diagnostics apply? | The findings and coverage of a specified check, including related spans and edits. A completed check can explicitly report no findings. |
| Which verification obligations have been discharged? | Evidence accepted by the owning verifier for these inputs and this scope. |

An omitted fact is unknown. An empty set of effects requires positive evidence that the set is empty. A successfully checked caller interface cannot certify the implementation, supply local references, or establish the absence of diagnostics from another phase.

**An error invalidates dependent answers.** Recovery results, incomplete answers and failed checks belong to the current editor revision only. Never install them as successful summaries or write them as build records. Previously verified answers may survive an error elsewhere only if every dependency still validates independently. In a recovered source graph preserve the existing restrictions on lowering and cache publication. If the compiler cannot establish independence, run the ordinary analysis for the affected scope.

## Compiler and tooling design

### One validator with several sources of results

Add a compiler-owned service to the existing `Frontend` request. The driver resolves immutable project and target settings. The LSP captures all open overlays and dependency generations. The compiler constructs the effective source graph, parses, registers declarations and validates reuse. A caller can supply no prior results and get the ordinary pipeline. The protocol server never interprets GTI types or decides which semantic checks can be skipped.

| Lifetime | Candidate source | Admission boundary |
| --- | --- | --- |
| One analysis | Body demands and the local instance cache | Same analysis, compatible state, settled dependencies and identity ranges. |
| Editor session | Bounded immutable generations, parsed units, preambles, instance deltas and per-body results | Validate the current graph including unsaved inputs. Rebind every retained identity and location required by the query. |
| Development builds | Driver-owned [application and unit records](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/driver/build.cpp#L5508-L5555) and [project snapshots](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/driver/build.cpp#L2965-L3051) | Require portable identities and current producer, configuration, integrity and local verification checks. The driver owns atomic persistence and native artifacts. |
| Dependency | [Checked package entries](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/include/gti/source_graph.h#L119-L154) from eligible `.gtilib` inputs | Require existing matching package verification and exact input closure. Where an editable dependency differs, use current source. Keep source demands for missing editor information. |

The sources offer candidates. The same compiler rule decides whether any candidate answers a given request. The LSP need not open the private project build cache, launch a build, or emit native code. Opening a file without a project cache must work. No editor overlay, recovery result or provisional diagnostic enters a build store.

### Identify inputs before demanding a body

1. Resolve each unit in the current graph. Include compiler and schema version, target, configuration, visibility, imports, implementations, profile, language options, resource policy and relevant debug or tooling requirements. Use content identities for sources, generated inputs and embedded bytes. A timestamp or document version alone is insufficient.
2. Extend [persistent declaration recipes](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/include/gti/persistent_declaration.h) and [instance identities](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/include/gti/instance_identities.h) so the compiler can identify a supported declaration before HIR discovery. Use logical owner, qualified declaration and overload signature, plus concrete type and value arguments. Reconcile later HIR identities with the same declaration. Ambiguous or unsupported mappings miss. Session-local syntax handles require retained storage and proven identity. Never persist pointers or dense IDs.
3. Separate the declaration interface from the body fingerprint as in RFC 0016. Include constructor initializers and implicitly selected operations. Start with conservative unit interfaces, [reverse imports and implementation peers](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/driver/verified_units.cpp#L71-L166). A new overload can invalidate a previous success or a failed lookup. Narrow only when the whole candidate set, visibility, constraints and negative lookups can be validated. Keep declaration order where observable.
4. Track executed compile-time bodies and their transitive inputs, including syntax inspected by macros, configuration and embedded data. Preserve evaluation limits and failure behaviour. Keep directives, generated syntax, unsupported specializations and position-sensitive expansions on the ordinary path whenever their dependencies cannot be represented.
5. Distinguish meaning from location. Store remappable anchors for diagnostics and occurrences. Rebind primary, related, expansion and fix spans to current source. If any needed mapping is ambiguous, recompute that answer. Include location in semantic or code inputs wherever the program can observe it.

### Validate the requested answer

The compiler records reads as the owning phases answer a request. An observation log alone cannot establish that all inputs were captured. A record contains its identity and input fingerprints, the outputs it covers, each dependency and the output consumed from it, its demand list, and the provenance required by each result. Begin with the full relevant summary for each dependency. Compare narrower fields only after auditing every reader. Untracked reads force a wider dependency or a miss.

1. Start from the roots required by the request. Preserve required diagnostics for otherwise unreachable application declarations. Include initializers, exports, tests, implicit cleanup and dispatch where applicable.
2. Look up candidate records before performing body work. Reject mismatched direct inputs or insufficient coverage. Validate recorded dependencies first, memoizing decisions for this revision. No record can validate itself through a cycle.
3. Treat mutually recursive functions as a group. Validate the whole group's inputs and external dependencies together. On a miss, use the existing solver until facts settle. Rediscover edges and regroup if demand changes. If the graph or result cannot be established, use the complete path.
4. On a hit, install only the proven outputs and replay demands, including on-demand bodies and preamble obligations. On a miss, run the ordinary owning phase, record current dependencies and remove obsolete edges. A changed body always gets its own required checks. Stop propagation to a caller only when every output it consumed still matches. A changed demand list still updates reachability and code generation.
5. Reconcile program-wide checks, diagnostics and root coverage for this request. Commit finished results together for the current generation. A cancelled attempt cannot replace a completed generation. Eviction, a missing record or a failed rebind changes cost only.

Share the decision at [lexical](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/semantic_body_analysis.cpp#L4365), [on-demand](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/semantic_body_analysis.cpp#L5216) and [deferred](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/semantic_body_analysis.cpp#L5561) analysis and at the concrete instance provider. A lookup only in `ensureBodyAnalyzed` misses the other paths.

### Reuse within and across requests

Give an analysis using an editor cache or an adopted preamble the same opportunity for **local** instance reuse as a build. Consult completed local results first. Validate an eligible older result before bringing it into the current analysis. Keep the [identity journal and rebasing checks](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/semantic_instance_reuse.cpp#L424-L463). Make only independently eligible results available to later generations.

The [program-effect sweep](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/semantic_flow_analysis.cpp#L643-L694) can already offer a clean concrete analysis to HIR in local mode. Preserve the sweep's own effect collection. Enabling a more permissive eligibility flag on the shared editor cache would let analysis-local identities escape. Extending cross-revision eligibility to application instances requires the dependency and rebinding rules above.

### HIR, MIR and the build driver

Semantics owns names, types, overloads and semantic facts. HIR owns concrete discovery and executable demands. MIR owns flow, effects, cleanup and verification. Each phase produces its own portion of a summary. An early request can use a previously validated later-phase result only after proving its complete inputs. Otherwise it demands that phase normally. A semantic result cannot predict a settled MIR fact.

Use [application facts](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/include/gti/application_functions.h) and [MIR summaries](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/mir_function_summary.h) to inventory what consumers need. Keep existing expression assignments and verification receipts at their current scope. A record that lacks the evidence needed to omit a body can still answer narrower semantic queries. Preserve required whole-program checks and [full library-body confirmation](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/src/compiler/frontend.cpp#L2429-L2447), including when a partial analysis reports no diagnostic. Initially run these checks in full wherever equivalent evidence is missing.

The driver retains `CompilationRequest`, `ExecutableBuildRequest`, the existing replacement and fallback rules, object selection and linking. A validated caller summary can save frontend work independently of whether its LLVM partition needs emission. LLVM still consumes only verified lowering. Formatting and syntax highlighting retain their current inputs.

### Publishing diagnostics during edits

Track findings by analysis root, owning declaration or program scope, check and source revision. Related locations belong to the finding even when they are in other files. The LSP assembles each document publication from validated contributions for that version. An unchanged diagnostic in a different open root remains the responsibility of that root.

* A fast query can replace its own findings when it covers the relevant check. Explicitly empty results clear that owner's findings. Revalidate independent contributions and retain them. Never clear an entire file merely because one body succeeded.
* If removing a previous finding needs a caller, dependency or program-wide check that is still pending, schedule that check promptly. Where the protocol cannot represent partial coverage safely, defer the replacement publication. Never label a partial result complete or present obsolete spans as current.
* Check the document version, project revision and all overlay generations again at publication. Discard superseded work. Changing or closing a dependency overlay invalidates its consumers even when their own text has not changed.
* Hover, definition, completion, references, rename and fixes request their own coverage. Preserve the [incomplete-source contract](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/architecture/lsp.md#incomplete-source). Cursor-marker recovery stays request-local. Decline a rename or fix when its required coverage cannot be established.

## Compatibility and migration

This extends the clients of RFC 0016 and preserves its semantic requirements. It adds no command, manifest field or protocol extension. Keep the current paths as the fallback and an internal way to disable the new reuse for comparisons. Initially run validation alongside fresh analysis without using its answers. Enable reuse separately by phase and client after the corresponding gates pass.

Keep `records-v1`, `verified-units-v1` and `frontend-v3` behind driver adapters. Treat any missing required field as a miss. If later evidence justifies new portable fields, version their encodings and reject incompatible producers. Users need no manual migration. The existing `--no-cache` build remains independent of persistent reuse.

RFC 0016 requires byte-identical executables in its rebuild comparisons. [Current replacement builds](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/architecture/build-and-driver.md#rebuilding-edited-functions) retain overridden functions and document equivalent behaviour with different bytes. Compare the new frontend enabled and disabled under identical code generation and link decisions. Also compare against a clean build and report byte differences separately. This proposal grants no waiver of RFC 0016's requirement.

## Safety and correctness

* Keep all ownership, lifetime, initialization, aliasing, failure, cleanup and explicit unsafe obligations. Equality of a signature alone never establishes equality of inferred behaviour. Incomplete proofs trigger fresh checks. If a required property remains unproven, preserve the fresh compiler's rejection.
* A cached declaration, available symbol or compiled library cannot turn a partial editor analysis into a verified program. Preserve local verification of package content, driver path checks, checksums, target matching and atomic publication. Never promote a failed or cancelled build.
* Readers hold immutable generations. Keep syntax, source buffers and symbol ranges alive for every retained reference. Rebase or reject dependent identities before use. A new generation cannot mutate a snapshot serving another request.
* Bound dependency traversal, retained generations and memory. On budget exhaustion, drop optional cached state and use the normal checked path under the original compilation limits. Replaying compile-time work must preserve resource-limit diagnostics. If equivalent accounting is unavailable, evaluate again.

## Performance and resource costs

The hypothesis is that validating unchanged dependencies is cheaper than repeating body analysis and lowering. Fingerprinting, reverse edges, dependency traversal, source rebinding and retaining additional semantic data have CPU and memory costs. Large interface changes may invalidate most of a project. Memoize validation within a revision and measure cold opens and full invalidations to expose overhead.

Charge retained syntax, semantic deltas, reverse edges, locations and diagnostic payloads to bounded caches. Report retained bytes, peak resident memory, evictions, disk reads and writes, and time spent validating hits and misses. Avoid retaining whole HIR or MIR programs per open document. This design introduces no runtime checks or required code size increase. Measure executable size and behaviour independently of frontend savings.

## Alternatives and tradeoffs

| Alternative | Benefit | Cost or limitation |
| --- | --- | --- |
| Continue individual LSP shortcuts | Small, targeted changes | A missed eligibility condition can return the user to full latency. The build gains little. |
| Use only `.gtilib` or existing native replacement records | Reuses checked package inputs and native objects immediately | Same-package edits, unsaved overlays, broken programs and local bindings still need analysis. |
| Persist every semantic snapshot or introduce a daemon first | Could reduce startup and serialization across commands | Adds lifetime, compatibility and memory costs before the compiler can prove which facts survived an edit. |
| Shared validation with conservative invalidation | One dependency contract for both clients, incremental adoption | Requires a complete inventory of consumed facts. Broad fingerprints will initially miss some valid reuse. |

## Unresolved questions

Before enabling the affected paths, resolve the following questions with evidence.

1. Which body-derived facts and program-wide checks are still read outside the summary and demand providers? Identify an owner and a fresh fallback for each. This continues the inventory in RFC 0016.
2. What latency, memory and cold-start budgets should gate each workload on supported runners? Establish them on a pinned baseline before enabling each path. Which parts of the editor's retained data should share an eviction budget?
3. How will the project reconcile the byte-identity requirement with existing replacement linking? This requires an explicit decision if the requirement changes.

Fine-grained lookup dependencies, independent identities for generated bodies, additional portable payloads and a shared daemon can be evaluated separately. None is needed for conservative initial reuse.

## Implementation plan

Each slice takes place in GTI after a design decision. Track compiler work in the [performance plan](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/plans/performance-tooling.md), build integration in the [build plan](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/plans/build-system.md) and editor measurements in [LSP evolution](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/plans/lsp-evolution.md). Use the same implementations for milestones shared with RFC 0016.

| Slice | Prerequisite and deliverable | Evidence to advance |
| --- | --- | --- |
| 1. Count work | Extend [build work counts](https://github.com/lang-gti-official/gti/pull/837) and LSP traces with unique requests, repeated visits, phase, miss reason, fallback and cancellation. | Pin comparable workload inputs. Distinguish restored results from merely loaded units. |
| 2. Combine instance reuse modes | With counts available, enable local reuse alongside preambles and editor generations. Keep separate admission and publication rules. | Fewer repeated eligible analyses in a measured editor workload, equivalent effects, diagnostics and source identities, bounded retention. |
| 3. Validate in parallel with fresh analysis | Reuse RFC 0016's summary and identity work. Extract shared comparisons from [#859](https://github.com/lang-gti-official/gti/pull/859) and the unit scheduler. Audit every read for the first supported functions. | Compare each predicted hit, replayed demand and invalidation with fresh results. No unexplained mismatch. |
| 4. Reuse application results | Admit validated ordinary function results for both clients. Add current occurrence and diagnostic coverage for the editor. Extend to eligible application instances as identities become available. | An unrelated error no longer forces independent clean bodies to be rechecked. Both exact undo and a different valid repair clear correctly. |
| 5. Carry demands through HIR and MIR | Use settled summaries and existing receipts at their proven scope. Preserve required confirmations and global checks. | Fewer body lowerings on warm edits, including a same-package framework workload. Verification and runtime behaviour remain equivalent. |
| 6. Integrate persistent inputs | Feed eligible build and package records through the same validator. Extend storage only for measured misses with portable representations. | Reuse survives process restart. Stale, incompatible, absent and corrupt records fall back correctly. |

## Validation and release criteria

### Correctness gates

Run deterministic and seeded edit sequences with the new reuse enabled and disabled. Compare every completed generation with a fresh request at the same revision and scope. Record enough input and seed information to reproduce disagreements. A discrepancy blocks enabling the affected path.

* Compare acceptance, diagnostic codes, severity, spans, related locations, fixes, demanded instances, effect summaries and verification outcomes. Test unchanged interfaces, inferred contract changes, overload additions and removals, recursive groups, dispatch, layout changes, compile-time inputs, generics, shifted source locations and a changed implementation peer.
* Compare hover, definition, completion, references, semantic tokens, rename and code actions. Exercise rapid typing, cancelled checks finishing late, two open roots sharing a dependency, dirty and closed overlays, malformed syntax, missing imports and a broken unrelated function. Assert the publication sequence as well as the final state. Clearing one finding must preserve others.
* Extend [edited-body diagnostics](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/tests/lsp/diagnostics/edited_body_borrow.jsonl), [complete MIR after a fix](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/tests/lsp/diagnostics/complete_mir_after_fix.jsonl) and [lifetime edits](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/tests/lsp/lifetimes/declared_store_edits.gti). Exercise both a changed obligation and unchanged caller facts. Keep negative cases rejecting and positive cases accepted.
* Run edited programs on LLVM and compare output, exit status, defined failure and cleanup with fresh builds. Test clean restart, cache eviction, relocated sources, target and configuration changes, damaged records, disabled caches and fallback modes. Preserve existing build gates and document any binary differences under the compatibility rule above.

### Performance gates

Use an optimized toolchain. Pin compiler and server identity, fixture revision, package layout, machine, profile, editor settings and edit sequence. Compare the current implementation, new implementation and reuse-disabled reference. Report cold, settled and interrupted runs separately. Include a small file, the library workflow, [rebuild_work_counts](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/tests/project/rebuild_work_counts/test.transcript), [edited_functions](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/tests/project/edited_functions/test.transcript), Glazier Notes and Counter, both within a package and through a compiled dependency where available.

Measure from sending the change to **first correct error**, **first correct removal** and **complete diagnostics** separately. A stale or transiently incorrect result fails correctness. Include a different valid repair so an undo-only shortcut cannot satisfy the gate. Collect at least 30 settled samples per measured edit class for latency comparisons, report sample count, median and p95, and include phase work, validation cost, peak memory and cold-start overhead. Report build time and body counts for unchanged, local and interface edits.

As a deterministic work gate, add an eligible two-function fixture like the price example. After a warm multiplier edit, require zero fresh body analyses of the unchanged caller in both clients. Prove that changing a consumed contract does recheck that caller.

Require a repeatable improvement in both error and repair latency on the affected large workload, fewer repeated semantic requests and lowerings on eligible edits, and no regression against agreed budgets or the existing build work bounds. Maintain permanent representative editor and project regressions. Update canonical frontend, semantic, HIR, MIR, driver and LSP documentation as each change lands. Implementation CI and release evidence follow GTI policy.

## Decision record

2026-12-12. Draft for review. No decision on this extension or implementation is recorded. The [decision for RFC 0016](https://github.com/lang-gti-official/rfcs/pull/17#issuecomment-7458882344) covers the earlier build design.

## References

* [RFC 0016 proposal and discussion](https://github.com/lang-gti-official/rfcs/pull/17) define the input fingerprints, summary cutoff, package and application milestones and remaining inventories.
* [ADR 005](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/decisions/005-lsp-compiler-semantics.md) places semantic authority in the compiler. [ADR 032](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/decisions/032-compiled-library-bundles.md) describes the compiled-library boundary.
* [Semantic instance reuse](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/architecture/semantic-analysis.md#instance-reuse-across-snapshots), [LSP document state](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/docs/architecture/lsp.md#document-state) and the [benchmark harness](https://github.com/lang-gti-official/gti/blob/ef43d22281f9d89da64f98fd55ba62a4b3619554/scripts/lsp_benchmark.py) describe existing editor mechanisms and measurements.
* [#778](https://github.com/lang-gti-official/gti/pull/778), [#816](https://github.com/lang-gti-official/gti/pull/816) and [#859](https://github.com/lang-gti-official/gti/pull/859) provide immutable editor inputs, verified body reuse and edited-function builds respectively.
* [#787](https://github.com/lang-gti-official/gti/pull/787), [#793](https://github.com/lang-gti-official/gti/pull/793) and [#836](https://github.com/lang-gti-official/gti/pull/836) are related experiments in reuse, dependency tracking and rebinding. Their techniques need independent coverage before adoption.
