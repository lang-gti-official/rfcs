# RFC 0016: Input-addressed incremental compilation

| Field | Value |
| --- | --- |
| Status | accepted |
| Authors | @gti-language-official (with Claude) |
| Created | 2026-12-06 |
| Updated | 2026-12-06 |
| Area | compiler |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/17 |
| Decision | https://github.com/lang-gti-official/rfcs/pull/17#issuecomment-7458882344 |
| Implementation | https://github.com/lang-gti-official/gti/pull/837 |
| Supersedes | none |
| Superseded by | none |

## Summary

After an edit, the compiler should do work in proportion to what the edit can affect, not to the size of the program. This proposal replaces the current reuse layers, which are keyed on the output of a stage and therefore run that stage first, with one mechanism keyed on a function's inputs. Each function and each generic instance gets a persisted record. If the record's inputs are unchanged, the compiler does not parse, check or lower that body. A body that is re-checked compares its new inferred summary with the old one, and its callers are left alone when the summary is unchanged.

This is an accepted design and not an implementation claim. The measuring tool it relies on is implemented in [gti#837](https://github.com/lang-gti-official/gti/pull/837).

## Motivation and goals

The goal is an edit-rebuild loop comparable to Rust's on the same kind of program: a one-body edit to a small application over a large framework should rebuild in about the time it takes to re-check that body, regenerate its object file and link.

### What happens today

Measured on `gti` main `76cf42dc3`, macOS arm64, dev profile, with the Glazier 0.1.3 registry package. The edit changes one token in `Note::label` in `examples/notes/view.gti` (`title.size() < 1` to `title.size() < 2`). The Notes application is about 130 lines over a framework of about 28,000 lines. Counts come from temporary counters at the entry of each routine.

| For one changed body | Count |
| --- | ---: |
| Function bodies analysed by semantics | 9,418 |
| Of those, generic instance analyses | 7,015 |
| Functions lowered to HIR | 6,230 |
| MIR bodies lowered | 35,312 |
| MIR bodies given to the verifier | 35,072 |
| Whole-program MIR lowering passes, staged programs included | 1,628 |
| Wall time | 15.8 s |
| Instructions retired | 239 billion |

The phases were checking 5.0 s, HIR 2.0 s, MIR 4.7 s and emitting 2.6 s. A rebuild with no change took 0.95 s. The same edit build reported "reused 6843 verified function bodies", "reused 6/8 LLVM code generation units", "reused compiled package code at 118 call sites" and a dozen other reuse lines.

The small fixture `tests/project/rebuild_work_counts` in gti#837 shows the same shape on `2ee05c009`: a one-body edit to a five-function application analyses 518 function bodies, lowers 1,142 MIR bodies in 13 passes and emits all 173 LLVM functions.

### Why the existing reuse does not shorten the build

Each of these was read in the source at the commits above.

- **Library code is matched by regenerating it.** `src/compiler/llvm/package_code.cpp` names a package function's native symbol by the SHA-256 of the printed LLVM IR that the consumer has just produced for that function. The consumer has parsed, checked and lowered the library function before it learns that the code already exists.
- **Verification receipts are keyed on the lowered body.** `src/compiler/mir_body_verification_key.cpp` writes the freshly lowered MIR body into the key that looks up its verdict.
- **Code generation units are keyed on their bitcode.** `LlvmCodegenUnitCache::lookup` in `include/gti/llvm_backend.h` takes the unit's serialized bitcode, so every LLVM function is emitted before any object is reused.
- **MIR lowering is a whole-program fixed point.** `MirLowerer::lowerVerified` in `src/compiler/mir_lowering.cpp` lowers the program as a seed, again as a provisional program, verifies that, lowers a final program and repeats while inferred failure effects change. A caller's MIR depends on facts inferred from its callees' bodies, and callers are lowered before those facts are known.
- **Generic instances are checked again in every build.** `InstanceAnalysisCache` (`include/gti/instance_analysis_cache.h`) reuses concrete analyses only inside one editor process and states that artifact builds never use it.
- **Identities are local to a process.** `mir_body_verification_key.cpp` notes that IDs are allocated per program, and `include/gti/persistent_declaration.h` covers non-generic namespace functions with scalar parameters. Every persisted artifact therefore needs its own translation layer.
- **The fast path is a special case.** `checkChangedBodies` in `src/driver/runtime_text_replay.cpp` pastes the edited body into a synthetic program with `int` and `bool` parameters and compiles that program. A body that names a type or calls another function cannot qualify.

The fast path matters as evidence. gti#831 reports 1.21 s for a Notes rebuild whose edited helper qualified for it. When body work is skipped, the remaining cost of loading, declaring, generating one unit and linking is already in the target range.

### Success

- After a one-body edit that changes no signature, layout or inferred summary, the counts above are bounded by the edited function's own code generation partition, whatever the size of the program or its dependencies.
- No library body and no previously checked generic instance is analysed, lowered or emitted in a consumer.
- An incremental build produces the same executable bytes as a build with the cache disabled.

## Non-goals

- Changing GTI's rule that callers may rely on facts inferred from a callee's body. Declared lifetimes and effects in signatures would give the same independence, but that is a language change and belongs in its own proposal.
- Persisting the whole semantic catalog between processes. Declarations are analysed again in each process. See [Performance and resource costs](#performance-and-resource-costs).
- A compiler daemon. The records proposed here are what a daemon would hold in memory, so one can be added later.
- Release-profile optimization across functions. This proposal targets the dev profile. Optimizing profiles keep their current whole-program behaviour until cross-function inlining inputs are recorded.
- The language server. It keeps its own in-process reuse and may adopt records later.
- Faster cold builds, apart from the single-pass MIR lowering in slice 3 and package records reused across applications in slice 5. Cold-build throughput is tracked in the gti performance plan (`docs/plans/performance-tooling.md`).

## Guide-level design

Nothing changes in the language or in a project's files. A user sees the same commands and the same output bytes.

`gti build --verbose` already ends with a work line in gti#837:

```text
gti: work: analysed 518 function bodies (284 generic instance analyses); lowered 151 functions to HIR; lowered 1142 MIR bodies in 13 program passes; checked 904 MIR bodies; emitted 173 LLVM functions
```

Under this proposal the same edit would report counts near the size of the edited file's partition, which has four members. The example below is the intended result for that fixture, not a measurement:

```text
gti: work: analysed 4 function bodies (0 generic instance analyses); lowered 4 functions to HIR; lowered 4 MIR bodies in 1 program passes; checked 4 MIR bodies; emitted 4 LLVM functions
```

Three kinds of edit behave differently:

- **A body edit that keeps its summary.** Only the edited function's partition is rebuilt.
- **A body edit that changes its summary**, for example a function that newly keeps a reference to an argument or can newly fail. The function's direct callers are re-checked. Each of those stops the spread if its own summary is unchanged.
- **A signature, type or macro edit.** Bodies in every source unit that imports the edited unit are re-checked. This is the coarse rule of the first version; slice 9 narrows it.

`--no-cache` and `--no-incremental` keep their meaning. A new validation mode recomputes every record it would have reused and fails on any difference.

## Semantic rules

The proposal adds no language rule. It must preserve every existing one, so this section states the contract the mechanism has to meet.

1. **Equivalence.** For every program and every sequence of edits, a build that reuses records accepts, rejects, diagnoses and emits exactly what a build with reuse disabled does. Diagnostics may differ only in order where today's order is already unspecified.
2. **A function's summary is its whole body-derived interface.** Every fact that another function's checking, lowering or code generation reads from a callee and that is derived from the callee's body belongs to the summary: a deduced return type, return-borrow origins and published text fields, retained and escaping arguments, storage accesses, whether it can raise a defined failure, whether it returns, and the facts that fix its call ABI. A reader may not consult a callee's body for anything else.
3. **Compile-time evaluation reads bodies.** A constant evaluation or macro expansion depends on the full bodies it executes. The record of the function that asks for it lists those bodies' content fingerprints as inputs, not their summaries.
4. **Summaries are computed callee-first.** The summary of a function is a function of its body and its callees' summaries. Mutually recursive functions form one group and are solved together by the existing monotone iteration.
5. **No trust is added.** A record is local build-cache state under the workspace. A record that arrives with a package is used only under the existing local verification receipt for that exact archive. A missing, corrupt or mismatched record means the ordinary path runs.

Unsupported shapes in the first version, each because its inputs are not yet recorded: optimizing profiles, raw-pointer audit builds, and bodies in a source unit that defines macros or uses source directives. These take the ordinary path.

## Compiler and tooling design

### Stable identities

Every function, constructor, destructor, lambda, class and generic instance gets an identity that is equal in two processes: the logical owner already defined by `PersistentDeclarationOwner` (package, target, module, unit), the qualified name, a parameter-type recipe to separate overloads, an ordinal within its owner for lambdas, and for an instance its concrete arguments as type recipes. `persistent_declaration.h` is extended from its scalar profile to every type; a shape it cannot encode has no identity and takes the ordinary path. Native symbols are derived from the identity. [RFC 0005](https://github.com/lang-gti-official/rfcs/pull/6) owns the spelling.

### Fingerprints

- **Body fingerprint.** The body's tokens, with positions relative to the start of the function. Moving a function does not change it.
- **Interface fingerprint of a declaration.** What other code can observe without the body: signature and declared contracts of a function, fields, members and layout facts of a class, enumerators, constant values, concept definitions and macro definitions.
- **Interface fingerprint of a source unit.** The combined interface fingerprints of its declarations and of the units it imports.
- **Summary fingerprint.** The canonical encoding of the summary in rule 2.

Absolute source positions are inputs only where the output contains them: debug information and source-location text used at run time. A build without source-level debugging does not re-check a function because lines above it moved.

### The function record

One record per function and per generic function instance, stored under the workspace build cache and addressed by identity.

| Inputs | Outputs |
| --- | --- |
| Compiler build, target, profile and configuration | Diagnostics to replay |
| Body fingerprint and the function's own interface fingerprint | Summary and its fingerprint |
| Interface fingerprint of the function's source unit | Demand list: the functions, instances and classes it requires, by identity |
| Summary fingerprint of each callee it resolved | Its code generation partition and symbol |
| Content fingerprints of bodies it evaluated at compile time | |
| For an instance: the generic definition's fingerprints and each argument type's interface fingerprint | |

A generic class instance has a smaller record of the same kind holding its layout and its checked copy, move, borrow and transfer properties.

The first version stores no HIR or MIR. Slice 9 adds stored MIR.

### Build algorithm

1. Load, hash and parse as today. Bodies stay unparsed until needed, as the parsed-body cache already arranges.
2. Analyse declarations and seal the catalog, as today.
3. Compute interface fingerprints.
4. Walk the program from its roots (the entry point, exported functions, the test catalog, global initializers and the members of classes with dynamic dispatch) over demand lists. For each function reached:
   - If its record exists, validate the inputs. Validating a callee's summary fingerprint first validates that callee, so validation runs callee-first. A valid record installs its summary and enqueues its demand list. Its body is not touched.
   - Otherwise analyse the body against the catalog, lower it with its callees' final summaries, check it, derive its summary and write the record. If the new summary fingerprint equals the old one, records that listed it remain valid.
5. Group functions into code generation partitions: one per source unit for ordinary functions, and one per defining unit and instantiating package for instances. A partition's key is its members' identities and record fingerprints with the code generation options. A partition whose key is unchanged keeps its object and no LLVM IR is built for it. A changed partition re-analyses and lowers all its members in memory; this is what bounds the work to one file while no MIR is stored.
6. Link the reused and new objects.

`SemanticVisitor::Impl::ensureBodyAnalyzed` is the existing demand point in semantics. It becomes the place that installs a summary from a valid record. MIR and LLVM already represent a function without a body: `MirFunctionInstance` has `definitionKind`, `externalSymbol`, `effectSummary`, `mayRaiseDefinedFailure` and the return-borrow fields, and with `lowerLibraryOnlyInstanceBodies` off the editor path already lowers an omitted instance as a signature-only declaration and checks its callers against it (`include/gti/frontend.h`). The change is that such a declaration carries the recorded summary as authority, where today it is conservative.

### Dependencies

Building a package writes the same records and partitions for the package's own target. A consumer validates the package once, by the fingerprint the driver already computes for the compiled library, and then treats every record in it as valid. Instances the package created, such as its own `vector<Element>`, are found in its records and objects and are not instantiated again. The standard library is one more package built this way with the toolchain. Binding by IR hash in `package_code.cpp` is removed.

### Program-wide steps

Some steps read the whole program today. Each must either become a per-function check that reads callee summaries, become a check over records that touches no body, or move to validation mode when it re-proves what records establish. The known ones are the lowering rounds and `verifyMirProgram` in `mir_lowering.cpp`, `deriveMirDefinedFailureEffects`, `closeConcreteProgramEffects` and program initialization in semantics, lowered-program verification, and LLVM admission inventory. `closeConcreteProgramEffects` belongs to slice 6, not slice 7: it analyses every reachable concrete instance from its body on every build, so application records cannot lower the counts while it runs. Slice 7 starts with a complete inventory of the rest, because this list comes from one profile.

### Validation mode

Under `GTI_COMPILER_VALIDATION`, the compiler recomputes every record it reused and fails if any output differs. The existing output-keyed machinery is exactly this check, so it becomes the validation path and stops being the production path.

### Diagnostics and tooling

Warnings in a reused body are replayed from its record. An error is never recorded; a failed body is checked again in the next build. `gti check`, audits and detached packages use the ordinary path at first. Formatting, Tree-sitter and the language server are unaffected.

## Compatibility and migration

No source or manifest change. The record store has its own schema version beside the existing cache directories, and an entry from another compiler build is ignored. Each slice lands behind the incremental project path that `--no-incremental` already disables. The existing reuse layers stay until the slice that replaces each one has met its count target, and are then removed or moved to validation mode. This proposal revises the direction of gti#787, gti#793 and gti#836, which extend reuse one body shape at a time.

## Safety and correctness

- The invariant is rule 1. It is tested by byte comparison of incremental and cache-disabled builds, which the project tests already do, and by a randomized sequence of edits to a fixture with a comparison after each one.
- Validation mode runs in the daily tier across the project tests.
- Borrow and lifetime checking still runs on every body that is analysed, with callee summaries as its inputs. A reused record means the same body was checked against the same summaries.
- The summary inventory in slice 2 is the main risk. A caller-visible fact that is left out of the summary gives a stale build. Slice 2 therefore includes a test that changes each summarized fact in a callee and requires the caller to be re-checked, and removes direct reads of callee bodies so a new fact cannot bypass the summary unnoticed.
- A record is written only after its body has passed every check, and atomically. Any failure to read one is a miss.

## Performance and resource costs

Measurements are in [Motivation](#what-happens-today). The rest of this section is estimate.

- **Per-process floor.** Declarations are analysed in every process. In one CPU profile of the Notes edit, semantic checking outside body analysis and program finalization was about 2% of main-thread samples, a few hundred milliseconds. With the 0.95 s no-change build and the 1.21 s reported in gti#831 for the existing fast path, a one-body edit to Notes should land between one and two seconds. This is the figure to confirm or refute after slice 6.
- **Cold builds.** Slice 3 removes the repeated program passes. Writing records adds hashing and I/O to a cold build. Both need measuring.
- **Disk.** Records without MIR are small: a summary, a demand list and fingerprints. Stored MIR in slice 9 is the large item and needs a size budget.
- **Memory.** Bodies that are not analysed are not held. Peak memory on an edit should fall with the counts. Not measured.

Acceptance is by work counts. Elapsed time on a shared machine has not separated small savings from noise in the implementation PRs so far.

## Alternatives and tradeoffs

- **Keep extending output-keyed reuse and shape-specific fast paths.** This is the current course. The measurements show every layer firing and the build still analysing the whole program.
- **Persist the whole semantic model**, as Rust does with crate metadata. It is the most general design and removes the per-process declaration cost. It needs every semantic structure to be serializable and lazily loadable. Deferred: the declaration cost is small next to body work.
- **A compiler daemon** that keeps the program in memory. It gives the lowest latency and avoids serialization. It needs the same invalidation rules, does nothing for a fresh process or CI, and keeps several gigabytes resident. It can be layered on these records later.
- **Dependencies only.** Stop at slice 5 and never analyse library bodies, without per-function records for the application. For a small application this captures most of the gain; the cost then grows with the application. It is the first half of this plan.
- **Declared contracts in signatures.** Removes inference across bodies and the summary machinery with it. A language change with a large migration; out of scope.

The tradeoff accepted here is a coarse first invalidation rule (a signature edit re-checks every importing unit) in exchange for a design whose records are small and need no serialized IR.

## Unresolved questions

- The complete list of body-derived facts that callers read. Slice 2 produces it.
- The complete list of program-wide steps. Slice 7 produces it.
- Whether lambdas have records of their own or belong to their enclosing function's record. This design assumes the latter.
- Partition size. One per source unit is simple; a large file makes each edit in it expensive until MIR is stored.
- How compile-time evaluation inputs are recorded for macros that inspect syntax, and how this joins the staged-program caches from gti#826.
- Whether warnings from dependency bodies are replayed or dropped in consumers.

## Implementation plan

Each slice has a count target on `tests/project/rebuild_work_counts`, whose bounds are lowered as the slice lands, and is confirmed on Glazier Notes. Slices 2 and 4 are enabling work and change no counts.

1. **Census and gate.** gti#837: the work line and the bounded fixture. Done when merged.
2. **Summary as one value.** Gather every body-derived fact a caller reads into one summary type with a canonical encoding. Route every read through it. Target: changing a callee body without changing its summary leaves the caller's MIR identical; the test for each summarized fact passes.
3. **Callee-first MIR lowering.** Lower in call-graph order so each function is lowered once with final summaries, iterating only inside a recursive group. Target: one program pass for a program without recursion, and MIR bodies lowered close to the number of bodies.
4. **Stable identities** for every function, class and instance kind, with symbols derived from them. Target: identities equal across processes and after moving the checkout.
5. **Dependencies by identity.** Package builds write records. Consumers install summaries and link objects without analysing package bodies or package-made instances. Remove IR-hash binding. Target: after an application edit, no function body from `shelf` or the standard library is analysed unless the application instantiates it with a type the package never used.
6. **Application records.** Records for the application's functions and instances with unit-level invalidation and summary cutoff; partitions keyed on records. The program-effect sweep (`closeConcreteProgramEffects`) reads recorded effect summaries for unchanged instances instead of analysing them. Target: the fixture edit analyses and emits only the members of `report.gti`'s partition, with zero generic instance analyses.
7. **Program-wide steps.** Inventory them and move each to summaries, records or validation mode. Target: the Notes one-body edit meets the time estimate above.
8. **Validation mode and randomized edit testing.**

#### Order after the Notes instance audit (2026-12-07)

A breakdown of the Notes edit's 5,560 generic instance analyses changes which slice pays off first for a framework-style application. Glazier's library modules are in the same package as Notes, so the compiler treats them as application code.

| Instances by their types | Analyses | Distinct |
| --- | ---: | ---: |
| Standard-library types only | 1,446 | 774 |
| Types of the Glazier package or its dependencies | 3,837 | 1,921 |
| Notes's own types | 277 | 134 |

2,922 of the analyses came from the program-effect sweep and 2,419 from HIR. gti#845 removed most of the HIR repeats within one build. Slice 5 can remove at most the first row for such an application, so slice 6, with the sweep, is where its edit work goes away. Slices 5 and 6 may proceed in parallel; for single-package applications slice 6 comes first. An application that consumes the framework as a compiled package (a separate `lib.gti` package) moves the second row into slice 5's reach; measuring both layouts tells the two slices apart.

The edit also gave 14,318 MIR bodies to the verifier for 6,650 lowered bodies. If the second check re-proves bodies already verified in the same build, it moves to validation mode with slice 7's inventory ahead of the rest of that slice.
9. **Refinements**, each on its own evidence: stored MIR for per-function partitions, recorded lookups in place of unit-level invalidation, persisted per-unit catalogs, and optimizing profiles.

## Validation and release criteria

- The fixture bounds in gti#837 reach the targets of slices 3, 5 and 6 and never rise.
- Glazier Notes and Counter one-body edits are reported as counts and as elapsed time, with the compiler and source identities.
- Incremental and cache-disabled executables are byte-identical in every project test that edits and rebuilds.
- Negative cases: a summary change re-checks callers and reports the same diagnostic as a clean build; a layout change re-checks importers; a changed macro or constant re-evaluates its users; a corrupt or truncated record is a miss.
- Validation mode passes on the project tests in the daily tier.
- `docs/architecture/build-and-driver.md` and `docs/architecture/mir.md` in the compiler repository describe the record, the summary and the lowering order when each lands.

## Decision record

2026-12-06. The project owner delegated the choice of frontend reuse strategy to this proposal's author during the session that produced the measurements, asking for whichever strategy leads to the fastest compile times. The author's choice is the design in this document: reuse keyed on inputs with per-function records and summary cutoff, in place of further output-keyed receipts and shape-specific fast paths. That answers the open question recorded in gti#787. At that point the document stayed `draft`.

2026-12-06, accepted. The project owner accepted this RFC in the same session, after the draft was published, and the [decision comment](https://github.com/lang-gti-official/rfcs/pull/17#issuecomment-7458882344) on the proposal PR records it. The accepted scope is the design as written at e784ffa. The reason is the one given for the delegation: the owner wants the strategy expected to give the shortest rebuilds after an edit. Two conditions apply. The questions under "Unresolved questions" stay open and are settled in the slices named for them. A material change to the semantic rules needs renewed approval or a replacement RFC. Acceptance authorizes the design and the implementation order. Only slice 1 has an implementation PR, gti#837, which had not merged when this was recorded.

## References

- [gti#837](https://github.com/lang-gti-official/gti/pull/837): the work census, the bounded fixture and the measurement record in `docs/plans/performance-tooling.md`.
- [gti#787](https://github.com/lang-gti-official/gti/pull/787) and [gti#793](https://github.com/lang-gti-official/gti/pull/793): earlier drafts that restore checked and lowered scalar bodies and record the open strategy decision.
- [gti#831](https://github.com/lang-gti-official/gti/pull/831): the isolated-body path and its 1.21 s measurement.
- [gti#836](https://github.com/lang-gti-official/gti/pull/836): early reuse of dependency bodies for closed scalar contracts, with its own entry counts.
- [RFC 0005](https://github.com/lang-gti-official/rfcs/pull/6): symbol mangling, which owns the spelling of identity-derived symbols.
- [RFC 0006](https://github.com/lang-gti-official/rfcs/pull/7): parallel code generation units, which this proposal's partitions must stay compatible with.
- rustc's incremental compilation (query results with dependency fingerprints and early cutoff) is the model for validation order and summary cutoff. GTI's summaries take the place of the signatures Rust checks against.
