# RFC 0025: Tracked generated build outputs

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official |
| Created | 2027-01-01 |
| Updated | 2027-01-01 |
| Area | tooling |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/27 |
| Decision | pending |
| Implementation | none |
| Supersedes | none |
| Superseded by | none |

## Summary

Let a registered generator return a declared set of data files to the GTI driver. Track, validate and publish them with a successful build. Libraries choose the format. The compiler retains authority over source declarations.

## Motivation and goals

A desktop release needs a compatibility manifest shared with its service. A simulator needs an inventory of channels that can be compared against a hardware build. A handwritten export step can drift from the checked executable.

At 2aae5d9c2 the approved build-script output schema enumerates native inputs such as C sources, include paths and libraries. The driver has specific reports and generated bindings. RFC 0018 tracks macro file reads. None of these interfaces offers a general checked contract snapshot to a library that returns product data with dependency tracking.

## Non-goals

No arbitrary macro writes, additional host execution privileges, generated source re-import, compiler-defined wire format, deployment or remote publication. Programs can use in-memory generated bindings without this optional export facility.

## Guide-level design

Illustrative project registration for the proposed output stage.

```toml
[outputs.contracts]
producer = "protocol.emit"
targets = ["api", "app"]
files = ["contracts.json"]
```

The package registers a checked compile-time producer and declares its complete output set. Each selected target independently publishes its own contracts.json under its build output root. A release test compares normalized protocol identifiers, compatible versions and data layouts across the two outputs. It need not compare private implementation details.

A different project selects `device.inventory` for hardware and simulation targets and declares `channels.json`. Both libraries supply their own encoders. A plain single-target generator can also emit a file from tracked inputs without using function discovery.

## Semantic rules

1. Resolve producer identity through explicit package imports and validate target names, bounded output paths and unique ownership before running any producer. Require normalized portable relative names. Reject absolute paths, parent traversal, symlink escapes, case collisions and reserved driver files.
2. After semantic checking, pass immutable selected public records, target facts and tracked inputs to a bounded producer. It returns a finite mapping from declared path to owned bytes or diagnostics. Each path appears exactly once. Missing or extra outputs, conflicting producers and exceeded byte or evaluation limits fail the build. The driver alone handles file I/O.
3. Keep results separate from same-build compilation inputs. Reject producer cycles and reads of this build's output tree. An exporter cannot add declarations, change linker flags or select more packages. An input recorded through RFC 0018 retains its original access and invalidation rules.
4. Stage a complete target-specific set under a fresh generation directory. Validate lengths and digests. Only after successful compilation, link and producer validation atomically replace the per-plan publication record naming the immutable executable and data set. Readers resolve one record per operation. A failed build leaves the prior successful record intact and returns failure. Remove abandoned staging data safely.
5. Record schema version, effective plan, producer and toolchain identities, tracked input identities, public snapshot identity, output names, lengths and digests. Require deterministic ordering. No ambient clock, credentials, absolute source paths or process addresses in implicit inputs. Verify restored files on cache hits and regenerate missing or corrupt entries.
6. Each target publishes independently. A failed multi-target invocation must report which plans succeeded and withhold any aggregate success record. Cross-target compatibility is library policy. Build checks and editor analysis may validate producers without publishing files.

## Compiler and tooling design

Extend the shared build graph with a terminal producer node. Preserve build-script approval and source pinning. Reuse frontend compile-time evaluation and resolved metadata where available. HIR, MIR, LLVM and runtime execution remain unchanged. The LSP points failures at the output declaration and producer source. Build reports list relative paths, owners, cache status and failure causes. Expose a read-only lookup by plan and output name.

## Compatibility and migration

Opt in through versioned manifest support. Existing native output schemas, build reports and manually managed release scripts continue to work. Test compatibility with simultaneous legacy native inputs and new data outputs. No new implicit artifact for existing projects.

## Safety and correctness

Return owned data through a bounded interface. Use safe directory-relative file operations and avoid following links across validation and publication. Keep distinct plans and concurrent writers isolated. Never expose private bodies or secret process state through compiler metadata. A manifest digest detects stale data and confers no deployment trust.

## Performance and resource costs

Measure clean and cached time, peak staged bytes, memory, contention and cleanup for small manifests and many files. Compare unchanged and single-input rebuilds with a standalone exporter. No extra runtime work in the executable. No measurements yet.

## Alternatives and tradeoffs

A standalone post-build CLI is suitable for prototypes but must reconstruct exact input identity and publication ordering. Extending the native build-script list alone would place typed metadata consumption before the facts exist. A writable procedural macro API would make ordinary analysis side-effecting.

## Unresolved questions

Should the first implementation accept only one file per producer? How should retention interact with concurrent readers? Can existing build report infrastructure provide the publication record?

## Implementation plan

1. Define output registration, immutable producer request, limits and validation.
2. Add transactional publication, reporting and cache verification for one target.
3. Exercise concurrent targets, tracked input edits and both umbrella fixtures.

## Validation and release criteria

- Reject undeclared paths, duplicate names, escape attempts, failed producers and stale cache entries. Interrupt a link and a write. Verify readers see only complete successful generations. Check and LSP must leave publication unchanged.
- **Desktop and service**. Compare generated public API and component manifests for compatible builds. Change a contract and prove the release test catches an incompatible client. A layout-only change keeps the old protocol usable.
- **Hardware and simulator**. Generate matching channel inventories without the distributed framework. Change a channel number and verify invalidation and a failing stale-pair comparison.
- Publish reproducibility results across clean roots, concurrent builds, resource measurements and migration guidance before release.

## Decision record

2027-01-01 — Draft recommendation. Treat durable data export separately from in-memory declaration generation. Both projects exercise it, while basic cross-environment calls remain possible without file output.

## References

- [Current driver](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/architecture/build-and-driver.md#approved-package-build-scripts), [output parser](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/src/driver/build_script.cpp#L383), [failure transcript](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/tests/project/build_script_explicit_output_errors/test.transcript) and [tracked macro reads](0018-macro-file-input.md)
- [Umbrella proposal and paired acceptance projects](https://github.com/lang-gti-official/rfcs/pull/24)
- [Frontend semantic authority](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/decisions/001-frontend-semantic-authority.md) and [LSP authority](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/decisions/005-lsp-compiler-semantics.md)
- [Declared function attributes and scoped contract discovery](https://github.com/lang-gti-official/rfcs/pull/25)
- [Checked declaration generation across environments](https://github.com/lang-gti-official/rfcs/pull/26)
