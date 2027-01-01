# RFC 0024: Checked declaration generation across environments

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official |
| Created | 2027-01-01 |
| Updated | 2027-01-01 |
| Area | language |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/26 |
| Decision | pending |
| Implementation | none |
| Supersedes | none |
| Superseded by | none |

## Summary

Allow an explicitly registered GTI library to generate ordinary checked declarations from selected function contracts. A generator can restrict the original to one environment and supply an alternative in another. The framework owns the meaning of each attribute.

## Motivation and goals

GTI procedural macros currently produce expressions at explicit invocations. Parameter-driven syntax input, tracked file reads and cached macro execution are valuable building blocks. A library still needs a checked way to introduce named declarations before the calling program resolves them. The two motivating programs require the same author-facing call in two different native builds.

## Non-goals

No privileged compiler plugins, arbitrary AST mutation, automatic RPC, body inspection, automatic serialization, implicit suspension or backend-specific injection. No change to the meaning of a bare environment annotation.

## Guide-level design

Proposed framework syntax in a module that imports shared types and the framework. The service implementation calls a helper available only in the service plan.

```gti
[[server]]
export async UserResult get_user(uint64_t id) {
  return await lookup_user(id);
}

[[client]]
export async UserResult refresh(uint64_t id) {
  return await get_user(id);
}
```

The application explicitly registers the framework's marker types, generator, participating modules and role mapping. The server marker here opts into a published action. A private service helper uses only the ordinary environment restriction. The library defines UserResult to carry both domain and transport failures.

| Plan | Original | Generated |
| --- | --- | --- |
| Service | get_user | Checked request dispatcher calling the original |
| Desktop | refresh | Async get_user client binding with the same public contract |
| Hardware | read_temperature | Optional device registration |
| Simulator | Simulation caller | read_temperature backed by a deterministic fixture |

The last two rows use a separate library's `[[device::channel(7)]]` and a different program. The compiler has no built-in mapping from a marker to any role. An unregistered attribute remains metadata. A plain restricted function has no substitute.

## Semantic rules

1. **Registration.** Resolve a manifest-declared generator in an independent compile-time dependency. Bind by attribute type identity, explicit source interfaces, and application-defined target roles. Validate required registrations before building. A generator cannot introduce dependencies, widen a policy or modify the plan. Register at most one implementation provider per source declaration and destination.
2. **Select originals.** A declarative registration maps each selected marker to the roles retaining the source implementation. Intersect with explicit environment restrictions. An empty producer set is an error. Selection precedes body analysis. Bare attributes never override an explicit restriction. Keep role-specific imports out of shared file scope using separate modules or existing conditional selection.
3. **Collect.** Resolve public signatures in their producing plans using the scoped contract proposal. Materialize all input interfaces before invoking any generator. A single destination build resolves required peer interfaces without linking or executing those applications. Permit mutual references to already resolved contracts. Reject a signature that depends on a generated body or an unresolved generated declaration with a cycle trace.
4. **Generate.** Invoke a bounded compile-time GTI function once per selected module, generator and destination, with immutable contracts, resolved role and declared inputs. Proposed result operations are `provide(contract, body)` and `add(declaration)`. A provider creates a distinct local declaration under the original qualified name and exact checked signature, including async and effect facts. It never changes the original. Helpers must be freshly named or explicitly exported. Use resolved type handles and hygienic tokens with source origins. No raw machine code.
5. **Validate.** Reject duplicate providers, collisions with active declarations, missing promised implementations, mismatched signatures and inputs unavailable in the destination. Mark generated declarations final for this round. Do not recursively discover them. Check the entire result atomically with normal visibility, imports, overload resolution, type, ownership, lifetime and effect checks. Generated references have only the destination's authority.
6. **Call.** Resolve user calls against the destination declarations. Ordinary argument evaluation, moves, destruction and task cancellation apply exactly once. A generator cannot implicitly turn a synchronous local signature into an async call. A transport library must define how errors are represented and reject contracts it cannot preserve. For the first remote example require owned serializable values and explicit error results. Reject process-local handles, borrowed returns and unsupported captures at their source.

## Compiler and tooling design

Split frontend work into registration, signature collection, generation and ordinary semantic checking. Reuse procedural evaluation limits and tracked inputs. Stamp each generated node with producer declaration, generator and destination. Map diagnostics to source with a secondary expansion trace. LSP uses the same plan for definitions, hover, generated previews and completion. Format source attributes normally. Checked HIR and MIR flow to LLVM unchanged. Preserve debug provenance. Do not emit excluded originals or expose their bodies to a consumer generator.

## Compatibility and migration

Opt in by registration. Existing expression macros and ordinary builds retain their behavior. Generation may run in one ordinary target without paired roles. Use the tracked outputs proposal only for durable data files. Generated declarations stay in the frontend.

## Safety and correctness

Generated code receives no exemption from safety checks. A library can reject unsupported contracts with a source diagnostic. Cross-process dispatch requires explicit publication, input limits, server-side authorization and protocol version checks in the framework. Fail closed on unsupported roles, missing registrations required by a project, resource exhaustion and partial generator failure. No automatic fallback to the original body.

## Performance and resource costs

Key reuse by generator identity, contract snapshot, destination facts, tracked inputs, policy and compiler version. Compare cold and incremental builds against equivalent handwritten code, measuring memory, generation time, code size and runtime allocations. Test body-only edits separately from signature changes. Transport costs belong to the chosen library. No estimates are measurements.

## Alternatives and tradeoffs

A source preprocessor duplicates lookup and can lose source locations. A built-in remote attribute couples GTI to a transport. Separate RFCs for generation and substitution would split one collision, identity and checking contract. This draft reviews them together.

## Unresolved questions

Should the initial result use typed declaration builders or parsed token templates? How should a project declare required marker registrations? Which signatures can be represented faithfully in the first version?

## Implementation plan

1. Generate additional named helpers for one module and check them through normal semantics.
2. Add paired interface snapshots and one-for-one providers with explicit role mappings.
3. Integrate LSP provenance, incremental invalidation and both complete fixtures with the umbrella proposal.

## Validation and release criteria

- Reject changed async results, generated invalid borrows, hidden dependencies, recursive generation, stale contracts and duplicate providers. Confirm an ordinary restricted call without a provider remains an error.
- **Desktop and service**. Compile the same source into two programs. Exercise a normal awaited call through generated bindings and dispatch, successful and denied actions and a disconnected client. Inspect artifacts for excluded implementation code. No hand-maintained endpoint list.
- **Hardware and simulator**. Compile one device call into a hardware driver and a deterministic simulator replacement using an independently authored generator. Run both and verify fixture edits invalidate the simulator. No RPC or UI dependency.
- Require LLVM tests, source-mapped negative diagnostics, toolchain documentation and both integration reports before marking implemented.

## Decision record

2027-01-01 — Proposed common mechanism for both applications. The owner requested explicit source separation with automatically generated calls. The registration protocol and generation API remain open.

## References

- [Macro execution contract](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/language/execution.md), [macro result tests](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/tests/macro_result_parser_tests.cpp) and [tracked inputs](0018-macro-file-input.md)
- [Parameter-driven input](https://github.com/lang-gti-official/rfcs/pull/19) and [native reuse](https://github.com/lang-gti-official/rfcs/pull/21)
- [Umbrella proposal and paired acceptance projects](https://github.com/lang-gti-official/rfcs/pull/24)
- [Frontend semantic authority](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/decisions/001-frontend-semantic-authority.md) and [LSP authority](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/decisions/005-lsp-compiler-semantics.md)
- [Declared function attributes and scoped contract discovery](https://github.com/lang-gti-official/rfcs/pull/25)
- [Tracked generated build outputs](https://github.com/lang-gti-official/rfcs/pull/27)
