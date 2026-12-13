# RFC 0016: Parameter-driven procedural input and source interpolation

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official (owner request, drafted with Codex) |
| Created | 2026-12-13 |
| Updated | 2026-12-13 |
| Area | language |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/19 |
| Decision | pending |
| Implementation | https://github.com/lang-gti-official/gti/pull/1002 |
| Supersedes | none |
| Superseded by | none |

## Summary

A procedural macro's resolved parameter type selects either ordinary GTI tokens or UTF-8 source with embedded GTI groups. Both use the same invocation marker. Name lookup belongs to the caller's semantic scope. A macro library decides what the text and embedded expressions mean.

## Motivation and goals

A markup renderer needs to accept prose such as `Don't miss Café ☕` while letting a caller reference local variables, capture signal handles and write ordinary nested lambdas. A message template or query builder needs the same separation. The [existing procedural contract](https://github.com/lang-gti-official/gti/blob/d4659ca42/docs/language/execution.md#procedural-expression-macros) accepts one imported token macro and balances its input as GTI. In that grammar an apostrophe can start a character literal and a URL can start a line comment.

A local experiment established that the native lexer must keep ownership of GTI comments, literals and nested expressions. Counting braces before knowing the input kind broke three valid token calls. A table keyed by name also selected the wrong mode under shadowing.

## Non-goals

This proposal adds no markup parser, callback convention, automatic capture, UI scheduler or runtime reflection. It retains the existing restriction on invoking a procedural macro defined in the same unit. Generic lambda deduction across expansions is an independent compiler concern. Arbitrary binary data and arbitrary embedded languages with their own delimiter conventions are outside the source profile.

## Guide-level design

Today a macro can receive `std::syntax::tokens`. The proposed second signature is shown here with an illustrative renderer.

```gti
export #macro(proc) std::syntax::expr view(std::syntax::source input) {
  return render(input);
}
```

The caller writes ordinary GTI in the braced portions.

```gti
return view!({
  <button class={style} onClick={[write = count.clone(), step]() {
    write.update([step](mut &n) { n += step; });
  }}>Don't miss Café ☕, {label}{count}</button>
});
```

Where [bare procedural invocations](https://github.com/lang-gti-official/gti/pull/998) are available, `view! { … }` has the same inner group. Parentheses around that group are invisible to the macro. The sample needs the proposed API and library definitions for the renderer and signals.

A token macro still receives the original braced token group. A source macro receives a request-local capability. Proposed operations are `raw_text(input)`, `raw_span(input, begin, end)`, `interpolations(input)` and `lex(input, begin, end)`. The first returns exact interior bytes. The second gives a diagnostic span. The third supplies the ordered braced token groups for existing group, slice, parse and splice operations. The fourth lexes an explicitly selected range for a library grammar such as a tag. All ranges are half-open UTF-8 byte offsets relative to the interior. A range that splits a scalar, crosses the input boundary, reverses endpoints or yields a forbidden directive as code fails with a located error.

## Semantic rules

1. Resolve the marked callee using ordinary lexical lookup and the current source graph. A non-function shadow, unresolved name, overload conflict, inaccessible declaration or same-unit definition supplies no procedural mode. Preserve existing diagnostics. Typed macros use their own expression grammar. A dependent callee cannot select a lexical mode.
2. Use the unique declaration's resolved parameter and result identities, including through aliases. Keep the non-generic, single by-value parameter, expression-result contract. Reject defaults, packs, constraints and lookalike classes. Only trusted compiler capabilities identify tokens and source. A declaration flag or spelling at the call site cannot override the signature.
3. In token mode use ordinary GTI lexing throughout. In source mode the outer braces delimit the capture. Outside GTI groups, apostrophes, comment markers, parentheses and brackets are data. An unescaped double quote toggles quoted text, inside which braces are data. The pairs `\\`, `\"`, `\{` and `\}` suppress the second byte's delimiter role. All bytes survive capture, including both bytes of each escape. Other backslashes are literal. The library may decode escapes for display. For example, `5\" screen` does not open a quote. An unclosed quote or outer group is an error.
4. At an unquoted, unescaped opening brace enter the GTI lexer until its matching close. Track all three delimiter kinds and respect comments, character literals and normal and raw strings. The matching brace returns to text. Only top-level embedded groups are enumerated. Nested blocks belong to their enclosing group. An unmatched delimiter is an error. Empty groups are lexically balanced. Parsing an empty expression fails. Group discovery alone does not execute an expression or require every group to be an expression.
5. Literal text cannot issue imports or directives. Reject them in embedded GTI, explicitly lexed ranges and generated syntax before any loader effects. Preserve source identity and caller hygiene for written groups. Generated identifiers retain definition context. A span never confers lookup or unsafe authority.
6. The sealed expansion undergoes ordinary typing, capture, move, borrow, cleanup and access checks. Evaluation order and multiplicity follow the generated GTI expression. A stored closure cannot borrow a dead local. Source capabilities have no runtime representation.

## Compiler and tooling design

**Discovery precedes committing a boundary.** Resolve each unit's import surface through [the module graph](https://github.com/lang-gti-official/gti/blob/d4659ca42/docs/decisions/024-explicit-source-module-interfaces.md). Use the checked declaration records of dependencies in dependency order, including re-exports. Preserve each caller's namespace aliases, source-ordered using declarations and local bindings. A library containing invocations needs its own scope, even when the entry only imports a component. The first compiler slice separates a callee-only semantic query from the lexical operation that consumes its result.

**Loader integration remains a prerequisite.** A scanner cannot assume that bytes following a possible raw group are active imports. Stage the caller through the marker with the already known module and lexical environment. When more declaration information is needed, keep candidate group extents private. If both modes agree on the closing position, the declaration walk can cross that opaque interval. If they disagree, resume only with a proven binding from the available declarations. The implementation must establish a unique dependency and scope result before publishing edges, diagnostics from a selected interpretation or reusable syntax. Handle unresolved cycles with a targeted diagnostic. Preserve the existing token path for units with no source candidates. Never silently choose whichever scan happens to succeed. Prove existing forward and later declarations remain compatible before enabling this path. A full duplicate compilation per caller is unsuitable.

**Analysis and reuse.** Recheck declaration identity, mode and extent at expansion. Reject a mismatch and discard stale state. Include source unit and lexical scope, resolved signature, dependency and re-export closure, exact bytes, token origins, configuration, target, compiler profile and limits in relevant cache identities. Compiled interfaces must carry the checked capability identity. Reuse the verified MIR evaluator, syntax arena and ordinary HIR/MIR lowering of the sealed expression. LLVM sees no runtime source carrier. No change to runtime layout or ABI is intended.

**Tooling.** Keep an immutable byte map from each group to the original file. The editor should invoke the same resolver, offer caller completions in embedded GTI and retain text verbatim outside it. Formatting must preserve opaque bytes and tolerate incomplete groups. Tree-sitter may show a conservative opaque shape when semantic information is absent. Diagnostics and debugging should point through expansion to written spans.

## Compatibility and migration

This extends the token-only lexical rule in [RFC 0001](0001-procedural-macros.md) for an additional parameter type. Existing token and typed macros keep their syntax and meaning. A library switching its parameter changes its input contract and must treat this as a potentially breaking API change. An old toolchain will lack the trusted source capability. Use quoted token input on that baseline.

## Safety and correctness

Only trusted syntax definitions may create capabilities. Preserve UTF-8 validity, source limits and line-ending checks. Charge bytes, token count, nesting, syntax allocations and work against the outer request, including discarded candidates. Bound speculative work and support cancellation. Publish no partial capture, directive, import edge or cached success after failure. Preserve caller context through splices and disallow synthesizing new privileges. Test collisions, missing dependencies, generated syntax and bad spans as rejection cases.

## Performance and resource costs

The temporary two-process experiment measured median discovery of 204 ms and a main pass with an index of 536 ms for one counter over seven warm runs. These were Release compiler MIR-emission measurements with repeated dependency work. They do not predict integrated compiler cost. Compare cold and incremental builds, peak memory and completion latency for token-only projects, many adjacent invocations, large text and deep imports. Require single ownership of source buffers, bounded scans, no repeated whole-unit copying per group, and no additional runtime allocations beyond the emitted program.

## Alternatives and tradeoffs

Quoted text in existing macros avoids all discovery costs and remains a useful baseline. An explicit invocation marker makes the lexical decision trivial but adds another spelling at each use. A declaration flag still requires discovery and can disagree with a parameter. A global name table loses scope. Deferring every braced invocation to a text scanner changes which brace ends valid GTI comments and literals.

## Unresolved questions

- Can the loader resolve every divergent extent without requiring declaration order changes? In particular, demonstrate mixed-mode collisions, inactive configuration branches, forward shadowing and later imports.
- Should source macros be nestable directly within GTI interpolations in the first public version? Recursive discovery and shared budgets must be proven first.
- Should the library receive group offsets directly alongside token groups, and should the standard library offer a decoded text helper? The raw byte contract remains independent of either convenience.

## Implementation plan

1. Introduce a scope-aware callee query and independently tested, bounded source and token scanning in GTI. Keep the public language token-only during this phase.
2. Integrate discovery into loading, checked package metadata, caching and editor snapshots. Add the trusted source type, verified MIR operations and diagnostics together. Validate declarations again before execution.
3. Adapt the independent markup package and validate an actual desktop component with caller bindings, stored callbacks, state invalidation and teardown.

## Validation and release criteria

Test both spellings where supported, aliases, qualified collisions, local shadowing, re-exports, hidden imports and a component in an imported module. Require identical outcomes for token groups containing a closing brace in a line comment, character or block comment. Check Unicode and CRLF spans, escaped and unmatched delimiters, directives, limit boundaries and cancellation. Exercise stored and borrowed callbacks, two independent state instances, cleanup and a failed move. Compare fresh and cached package builds after changing only the parameter type or a re-export. Verify formatter fidelity, LSP navigation, native LLVM execution and GTI's integration gates before documenting public support.

## Decision record

Draft for review. No acceptance or release decision has been recorded.

## References

- [GTI issue 251](https://github.com/lang-gti-official/gti/issues/251) records the original procedural macro direction.
- [Frontend architecture](https://github.com/lang-gti-official/gti/blob/d4659ca42/docs/architecture/frontend.md) describes the current loader guard and capture ownership.
- [Semantic expansion](https://github.com/lang-gti-official/gti/blob/d4659ca42/src/compiler/semantic_macro.cpp) owns ordinary callee lookup and staged execution.
- [Procedural syntax tests](https://github.com/lang-gti-official/gti/tree/d4659ca42/tests/ui/macros/procedural_syntax) supply the compatibility baseline.
- [Implementation sequence](https://github.com/lang-gti-official/gti/blob/d4659ca42/docs/plans/implementation-sequence.md) records the compiler's staging and verification architecture.
