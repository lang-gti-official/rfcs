# RFC 0022: Named compilation environments and explicit build controls

| Field | Value |
| --- | --- |
| Status | draft |
| Authors | @gti-language-official |
| Created | 2027-01-01 |
| Updated | 2027-01-01 |
| Area | tooling |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/24 |
| Decision | pending |
| Implementation | none |
| Supersedes | none |
| Superseded by | none |

## Summary

Add optional named presets to the GTI project driver. A preset selects an existing executable target and additive features. A new `[[environment(...)]]` attribute makes declaration availability visible to readers and enforceable by the frontend. The target supplies the same environment identity through both interfaces. A target can constrain its entire dependency graph through a named policy. Both named and explicit invocations resolve to the same checked build plan. Existing projects need no environment declarations.

This draft requests feedback on the build model and source-level boundaries. All new keys and switches below are proposals. This document also tracks the end-to-end goal. The companion drafts have independent review and implementation decisions. Both integration projects below must pass before claiming the complete design works.

## Motivation and goals

A desktop client and a service can both run on the same development machine, with the same optimization settings, while only the service should link a database adapter. A third tool might legitimately need that adapter too. Let application authors express these choices without teaching the compiler that a database belongs to a server.

GTI already has executable roots, a machine target, profiles, project dependencies, program-wide configuration flags and direct compilation. The driver composes project flags for analysis. A source directive can undefine a flag. A flag is therefore a useful switch but an unreliable authority for enforcing a dependency boundary.

A reader reviewing a mixed module should be able to tell which functions can execute locally without tracing every import or opening the manifest. A package policy alone cannot express that two neighbouring functions belong to different programs.

Goals are reproducible selection, early diagnostics for indirect dependencies, an explicit interface for framework tools, and continued use of small independent packages.

## End goal and implementation audit

Write explicitly separated functions and components together. Build two native applications. A developer calls a marked service function with ordinary typed async syntax. An opted-in library generates the client binding, serialization, route and server dispatch. The client mounts locally compiled components from a server-composed view. The same GTI machinery must also work when every framework name, execution role and transport assumption is replaced.

### Evidence at [GTI 2aae5d9c2](https://github.com/lang-gti-official/gti/commit/2aae5d9c247f6eba3310dd9c4721435ac96833d2)

This is a source, specification and test audit. No new compiler or application test results are claimed.

| Existing evidence | Reuse and remaining work |
| --- | --- |
| [Project facts](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/src/driver/project_facts.cpp) and [scoped flag tests](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/tests/lsp_project_facts_test.py) | Reuse targets, profiles and conditional flags. Add stable role identity and source availability here. |
| [Declared attributes §3.12.3](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/language/static-semantics.md#3123-declared-attributes), [attribute fixture](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/tests/slow/reflection/attributes.gti) and [std.meta](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/stdlib/std/meta.gti) | Constant attribute objects work on class-like declarations and instance fields. Functions are explicitly excluded. Selected callable signatures and reflected methods provide building blocks. [RFC 0023](https://github.com/lang-gti-official/rfcs/pull/25) adds free-function attributes and scoped discovery. |
| [Procedural macro contract](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/language/execution.md), [result tests](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/tests/macro_result_parser_tests.cpp) and [tracked inputs](0018-macro-file-input.md) | Reuse checked expression expansion and tracked reads. [RFC 0024](https://github.com/lang-gti-official/rfcs/pull/26) adds generated declarations and environment-specific implementations in one checking phase. |
| [Build output parser](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/src/driver/build_script.cpp#L383) and [error cases](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/tests/project/build_script_explicit_output_errors/test.transcript) | The approved script schema describes native inputs. [RFC 0025](https://github.com/lang-gti-official/rfcs/pull/27) adds tracked data outputs for release comparison. In-memory bindings can work independently. |
| [Typed JSON](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/language/json.md), [async](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/language/async.md), [HTTP codec](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/docs/language/http.md#serving-http11) and [connection fixture](https://github.com/lang-gti-official/gti/blob/2aae5d9c2/tests/slow/project/http_server_connections/web/src/session.gti) | Start with existing libraries. Implement routing, authorization, compatibility, component protocol, event handling and native mounting in packages. Verify transport scheduling and responsiveness in the application. |

### How the proposals compose

1. Resolve each plan independently. Keep the low-level invocation equivalent to the preset.
2. Resolve application-selected marker registrations and source restrictions. Export only explicitly selected public contract facts from each producing plan.
3. A library reads those facts and supplies checked declarations in each destination before call resolution. Excluded originals remain inaccessible. Paired generation receives public facts through a separate input, never through unrestricted reflection.
4. Compile each checked program normally. A registered exporter can publish a versioned inventory for release verification. No server, client, hardware or simulator names are intrinsic to GTI.

## Non-goals

No new keywords, reserved role names, automatic source partitioning, implicit network calls, runtime permission system or framework dependency. Existing ownership, access control and module interface rules still apply to available declarations. No requirement to adopt presets, publish new package metadata or build every role in development.

## Guide-level design

Keep four independent choices. A project target selects an entry point. The machine target selects the platform. A profile selects build settings. Features add functionality. A target may declare its execution role with `environment`. The `[environments.*]` tables name convenient presets. A preset can select features but cannot change its target’s role. The target carries any mandatory restrictions.

Example manifest excerpt with proposed optional dependencies, features, policies and environments.

```toml
[dependencies]
models = { path = "../models" }
ui = { path = "../ui", optional = true }
db = { path = "../db", optional = true }

[features.ui]
dependencies = ["ui"]

[features.storage]
dependencies = ["db"]

[features.trace]
defines = ["APP_TRACE"]

[policies.interactive]
allow = ["windowing"]

[policies.service]
allow = ["database"]

[targets.app]
kind = "executable"
root = "src/app.gti"
environment = "desktop"
policy = "interactive"

[targets.api]
kind = "executable"
root = "src/api.gti"
environment = "server"
policy = "service"

[environments.desktop]
target = "app"
features = ["ui"]

[environments.server]
target = "api"
features = ["storage"]
```

The UI package declares `requires-capabilities = ["windowing"]` under its own `[package]`. The database adapter declares `["database"]`. Neither needs the consumer's role names. The models package needs neither capability.

These proposed pairs must produce equivalent effective plans given identical other inputs.

```sh
gti build --environment desktop --feature trace
gti build app --feature ui --feature trace

gti build --environment server
gti build api --feature storage
```

For a project without features or policies, keep using `gti build app`. For one-off source configuration keep `-D APP_TRACE` and the existing conditional syntax.

```gti
#if defined(APP_TRACE)
  trace_request();
#endif
```

Setting the flag alone never enables a dependency. Features can select dependencies and seed flags together. No compilation step implicitly defines DESKTOP or SERVER.

Propose `gti build --environment desktop --plan-json` to print a versioned read-only plan before compilation. Include the effective target environment separately from the optional preset name, the expanded explicit invocation, selected package and project target, platform, profile, sorted features, flags and their origins, active edges, policy, requirements and reasons. Separate diagnostic provenance from identity. No process environment dump or credentials. The output is for inspection. Re-resolve inputs on build instead of trusting an edited plan.

### Reading the execution boundary in source

These proposed declarations can share one file. The validation helper is available in both programs. The desktop can prepare a request, while only the server can call the local mutation.

```gti
export namespace repositories {
  bool valid_id(uint64_t id) { return id != 0; }

  [[environment("server")]]
  void update_star(uint64_t id);

  [[environment("desktop")]]
  void on_click(uint64_t id) {
    if (valid_id(id)) update_star(id);
  }
}
```

The direct call above is intentionally invalid. Both desktop commands in the example must report the same failure.

```text
error: 'update_star' is unavailable in environment 'desktop'
  if (valid_id(id)) update_star(id);
                    ^^^^^^^^^^^
note: 'update_star' requires 'server' at its declaration
note: target 'app' selects 'desktop' in gti.toml
```

A framework can supply a separate desktop binding such as `await remote::update_star(id)` with explicit transport errors. A future library might offer `[[server]]` and `[[client]]` shorthand. GTI reserves neither name. Availability alone never publishes an endpoint, moves an argument across a process boundary or authorizes a request.

Use a wider annotation when a whole module or namespace shares a boundary. These are independent examples. The second assumes an additional target declaring the worker role.

```gti
[[environment("server")]]
export module database;
```

```gti
[[environment("server", "worker")]]
export namespace jobs {
  void process_job(uint64_t id);

  [[environment("server")]]
  void schedule_job(uint64_t id);
}

[[environment("desktop")]]
export struct WindowState {
  bool focused;
};
```

The worker can process jobs but cannot schedule them. An unannotated member of `WindowState` inherits the desktop restriction.

## Semantic rules

### Build selection

1. Select one project target by the existing mechanism or through one package-local environment. Reject conflicting selectors, repeated environments, missing targets, unknown names and duplicate definitions. No inheritance or implicit role selection. Profiles and machine targets remain independently selectable.
2. Union preset and explicit feature names. Order and repetition have no effect. Version one scopes selectable features to the root package. Each feature adds direct optional aliases and/or ordinary configuration flags. Validate alias references. Required edges remain active. No negative features, automatic defaults, forwarding or cross-root unification. Dependency packages retain their ordinary required edges. Reject an attempt to select a dependency's private feature.
3. Resolve the active edges, including transitive required dependencies, per invocation. Check every active edge even if no symbol is ultimately linked. Inactive optional aliases cannot be imported, contribute defines or schedule build work. An activated alias is available only at its declaring package boundary. Preserve the lockfile's pinned identities across role switches. Resolve the union for locking and validate the selected subset for building. Report incompatible lock constraints during resolution.
4. For a target with a policy, every declared requirement in its active artifact graph must occur in the allow set. An empty set permits no declared requirements. Without a policy retain unrestricted builds. Labels are exact case-sensitive strings. No inference from package names. Attach restrictions to the project target so explicit selection, feature additions and source flags cannot relax them. A package may require capabilities but cannot grant them.
5. Evaluate policy before executing selected package build scripts. Include native dependencies represented by package edges. Keep host build tools in a separate graph governed by existing build approvals. Report host edges separately. Undeclared native behavior, filesystem access, network access and hostile build scripts are outside this guarantee.
6. Add feature defines to the initial program flags using existing flag semantics. Subsequent source directives affect source selection only. Reject generated imports through inactive aliases using normal module validation. Keep direct single-file mode independent of manifest policy and reject project-only switches there.
7. Apply the same resolver to build, check, run, test and editor analysis for a selected target. A test targeting a restricted program inherits its policy. A separate test executable follows its own target policy. A proposed `--all-environments` enumerates presets in stable order with independent plans and output locations. Preserve existing `--all` target enumeration with no preset features. A target that needs optional imports should guard those imports or use required dependencies in its own package. Diagnose missing features with the activating preset or feature name.

For example, `gti build app --feature ui --feature storage` fails even though both features exist. An indirect violation should identify the shortest offending path with lexical tie breaking.

```text
target app (policy interactive) excludes capability database
app -> models -> persistence -> db
db requires database at ../db/gti.toml
move persistence behind an optional edge or review the target policy
```

Here the hypothetical models package gained a required persistence edge. Removing the direct db feature alone cannot fix this path.

### Declaration availability

The source boundary is in scope. The following detailed rules are proposed for review.

1. **Identity.** A selected target supplies zero or one immutable environment string. Both `gti build app --feature ui` and the desktop preset select `desktop` through the app target. Several presets may select the same target. A different role needs another target, which may reuse the same root. Features, source directives, profile names, preset names and `-D` cannot set or override the identity.
2. **Placement.** Accept a single `[[environment("name", ...)]]` on a module declaration, namespace block, function or named type declaration. Require one or more distinct, nonempty, case-sensitive string literals. In the first version the root package’s target environment values form the vocabulary. Diagnose unknown names at the attribute. Keep role annotations in application code. Reusable packages should prefer capability requirements. Cross-package role mapping remains open.
3. **Composition.** Names inside one attribute are alternatives. Intersect restrictions across lexical scopes, starting with all environments. Unannotated declarations inherit the enclosing restriction. Reject an empty intersection even in an inactive scope. A reopened namespace block affects only its own contents. Require matching effective restrictions on declarations and definitions of the same entity, including interface and implementation. Distinct restrictions cannot distinguish otherwise identical signatures.
4. **No selected role.** Unrestricted source remains usable. Diagnose a loaded role annotation without an environment, including in direct single-file mode, and suggest a role-bearing project target. Never silently enable all roles. An unconfigured target that never loads annotated source is unaffected.
5. **Checking.** After ordinary conditional source selection, parse syntax and validate annotation structure throughout loaded source. Skip body type checking, instantiation and emission for unavailable declarations. Exclude those declarations from overload selection, ordinary reflection and generated public interfaces for this plan. Retain locations for diagnostics. Check active signatures, type uses, function values, generic instantiations and generated references against the same availability rules. An active import of an unavailable module fails. An annotated function cannot hide a file-level import. Keep role-specific imports in separate modules or guard them with existing conditional compilation.
6. **Coverage.** A check of one plan makes no claim about inactive bodies. Check every supported role in CI. For an unannotated helper calling a server function, the server plan may pass while the desktop plan must fail. A worker sharing the same machine platform receives no desktop or server access implicitly.

## Compiler and tooling design

Extend manifest parsing and the shared project resolver. Keep the selection request and resolved result typed and immutable. Expose the same result through project facts and the inspection command. Resolve and validate the graph before frontend loading. The frontend receives source roots, configuration flags and the resolved role. The parser records attribute spans. Semantic analysis computes availability before resolving active uses. Preserve restriction metadata for interface consistency checks across separately compiled units. Preserve ADR 024 interface authority, ordinary type checking and ownership analysis. LLVM consumes the normal checked program. No backend-specific environment logic, new ABI or C++ work is required.

Use separate output paths for distinct effective plans. Include the effective environment even when flags match, the active graph, flags, target, policy facts, profile, toolchain and existing input identities in validation keys. Recheck changed policies even on a code cache hit. Reuse existing code artifacts only when all effective compilation inputs match. Names alone must never key reuse. Preserve tracked macro inputs under RFC 0018. Record selection and provenance in build reports.

The LSP selects one plan per analysis context, shows the active preset or explicit selection and invalidates affected snapshots when the effective inputs change. A shared file can be checked in multiple contexts. Label diagnostics by context and avoid merging feature sets. Show declared and inherited role restrictions on hover. Filter completion by availability and point invalid references to both the declaration and the target selection. Offer the dependency chain and manifest locations for rejected imports.

## Compatibility and migration

Existing manifests and unannotated sources retain existing behavior. Require toolchain support for the attribute before relying on it. Check for collisions with existing user-defined attributes during rollout. Start with separate packages, or name a target without adding features. Move role-specific dependencies behind optional edges, then opt targets into policy after auditing their dependencies. An older driver must reject unsupported manifest keys or require a new manifest version before publishing packages that rely on enforcement. Decide that version gate before implementation.

## Safety and correctness

Policies constrain declared dependency graphs. Unlabelled packages can still contain sensitive code. Do not store secrets in application sources, feature values or plans. Keep credentials on the service and authenticate and authorize each remote request independently. Treat remote data as untrusted. Direct builds and modified manifests remain under the control of the person building them. A release process should verify the selected target and policy in its build report.

## Performance and resource costs

Expect additional resolution and diagnostic state per selected graph. A traversal can collect requirements and predecessor paths in linear graph time after ordering edges. Whole-program flags can force recompilation of shared modules. Avoid enumerating the power set of features. No runtime dispatch, allocation or binary payload is required for a preset itself. No measurements yet.

Compare clean and incremental wall time, peak memory, reused units, artifact bytes and dependency counts for explicit versus preset builds, a two-role build, a shared edit and a role-only edit. Record revision, hardware, commands and cache state. Check that an inactive adapter contributes no linked code or build steps.

## Alternatives and tradeoffs

- Separate packages and workspaces give strong direct dependency separation today. Prefer them for simple products. They require an additional graph check for a transitive exclusion.
- Cargo-style additive features compose well. Combining roles through feature union alone can accidentally include both dependency sets. Here each root resolves independently.
- Manifest-only restrictions keep the frontend simpler but leave mixed files ambiguous to readers. Explicit source annotations add analysis and cache costs. Keep them optional and leave role names to applications.
- A preset-only policy is shorter to write but can disappear during explicit builds. A target-bound policy costs an extra manifest reference and makes both paths agree.
- A separate external orchestrator is useful for experiments. It would need to keep the driver and LSP in sync independently.

## Unresolved questions

- Should standalone compilation accept an explicit role with a declared vocabulary? How should a workspace map roles across independently published packages?
- Should an active declaration inside a broader scope be allowed to list additional roles that the intersection removes, or should that be a diagnostic?

- Should the first version ship only presets and features while capability labels are trialled in an external graph checker?
- Should a strict mode require packages to explicitly declare an empty requirement set? How should applications classify legacy dependencies without forking them?
- Is a workspace-wide label registry worth the extra coordination to catch misspellings?
- Should a later version support dependency feature forwarding, target-required features or multiple policies for a shared root? Require a concrete use case and specify unification first.
- Which manifest version and inspection schema should tooling negotiate?

## Implementation plan

1. Establish the baseline with separate packages and ordinary flags. Capture explicit build inputs and dependency paths in a fixture.
2. Introduce optional aliases, root features and the shared resolver. Add named expansion and plan inspection. Demonstrate equivalence before adding policy.
3. Add target policies and transitive checks including native and host edge classification. Integrate reports, LSP selection, caching and isolated multi-build outputs.
4. Implement source annotations over the resolved identity. Cover lexical restrictions, interface consistency, role-specific analysis, diagnostics and LSP feedback before starting the framework experiment.
5. Integrate function discovery and checked generation from the companion drafts. Handwritten bindings may establish a baseline only. Compare generated and handwritten versions in both projects.
6. Add tracked inventories and run the paired acceptance suite below from clean and incremental builds.

## Validation and release criteria

- Check existing packages, direct compilation, profiles, machine targets and `--all` against the baseline. Confirm no new declarations are required.
- Compare normalized plans and linked inputs for each example pair. Switch server to desktop and back on a single machine, then repeat concurrently. Verify stable locks and separate outputs.
- Reject unknown names, conflicting selectors, inactive imports, direct and transitive policy violations, generated forbidden imports and attempts to override policy through defines. Verify rejection precedes package scripts.
- Test all four annotation placements, multiple roles, inherited narrowing, empty intersections, misspelled roles, unconfigured builds and mismatched definitions. Confirm the invalid call fails through both interfaces and that a separate explicit client binding succeeds.
- Check excluded types, overloads, function references, reflection, generated code and generic instantiations. Inspect LLVM output for absence of inactive definitions. Switch roles with identical flags and verify CLI, cached interfaces, hover and completion agree.
- Exercise stale caches after editing a policy, dependency manifest, feature or profile. Compare CLI and LSP diagnostics for each context. Verify a distinct CLI tool can opt into database access without changing the database package.
- Publish timings, migration examples and canonical driver and tooling documentation with implementation evidence. A component may be reviewed independently. Record each project as pending, passed or failed separately from language approval.

### Project A — Native service and desktop application

**Pending.** Build a Prism marketplace fixture. The illustrative library API below uses a published action, a server component and a client component. These are library annotations. The action returns an owned result that can report transport errors.

```gti
[[server]]
export async InstallResult request_install(PackageId id) {
  return await authorize_install(id);
}

[[server_component]]
export async View Marketplace() {
  auto item = await featured_package();
  return view! { <InstallButton id={item.id}/> };
}

[[client]]
export View InstallButton(ButtonProps props) {
  return view! {
    <Button onClick={async [=]() {
      auto result = await request_install(props.id);
      show_result(result);
    }}>Install</Button>
  };
}
```

1. Build a native service and desktop application from one project. Require generated route registration, codecs, dispatch, typed async client calls and component registration. No hand-written per-action endpoints, binding tables or client stubs.
2. Launch both. Mount the server-composed page through Glazier. Click the local button and observe one authorized request and displayed response. Check denial, malformed input and offline failure. Local installation remains a separate desktop permission decision.
3. Change only the service layout using supported components. Redeploy and refresh the unchanged running desktop. Preserve keyed state and keyboard focus. Reject unknown components safely. A new native widget requires a compatible client release.
4. Verify private helpers are absent from the public inventory, no service body or database dependency ships in the desktop and no native UI implementation is linked into the service. Reject nontransferable signatures during generation. Detect incompatible versions in generated inventories.

### Project B — Hardware and simulator

**Pending.** In an independent package register `[[device::channel(7)]]` on `read_temperature()`. Bind the original to a hardware target and generate the same typed function from a deterministic fixture for a simulator. Use the same caller in both.

1. Build and execute both outputs. Capture a real driver reading on the selected device and the expected fixture value in simulation. Record board and toolchain details. A host test double can supplement the hardware run.
2. Verify the simulator excludes the driver and the hardware excludes the fixture. Neither project B artifact or generator may depend on the distributed application framework, Glazier or RPC. No compiler changes between projects.
3. Change only the fixture and verify simulator invalidation. Change the channel number and compare regenerated inventories. Reject duplicate channel IDs and an unavailable call without a provider.
4. Rename the roles in the project and registration, rebuild with the same compiler, and repeat. This tests that a framework can supply its own vocabulary.

For each project retain the pinned source revisions, build commands, normalized plans, generated previews, inventories, artifact inspection and positive and negative test results. Both are required for end-to-end acceptance. Passing document checks alone leaves both pending.

## Decision record

| Date | Standing | Direction and rationale |
| --- | --- | --- |
| 2027-01-01 | Requested design goal | Preserve low-level build controls while adding a convenient named interface. Keep application concepts out of GTI. |
| 2027-01-01 | Proposed | Expand presets into explicit selections through one resolver so tools can explain and reproduce builds. |
| 2027-01-01 | Proposed | Keep features additive and scope selection to one root to prevent accidental cross-role unification. |
| 2027-01-01 | Proposed | Bind policy to targets and requirements to packages so libraries remain reusable and explicit builds enforce the same checks. |
| 2027-01-01 | Earlier proposal, superseded | Defer declaration attributes until after a prototype. This overlooked the need to read boundaries within a mixed file. |
| 2027-01-01 | Owner direction | Include explicit environment annotations in the RFC now so readers and writers can see execution boundaries at the declaration. Build primitives still come first in implementation order. |
| 2027-01-01 | Proposed | Derive role identity from the target. Preserve the same availability checks through named and explicit builds even when features match. |
| 2027-01-01 | Proposed | Support modules, namespace blocks, functions and types, with alternatives within an annotation and narrowing across scopes. |
| 2027-01-01 | Proposed separation | Keep remote exposure, transport, client and server shorthand and UI composition in framework code. Evaluate code generation separately. |
| 2027-01-01 | Owner direction | Require both the native distributed application and an unrelated hardware and simulator project. Preserve explicit source boundaries and generate the connecting calls at build time. |
| 2027-01-01 | Proposed split | Separate metadata discovery, checked declaration generation and durable data outputs. Use existing JSON, async and HTTP facilities first. |

No owner acceptance of the complete RFC or implementation is recorded. Append dated review links and rationale as decisions change.

## References

- GTI [programs and targets](https://github.com/lang-gti-official/gti/blob/d7d56b750/docs/language/programs-and-targets.md), [driver](https://github.com/lang-gti-official/gti/blob/d7d56b750/docs/architecture/build-and-driver.md) and [conditional compilation history](https://github.com/lang-gti-official/gti/blob/d7d56b750/docs/plans/archive/conditional-compilation.md)
- [ADR 024](https://github.com/lang-gti-official/gti/blob/d7d56b750/docs/decisions/024-source-module-interfaces.md), [project facts implementation](https://github.com/lang-gti-official/gti/blob/d7d56b750/src/driver/project_facts.cpp), [LSP coverage](https://github.com/lang-gti-official/gti/blob/d7d56b750/tests/lsp_project_facts_test.py) and [RFC 0018](0018-macro-file-input.md)
- Cargo [features](https://doc.rust-lang.org/cargo/reference/features.html), [workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html) and [profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)
