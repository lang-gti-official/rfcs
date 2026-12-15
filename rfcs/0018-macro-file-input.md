# RFC 0018: Tracked file input for procedural macros

| Field | Value |
| --- | --- |
| Status | accepted |
| Authors | @gti-language-official (owner request, drafted with Claude Code) |
| Created | 2026-12-15 |
| Updated | 2026-12-15 |
| Area | language |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/20 |
| Decision | https://github.com/lang-gti-official/rfcs/pull/20#issuecomment-7722250730 |
| Implementation | none |
| Supersedes | none |
| Superseded by | none |

## Summary

Procedural macros may read files and list directories while they expand. The
reads go through a new `std.macro` module, and every read is recorded. That includes the
absence of a file and the full contents of a directory listing. The compiler,
the incremental caches and the language server re-expand a macro exactly when
something it observed changes. Paths are rooted in packages: the package that
invoked the macro, the package that defined it, or a named dependency.
Expansions never see host paths, so they stay reproducible across machines.

There is no manifest configuration and no allowlist. A macro may read any file
in those packages. The design accepts that a careless macro can read something
it should not. In exchange, a library can offer compile-time-checked behavior
that a user enables by adding a file, such as a Tailwind theme file, with no
other setup.

The design is accepted. Nothing in it is implemented yet.

## Motivation and goals

**Current behavior.** A procedural macro sees only its one `tokens` or `source`
argument. The [procedural macro contract](https://github.com/lang-gti-official/gti/blob/3ad8c8a0bff65000e8c85285b6159a5d2c4fc0b7/docs/language/execution.md#procedural-expression-macros)
and [RFC 0001](0001-procedural-macros.md) leave out filesystem, environment,
clock and network access. RFC 0001 also requires that configuration facts
"must be explicit inputs to the request, not accidental ambient
dependencies". Generated identifiers resolve in the macro's definition context.
As a result, a macro cannot learn anything about the project that invokes it
unless the caller writes that information inside the macro's input.

[`embed_bytes`](https://github.com/lang-gti-official/gti/blob/3ad8c8a0bff65000e8c85285b6159a5d2c4fc0b7/docs/language/ranges.md#embedding-files-as-bytes)
reads one file at compile time and tracks it as a build input. However, its
path is relative to the file that contains the call, and its result is a
runtime span. A macro body cannot use it to inspect the caller's files while
it expands. [Approved package build scripts](https://github.com/lang-gti-official/gti/blob/3ad8c8a0bff65000e8c85285b6159a5d2c4fc0b7/docs/architecture/build-and-driver.md#approved-package-build-scripts)
can read arbitrary files, but they have three limits for this purpose. They
need declared `inputs` in the manifest. They cannot declare GTI outputs. And
`gti check` and the editor never run them.

**The motivating case: theme-aware Tailwind utilities.** Glazier is a GTI
desktop UI framework. It expands Tailwind class lists at compile time, through
`tw!` and through the `class` attribute of its `view!` markup macro. Each
utility becomes typed style declarations, and misspellings are compile errors
that the editor shows while the user types.

On the web, a component library such as shadcn/ui ships a CSS theme. The theme
*adds names*: `@theme { --color-muted: … }` makes `bg-muted` exist. It also
*supplies values*: `:root { --muted: oklch(…) }`. A project enables the theme
with `@import`.

Glazier already resolves theme values at run time through typed custom
properties. It cannot accept the names. `view!` cannot know which UI library
the calling project uses, so `class="bg-muted"` is a compile error. Today the
UI library works around this with its own `ui!` macro and a hard-coded list of
names. That is a second macro for something the user expects `view!` to do,
and it does not compose with application themes.

With this proposal, `tw!` and `view!` read a theme file from the invoking
package and follow its `@import`s into dependencies. They then accept exactly
the names that theme defines. The default stays plain Tailwind: a project with
no theme file gets the standard palette and radii.

**Other programs this enables.** Each of these follows the same pattern: a
file in the project becomes a compile-time-checked vocabulary, with no build
step to configure.

- Message catalogs, where `t!({"greeting"})` fails at the call if
  `locales/en.json` has no such key.
- SQL checked against a schema file in the project, comparable to
  `sqlx::query!`'s offline mode but without a separate prepare step.
- Templates (Askama- or Maud-style) and shader sources compiled or validated
  from files.
- File-based routing that notices a new page. Directory tracking is the part
  of this that the proposal supplies. Referencing a page's code from the
  expansion needs a separate capability; see **Non-goals**.

**Success** means that:
- Adding, editing, renaming or deleting any file or directory entry a macro
  observed causes exactly the affected expansions to re-run in `gti build`,
  `gti check` and the editor.
- Nothing a macro did not observe causes a re-run.
- Identical inputs produce identical expansions on any machine.

## Non-goals

- **Writing files, running processes, reading environment variables, the
  clock, or the network.** These are excluded because none of them can be
  tracked and replayed as a content-addressed input. They are not excluded to
  protect users. A future RFC could add tracked environment reads.
- **Absolute or host paths.** Every path is relative to a package root (see
  **Unresolved questions**).
- **Manifest configuration.** There are no `inputs` lists, allowlists, or
  per-package "exported files" tables. This is a deliberate usability choice.
- **Fabricating caller-scope names or generating imports.** A routing macro
  could list `app/` with this proposal, but naming the code inside the listed
  files needs a separate capability. Glazier's current workaround (a build
  script that writes generated GTI modules) remains until that capability
  exists.
- **Replacing build scripts.** Native outputs, generated C/C++ and side effects
  stay with build programs.
- **A Tailwind or CSS parser in the standard library.** Theme formats belong to
  libraries.

## Guide-level design

All examples require this proposal unless they are marked otherwise.

### Reading the caller's files

```gti
export module i18n;
import std.syntax;
import std.macro;

// t!({"greeting"}) checks the key against the calling package's catalog.
export #macro(proc) std::syntax::expr t(std::syntax::tokens input) {
    auto key = std::syntax::slice(input, 1u64, std::syntax::size(input) - 1u64);
    auto catalog = std::macro::caller().read("locales/en.json");
    if (!catalog.has_value()) {
        return std::syntax::fail(std::syntax::location(input, 0u64, std::syntax::size(input)),
                                 "t! needs locales/en.json in this package");
    }
    // A library JSON reader looks the key up in catalog->contents() and
    // reports a missing key at the call, with a note at the catalog.
    return i18n_detail::lookup(*catalog, key);
}
```

The invocation records one observation: the digest of `locales/en.json`, or
its absence. Editing the catalog re-expands every `t!` call in that package. Editing an
unrelated file does not. If the file does not exist yet, creating it re-runs
the macro, because absence was recorded.

### A theme that follows imports across packages

```css
/* theme.css in the glazier-ui package */
@theme inline {
  --color-background: var(--background);
  --color-muted: var(--muted);
  --radius-lg: var(--radius);
}
:root { --radius: 0.625rem; --background: oklch(1 0 0); --muted: oklch(0.97 0 0); }
.dark { --background: oklch(0.145 0 0); --muted: oklch(0.269 0 0); }
```

```css
/* theme.css at the application's package root */
@import "glazier-ui/theme.css";
@theme { --color-brand: oklch(0.6 0.2 250); }
```

```gti
// In the tailwind package. view! calls the same loader for class attributes.
export #macro(proc) std::syntax::expr tw(std::syntax::tokens input) {
    auto theme = tailwind::load_theme(std::macro::caller(), "theme.css");
    if (!theme.has_value()) return theme.error();        // a located failure
    return tailwind::parse(input, theme.value());
}

// Library code, simplified. A failure is a std::syntax::fail result whose
// span points into the CSS file.
constexpr expected<tailwind::Theme, std::syntax::expr> load_theme(std::macro::package root,
                                                                  std::string_view path) {
    mut tailwind::Theme theme = tailwind::Theme::defaults();
    auto file = root.read(path);
    if (!file.has_value()) return theme;                  // no file: plain Tailwind
    for (auto import : ?css::imports(*file)) {
        // "glazier-ui/theme.css" → the dependency named glazier-ui, path theme.css
        auto target = root.dependency(import.package);
        if (!target.has_value()) {
            return unexpected(std::syntax::fail(file->span(import.begin, import.end),
                                                "no dependency with this name"));
        }
        theme.merge(?load_theme(*target, import.path));
    }
    theme.merge(?css::theme_block(*file));
    return theme;
}
```

The application then writes `view! { <div class="bg-muted rounded-lg"> … </div> }`
with no extra macro and no configuration. Some failure cases:

- `class="bg-mutde"` fails at the class string, with a note pointing to the
  theme files that were consulted.
- `@import "glazier-iu/theme.css"` fails inside the application's `theme.css`,
  at the import's span. The editor shows it in that CSS file.
- Deleting `theme.css` re-expands every `tw!` and `view!` in the package, and
  utilities fall back to plain Tailwind. Classes that only the theme defined
  now report errors.
- The glazier-ui package's own components expand with *its* `theme.css`,
  because they are its invocations.

### Directory listings

```gti
auto pages = std::macro::caller().list("app");
if (pages.has_value()) {
    for (mut uint64_t i = 0u64; i < pages->size(); i++) {
        if (pages->kind(i) == std::macro::entry_kind::directory) {
            // recurse with list("app/" + pages->name(i))
        }
    }
}
```

Each listing is recorded as its sorted entries (name and kind). Adding
`app/settings/page.gti` changes the listing of `app/settings`, or of `app` if
the directory is new, so the macro re-runs. Listings are not recursive. A
library builds globbing or recursion from repeated `list` calls, and each call
is recorded.

## Semantic rules

### Availability

The new API is available only while a procedural macro expands: in its body
and in constant helpers it calls. Like the existing syntax capabilities, the
`package`, `file` and `listing` handles are local to the request. They cannot
be constructed, stored or used at run time, or by ordinary constant
evaluation. Using them anywhere else is a located error.

### Proposed API (`std.macro`)

`std.syntax` keeps what a macro *manipulates*: tokens, spans, parsing and
diagnostics. The new `std.macro` module holds what a macro can *observe* about
its surroundings. It is the natural home for later tracked inputs, such as
environment variables or target facts. Rust's `proc_macro::tracked_path` and
`tracked_env` make the same split. The two modules meet at spans: a file's
`span` is a `std::syntax::span` that `std::syntax::fail` accepts.

```gti
export module macro;
import std.syntax;

export namespace std::macro {
    enum class entry_kind { file, directory, other };

    @compiler_type("macro_file") struct file {
        std::string_view contents();                       // bytes, verbatim
        std::string_view path();                           // package-relative, normalized
        std::syntax::span span(uint64_t begin, uint64_t end);
        file_reader reader();                              // a std::io::buffered_source
    };

    @compiler_type("macro_listing") struct listing {
        uint64_t size();
        std::string_view name(uint64_t index);
        entry_kind kind(uint64_t index);
    };

    @compiler_type("macro_package") struct package {
        std::string_view name();
        std::optional<package> dependency(std::string_view name);
        std::optional<file> read(std::string_view path);
        std::optional<listing> list(std::string_view directory);
    };

    package caller();
    package definition();
}
```

`file::reader()` returns a constant-evaluable reader over the file's bytes
that satisfies `std::io::reader` and `std::io::buffered_source`. A parser
written against those concepts can then read a runtime file and a macro's file
with the same code (see **Alternatives**).

The handles use member functions. `std.syntax` uses free functions over opaque
compiler types, but member functions read like the rest of GTI. If a
compiler-provided type cannot declare members, the fallback is free functions
with the same names in `std::macro`. Review may change any spelling; the rules
below are the substance.

### Package roots

- `std::macro::caller()` is the package that owns the source unit containing the
  written invocation. If another macro generated the invocation, it is the
  package of the outermost written invocation. The user's package decides,
  for example, which theme a `view!` that a library macro emitted uses.
- `std::macro::definition()` is the package that owns the macro's declaration.
- `from.dependency(name)` resolves `name` against the dependencies that code
  in `from` may import in the unit being compiled. Aliases work as written:
  - for the calling package in an ordinary unit, its `[dependencies]`;
  - in a build program, its `[build-dependencies]`, which, as for imports,
    excludes `[dependencies]`;
  - in a test target, also any dependencies the manifest makes available only
    to tests;
  - for any other package, its `[dependencies]`.

  The result is the exact
  locked revision the build uses: a registry archive, a path dependency's
  directory, or a pinned Git checkout. It returns empty when there is no such
  key. The manifest and lockfile are already build inputs, so the result needs
  no separate observation.
- A package's root is the directory containing its `gti.toml`.

### Paths

- Paths are relative, use `/` and have non-empty components. They contain no
  `.` or `..` component, no backslash, and no leading `/`. The empty path names
  the root (for `list`). Anything else is a located error at the call.
- **Matching is case-exact on every platform.** On a case-insensitive file
  system, the compiler checks each component against the directory entry's
  actual name. So `root.read("Theme.css")` fails the same way on macOS and
  Linux.
- **Symbolic links are followed, including to targets outside the package.**
  This is a deliberate difference from `embed_bytes`, which confines links.
  The observation records the content that was reached. The path the macro
  sees stays package-relative.
- **Build output can be read.** Nothing stops a macro from reading inside a
  package's build output tree (`build/gti/` under its root). Such a macro may
  invalidate its own expansion on every build. The compiler warns once per
  macro and path when an observation falls inside that tree. It does not
  reject the read.

### `package::read`

- A regular file returns a handle to its bytes, verbatim. A UTF-8 view is a
  library concern; `contents()` may contain any byte.
- A missing entry, or a missing parent directory, returns empty and records
  the absence.
- A directory, a special file, a broken link or an unreadable file is a
  located error at the call. The error is recorded too, so fixing the file
  re-runs the macro.

### `package::list`

- A directory returns its entries, excluding `.` and `..`. Hidden entries are
  included. Entries are sorted bytewise by name. A link reports the kind of
  its target, and a broken link reports `other`.
- A missing directory returns empty and records the absence. A non-directory
  is a located error.

### Observations and reuse

1. Each successful or failed call adds an observation to the invocation's set:
   - `(package identity, path, content digest)` for a read;
   - `(…, absent)` for a missing entry;
   - `(…, kind)` for an error;
   - `(…, listing digest)` for a listing.

   A package's identity is its locked name, version and source checksum, or
   its canonical root for a path dependency. Host paths are never part of an
   observation's public identity.
2. **An expansion is a function of the existing expansion key and its
   observation set.** A compiler, cache or language server may reuse an
   expansion only after confirming that every observation still holds. It must
   not reuse an expansion otherwise.
3. **One snapshot per build.** Within one build, or one editor analysis
   generation, every read of the same file and every listing of the same
   directory returns the same result. That holds even if the file changes
   during the build. A change after the snapshot is seen by the next build.
4. **The language server reads unsaved editor content.** Observations validate
   against the overlay, as source units already do
   ([RFC 0017 proposal](https://github.com/lang-gti-official/rfcs/pull/18)).

### Diagnostics

`file::span` maps a byte range of a read file to a `std::syntax::span`. `fail` and
`fail_related` accept such spans. A diagnostic whose primary span is in a read
file is reported in that file, with a related note at the invocation that
caused it. This works for non-GTI files such as CSS and JSON, and the editor
publishes it to that file's document.

### Limits

These are proposed engineering limits, not measured values:
- 16 MiB per file, and 64 MiB of distinct file bytes per compilation, shared
  with `embed_bytes`;
- 65,536 listing entries and 4,096 observations per outermost invocation.

Exceeding a limit is a deterministic, named-limit diagnostic under the
existing limits contract. Reading a file counts toward an invocation's work
budget even when its bytes come from the build snapshot.

### Unsupported shapes

- Writing, watching from macro code, metadata such as timestamps and sizes
  without contents, environment, clock, network and processes: these cannot be
  tracked and replayed as content-addressed inputs.
- Globs and recursive listing as primitives: they can be built from `list`.
- Paths outside package roots: see **Unresolved questions**.

## Compiler and tooling design

**Driver.** The driver already resolves the package graph and lockfile. It
passes each frontend request a package table: identity, root and dependency
map for every package in the graph. It also owns a file snapshot service for
the build generation. That service reads each file and directory once, records
content digests, and enforces case-exact matching and the limits.

**Procedural executor.** The new functions are intrinsics of the procedural
profile in the MIR constant executor that RFC 0001 specifies. They call the
snapshot service and append to the invocation's observation log. The log
travels with the expansion result. Nested expansions merge their logs into the
outermost invocation.

**Expansion caches.**
- The in-process expansion table adds the observation set to its key and
  checks it on lookup.
- The cross-process reuse table described under
  [procedural macro reuse](https://github.com/lang-gti-official/gti/blob/3ad8c8a0bff65000e8c85285b6159a5d2c4fc0b7/docs/architecture/build-and-driver.md)
  stores observation sets with each result and validates them before reuse.

Validation may use a size-and-mtime fast path, but content digests decide. An
expansion whose observations cannot be validated, for example because a target
outside the package disappeared, takes the ordinary path.

**Shared incremental frontend.** Under the [RFC 0017 proposal](https://github.com/lang-gti-official/rfcs/pull/18),
observations join the tracked transitive inputs of compile-time bodies. That
RFC already lists "embedded data" there.

**Parse once.** Hundreds of invocations may read the same theme. Each read
already shares the snapshot's bytes. The expensive part is the library parsing
the file again in every invocation. The constant-function result table already
keys imported constant calls on their arguments. This proposal extends that
key so a `file` handle argument is keyed by its package, path and digest. The
cached result carries the observations made while computing it, and those are
replayed into each caller's log. That makes `load_theme` run once per theme per
build. Whether the parsed result can be a persistent constant value is a
prerequisite to confirm (see **Unresolved questions**).

**Editor.**
- The language server watches every observed path. For an absence, it
  watches the nearest existing ancestor, and for a listing, the directory
  itself. For a followed link, it watches both the link and its target. Where
  a platform's watcher cannot observe a target outside the project, the
  language server revalidates those observations on each analysis generation
  instead.
- When a watched path changes, it re-expands the affected invocations.
- It publishes diagnostics into non-GTI files.
- It can offer navigation from an invocation to the files it read. For
  example, from `bg-muted` to its `@theme` declaration, when a library supplies
  the span.

**Transparency instead of restriction.** `gti build --verbose` reports
observation counts per macro. A new report (spelling to be decided, for
example `gti explain macro-inputs`) lists every file and directory each macro
observed, grouped by the macro's package. This is how a user audits what
dependency macros read.

**Formatting and debugging.** No source formatting changes. Expansion
inspection shows each expansion's observation set.

## Compatibility and migration

- **Additive.** Existing macros observe nothing and keep their current cache
  keys.
- **RFC 0001.** This revises RFC 0001's exclusion of filesystem access for the
  procedural profile. It keeps that RFC's principle: every input is explicit
  in the request, here as recorded observations, and nothing is ambient.
- **`embed_bytes`.** Unchanged. Its confinement of symbolic links differs from
  this proposal. Aligning the two is a follow-up decision.
- **Build scripts.** Unchanged. A library may move work that produces an
  expression out of a build script and into a macro.
- **Publishing.** A published package whose macros read its own files
  (`std::macro::definition()`) needs those files in the archive, and only tracked
  files are archived. `gti publish --dry-run` should report files that the
  package's own expansions observed but that are missing from the staged
  archive.
- **Glazier.** Moving Glazier to this feature removes the UI library's separate
  `ui!` macro and the hard-coded theme names. Applications keep writing
  `view!` and `tw!`. That migration belongs to the Glazier and tailwind
  repositories.

## Safety and correctness

**Memory and type safety are unchanged.** Handles are local to the request.
Results are syntax published through the existing sealed-expression boundary,
and every generated expression is checked normally.

**Trust model.** Any macro from any dependency may read every file in:
- the invoking package, including dotfiles, local configuration and secrets;
- the macro's own package;
- any dependency of either;
- anything reachable through their symbolic links.

It may embed what it reads in its output. This is deliberate. The owner's
direction for this draft is to prefer power and usability over restricting
what macros can see. GTI already runs approved build programs without a
sandbox, and macros here are strictly weaker: they are read-only, with no
network, processes or environment. The proposal relies on the inputs report
for auditing instead of enforcement.

**Correctness invariants.**
1. No file or directory information reaches a macro except through a recorded
   observation.
2. Every reuse validates the complete observation set, including absences and
   listings.
3. All invocations in one build or analysis generation see one snapshot.
4. Path resolution is case-exact and gives the same result on every platform
   for the same tree.
5. Expansions never depend on host absolute paths, timestamps, or the order
   of directory iteration.

**How these will be checked.** Tests (listed under **Validation**) mutate each
kind of observed input and assert exactly-once re-expansion, and assert that
unrelated mutations cause none. A differential test builds the same project
from two different absolute locations and compares expansion outputs and
cache keys. A passing demonstration is evidence for the tested cases, not a
proof of the general invariant.

## Performance and resource costs

These are estimates, not measurements:
- **Builds:** hashing each observed file once per build generation, plus
  validating observation sets on reuse. Validation is one metadata check per
  observed path on the fast path, and a content hash when metadata changed.
- **Memory:** one snapshot copy of each read file per generation, bounded by
  the 64 MiB limit.
- **Parsing:** with result caching keyed by file identity, a theme is parsed
  once per build. Without it, cost scales with the number of invocations.
  Glazier applications may contain hundreds of `view!` and `tw!` calls, so
  acceptance should compare the two.
- **Editor:** a watch set per observed directory, and re-expansion only of
  affected invocations.
- **Runtime:** none. Generated code is ordinary GTI.

Representative workloads for acceptance:
- a Glazier application with 200 or more `view!`/`tw!` invocations and a
  two-file theme chain, measuring a cold build, a no-op rebuild, a theme edit,
  and an unrelated edit;
- a 500-file directory tree listed recursively;
- the editor's response time after editing a watched file.

## Alternatives and tradeoffs

- **Keep the current behavior.** Libraries use second macros with hard-coded
  vocabularies, or build scripts that write generated GTI. `gti check` and the
  editor do not run build scripts, and they cannot yet declare GTI outputs.
- **Manifest data or a manifest key naming the theme file.** This is simpler
  to track, but it is a second configuration language. It cannot follow a
  native format's own imports, and it conflicts with the owner's preference
  for no manifest keys.
- **Untracked host I/O, as in Rust proc macros.** This is maximally powerful,
  but edits do not trigger rebuilds and directory changes are never seen.
  Rust's `proc_macro::tracked_path` has stayed unstable, and it does not cover
  absence or listings. This proposal keeps the power to read files but makes
  tracking unavoidable.
- **Declared inputs or allowlists, like build scripts' `inputs`.** These are
  safer and easier to audit. They were rejected for usability: enabling a
  theme should mean adding a file.
- **Per-dependency exported-file lists.** These would make readable files part
  of a package's declared API. They were rejected for the same reason, and
  could return later as an opt-in lint.
- **Runtime-only theme names.** These need no compiler work, but they lose
  compile-time checking and editor diagnostics for theme names. Glazier may
  ship this as an interim step. It is complementary to this proposal, not a
  replacement.
- **Glob primitives.** These are convenient, but a recorded listing is the
  smaller primitive, and globbing belongs in libraries.
- **Make `std.filesystem` and `std.io` constant-evaluable, and build
  `std.macro` on them.** This would give one I/O API, usable everywhere. It
  was rejected for four reasons.
  - **There are not two implementations to merge.** Runtime file access ends
    in native calls (`std.filesystem` goes through
    `gti_internal::filesystem_result`). The MIR constant executor cannot run
    native code. A compile-time read must therefore be a compiler intrinsic
    backed by the driver's snapshot service, whichever library name it is
    spelled with.
  - **The meaning differs.** A runtime path is relative to the working
    directory, sees live state, reports `errc` and timestamps, and can write.
    A compile-time path must be package-rooted, snapshot-consistent,
    case-exact, recorded and read-only. Giving both the same names would hide
    that difference.
  - **Ordinary constant evaluation should stay pure.** Templates, array
    bounds, `static_assert` and the constant-result cache all assume a
    constant call is a function of its arguments. Hidden file inputs there
    would spread tracking through every constant evaluation, not only through
    expansions that already have a request and a cache key. C23 and C++26
    `#embed`, Zig's `@embedFile` and Rust's `include_bytes!` all keep
    compile-time file input as an explicit primitive for the same reason. GTI
    already has `embed_bytes` for that role.
  - **The duplication worth removing is in parsing, not I/O.** This proposal
    shares at the layer above I/O instead. `file::reader()` satisfies
    `std::io::reader` and `std::io::buffered_source`, so a parser written
    against those concepts runs on runtime files and macro files alike.
    Making pure libraries constant-evaluable (`std.json`, UTF-8 decoding,
    `std.charconv` and path manipulation) is worthwhile follow-up. It lets
    macros reuse the standard parsers without any new I/O semantics.

## Unresolved questions

1. **Persistent parsed results.** Can a constant helper's result built from
   file contents (for example a theme with vectors of strings) be published as
   a persistent constant, so the cross-invocation cache can hold it? If not,
   the cache keeps only bytes, and parsing repeats per invocation until a
   suitable result form exists.
2. **Generated invocations.** *Decided 2026-12-15:* `std::macro::caller()`
   is the package of the outermost written invocation.
3. **Links outside packages.** *Decided 2026-12-15:* links are followed. The
   language server watches link targets, and revalidates them on each
   analysis generation where it cannot watch them.
4. **Dependency scope.** *Decided 2026-12-15:* `package::dependency` sees the
   dependencies the compiled unit may import, including build dependencies in
   a build program and test-only dependencies in a test target.
5. **Self-invalidation.** *Decided 2026-12-15:* reads inside the build output
   tree are allowed, and the compiler warns.
6. **Non-UTF-8 names.** Report entry names with non-UTF-8 bytes verbatim, as
   proposed, or reject them?
7. **Host paths.** Is there a credible need for a tracked absolute-path root,
   for example a system SDK's headers? This draft defers it because host paths
   break reproducible cache keys.
8. **`embed_bytes` in generated code.** Should a path in a generated
   `embed_bytes` call resolve relative to the caller's package, so a macro can
   embed files it discovered without copying their bytes into tokens?
9. **Members on compiler-provided types.** Can `@compiler_type` structs
   declare the member functions the API uses? If not, `std::macro` falls back
   to free functions with the same names.
10. **A reader in constant evaluation.** Can the `std::io` concepts be
    satisfied by a constant-evaluable type today (`expected`, spans and
    `io_errc` in the procedural profile)? Which standard parsers are worth
    making constant-evaluable first?

## Implementation plan

1. **Reads and packages.**
   - Add the `std.macro` module with `caller`, `definition`, and the
     `package` and `file` handles (`dependency`, `read`, `contents`, `path`,
     `span`, `reader`).
   - Build the driver's snapshot service with case-exact matching and limits.
   - Record observations in process and validate in-process reuse.
   - Report diagnostics in read files.
2. **Listings.** Add `package::list` and the `listing` accessors, with listing digests and
   absence for directories.
3. **Persistent reuse.** Store and validate observation sets in the
   cross-process expansion table, and integrate with the shared incremental
   frontend (RFC 0017, if accepted).
4. **Editor.** Add watch sets, overlay reads, diagnostics in non-GTI
   documents, and navigation to observed spans.
5. **Parse once.** Key the constant result table by file identity, and replay
   observations on a hit.
6. **Auditing.** Add the inputs report and the `gti publish --dry-run` check.

Follow-up outside this RFC: a theme loader in the tailwind package, `tw!` and
`view!` reading `theme.css`, and a standalone Glazier UI package that ships its
theme file.

## Validation and release criteria

- **Re-expansion:**
  - editing an observed file;
  - creating a file whose absence was observed;
  - deleting or renaming an observed file;
  - adding, removing or renaming an entry in a listed directory;
  - changing a file kind (file ↔ directory);
  - editing a file reached through an `@import`-style chain across two
    packages;
  - changing a dependency's locked revision.
- **No re-expansion:** editing unobserved files, touching an observed file
  without changing its bytes, or editing another package's unobserved files.
- **Determinism:** the same project built from two absolute locations
  produces identical expansions and cache keys. Listing order does not depend
  on the file system.
- **Portability:** a case mismatch fails identically on macOS and Linux.
  Links inside and outside the package behave as specified.
- **Decided rules:**
  - A generated `view!` resolves the outermost caller's theme.
  - `dependency()` sees build dependencies in a build program and test-only
    dependencies in a test target, and nothing extra elsewhere.
  - Editing a link's external target re-expands, through a watch or through
    revalidation.
  - Reading `build/gti/` produces one warning per macro and path.
- **Errors:** invalid paths, directories passed to `read`, special files,
  unreadable files, missing dependencies and each limit produce located,
  named diagnostics. A diagnostic spanning a CSS or JSON file appears in that
  file in the editor.
- **Editor:** an unsaved edit to an observed file updates diagnostics without
  saving, and closing the overlay reverts to disk contents.
- **Snapshot consistency:** modifying a file during a build does not split one
  build's invocations between two versions.
- **Performance:** the workloads under **Performance and resource costs**,
  reported as measurements with their environment.
- **Documentation:** the procedural macro section of `execution.md`, the build
  and driver architecture document, and a runnable example macro that reads a
  file.

## Decision record

The owner accepted the RFC on 2026-12-15. Earlier entries record the direction given while it was a draft.

The requester's stated direction for the draft:
- one general language feature, useful beyond Glazier, with Glazier's theme
  names as the first client;
- no manifest keys;
- prefer power and usability over limiting what macros may read.

The requester then reviewed two points of the draft and agreed with the
direction for both (2026-12-15):
- **The API lives in a new `std.macro` module**, with methods on the handles.
  `std.syntax` keeps tokens, spans, parsing and diagnostics.
- **`std.filesystem` and `std.io` do not become constant-evaluable as the
  layer under `std.macro`.**
  - Compile-time reads stay a compiler intrinsic with package-rooted,
    snapshot-consistent, recorded and read-only meaning.
  - Ordinary constant evaluation stays pure.
  - Code is shared at the parsing layer instead: `file::reader()` satisfies
    the `std::io` reader concepts, and making pure standard libraries
    constant-evaluable is follow-up work.

  The reasoning is under **Alternatives and tradeoffs**.

The two entries above recorded the requester's direction for the draft, not
acceptance.

- 2026-12-15: the owner accepted the RFC as written
  ([decision](https://github.com/lang-gti-official/rfcs/pull/20#issuecomment-7722250730)). The questions under **Unresolved questions** stay open
  for implementation. Settling one in a way that changes the accepted rules
  needs a further recorded owner decision. No implementation exists yet.
- 2026-12-15: the owner settled unresolved questions 2 to 5, taking the
  recommendations given in review. The semantic rules now state each answer.
  - (2) `caller()` for a generated invocation is the package of the outermost
    written invocation, so the user's package decides, for example, the theme.
  - (3) Symbolic links, including targets outside the package, are followed,
    consistent with preferring power over confinement. The language server
    watches link targets and falls back to revalidation where it cannot watch.
  - (4) `dependency()` resolves against what the compiled unit may import:
    `[dependencies]` in ordinary units, `[build-dependencies]` in build
    programs, plus test-only dependencies in test targets. This widens the
    accepted rule, which named only `[dependencies]`.
  - (5) Reading the build output tree is allowed. The compiler warns once per
    macro and path; it does not reject the read.

  Questions 1 and 6 to 10 remain open for implementation.

## References

- [RFC 0001: Typed procedural macros](0001-procedural-macros.md): the
  procedural profile, its exclusion of ambient inputs, and its expansion cache
  key. This RFC revises the filesystem exclusion.
- [Procedural expression macros](https://github.com/lang-gti-official/gti/blob/3ad8c8a0bff65000e8c85285b6159a5d2c4fc0b7/docs/language/execution.md#procedural-expression-macros):
  the current contract, including definition-context lookup for generated
  names.
- [Embedding files as bytes](https://github.com/lang-gti-official/gti/blob/3ad8c8a0bff65000e8c85285b6159a5d2c4fc0b7/docs/language/ranges.md#embedding-files-as-bytes):
  existing tracked file input, limits, and symlink confinement.
- [Approved package build scripts](https://github.com/lang-gti-official/gti/blob/3ad8c8a0bff65000e8c85285b6159a5d2c4fc0b7/docs/architecture/build-and-driver.md#approved-package-build-scripts):
  declared inputs, cache identity, and the no-sandbox trust model.
- [RFC 0016 proposal (procedural source input)](https://github.com/lang-gti-official/rfcs/pull/19):
  `std::syntax::source` input. It is independent of this RFC, which applies to
  both input kinds.
- [RFC 0017 proposal (shared incremental frontend)](https://github.com/lang-gti-official/rfcs/pull/18):
  editor overlays and tracked compile-time inputs that observations join.
- [`std.io` reader concepts](https://github.com/lang-gti-official/gti/blob/3ad8c8a0bff65000e8c85285b6159a5d2c4fc0b7/stdlib/std/io.gti):
  `reader` and `buffered_source`, which `std::macro::file::reader()` satisfies
  so parsers can be shared with runtime code.
- [Tailwind CSS v4 theme variables](https://tailwindcss.com/docs/theme): the
  `@theme` and `@import` model that the motivating theme loader follows.
- Rust `proc_macro::tracked_path` (unstable): prior art for file tracking that
  does not cover absence or directory listings.
