# RFC 0021: Lifetimes in the borrow checker

| Field | Value |
| --- | --- |
| Status | accepted |
| Authors | @gti-language-official (with Claude) |
| Created | 2026-12-24 |
| Updated | 2026-12-26 |
| Area | compiler |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/23 |
| Decision | https://github.com/lang-gti-official/rfcs/pull/23#issuecomment-8025955369 |
| Implementation | https://github.com/lang-gti-official/gti/pull/1333 |
| Supersedes | none |
| Superseded by | none |

## Summary

Give every type in a function body its lifetimes back while the borrow checker
runs, and check every movement of a value with one rule: what the value borrows
must live as long as the place it moves into needs it.

Today GTI erases lifetimes before it builds types, so the borrow checker tracks
which borrows each value holds and relies on a separate check for each way a
borrow can leave: returned, stored, captured, put in an enum, kept by a
constructor. Combinations nobody wrote a check for are accepted, and some of them
read freed memory. With lifetimes in the checker's types, all of these become the
same question, answered by one solver.

Nothing changes in layout, overload choice, generic instantiation or generated
code. No new syntax is proposed.

The end state is:

- all sound GTI code that compiles today still compiles;
- programs that compile today but are unsound are rejected;
- a comparison with `rustc` has no unexplained difference in either direction;
- the checks this replaces are deleted.

This proposal stands on its own: its baseline is GTI `main` at
[`97edb4e30`](https://github.com/lang-gti-official/gti/commit/97edb4e30a9b3ecbe63da56c6717ec1a0aba5b2b),
and it does not inherit decisions from earlier lifetime or container proposals.

## Motivation and goals

### The problem

This program compiles on `main`. `bad` leaves a reference to its own local in the
caller's vector ([gti#1315](https://github.com/lang-gti-official/gti/issues/1315)):

```gti
import std.vector;
enum class V { none, r(int& f) };
void bad(mut std::vector<V>& e) { int local = 3; e.push_back(V::r(local)); }
int main() { mut std::vector<V> e{}; bad(e); return 0; }
```

The same program with a class in place of the enum is rejected (GTI-S2045). The
rule exists. The check that enforces it looked only at classes.

Other open reports have the same form: a rule GTI already has, missed for one
combination.

| Report | What escapes | Which combination was missed |
| --- | --- | --- |
| [#1315](https://github.com/lang-gti-official/gti/issues/1315) | a borrow of a local | stored in a container, inside an enum |
| [#1317](https://github.com/lang-gti-official/gti/issues/1317) | borrows of locals | a whole vector of borrowing objects moved into the caller's container |
| [#1318](https://github.com/lang-gti-official/gti/issues/1318) | a reference to a by-value view parameter | the referent itself holds a borrow |
| [#1321](https://github.com/lang-gti-official/gti/issues/1321) | a view into storage a destructor changes | stored instead of returned |
| [#1303](https://github.com/lang-gti-official/gti/issues/1303) | nothing known to be exploitable | two lifetimes swapped inside an enum payload |

Several have fixes in progress. Fixing them one at a time does not end the stream,
because each new way to move a value needs its own handling.

### Why this happens

- **Types carry no lifetimes in MIR.** `src/compiler/semantic_lifetime_contracts.cpp`
  opens with "Lifetimes never reach `SemanticType`". Signature contracts survive,
  as facts such as "the result borrows parameter 1" and "parameter 2 may be stored
  in parameter 0".
- **A body is therefore checked by tracking sets of loans** through values and
  places (`mir_carrier_flow.cpp`), plus separate checks for returned, stored,
  dispatched, erased, moved and guarded borrows (`mir_declared_stores.cpp`,
  `mir.cpp`, `mir_program_verifier.cpp`).
- **When tracking loses a value, a separate decision says whether that is an
  error.** Some paths still accept
  ([gti#1190](https://github.com/lang-gti-official/gti/issues/1190)).

`docs/architecture/mir.md` says MIR "assigns a region to every loan and infers the
outlives relationships between them". The code does not do that today: `region` in
`mir_loan_liveness.cpp` is a block of statements, and there are no lifetime
variables or outlives constraints. This proposal would make that sentence true.

The same gap also rejects valid programs. The ownership specification lists many
limits, and several come from it: a lifetime "cannot travel through a type
argument", a function cannot return an object whose constructor stored a borrow, a
reference taken from one part of a two-lifetime object keeps both owners borrowed.

### Goals

1. One rule and one solver decide every borrow that leaves a value, for every type.
2. A flow the checker cannot type is an error, by construction. There is no
   "unknown" result to accept.
3. All sound code that compiles today still compiles.
4. Agreement with `rustc` is measured automatically, and every difference is
   explained and recorded.
5. The replaced checks are removed, so GTI has one borrow checker.

## Non-goals

- New lifetime syntax, or new places where a lifetime must be written.
- Changing which types are the same type, which overload is selected, what gets
  instantiated, layout, reflection or generated code.
- Checking unsafe code. What a raw pointer refers to stays the author's obligation.
- Checking generic bodies at their definition. They are still checked per concrete
  instance. See [Unresolved questions](#unresolved-questions).
- A formal proof of soundness. RFC 0002 covers verification; this proposal gives it
  a smaller rule to verify.

## Guide-level design

Most users should notice two things: fewer valid programs are rejected, and errors
name the two lifetimes that disagree.

### Checking one store

```gti
void keep<lifetime a>(mut std::vector<View<a>>& list, int&<a> x) {
  list.push_back(View<_>(x));
}
```

Inside the checker, `list` has type `vector<View<'a>>` and `View<_>(x)` has type
`View<'1>`, where `'1` is a fresh lifetime. Building the view requires `'a: '1`,
read "`'a` lives at least as long as `'1`". Passing it to `push_back` requires
`'1: 'a`. Both hold with `'1 = 'a`, so the body is accepted.

With a local instead of `x`, `'1` would have to fit inside the local's scope and
also reach `'a`, which extends past the function. No lifetime does both, so it is
an error. Nothing in this reasoning mentions a vector, a class or an enum.

### What becomes rejected

These compile on `main`:

```gti
// A local in the caller's container, inside an enum.
void bad(mut std::vector<V>& e) { int local = 3; e.push_back(V::r(local)); }

// The payload declares Pair<a, b>, but receives a Pair<b, a>.
Choice<a, b> wrap<lifetime a, lifetime b>(int&<a> x, int&<b> y) {
  return Choice<a, b>::some(make(y, x));
}
```

The first becomes GTI-S2045, as the class form is today. The second becomes
GTI-S2127, as returning the plain `Pair` is today.

### What becomes accepted

These are rejected on `main`, and `rustc` accepts the equivalents:

```gti
// Only `o` stays borrowed through `f`, so `p` may change (gti#1189).
Pair<_, _> v{o, p};
int& f = v.first_ref();
p = 3;
return f - 41;

// An object whose constructor stored a borrow can be returned.
Idx<a> build<lifetime a>(int&<a> x) { return Idx<a>(x); }
```

### What stays accepted although Rust rejects it

GTI accepts three kinds of sound program that `rustc` 1.99 rejects. All must keep
compiling.

```gti
// 1. No lifetimes are written. GTI learns from the body that `list` keeps `text`,
//    and callers must keep the owner alive.
void add(mut std::vector<std::string_view>& list, std::string_view text) {
  list.push_back(text);
}

// 2. A borrow returned early on one path does not block a change on the other.
std::string_view get(bool k) mut {
  if (k) {
    std::string_view hit = this.text.view();
    if (hit.size() > 0u64) { return hit; }
  }
  this.text.append("x");
  return this.text.view();
}

// 3. Both methods take `mut` this. The receiver of the outer call is a plain place,
//    so it is borrowed after the arguments (LC-5).
this.decode(this.colored(input));
```

Changing the owner after `add` while `list` is still used is rejected today and
stays rejected.

### Errors

Existing codes keep their meaning: GTI-S2017 for a borrow used after its owner
ended or changed, GTI-S2045 for storing a borrow somewhere it cannot stay, and
GTI-S2127 for two declared lifetimes that are not related. The message gains the
path that connects them:

```text
error[GTI-S2045]: `local` does not live long enough to be kept in `e`.
  e.push_back(V::r(local));
                   ^^^^^ borrowed here, for as long as `e` holds it
note: `e` belongs to the caller, so it outlives this function.
note: `local` is destroyed when `bad` returns.
```

This wording is illustrative.

## Semantic rules

`'a` is notation for this document, not GTI syntax.

### LC-1. Lifetime slots

Every type has an ordered list of lifetime slots, possibly empty:

| Type | Slots |
| --- | --- |
| `T&`, `mut T&` | its own, then those of `T` |
| `std::string_view`, `c_string` | one |
| class, struct or enum | its declared lifetime parameters, one for each unwritten slot of its field, base and payload types, then those of its type arguments |
| lambda | those of its captures |
| erased callable (`std::function`, `std::function_ref`, ...) | one for everything its target holds, then those its signature fixes |
| `std::task<T>` | one for everything the task was started with, then those of `T` |
| raw pointer | those of the pointee, not checked through the pointer |
| array, unique owner, shared pointer, parameter pack element and any other type that contains types | those of the types it contains |
| scalar, enum without payloads, function item | none |

An unwritten slot nested in a field's type counts: `std::vector<std::string_view>
names;` gives its class one slot. A type that reaches itself, directly or through
other types, uses its own unwritten slots at every recursive occurrence, whatever the
type arguments there. The slots of those type arguments come by substitution, so
`Node<Pair<T, T>>` inside `Node<T>` holds `T`'s slots twice and adds none. The list is
therefore finite, and sharing can only add errors, never hide one.

The table must stay exhaustive over the compiler's type kinds. A kind without a row
is an internal error, never "none".

Slots exist only inside the borrow checker.

### LC-2. A type parameter has one set of slots

Within one declaration, every occurrence of a type parameter `T` stands for the
same type with the same slots. In `void push_back(T value) mut` of `vector<T>`, the
element type of the receiver and the type of `value` therefore share their slots.

This is what makes a container safe, and erasure loses it: the instance
`push_back(View) mut` no longer says that its two `View`s came from the same `T`.
The compiler must keep that link for signatures, fields, bases and payloads.

### LC-3. One rule for every flow

When a value of type `S` moves into a place of type `D`, `S` must be a subtype of
`D`: the same erased type, with each pair of slots related by the variance of its
position (LC-4). The relation is a set of constraints `'x: 'y`.

This applies to every operation that moves or copies a value, with no exceptions
by kind of type:

| Operation | Flow |
| --- | --- |
| initialization, assignment | value into place |
| argument | value into the parameter's type |
| call result | the declared result type into the result |
| `return` | value into the declared result type |
| construction | argument into parameter; initializer into field or base |
| enum payload | value into the payload's type |
| lambda capture | value or borrow into the capture |
| erased callable, interface conversion | the target's slots into the erased type's slot |
| async frame | value into the frame slot |
| control-flow join | each incoming value into the joined one |

Before a call, each lifetime parameter of the callee and each slot of its type
arguments gets a fresh lifetime. The callee's declared `outlives` requirements and
its inferred ones (LC-7) are added as constraints.

**Written lifetimes inside a body.** A lifetime written in the type of a local, a cast or a
type argument is the lifetime of that name, as in Rust. It is not a hint that the check may
replace. The value must fit it at that point, even if nothing uses the variable afterwards. A
lifetime that is not written there is fresh, and the flow decides it.
It binds the type of the expression or the declared variable, not an inferred variable that
takes the value.

### LC-4. Variance

A longer borrow may be used where a shorter one is enough, unless something could
write a shorter one back:

- The slot of `T&` or `mut T&` itself may be shortened.
- Slots of `T` inside a read-only `T&` may be shortened.
- Slots of `T` inside a `mut T&` may not change.
- A class or enum slot takes the strictest variance of its uses in fields, bases
  and payloads, computed as a fixed point for recursive types.
- `std::task<T>` has the variance of its result type, and its first slot may be
  shortened.
- Storage that can be written through a shared reference (`std::ref_cell`,
  `std::mutex`, atomics) and mutable raw pointers do not allow change.
- Callable parameters go the opposite way; callable results go the same way.
- Untyped storage takes its variance from the owning storage capability that
  declares it. Without such a declaration, no change is allowed.
- A lifetime a class declares itself, and that no field uses, allows no change.
- A slot that arrives through a type parameter puts no limit when the class stores nothing.
  See below.

**Classes that store nothing.** `std::less<K>` names `K` and holds no `K`. A map that stores
its comparator should still let its keys take a shorter lifetime, so such a class puts no
limit on `K`. A class stores nothing if it has no fields, no bases, no virtual methods, and no
static storage that depends on the parameter. This holds for a program's own classes as for
the library's. Any field, even an integer, brings back "no change". An empty class can
therefore no longer serve as a marker that fixes a parameter. Unsafe code that needs `T` to
stay fixed says so with a field, `mut T* never = nullptr;`. The language guide and the
release note of the switch must name this.

- "No limit" is neutral. Another use of the same slot decides, and behind `mut`, writable
  shared storage or a callable's signature the slot stays fixed.
- The input of a computed type allows no change, even if it is an empty class. A type that a
  class exports with its parameter, and that is named through the class, is a computed type.

Rust does not have the case: it refuses a type parameter that nothing uses, and its maps do
not carry one in the hasher.

Without this rule, a `mut std::vector<View<'long>>&` could be passed as a
`mut std::vector<View<'short>>&`, receive a short view, and be read later as if
the view were long.

### LC-5. When a loan is live, and what conflicts

A borrow creates a loan and puts it in one lifetime at one point. From there loans
move along control flow:

- When a value flows (LC-3) at a point, the loans its lifetimes hold **at that point**
  enter the destination's lifetimes. The relation holds on every path from there, and
  not before it or on other paths.
- When a variable is completely overwritten or ends, the loans it held leave its
  lifetimes.
- Loans that enter a caller's lifetime never leave it.

A loan is live at a point if a lifetime that holds it there is still needed there. A
variable's lifetimes are needed while it may be used later or has a pending
destructor (LC-8). A caller's lifetime is always needed. So a borrow returned on one
path is live on that path only, and a borrow stored in the caller's container in one
loop iteration is still live at the top of the next.

While a loan is live, conflicting access to the borrowed place is an error. The
place and access rules do not change: disjoint fields, reborrows, two-phase
borrows and read-only access through a `mut` reference behave as specified today.

One rule about order is new. A call whose receiver is borrowed, `mut` or read-only,
takes that borrow after evaluating the arguments, if the receiver's path consists only
of a local, a global, `this` or a reference binding, and by-value fields of those. This holds for
every call with a receiver, including operators. `a.show(a.bump(3))` is therefore
accepted when `bump` is a `mut` method that returns a number. Rust rejects that call; this
is a decided difference. Still rejected are an argument that moves or destroys the
receiver, and one whose result is a `mut` borrow of the receiver that is alive at the call,
also when the receiver is a reference binding. A path through a stored reference or pointer, an
index, a call, a union member or an enum payload keeps today's order, because an
argument could change which place it names. An index into a fixed array is the exception,
if the array itself is reached by a path of the first kind: the index is read before the
arguments, and an argument can neither move the elements nor change which one is meant, so
`v[0] += touch(v[0])` is accepted there. MIR has the order the check assumes. An
argument that still borrows the receiver at the call remains an error, and so does one
that moves it.

`[[unsafe_disjoint]]` on a cursor class keeps its meaning. In a range loop over such a
cursor, the element that `operator*() mut` returns borrows the range for the lifetime the
cursor holds it for, and not the cursor. Moving on, comparing, reaching a later element
and destroying the cursor therefore do not conflict with an element that was kept.
Changing, moving, dropping or traversing the range again still does, and so does changing
the same element through its own binding. Outside range loops the attribute grants
nothing.

This applies only if the cursor holds the range through a `mut` reference and the element
has that reference's lifetime. A cursor that owns what it yields, or yields something
stored in itself, has no such lifetime, and its elements borrow the cursor as they would
without the attribute. The author still promises that no element is returned twice.

Which of the two holds is part of the scheme of `operator*() mut`:

- A lifetime written in its result decides it. The body is still checked against that
  lifetime like any other. The attribute excuses one thing there: returning the lifetime
  of a stored `mut` reference out of a shorter `mut this`.
- If none is written, the body decides. The answer starts as "borrows the cursor" and
  changes only when every return is shown to have the lifetime of the stored reference
  and none to borrow from the cursor itself. A body that the check cannot judge, one
  that depends on a callee it cannot judge, and one whose answer depends on itself keep
  the first answer.
- An element that comes from two stored references, as in a zip, borrows both.
- Each instance of a generic function uses the scheme of its own cursor type. Where the
  cursor is only known as an interface, only a written lifetime in the interface's
  `operator*` can give another answer than "borrows the cursor".
- The rule is about `operator*() mut`. If the loop selects a read-only `operator*`, that
  one follows its signature as any other call does, also in a class that has both.

Like the relations in LC-7, the answer is recorded in the interface of a compiled package,
and changing it can break callers.

A range loop over a fixed array has no cursor class. Each step of the loop, as the compiler
writes it, lends another element of the array, so an element that was kept borrows the
array and does not conflict with later steps. Everything else does conflict while it is
alive: indexing or changing the array in the loop's body, a second loop over the same
array, and moving or overwriting it. An array that is reached through a stored reference,
an index or a call keeps today's rule for which place is meant. `rustc` accepts the same
for `iter_mut()`.

The analysis follows control flow. A lifetime that is needed on one path does not
keep a loan live on a path that cannot reach the need. Example 2 above requires
this, and it is more precise than the checker in `rustc` 1.99.

### LC-6. Checking a body against its signature

Lifetimes that belong to the caller are fixed inside the body. If the constraints
need `'b: 'a` and neither the signature's `outlives` clauses nor the bounds implied
by its types provide it, the body is rejected.

Current elision rules do not change, including the implicit `static` result of a
function with no borrowing input, and the error for an ambiguous elided result. One case
is corrected: if no other parameter supplies an input lifetime, one behind a raw pointer
parameter does.
The text returned by `std::string_view at(std::string_view* item)` lives as long as the
text that `item` points to, where today it counts as `static`. Rust always counts such a
lifetime, and so finds a function with a reference and such a pointer ambiguous. GTI keeps
tying that result to the reference, which is sound because the body is checked against it. What
changes is that the body no longer lengthens an unwritten result: first for text returned
by a method, then for every lifetime inside a result.

An unwritten borrow in a method's result comes from the receiver. Today that holds for
`int&`, but for `std::string_view` the compiler reads the body and may find another
parameter instead. Text now follows the same rule as a reference, as in Rust:

```gti
class Reader {
public:
  // Error: the unwritten result borrows `this`, but the body returns `text`.
  std::string_view view(std::string& text) { return text.view(); }

  // Accepted: the lifetime says where the result comes from.
  std::string_view<a> named<lifetime a>(std::string&<a> text) { return text.view(); }
};
```

The error names the parameter and suggests the written lifetime. The change takes effect
at the switch, like every other change in what GTI accepts. Today's compiler refuses the
written form for text (GTI-S2045), in functions as well as methods, so code cannot be
repaired early unless that is fixed first. Otherwise the switch repairs the affected code
in the same change.

**Lifetimes inside a result.** The same holds for every unwritten lifetime in a result,
in methods and functions: it is the elided one, not a longer one that the body happens to
return. As in Rust, the longer one must be written:

```gti
class Cursor<lifetime a> {
  mut View<a>&<a> item;

public:
  // Error: the unwritten lifetime of `View` is the borrow of `this`, and behind `mut&`
  // the stored one cannot be shortened to it.
  mut View& current() mut { return this.item; }

  // Accepted.
  mut View<a>&<this> named() mut { return this.item; }
};
```

**The class's own name.** In the result of a method, the name of the enclosing class
without written lifetimes means the class with this object's lifetimes, as `Self` does in
Rust. `mut C& f() mut { return this; }` therefore needs no annotation. A reference in
front of the name still borrows the receiver, and `C<_>` stays elided. The name of a base
class means this object's base part, so an override that repeats the text of the method it
overrides also repeats its meaning. A generic base must be named with the type arguments
it has there. A name that is a base twice with different lifetimes stays elided.

Only results are read this way. An unwritten lifetime in a parameter stays fresh in every
call, with relations from LC-7. The same goes by position inside a callable type: whatever
stands in one of its parameters is fresh, and its result in a method's result is read like
the method's own. This differs from Rust's `Fn(&Self)` on purpose, so that such a callable
still accepts any object of the class.

A static method and a function have no object, so there the class name stays elided. So it
does in a function of a conformance block and in a result written as `auto`.

**Consumed objects.** A method with an `&&` receiver owns its object, as a method taking
`self` does in Rust. It may return a borrow made through a reference the object stores, for
that reference's lifetime:

- Through a stored read-only reference, always, because the reference is copied out.
- Through a stored `mut` reference, only if no destructor of the object may use that
  reference. As in LC-8, any user-written destructor of the class, a base or a field whose
  type has that lifetime counts. The destructor's body is not examined;
  `[[unsafe_drop_unobserved]]` keeps its meaning.

The test applies to the object's own type at the call, not only to the class that declares
the method. A derived class may add a destructor that the method's body cannot know about.
Whenever the object's exact type is not known at the call, such a destructor is assumed. That
is the case for an object reached through a reference to a base or an interface, or owned
through a pointer to one. In a generic body the test uses the concrete type of each instance.

With an ordinary receiver, a borrow made through a stored `mut` reference lasts no longer than
the borrow of `this`.

**Callables inside callables.** The rules above follow the position in the outer type. In a
returned `std::function<std::function<Out(Out)>(Out)>`, both results named `Out` are therefore
this object's, not the inner parameter's. A callable that is itself a parameter and takes no
borrow has the `static` result every function without a borrowing input has. Written lifetimes
say anything else.

**Closures.** For an unwritten result the body determines which arguments and
captures supply a borrow. Returning a variable captured by reference keeps a loan
of that variable. A caller must meet the resulting lifetime even when there is
only one input or the closure takes no arguments. Converting the closure to a
callable requires proving the result and any stores against the promised signature.

**Tasks.** The task of an async function or closure borrows the inputs, including
the closure. For a task in a covariant result position of a callable signature or
an interface type argument, an unwritten task lifetime is fresh at each call.
The receiver borrow and the call inputs flow into it. In an invariant position
the object's lifetime applies. A written lifetime always binds. These rules
concern the task's own slot. The awaited type follows the usual result rules.

Check each method body against its own signature, then compare each override
with every interface it implements. It may promise a longer lifetime. Preserve
the distinction between written and per-call task lifetimes through conversions,
assignments, fields, type arguments and deduction. A per-call promise cannot
become a written longer one by passing through another callable.

### LC-7. Relations that are not written

Today, if a `mut` destination parameter's type names no lifetime, the body may
store another input there and callers rely on the body. That works for a view passed
straight through, as in `add` above. It is rejected when the body first wraps a
reference parameter in a class, and accepted without protecting the owner when it
wraps one in an enum (gti#1315). This proposal gives all of these the first
behavior and makes it exact. A body may need one of its input lifetimes to outlive
another that is unwritten. Each such constraint becomes part of the function's contract,
and callers must satisfy it.

- Only relations between inputs, or between an input and `static`, are inferred. A result still follows elision or a
  written lifetime.
- This is decided for each destination slot. A slot whose lifetime is written gets
  nothing inferred, and a missing relation is an error, as today. An elided slot or `_`
  in the same type can still receive one. The lifetime of the stored value may be
  written or not.
- The destination may be any slot of a parameter or receiver that the body can write
  through, including storage that is writable through a read-only reference.
- A constructor's object is an input for this rule. `Ref(int& x) : r(x)` therefore
  records that `x` must outlive the object's unwritten slot, and a second parameter
  the constructor does not store is not held.
  The object's slot may also be one the class names: in `class K<lifetime a>`, the
  constructor `K(int& x)` records that `x` must outlive `a`. If the parameter's own
  lifetime is written, as in `K<lifetime b>(int&<b> x)`, nothing is inferred, and storing
  it needs `requires outlives<b, a>`.
- A flow into a global, or into any other place whose type says `static` (such as a local
  object with a `std::vector<View<static>>` field), needs `static`. If the stored lifetime belongs to an input and is
  not written, the contract records that this input must be `static`, and callers must
  satisfy it, as today. If it is written, the signature must say `static` itself.
- Relations are recorded for each erased instance, between individual slots, because
  a generic body can relate slots inside two type arguments.
- Recursive functions take the least fixed point. It exists and is finite, since a
  signature has finitely many lifetimes.
- Interface methods, overridable methods and `extern` declarations have no single body
  to rely on. An unwritten relation there, including one to `static`, is an error at the
  store unless the signature or the root's signature states it. An override may not need
  more than its root says.
- A callable value hides which function it holds. A call through one assumes every
  relation this rule could infer between the slots of its signature, so converting a
  function that needs only such relations is allowed, and an unsafe call is rejected.
  This also rejects some calls whose target stores nothing.
- That covers the signature only. If the target needs a relation between a signature
  slot and anything else, such as a capture, a bound receiver or a global, no call
  could check it, so the conversion is an error.
- Slots that arrive through a type argument count as unwritten. A generic function
  that calls through a callable therefore passes the relation on to its own callers.
  A body that cannot pass one on, such as a virtual method, gets the error at the
  call.
- A compiled package records inferred relations in its interface. Changing them
  can break callers, as changing a stored borrow does today.

### LC-8. Destructors

In a program with `main`, namespace globals, static fields and static locals
live through program termination. Their destructors do not run on exit.
An immutable global may therefore lend for `static`. Mutable globals and
`thread_local` storage cannot. A thread can end while the program continues.
Ordinary locals of `main` and thread-local values keep their cleanup rules.
Warn when a global's cleanup would be lost. The class attribute
`[[releases_memory_only]]` affects only this warning and confers no lifetime,
aliasing or cleanup permission.

Destroying a value needs every slot its destructor may observe, including slots of
fields and bases it destroys. `[[unsafe_drop_unobserved]]` keeps its meaning: the
class's own destructor needs none, and its contents are judged by their own
destructors. It also turns off the writing rule below for that destructor, because it
asserts that the destructor touches nothing the object borrows.

This applies whether or not the borrowed value has a destructor of its own
([gti#1338](https://github.com/lang-gti-official/gti/issues/1338)).

Destroying a value that has a destructor also counts as writing everything the
value can reach through a `mut` reference it holds. A borrow made through that
reference cannot outlive the value, whether it is returned or stored
([gti#1301](https://github.com/lang-gti-official/gti/issues/1301), #1321).

Destroying an erased callable needs only the callable's own slot, because that slot
covers everything its target holds (LC-9). A lifetime that appears only in the
callable's parameter or result types is not held by the value, so destruction does not
need it. Rust's drop check is stricter: it requires every lifetime in the type. Two
conditions make this safe:

- Converting to an erased callable always produces both relations: from the target's
  held slots to the erased slot, and between each parameter and result slot of the
  erased signature and the target's. A slot that is not held still takes part in
  relations.
- Those relations outlast the converted temporary. The checker may forget a variable that
  has ended only after it has kept every relation that passes through it. A target that
  collects its arguments shows why: the argument's lifetime reaches the erased slot
  through the target, which is moved into the callable and gone.

### LC-9. Erased and dispatched calls

An erased callable's slot must cover everything its target holds. A lifetime
quantified for each call (`for<lifetime a>`) is fresh at each call and cannot reach
the environment. An override must accept what its base accepts and promise at least
what its base promises, with the base's lifetimes held fixed.

Erased types that may not hold borrows today, such as unique allocations behind an
interface, keep that restriction: their slots must be `static`. Relaxing it is a
separate decision.

This is only about erased types, whose slots are not in the type. A unique owner of a
concrete type shows its slots (LC-1), so the checker tracks what it holds, as Rust
does for `Box`.

Today's compiler refuses some of these owners before the checker runs:

- a `std::unique_ptr` of a concrete type that holds a borrow (GTI-S2018);
- an empty `std::optional` of such a type (GTI-S2045);
- a user class that constructs such a value in its own raw storage (GTI-S2019), although
  `std::vector` may, because its stores use internal tracked storage.

These refusals stay until the switch, because the earlier steps accept nothing new. They
are then removed wherever the checker can judge the program. A user's container and a
standard one must follow the same rule.

**Erased references.** `std::erase_ref` and `std::erase_mut` make a reference that doesn't show the type of
its object. It has one lifetime, its own. Every lifetime inside the object must outlive
it, and no lifetime of a restored object may outlive it. So nothing read through it
lives too long.

Storing is different. The erased reference doesn't show what its object holds, so a
borrow stored through the restored object would never reach the owner. To allow it, the
check would have to know which object is meant, and a signature doesn't say that: a
function can return any erased reference with the right lifetime. Restoring is therefore
rejected as unsupported when a borrow could be stored through the result:

- with `std::restore_mut`, if the type holds a borrow;
- with `std::restore_ref`, if the type has a lifetime that may not be shortened (LC-4),
  such as the one in `std::ref_cell<std::string_view>`.

All other types can be restored. This holds for each instance of a generic function, and
an `unsafe` function is no exception. Rust accepts more here: it leaves the store to the
author of the `unsafe` block.

### LC-10. Nothing is unknown

Every value has a type, so every flow produces constraints. If the compiler cannot
determine a slot, or a loan's source, the program is rejected. If the cause is a missing case in the
compiler, that is an internal error, never an acceptance. The same applies to a body
that lowering could not represent faithfully, for example because it replaced a
statement after an error: such a body is never accepted.

The same holds for whole programs. Every route that produces a program runs the
check on all its bodies: a direct compile, a project build, a build with source or
compiled packages, and an incremental or cached build. A body counts as checked only
if this build judged it, or if a stored verdict still applies to exactly that body
and to everything the verdict depended on. This is counted over the whole linked
program, packages included, and a build with any body left over fails. A body without
code counts as checked. The initializers of globals have code and are judged.

A checked reference made from a raw pointer in unsafe code has a lifetime the
compiler cannot verify. As today, the author of the unsafe code is responsible for
it. Copying bytes in unsafe code carries the same obligation to preserve the
validity, lifetimes and ownership of every value reconstructed from those bytes.

### LC-11. Lifetimes stay invisible

Lifetimes never affect layout, overload or specialization choice, instance
identity, constant evaluation, reflection or generated code. A body is checked once
for each erased instance, with its lifetimes treated as arbitrary, so the result
holds for every caller.

## Compiler and tooling design

### Ownership of facts

| Layer | Change |
| --- | --- |
| Syntax | none |
| Semantics | publishes a *lifetime scheme* for each declaration: slots, how each written type maps to them, `outlives` clauses and variance inputs. `SemanticType` stays erased |
| HIR | carries schemes as declaration metadata, with the origin of each use of a type parameter (LC-2). Instance keys and value types stay erased |
| MIR | gives each place and value a slot vector beside its erased type, generates constraints, solves them, and places loan ends |
| Optimizer, LLVM | none. They keep reading erased types, loans and `EndBorrow` |
| Driver | stores schemes and inferred relations in compiled package interfaces, under a new format version |

Slot vectors live in the checker's side tables, not in MIR types, so MIR's printed
form and the optimizer do not change.

### The check, per body

1. **Assign slots.** Caller lifetimes for the signature and for every lifetime
   written in the body, fresh ones for everything else. Locals need no link to a type parameter, because constraints connect them.
2. **Generate constraints** from each MIR instruction by the table in LC-3. This is
   one exhaustive switch over instruction kinds, so a new kind does not compile
   until its flow is stated.
3. **Compute what is needed where**, including on failure edges and in cleanup.
4. **Solve** for the loans that reach each lifetime at each point, following control
   flow (LC-5).
5. **Report** conflicts and missing caller relations.
6. **Place loan ends** for the optimizer from the same result.

The solver's answer can be checked independently at low cost: a small verifier
confirms that every constraint holds and every live loan was accounted for. Tests
can corrupt an answer and require that verifier to reject it.

### Diagnostics and editor

Each constraint records the instruction and source span that produced it. An error
reports the shortest chain of constraints that links the borrow to the requirement.
The LSP publishes the same diagnostics. Hover may show solved lifetimes later; that
is not part of this proposal.

### Incremental builds

A body's result depends on its own MIR and on the schemes and inferred relations of
its callees. Those become part of its cache identity. A body edit that leaves its
inferred relations unchanged does not affect its callers.

### Comparison with Rust

The comparison is a deliverable and comes first, because it is useful with today's
checker.

- A generator builds small programs in a neutral form and prints each one as GTI and
  as Rust. It combines how a value is made (borrow, copy, call, constructor, enum
  payload, capture), what holds it (reference, view, class, enum, container, nested
  forms), where it goes (return, field, parameter, container, global), and what then
  happens to the owner (nothing, write, move, end of scope, destructor).
- Lifetimes GTI elides or infers (LC-7) are written out in the Rust text. Otherwise
  the comparison would report GTI's lighter syntax as a difference.
- Only borrow verdicts are compared. A program either compiler rejects for another
  reason is discarded, and the discard rate is reported.
- Programs GTI accepts are also run, so an unsound one can show itself.
- Each difference is a bug, or an entry in a reviewed list with a reason. An
  unexplained difference fails the check.

Known reasons for a reviewed entry:

| Reason | Example |
| --- | --- |
| GTI is more precise | a borrow returned on only one path (LC-5) |
| Rust cannot express it | class inheritance and base subobjects; constructor bodies that run on a partly built object; parameter packs |
| the languages differ | mutable globals, which Rust requires `unsafe` to use |
| the receiver is borrowed later | `this.decode(this.colored())` with two `mut` methods (LC-5) |

Where Rust cannot express a construct, the generator uses the closest lowering, such
as a field for a base class, and marks the pair as approximate. An approximate pair
can reveal a problem but does not count as agreement.

## Compatibility and migration

### What "all code still compiles" means

Two of the goals can conflict, so the order is fixed:

1. Unsound programs must be rejected, even if they compile today.
2. Sound programs that compile today must still compile, even if Rust rejects them. The
   owner has approved one exception: a result whose borrow lives longer than elision says
   must write its lifetime (LC-6).
3. Otherwise, GTI and Rust should agree.

The corpus is every example, the standard library, every test that expects success,
and three downstream projects chosen by the owner:

| Project | Why it is useful |
| --- | --- |
| a desktop code editor, about 21,000 lines of GTI plus the UI framework and libraries it uses | large, actively developed, and built from many packages |
| the backend of the GTI package registry | a small server program that handles requests |
| a sudoku program, about 300 lines | small ordinary code |

The comparison pins an exact revision of each. Before it is used as a baseline, each
must compile with the current checker; that has not been checked yet.

For each corpus program the new checker
rejects, one of these must be recorded:

- the program is unsound, shown by a run that misbehaves or by Rust's rejection plus
  an explanation;
- the new checker is wrong, and the switch waits for the fix; or
- the owner approves the specific incompatibility.

"Rust also rejects it" alone is not enough, because GTI accepts sound programs that
Rust does not.

### Known risks to existing code

- **Enum payload conditions.** GTI can currently record that a borrow exists only
  when a given alternative is active. Slots belong to the whole enum, so a program
  that relies on that precision could be rejected.
- **Range elements.** GTI knows that a range yields different elements and allows a
  `mut` reference to each to be stored. The new rules need that fact stated in the
  range protocol's scheme.
- **Unchecked bodies become checked**, such as a constructor nothing calls
  ([gti#1187](https://github.com/lang-gti-official/gti/issues/1187)). Its status is
  a separate decision, and this proposal does not change it.

### Users and packages

No source change is expected for sound code. Compiled packages must be rebuilt,
because their interface format changes. An old interface is refused with a clear
message, never read as having no relations.

This would revise the lifetime sections of `ownership-and-lifetimes.md`, `mir.md`,
`hir.md` and the "Lifetime Authority" section of `overview.md`. Parametricity and
erased instance identity are kept.

RFC 0002 is a verification plan and lists replacing the checker as a non-goal; this
proposal is that separate change. RFC 0003 covers borrowed container elements. If
this proposal is accepted, the owner should decide which parts of RFC 0003 it makes
unnecessary.

## Safety and correctness

Invariants:

1. Every MIR operation that moves a value generates its flow constraints.
2. Every slot is connected to its declaration, or the program is rejected.
3. Variance is derived from storage, never assumed. The default allows no change.
4. A caller's lifetimes are fixed in a body, and only declared, implied or exported
   inferred relations hold between them.
5. Every solved result passes the independent verifier before code generation.

The most dangerous mistakes are a missing link between uses of a type parameter
(LC-2) and a variance that is too permissive (LC-4). Both accept unsound programs
silently. Each needs its own negative tests, and tests that break the rule on
purpose and require a failure.

Unsafe obligations do not grow. A class that manages untyped storage must have a
correct storage capability, as today, since its variance now follows from it.

Agreement with Rust is evidence, not proof. The generator covers only the shapes it
builds, and the two languages can be wrong in the same place.

## Performance and resource costs

There is no runtime cost: no lifetime reaches generated code.

Compile time could go either way, and nothing has been measured. The new check adds
slots and constraints for each value. It removes the current loan-set tracking and
several whole-body scans. The control-flow-sensitive solve in LC-5 is the part most
likely to be expensive on large functions.

### Budget

The owner accepts that compile times vary and asked for a wide margin that still
forces a change of course on a significant slowdown. The aim is to be no slower than
today. The limits below say when work must stop and change direction. All are
relative to the current checker, measured on the same machine and commit, as the
median of repeated runs.

| Measurement | Change course above | Stop and return to the owner above |
| --- | --- | --- |
| full build of any corpus project | 25% slower | 50% slower |
| build after a one-line edit | 25% slower | 50% slower |
| editor diagnostics after an edit | 25% and 50 ms slower | 50% and 100 ms slower |
| peak compiler memory | 25% more | 50% more |
| time when a function doubles in size | more than 3 times | more than 4 times |

- **Change course** means the next feature waits. The cause is profiled, then either
  fixed or the approach is changed, for example by running the precise solve only
  where a cheaper pass finds a possible error (question 3).
- **Stop** means the plan pauses until the owner decides, with measurements and
  options.
- These are proposed numbers, not predictions. The time a function takes when it
  doubles has its own row because an average hides that problem.

The limits are checked at the end of every implementation step from the prototype on,
not only before the switch, so a slow design is found while it is cheap to change.
The size of compiled package interfaces is reported as well.

One large function and one with many loops are always measured
([gti#1224](https://github.com/lang-gti-official/gti/issues/1224) is a case where the
current checker grows roughly with the cube of the loop count). If the current checker
already exceeds the last row for a program, the new one must not be worse.

While both checkers exist, ordinary builds run only the one that decides. The second
runs in the comparison and in tests, so users do not pay for both.

## Alternatives and tradeoffs

**Keep fixing holes one at a time.** Cheapest now, and known unsafe programs must be
fixed this way until the switch. The cost is that each new type or operation can
reopen the problem, and the number of remaining holes is unknown.

**Share one "may this store keep its borrow?" check.** Moderate work. It would close
gaps where one kind of type is handled and another is not. It would not fix swapped
lifetimes, lifetimes lost through type arguments, or gaps in tracking what a value
holds. Much of it would be deleted if this proposal went ahead.

**Put lifetimes in `SemanticType`.** Then every phase could see them, and every phase
would have to ignore them correctly for overloads, instances and layout. Keeping
them in the checker confines that risk.

**Match Rust exactly.** A simpler target and a simpler solver. It would break code
like `add` and `get` above, or require users to write lifetimes they do not write
today. The owner chose to keep such code compiling.

**The tradeoff.** The owner would be accepting a large compiler change and a period
with two checkers, in exchange for one rule that covers new types and operations
without new checks.

## Unresolved questions

The owner has settled four questions this draft first raised: unwritten stores, two
checkers during the change, the downstream projects and the compile-time budget. See
the [Decision record](#decision-record).

Technical questions to answer with a prototype:

1. How much existing code relies on per-alternative enum conditions?
2. Which declarations need variance stated explicitly because it cannot be derived
   from their storage?
3. Can the control-flow-sensitive solve stay within the budget, or should it run only
   when a cheaper pass finds a possible error?
4. How are borrows between parts of an async frame represented?

Deferred:

5. Checking generic bodies once at their definition.
6. Letting unique allocations behind interfaces hold borrows.

## Implementation plan

Each step ends in something usable. Steps 1 to 4 do not change which programs GTI
accepts.

1. **Compare with Rust.** Build the generator and run it against today's checker. It
   finds existing holes at once and shows how many there are and of what kind. This
   is also the evidence for or against the rest of the plan.
2. **Lifetime schemes.** Compute slots, variance and type-parameter links for every
   declaration, including the standard library. Print them and test them directly.
3. **Prototype.** Constraints and solver for straight-line code, calls, stores, enums
   and generics. Answer questions 1 to 3 and take the first budget measurements. Stop
   here if the answers are bad.
4. **Full checker, reporting only.** Cover every MIR operation: closures, erased
   callables, virtual calls, async, destructors, failure edges and packages. Run it
   beside the current checker and record every disagreement on the corpus and the
   generated programs.
5. **Switch.** When every disagreement is resolved or approved and the measurements
   are accepted, the new checker decides. Old and new still both run in tests until
   step 6.
6. **Delete** what is replaced: loan-set tracking, the declared-store and
   text-contract checks, the lifetime flow checks in semantics, and the return-origin
   reconstruction in the program verifier. For scale,
   `mir_carrier_flow.cpp`, `mir_declared_stores.cpp`, `mir_text_contracts.cpp` and
   `semantic_lifetime_contracts.cpp` hold about 16,000 lines today. Not all of that
   goes away.

Until step 5, use-after-free bugs are still fixed in the current checker. Each fix
adds its programs to the comparison.

Implementation tracking: step 1 is [gti#1333](https://github.com/lang-gti-official/gti/pull/1333).

## Validation and release criteria

The new checker becomes the default (step 5) only when all six gates hold. The owner
set them on 2026-12-24.

1. **Safety.** GTI accepts no generated program that Rust rejects, unless a written
   argument shows why it is safe. An open issue is not an argument. Every
   use-after-free ever filed against the borrow checker, open or closed, is a
   rejecting test.
2. **Coverage.** Before its result counts, the comparison covers `mut` borrows, async,
   inheritance, closures, destructors and generics as well as the shapes it started
   with.
3. **The tests are shown to work.** Breaking the checker on purpose, one rule at a
   time, fails a test every time. The checker reports an error whenever it cannot work
   out where a borrow comes from.
4. **Existing code.** The standard library, the examples and the three downstream
   projects compile and pass their tests. An exception is unsafe code, or a break the
   owner approved. No program crashes the compiler, and every remaining wrong
   rejection is listed with its reason.
5. **Speed.** Every measurement is within the [budget](#budget): past 25% the design is
   reworked, past 50% the owner decides.
6. **Side-by-side replay.** Run both checkers on the same switch candidate and
   a recorded inventory of the corpus, generated comparisons, standard library,
   examples, downstream projects and all new work through the switch. Cover direct
   and project builds, compiled dependencies, incremental edits and the editor.
   Record compiler, library, source, target and test-tool identities, whole-program
   and body verdicts, and the explanation for each difference in either direction.
   Skips, missing verdicts, incomplete lowering, timeouts and crashes provide no
   evidence of a correct rejection. Repair unsafe acceptances and replay the
   comparison on the corrected candidate. Reconcile intervening changes before
   switching. No disagreement may remain unexplained.

Unwritten stores (LC-7) have no direct Rust equivalent. They are compared with a Rust
program that writes the inferred lifetimes, and accepted ones also run under a memory
checker.

In detail, those gates require:

- **Corpus:** every program compiles, or has a recorded outcome as described under
  [Compatibility and migration](#compatibility-and-migration).
- **Known holes:** every use-after-free issue filed against the borrow checker, open
  or closed, is a rejecting test.
- **Known false rejections:** each limit listed in `ownership-and-lifetimes.md` is
  retested and either lifted or kept with a reason that is not the checker.
- **Rust:** no unexplained difference over the generated programs, in either
  direction. The count, the discard rate and the reviewed list are published.
- **Rules:** positive and nearby negative tests for each of LC-1 to LC-11, including a
  user-defined container and no special handling of any `std` name.
- **Deliberate damage:** removing one constraint, one type-parameter link or one
  variance rule makes a test fail.
- **Execution:** accepted programs run at `-O0` and `-O3`, with a memory checker where
  the platform has one.
- **Costs:** every measurement is within the [budget](#budget), or the owner has
  accepted the exception.
- **Independent review:** a reviewer derives cases from these rules before reading the
  implementation.

After the switch the old checker keeps running in tests for a second quiet period, so
that going back stays easy. Before calling the work complete (step 6): the replaced
code is gone, and the
language and architecture documents describe the new model.

Document checks here do not establish any of this.

## Decision record

On 2026-12-26 the owner waived the original two-week waiting period before
step 5 and authorized the switch once the six gates hold. Gate 6 now uses a
reproducible comparison through the switch. The post-switch comparison period
and separate retirement in step 6 remain. The owner also chose to keep program
globals alive through exit and to limit `[[releases_memory_only]]` to the warning
described in LC-8.

**Accepted by the owner on 2026-12-24.** The owner directed that this proposal be
implemented, subject to the six gates in
[Validation and release criteria](#validation-and-release-criteria), and added that where
the two languages do not fit together GTI takes its own way with as much guidance from
Rust as possible.

Before that:

On 2026-12-24 the owner asked for a draft, and asked that it stand alone, start
from current `main` rather than earlier lifetime decisions, and aim for all code to
compile and match Rust wherever Rust can express the same thing. That request
authorized the draft, not the design.

The same day the owner answered the four questions the first draft raised:

1. **Unwritten stores (LC-7) stay.** Existing code that stores one parameter in another
   without writing lifetimes keeps compiling, although Rust rejects it.
2. **Two checkers during the change are acceptable.**
3. **Downstream projects:** the code editor, the sudoku program and the package registry
   backend.
4. **Compile time may vary.** Set a wide margin that corrects course on a significant
   slowdown. The numbers in the budget are the authors' proposal to meet that.

These settled parts of the draft before it was accepted.

After acceptance, also on 2026-12-24, the owner decided that an unwritten text result of
a method follows Rust and borrows the receiver. Methods that return another parameter's
text must write the lifetime, although they are sound and compile today.

On 2026-12-25 the owner extended that to every unwritten lifetime in a result, of methods
and functions. The count behind the decision, with the rule for the class's own name:
in the standard library the two mutable map iterators' `operator*`, and three
`mutable_span` methods that the own-name rule makes too long; 96 functions in GTI's own
tests; one function so far in the downstream projects, one of which is not fully counted.
Virtual methods and files that do not compile alone were left out. The library and the
tests are repaired with the switch. The downstream function returns text from a text
parameter, which today's compiler cannot write
([gti#1372](https://github.com/lang-gti-official/gti/issues/1372)); that must be fixed
before the switch.

### Revisions after acceptance

2026-12-24, from an independent review of the rules before implementation: LC-1 covers
every type that contains types, and recursion; LC-5 states when a flow takes effect;
LC-7 is decided per slot and covers constructors, globals and callable values; LC-8
says what `[[unsafe_drop_unobserved]]` turns off. LC-9's restriction on unique
allocations is limited to erased types. LC-8 says what destroying an erased
callable needs, a deliberate difference from Rust.

2026-12-25, during implementation: LC-5 borrows a plain receiver after the arguments, and
LC-6 reads the names of the class and its bases in a method's result as this object. Both
keep sound code compiling and were reviewed independently as rules; the pairs that Rust
rejects because of LC-5 are counted under their own reason in the comparison.

## References

- [`semantic_lifetime_contracts.cpp`](https://github.com/lang-gti-official/gti/blob/97edb4e30a9b3ecbe63da56c6717ec1a0aba5b2b/src/compiler/semantic_lifetime_contracts.cpp):
  lifetimes are erased before semantic types.
- [`mir_carrier_flow.cpp`](https://github.com/lang-gti-official/gti/blob/97edb4e30a9b3ecbe63da56c6717ec1a0aba5b2b/src/compiler/mir_carrier_flow.cpp)
  and [`mir_declared_stores.cpp`](https://github.com/lang-gti-official/gti/blob/97edb4e30a9b3ecbe63da56c6717ec1a0aba5b2b/src/compiler/mir_declared_stores.cpp):
  today's loan-set tracking and store checks.
- [Ownership and lifetimes](https://github.com/lang-gti-official/gti/blob/97edb4e30a9b3ecbe63da56c6717ec1a0aba5b2b/docs/language/ownership-and-lifetimes.md):
  current rules, elision, unwritten stores and known limits.
- [Architecture overview](https://github.com/lang-gti-official/gti/blob/97edb4e30a9b3ecbe63da56c6717ec1a0aba5b2b/docs/architecture/overview.md#lifetime-authority):
  who owns lifetime facts today, and the parametricity rule kept here.
- [RFC 0002](0002-borrow-checker-verification.md): verification of the borrow checker.
- [RFC 0003](0003-borrowed-container-elements.md): borrowed container elements, which
  overlaps in outcome.
- [Rust reference: subtyping and variance](https://doc.rust-lang.org/reference/subtyping.html):
  the model for LC-4.
- [RFC 2094, non-lexical lifetimes](https://rust-lang.github.io/rfcs/2094-nll.html):
  constraints solved over control flow.
- [Polonius](https://rust-lang.github.io/polonius/): the control-flow-sensitive
  analysis LC-5 needs.

The GTI examples were tried with a compiler built from `6f1e479b5` plus the
warning-only change in [gti#1316](https://github.com/lang-gti-official/gti/pull/1316).
The Rust comparisons used `rustc` 1.99.0.
