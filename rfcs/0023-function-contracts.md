# RFC 0023: Declared function attributes and scoped contract discovery

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official |
| Created | 2027-01-01 |
| Updated | 2027-01-01 |
| Area | language |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/25 |
| Decision | pending |
| Implementation | none |
| Supersedes | none |
| Superseded by | none |

## Summary

Extend GTI's declared attributes to namespace-scope functions. Give libraries an explicit, deterministic way to read selected public signatures and constant metadata at compile time. The snapshot contains no implementation bodies.

## Motivation and goals

GTI at 2aae5d9c2 already checks attribute objects on class-like declarations and instance fields. Static semantics §3.12.3 explicitly excludes functions. The reflection library describes methods and selected callable types. Neither selecting a known callable nor enumerating a type's methods discovers annotated free functions in an application module.

A framework wants a complete list of explicitly published actions. A device library wants a table of simulator entry points. Both should consume the same facts without parsing source or inspecting everything linked into a binary.

## Non-goals

No environment keywords, unscoped package scan, invocation authority, automatic exposure, body reflection, generated code or required network format. Discovery works without named environments.

## Guide-level design

Illustrative new use of an existing attribute type declaration pattern.

```gti
namespace device {
  [[attribute]] struct channel {
    uint64_t number = 0;
    public: channel() = default;
  };
}

[[device::channel(7)]]
export float read_temperature();
```

A consumer explicitly selects a visible module interface and the resolved type `device::channel`. A proposed `contracts_of(module, attribute_type)` query returns the record for `read_temperature` including the constant 7. An identically spelled type from another module does not match. A framework selects its own marker the same way. Query spelling is illustrative. A manifest or generator can supply module handles through checked imports.

A plain helper stays absent. An invalid argument such as a string for the numeric field points to the argument and field definition. A repeated channel number across functions is a device library diagnostic.

## Semantic rules

1. Reuse declared attribute lookup, type checking, constant initialization, argument defaults and one application per type. Allow free functions including async functions. Initially reject templates, local functions, methods, foreign declarations and variadics in this new placement. These shapes need specialization, receiver or ABI rules.
2. Attach facts to the canonical declaration. A definition may omit attributes from its prior declaration. Repeated facts must agree. For exported declarations put the contract on the interface. Reject additions hidden on a later definition. Keep overloads distinct by resolved declaration identity.
3. Query an explicit finite list of checked interfaces. Include only matching exported declarations directly owned by each selected module. No implicit transitive imports. Deduplicate by canonical identity and order by stable package identity, module, qualified name and canonical signature. Report a conflicting identity. No filesystem order or process addresses.
4. Expose a read-only descriptor with module identity, qualified name, parameter names and exact types, result, async status, calling restrictions, constant attribute objects, effective availability and diagnostic origins. Preserve reference and borrow facts. A descriptor grants neither access to private types nor a callable value. Source spans are diagnostic metadata, never stable external identifiers.
5. Ordinary queries see the current plan. A build explicitly pairing plans may supply the public snapshot from a successful producer interface check to a generator. This input is data only. Resolve every referenced public type in the consuming plan and reject unavailable or incompatible types. Never reinsert excluded functions into ordinary lookup.
6. Evaluate after source selection and interface resolution, before body generation. The snapshot excludes generated declarations in this round. Diagnose a cycle if a selected signature needs its own generated output. Repeated queries have no runtime effects and create no new ownership or cleanup obligations.

## Compiler and tooling design

Extend the parser, formatter and semantic attribute checker. Intern immutable records in frontend interface data. Reuse resolved callable information and the public API projection where suitable. Expose a compiler-owned typed list to compile-time consumers. LSP hover shows attribute origin and signature. Navigation goes to the source declaration. Index keys include selected modules, resolved attributes, signatures, availability and toolchain. Recheck origin mappings after edits. HIR, MIR and LLVM need no new runtime representation.

## Compatibility and migration

Existing attribute sites retain their rules. Opt in through new placement and queries. Version the snapshot and reject unsupported consumers. Keep the draft API listing in PR 13 a presentation format. Never parse a listing as compiler input.

## Safety and correctness

Validate visibility and type accessibility before exporting facts. Metadata must never preserve a borrow into temporary compiler storage. No default function arguments, bodies or application code execute during enumeration. Apply existing compile-time resource limits and reject invalid or incomplete snapshots atomically.

## Performance and resource costs

Measure interface check time, peak memory and cache reuse for zero, one and many annotated modules. Compare selected queries with a manual list. Vary unrelated imports, body-only edits and signature edits. Keep serialization lazy for unqueried modules. No measurements yet.

## Alternatives and tradeoffs

An explicit tuple of function values works for small local registries but requires duplicate registration and a callable in scope. Scanning all packages makes unrelated dependencies observable. Source parsing would duplicate semantic resolution.

## Unresolved questions

Should exported re-exports be separately selectable? How should generic specializations opt in? Should libraries receive an ordinary metaobject list or a dedicated generator input first?

## Implementation plan

1. Extend attribute placement and redeclaration diagnostics.
2. Add scoped queries over resolved interfaces with deterministic ordering.
3. Add versioned paired-plan projection and tests with the checked generator proposal.

## Validation and release criteria

- Test constants, duplicates, hidden declarations, overloads, async signatures, renamed imports, cycles and a private type leaking into an exported signature. Verify deterministic results after reordering inputs.
- **Desktop and service**. Discover a marked action and a client component from selected interfaces. Exclude an unmarked database helper. Confirm the desktop has no callable server implementation.
- **Hardware and simulator**. Discover channel 7 with a third-party marker, exclude an unrelated module and verify identical metadata with no desktop or network dependencies.
- Require both fixtures for integration and publish frontend, LSP and cost evidence before claiming implementation. The umbrella draft specifies the complete runtime demonstrations.

## Decision record

2027-01-01 — Draft recommendation. Keep metadata discovery usable independently of code generation. The owner requested two unrelated acceptance projects. Exact API and scope await review.

## References

- [Declared attributes](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/language/static-semantics.md#3123-declared-attributes), [std.meta](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/stdlib/std/meta.gti) and [attribute fixture](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/tests/slow/reflection/attributes.gti)
- [Public API projection proposal](https://github.com/lang-gti-official/rfcs/pull/13)
- [Umbrella proposal and paired acceptance projects](https://github.com/lang-gti-official/rfcs/pull/24)
- [Frontend semantic authority](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/decisions/001-frontend-semantic-authority.md) and [LSP authority](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/decisions/005-lsp-compiler-semantics.md)
- [Checked declaration generation across environments](https://github.com/lang-gti-official/rfcs/pull/26)
- [Tracked generated build outputs](https://github.com/lang-gti-official/rfcs/pull/27)
