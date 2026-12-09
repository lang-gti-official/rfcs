# RFC 0015: Async functions and await

| Field | Value |
| --- | --- |
| Status | accepted |
| Authors | @gti-language-official (with Claude) |
| Created | 2026-12-05 |
| Updated | 2026-12-09 |
| Area | language |
| Proposal | https://github.com/lang-gti-official/rfcs/pull/16 |
| Decision | https://github.com/lang-gti-official/rfcs/pull/16#issuecomment-7541415276 |
| Implementation | https://github.com/lang-gti-official/gti/pull/820 |
| Supersedes | none |
| Superseded by | none |

## Summary

This RFC proposes asynchronous functions for GTI. A function is marked `async` on its declaration, and a prefix `await` expression waits for an asynchronous result. `await` composes with the existing prefix `?`:

```gti
async expected<Page, http_errc> fetch_page(std::string_view url) {
  auto response = ?await http::get(url);
  return parse(?await response.body());
}
```

The syntax follows JavaScript. The semantics keep the parts of JavaScript's model that survive compilation without a garbage collector: a call starts running at once, one scheduler ships with the language, and control changes hands only at `await`. They drop the parts that depend on a collector. A task has one owner and cannot be left running unobserved.

The syntax above, eager start, a single-threaded scheduler, cancellation delivered as an ordinary error, and cancel-and-wait for child tasks when `?` exits are the owner's chosen direction. The remaining semantics are recommendations with open questions, listed in [Unresolved questions](#unresolved-questions). Nothing here is implemented.

## Motivation and goals

GTI has no way to suspend a function. Its concurrency today is thread-based: `std::thread` owners that join on cleanup, and `std::parallel_invoke` for scoped parallel work. The concurrency specification lists "asynchronous suspension" as a separate facility that these do not provide. The standard library says the same in three places: `std.tcp` lists a concurrent or asynchronous `serve` as not provided, `std.http` lists asynchronous client execution and cancellation of an in-flight call as later layers, and `std.process` lists asynchronous child ownership as a future capability.

A program that serves many connections has two choices today. It can use one OS thread per connection, or it can write a readiness loop by hand over `std::tcp::poller` and keep each connection's progress in an explicit state machine. The second choice is what RFC 0011 and RFC 0014 make possible, and it is the code that `async` exists to generate.

Goals:

- Sequential-looking code for I/O that waits, with `await` marking every point where other work may run.
- Syntax a JavaScript or TypeScript programmer can read without a guide.
- Fewer concepts than Rust's model. A user should not meet pinning, an executor choice, `'static` bounds on spawned work, or silent cancellation by drop.
- Borrowing across `await` checked by the existing loan rules, so a task can use its caller's data without reference counting.
- No cost for programs that do not use it, and a known frame size and allocation count for those that do.

Success means the many-connection server from RFC 0011 can be written as one `async` function per connection, with no hand-written state machine, and passes the same behavioural tests.

## Non-goals

- Generators and `yield`. They share the frame transform but need their own surface design.
- A multi-threaded, work-stealing scheduler. A scheduler runs on one thread and a task never moves to another. A program scales by running one scheduler per thread.
- Detached or background tasks that outlive the scope that started them.
- Async iteration (`for await`), async destructors, and async functions in concepts or virtual dispatch.
- Replacing `std::thread` or `std::parallel_invoke`. Those remain the tools for CPU-bound parallel work.
- Compatibility with C++20 coroutines or their customization points. `co_await`, `co_return` and `co_yield` stay reserved identifiers and gain no meaning.
- C++ backend parity. LLVM is the development backend.

## Guide-level design

Every example in this section requires this proposal. None compiles today.

### Declaring and awaiting

`async` goes before the return type. The declared return type is the type the caller gets after `await`:

```gti
async int32_t answer() {
  return 42;
}

async void report() {
  int32_t value = await answer();
  std::println("{}", value);
}
```

Calling an async function without `await` gives a task, `std::task<T>`, which is awaited later:

```gti
async void both(std::string_view a, std::string_view b) {
  auto first = http::get(a);    // std::task<expected<response, http_errc>>, already running
  auto second = http::get(b);   // also running
  auto left = ?await first;
  auto right = ?await second;
}
```

Both requests are in flight before the first `await`, because a call runs until its first real suspension before it returns the task. This is JavaScript's behaviour and the reverse of Rust's, where nothing happens until a future is polled.

### Errors

Async adds no error channel. An async function that can fail returns `expected<T, E>` or another type satisfying `std::tryable`, exactly as a synchronous one does. `await` produces that value and `?` propagates it:

```gti
auto body = ?await response.body();
```

`?await x` means `?(await x)`. Both are prefix operators and apply right to left.

### Entering async code

`await` is allowed only inside an `async` function. Synchronous code enters through one library call that runs the scheduler until the task finishes:

```gti
int main() {
  auto page = std::async::run(fetch_page("https://example.org/"));
  return page.has_value() ? 0 : 1;
}
```

Whether `async int main()` is also accepted, with the scheduler started by the program entry, is an open question.

### Tasks have one owner and must finish

A task is a move-only value. It must be awaited or moved before its scope ends; cancelling a task is itself an awaited operation. Leaving a task unobserved is a compile-time error. The one exception is an exit through `?`, described below:

```gti
async void careless() {
  http::get("https://example.org/");   // error: task result is discarded; await it or cancel it
}
```

This replaces JavaScript's floating promise, which relies on a collector to keep the work alive and reports failures out of band.

### Borrowing

A task may hold references to its caller's data, because the task cannot outlive the scope that owns it:

```gti
async void fill(mut std::vector<uint8_t>& buffer, mut std::tcp::stream& stream) {
  ?await stream.read_into(buffer);
}

async void caller(mut std::tcp::stream& stream) {
  mut std::vector<uint8_t> buffer;
  auto pending = fill(buffer, stream);
  buffer.clear();                 // error: buffer is exclusively borrowed by 'pending'
  await pending;
  buffer.clear();                 // accepted
}
```

The task is a carrier of the loans its arguments created, under the rules that already apply to a class with reference fields. No `'static`-style bound, no reference counting, and no annotation is needed.

### Failure cases the user sees

- `await` in a function not marked `async`: error, with a fix-it to add `async` where the function's callers allow it.
- `await` applied to a value that is not awaitable: error naming the operand type.
- A task discarded, or still owned when its scope ends normally or through `return`, `break` or `continue`: error at the creation site, with the path. An exit through `?` is not an error; the task is asked to cancel and awaited.
- Use of a place while a live task holds a conflicting loan on it: the existing loan diagnostics, with the task named as the holder.
- An async function used where a synchronous callable type is expected: error naming both signatures.

## Semantic rules

The rules are stated for any user-defined type. No rule names a standard-library type other than the two the compiler must bind by declaration identity, `std::task` and the awaitable protocol.

### Syntax

- `async` is a declaration specifier on a free function, a member function, and a lambda. It precedes the return type; for a lambda it precedes the capture list.
- `await` is a prefix unary operator with the precedence of the other prefix operators, including `?`.
- `async` and `await` become keywords. No GTI source in the compiler repository uses either word as an identifier today.

### Types

- An async function declared `async T f(P...)` has call type `std::task<T>`. `T` may be `void`.
- `await operand` requires the operand to satisfy the awaitable protocol and has that protocol's result type. For `std::task<T>` the result is `T`. When the result is `void`, `await operand` is a statement.
- `std::task<T>` is move-only. It is not copyable, not shareable, and not transferable to another thread. This is a permanent property of the type, not a first-version limit. If tasks that move between threads are added later, they arrive as a separate, explicit way to start a task that requires the task to be transfer-capable, checked as `std::thread::start` checks its argument today.
- A `return` in an async function initializes the task's result as a `return` in a synchronous function initializes its return object. Implicit return movement is unchanged.

### Evaluation order and start

- A call to an async function evaluates its arguments as an ordinary call does, creates the frame, and runs the body on the caller's stack until the body suspends or finishes. It then yields the task to the caller. This is eager start, chosen by the owner on 2026-12-05.
- `await f(args)`, where the operand is directly a call to an async function, creates no task value. The callee's frame is part of the caller's frame, or is otherwise placed without a separate allocation, and the call suspends the caller whenever the callee suspends. The cost of a task object applies only when a program stores one. This guarantee is part of the draft's proposal and is not yet decided; recursion and calls across a compiled-library boundary are the cases that may need an exception, under question 6.
- A task that finished before the caller awaited it holds its result. Awaiting it does not suspend.
- `await` evaluates its operand once. If the operand is complete, evaluation continues without suspending. Otherwise the current function suspends and control returns to whoever resumed it, in the end the scheduler.
- A suspended function resumes on the same thread, at the `await`, when its operand completes.
- No other construct suspends. Between two `await` expressions a function runs without interleaving from any other task on its scheduler. The one exception is cleanup of unfinished child tasks when `?` exits, described under [Cancellation and early exit](#cancellation-and-early-exit).

### Ownership and lifetime

- The frame holds the parameters and every local whose lifetime spans an `await`. The compiler owns its layout. The frame does not move after the call starts; moving the task value moves a handle, not the frame.
- Because the frame does not move, a local may hold a reference to another local of the same function across an `await`. This needs no user-visible pinning concept.
- By-value parameters are moved into the frame. Reference parameters stay references, and the returned task carries the corresponding loans for as long as it is live.
- A task value is subject to the existing rules for a value that stores borrowed state: it cannot be returned or stored beyond the lifetime of what it borrows, and it cannot cross to `std::thread::start`.
- A task that is awaited is consumed. A task must be consumed on every path that leaves its scope, except a path that leaves through `?` propagation; the check is a definite-consumption analysis on the function body.
- Destruction of frame locals follows ordinary lexical cleanup order at the point the function returns. A frame is freed only after its function has returned; no frame is destroyed while suspended.

### Cancellation and early exit

How cancellation is observed and what happens to child tasks on early exit were decided by the owner on 2026-12-05.

- A cancelled function is never torn down at an `await`. Once started, an async function leaves only through `return` or `?`, as a synchronous function does.
- Cancellation is a request. `task.cancel()` consumes the task and yields an awaitable whose result is the task's own result type. The canceller therefore sees whether the task stopped with a cancellation error, failed for another reason, or had already finished.
- The request is forwarded down the chain of awaits to the operation the task is actually waiting on, such as a timer, a socket operation or a channel receive. That operation completes early with the `cancelled` value of its own error type. Awaiting a child task forwards the request to the child and adds no error of its own.
- Every function between that operation and the cancelled task sees an ordinary failed result and handles or propagates it with the existing rules for `?`. `await` gains no type rule for cancellation and the language gains no cancellation-specific control flow.
- The request is sticky. Once a task has been asked to cancel, every later cancellable wait in it fails with `cancelled` without suspending.
- Cancellation is cooperative. A function may handle the error and continue, for example to return partial data or release resources in order. A function that performs no cancellable wait runs to its `return`.
- An operation that can be interrupted must have a fallible result type that can express `cancelled`. An operation with an infallible result is not interruptible, and a cancelled task waiting on one waits for it to complete. The standard library's error enumerations for waiting operations each gain a `cancelled` value.
- Nothing is cancelled by letting a value go out of scope, because that is a compile-time error.

Three details follow from that decision. The draft recommends an answer to each; none is decided.

- **Where `cancelled` is spelled.** An operation that already has an error enumeration reports cancellation through a `cancelled` value added to that enumeration, so `std.tcp` operations report it through the `std.tcp` error type. Operations with no error type of their own, such as a sleep or a channel receive, share one small enumeration in the async library. There is no universal cancellation type that every async function must return, and no implicit conversion between error types beyond what `?` already permits. A task can also ask whether cancellation has been requested, through a library query that does not suspend, so a long computation can stop itself between waits.
- **Timeouts.** A timeout is the same request, not a second mechanism. It is a library operation written in source: it starts a timer beside the task, and if the timer finishes first it asks the task to cancel and waits for it to return. Waiting operations therefore need no timeout parameter of their own. The interrupted operation reports `cancelled`, since it cannot know why it was asked; the timeout operation's own result says that the deadline passed and still carries the task's result. Its exact type belongs to the combinator design, question 13.
- **Interruptible and infallible waits.** Every standard-library operation that can wait for an unbounded or caller-chosen time is interruptible and therefore fallible. This includes sleep: there is one sleep, and its result can be `cancelled`. There is no infallible twin. An infallible sleep would make a cancel request wait for the full duration, and a sleep that returned early without saying so would turn a polling loop into a busy loop once the request is sticky. Infallible awaitables are reserved for operations that complete promptly, such as yielding to the scheduler. The cost is that a function which sleeps must either be fallible or handle the result where it sleeps.
- When `?` propagates a residual out of a scope while a task owned in that scope is unfinished, the exit performs cancel-and-wait:
  1. every unfinished task owned by the scopes being left is asked to cancel, all before any is awaited, so they wind down together;
  2. the function waits until each has returned, and their results are discarded;
  3. the scopes' locals are then destroyed in ordinary lexical order, after the tasks that may borrow them;
  4. the residual is delivered to the function's own awaiter.
- This wait is the one suspension not written as `await`. It occurs after the function's own statements have finished executing; only cleanup follows it.
- Every other exit with an unfinished owned task is a compile-time error: reaching the end of the scope, `return`, `break` and `continue`. The program must await the task or await its `cancel()` first.
- The same rule applies to any type that owns unfinished tasks, such as a task group.

### Interaction with existing features

- `?`: unchanged. It applies to the value `await` produces. The residual becomes the task's result.
- Threads: a task and its scheduler belong to one thread, and a suspended function always resumes on the thread that started it. A task may therefore hold a value that is not transfer-capable across an `await`, and two tasks on one scheduler may share a reference to a value that is not share-capable. `std::parallel_invoke` and `std::thread` are unaffected. A long computation or a blocking call between two `await` expressions stalls every task on that scheduler, so a way to hand such work to a thread and await its result is required; its design is question 14.
- Mutex guards: holding a `std::mutex` guard across an `await` is rejected, through the general type property recommended under question 17, since the lock would be held while unrelated tasks run, and another task on the same thread that tried to take it would block the scheduler it needs in order to be released.
- `constexpr`: an async function is not usable in a constant context.
- `unsafe` and raw pointers: a raw pointer held across an `await` keeps its existing unsafe obligations. The frame's fixed address makes a pointer to a frame local valid for the local's lifetime.
- Panics: a panic in a task is terminal, as it is elsewhere. Tasks do not catch or transport panics.

### Unsupported shapes

- `await` in a destructor, a `constexpr` function, a static initializer, or a non-async lambda nested in an async function. Each would need suspension in a context that has no frame to suspend.
- Async functions as concept requirements, in `for concept` blocks, or as virtual members. The task type of an implementation is not nameable through the interface without boxing, which needs its own design.
- Direct recursion without a heap-allocated frame, if frame elision is adopted.
- An async function with C linkage or as a native callback.

## Compiler and tooling design

The permanent rule from the backend-authority campaign applies: the feature extends verified MIR and adds no AST-only or HIR-only path.

- **Lexer and parser.** Two keywords, one declaration specifier and one prefix expression. Recovery treats a stray `await` as a unary expression so later diagnostics stay precise.
- **Semantics.** Owns the legality of `await`, the call type `std::task<T>`, and binding of the task type and the awaitable protocol by trusted declaration identity, the mechanism ADR 029 uses for `std::tryable`. It records, for each function, that it is async and its result type. It does not compute the frame.
- **HIR.** Carries concrete async instances. An async generic function instantiates as any generic does; each instance has its own frame type.
- **MIR.** Gains a suspend terminator with a resume block. Borrow checking, definite-consumption of tasks and the mutex-guard rule run on this form, before any lowering, so they see `await` as an ordinary control-flow edge. A later MIR-to-MIR pass computes liveness across suspend points, builds the frame layout, and rewrites the body into a resume function over a state index. Because a frame is freed only after its function returns, the transform emits no path that destroys a suspended frame's locals. The result is verified MIR with no suspend terminators.
- **LLVM.** Receives ordinary functions and a frame struct. The proposal does not depend on LLVM's coroutine intrinsics; see alternatives.
- **Runtime and library.** The scheduler, the task type's operations, timers and the reactor are GTI source in `std`, in line with the direction that policy lives in source where its invariants can be expressed. The compiler supplies the frame transform and a small resume/complete/request-cancel contract between a frame and whoever wakes it. The reactor sits over the readiness facility `std.tcp` already documents.
- **Diagnostics.** New codes for the cases listed under the guide-level failure cases. Loan diagnostics gain "held by task" related information pointing at the call that created the task.
- **Formatter, Tree-sitter, LSP.** Keyword highlighting, `await` formatting as a prefix operator, hover showing the task type of an unawaited call and the result type of an `await`, and a code action for the "add `async`" fix-it.
- **Debugging.** Locals in a frame need debug locations that follow the frame rather than the stack, and a suspended task has no native stack to walk. What a debugger and a panic report show for a chain of awaiting tasks is an open design point.

## Compatibility and migration

- `async` and `await` stop being usable as identifiers. No source in the compiler repository uses them; third-party packages need a check before the keywords land. Introducing the reservation one release ahead of the feature is an option.
- No existing program changes meaning. The synchronous standard-library APIs stay.
- The concurrency specification's omission list, the callable-ownership plan's deferral of "coroutine/generator frames" and "detached tasks or unrestricted asynchronous borrowed escape", and ADR 012's statement that coroutines remain later breadth would each be revised when a slice lands. This RFC proposes frames and scoped tasks; detached tasks stay deferred.
- No prior RFC is superseded. RFC 0011 and RFC 0014 are prerequisites in spirit: they define the I/O surfaces the async layer would wrap.

## Safety and correctness

Invariants the design must hold:

- A frame is never moved or freed while any reference into it, or any loan it holds, is live.
- A task never outlives a place it borrows. This follows from the task being a carrier of its argument loans and from the rule that a task is consumed before its scope ends.
- Two tasks never hold conflicting loans on one place while both are live. This is the ordinary rule for two carriers; single-threaded interleaving does not weaken it, because both tasks may run between any two `await` points of their owner.
- Every local in a frame is destroyed exactly once, by the function's own lexical cleanup on its way to a `return` or a propagated residual. No frame is freed while its function is suspended.
- A cancellation request never removes a result: a task that was asked to cancel still produces a value of its result type, and that value is read at most once.
- A task's result is read at most once.
- No data race is introduced: a task does not cross threads.

Proof and test obligations:

- The frame transform is validated by MIR verification after lowering, and by executing each case both as lowered async code and as an equivalent hand-written synchronous sequence where one exists.
- Cancellation is tested by requesting it at every suspend point of representative functions and checking that each function reaches a `return`, that destructor counts match, and that the canceller receives the result. Cases include a function that handles the error and continues, and one waiting on an uninterruptible operation.
- Borrow rules are stated and tested with user-defined types and user-defined awaitables, not only standard-library ones.
- Negative tests cover each rejection listed above, including that the rejections hold through generic forwarding.

The proposal adds no new `unsafe` obligation for users. The scheduler and reactor in `std` contain trusted code; its boundary is part of the implementation design.

## Performance and resource costs

No measurements exist. The following are expectations to be tested, not results.

- **Calls.** An async call that never suspends should cost a frame setup and a completed-task check beyond a normal call. With frame elision for a directly awaited call, the callee's frame is part of the caller's and no allocation occurs.
- **Allocation.** Without elision, one heap allocation per task. A task that is stored, moved, or recursive needs its own allocation in any design.
- **Frame size.** The locals live across at least one `await`, plus a state index and the completion link. Locals that do not span an `await` stay on the native stack.
- **Scheduling.** A wake is a queue push; a resume is an indirect call. The reactor's cost is the poller's.
- **Code size.** Each async function becomes one resume function; no separate destroy function is needed. Generic async functions multiply this per instance.
- **Compile time.** One additional liveness pass and one rewrite per async function. Synchronous functions pay nothing.

Acceptance needs at least: a many-connection echo or HTTP server compared against the same server written with one thread per connection and with a hand-written poller loop, reporting throughput, memory per connection and allocations per request; and a compile-time comparison on a tree with and without async code.

## Alternatives and tradeoffs

- **Keep the current state.** Servers use threads or hand-written state machines. This costs nothing in the compiler and keeps the language smaller. It leaves the three standard-library omissions open and makes many-connection code the hardest code to write in GTI.
- **Postfix `.await` (Rust).** It chains better than a prefix operator. GTI's `?` is already prefix, so a prefix `await` composes with it directly, and the prefix form is the one the owner asked for.
- **C++ spelling, `co_await`.** It matches the language GTI's syntax resembles, but brings an expectation of the C++ promise-type customization model, which this proposal deliberately avoids.
- **Lazy start (Rust).** Nothing runs until awaited. A task that has not started can be moved freely and dropped at no cost, which makes early exit trivial and lets every task, stored or not, live in its parent without allocation. Rust's choice follows from wanting allocation-free futures with no built-in scheduler; it is also what requires `Pin` and what makes cancellation by drop the default. It makes `auto a = f(); auto b = g();` sequential, which surprises anyone arriving from JavaScript and forces a combinator for the common concurrent case. Not chosen; see the decision record. Lazy start is the only model that guarantees async code on a target with no allocator, which is not a stated goal.
- **Stackful tasks (Go, Java virtual threads).** Every function can suspend, so there is no `async` marker and no split between sync and async APIs. The costs are a stack per task, a runtime that switches stacks, harder C interop, and no visible mark where interleaving can happen. It would make borrow reasoning across suspension implicit everywhere rather than explicit at `await`.
- **LLVM coroutine intrinsics for the transform.** Less compiler code. It moves frame layout and suspend semantics out of verified MIR and into a backend, which contradicts the directional phase rule and would hide the frame from GTI's borrow and cleanup verification.
- **Cancellation by tearing the frame down (Rust).** A cancelled task's frame is destroyed at its current `await`: its locals' destructors run and no value is produced. It is prompt and guaranteed, needs no error values, and makes early exit of a parent immediate, with no wait for the child. It puts an exit that is written nowhere on every `await`, loses any work held in locals at that point, which is the source of Rust's cancel-safety defects, and needs a generated and verified destroy path for every suspend point. GTI has no other unwritten exit, since it has no exceptions and panics are terminal. Not chosen; see the decision record.
- **Reject every early exit while a child task is unfinished.** No suspension outside `await` at all. It makes the basic concurrent pattern, two tasks started and then awaited with `?`, fail to compile, because the first `?` can leave with the second task running; each such exit would need hand-written cancellation. Not chosen; see the decision record.
- **Cancel and wait on every early exit, including `return`.** One rule fewer. A `return` with a task still running is more likely a forgotten `await` than an intent to cancel, so the draft keeps it an error. Not chosen.
- **A multi-threaded, work-stealing default scheduler (Rust's Tokio, Go).** A task may resume on any thread, so idle threads take work from busy ones and uneven or CPU-mixed load is balanced without user effort. The price is that everything a task holds across an `await` must be transfer-capable, shared state needs locks or atomics again, and the guarantee that nothing interleaves between two `await` expressions is lost. Not chosen; see the decision record.
- **A user-selectable executor (Rust).** More flexible. It splits the ecosystem by runtime and puts a choice in front of every new user. One scheduler in `std` is the simpler default; a replaceable scheduler can be considered once the contract is proven.
- **Garbage-collected or reference-counted tasks (JavaScript, Swift).** Removes the single-owner rule and permits floating tasks. It needs shared ownership of every frame and gives up scoped borrowing.

The tradeoff in the proposed design: the owner accepts function colouring and a second set of I/O APIs in exchange for explicit interleaving points, statically checked borrowing, and no runtime stack switching.

## Unresolved questions

All questions are resolved. The owner decided questions 1 to 4, 6, 11, 12, 16 and 17 individually, and on 2026-12-09 adopted the recommendations below for the rest. The section keeps the questions as they were asked.

Core questions:

1. **Eager or lazy start.** Resolved on 2026-12-05: eager. See the decision record. The consequences that remain open are question 4, since a started child must be cleaned up on early exit, and question 6, since a stored task needs a stable frame address from the call onward.
2. **Scheduler threading.** Resolved on 2026-12-05: single-threaded, and a task never moves threads. See the decision record. How a program runs one scheduler per thread was open and was decided on 2026-12-08: two library modules, nothing new in the language. `std.async.channel` carries transfer-capable values from any thread to an awaiting task. `std.async.pool` starts worker threads, each running its own scheduler, and gives each job to the worker with the fewest; the job and its argument must be transfer-capable, and the task the job makes stays on its worker. One thread accepts connections and passes them to the pool. How several threads accept on one listening address is a `std.tcp` matter for a separate proposal.
3. **How cancellation is observed.** Resolved on 2026-12-05: as an ordinary error from the operation the task is waiting on; a function is never torn down at an `await`. See the decision record. Three details are still open, each with a recommendation under [Cancellation and early exit](#cancellation-and-early-exit): `cancelled` is a value of each operation's own error enumeration, with one shared enumeration for operations that have none; a timeout is a library operation that uses the same request; and every unbounded standard-library wait, including sleep, is interruptible and fallible with no infallible twin.
4. **Cleanup of child tasks on early exit.** Resolved on 2026-12-05: cancel and wait when the exit is through `?`; a compile-time error for every other exit with an unfinished owned task. See the decision record.
5. **Function colouring and the standard library.** Blocking `std.tcp`, `std.http` and `std.process` exist. Options are async twins beside them, async-only I/O with `run` for synchronous callers, or one API generic over the mode.
   - Recommendation: async twins in parallel modules, for example `std.async.tcp`, with the same operation names, the same error types and their own owner types. A blocking socket and a socket registered with a scheduler are different states, so a value converts between the two by move.
   - Protocol logic that performs no I/O, such as the HTTP codec of RFC 0011 and the stream composition of RFC 0010, is written once and used by both.
   - The blocking APIs stay. Async-only I/O would put a scheduler into every small program. An API generic over the mode needs a way to abstract over `async` itself, which is a larger language feature than this RFC and is not proposed.
   - Accepted cost: two surfaces to document and keep consistent. Porting a function is adding `async` and `await` and changing an import.
6. **Frame allocation.** Where a frame lives, and when a call allocates. Resolved on 2026-12-07: accepted, with the details in the decision record.
   - Recommendation: placement is decided by fixed rules of the frame transform, not by optimization level, so the allocation count of a program is predictable in every build mode.
   - `await f(args)` written directly: the callee's frame is part of the caller's frame. No allocation.
   - A task held in a local that is only awaited, cancelled or passed by reference: its frame is a slot in the owner's frame. No allocation.
   - A task that is moved, including into a task group or out of the function: one heap allocation, made at the call.
   - A call that closes a recursion cycle, and a call whose callee frame size is not visible to the caller, which is the compiled-library boundary of ADR 032: one heap allocation. Frame layout is not part of a library's published interface.
   - Heap frames use the program's ordinary allocator. A per-task allocator choice is deferred.
7. **Structured tasks only.** With no detach, dynamic sets of tasks need an owner.
   - Recommendation: no detach, permanently. A task group type in the async library is part of the first usable version, in slice 3.
   - A group owns any number of tasks of one result type. Tasks are moved in; the group yields results as tasks finish; and a group is consumed by awaiting it to completion or cancelling it. The rules of question 4 apply to it as they do to a single task.
   - A group carries the loans of its members, so tasks in a group may borrow anything that outlives the group. Expressing that for a container of borrowing values depends on RFC 0003 or RFC 0004; until one lands, group members may hold only owned state.
   - Work meant to last for the whole program belongs to a group owned by the entry function.
8. **Borrowing across `await`.** Whether a task's borrows appear in its type.
   - Recommendation: no lifetime parameter in ordinary use. `std::task<T>` is written without one, and a call infers that the task depends on every reference argument and on every by-value argument that itself stores borrowed state, since the frame holds them all.
   - Returning a task from a function, or storing one in a field, uses the origin-summary rules that already apply to any value with stored borrowed state. If RFC 0004 lands, its lifetime spelling applies to tasks as to any other such type, with no rule specific to tasks.
   - Slice 1 does not wait for RFC 0004.
   - Sibling tasks that need to mutate one shared value cannot both hold exclusive loans. A single-thread shared-mutation type for that case is a separate library proposal.
9. **Stackless or stackful.**
   - Recommendation: confirm stackless frames. The decisions on questions 1 to 4 already depend on them: the guarantee that nothing interleaves between two `await` expressions needs suspension to be marked, and cancellation as an error needs every wait to be a visible expression.
   - Stackless frames also need no stack switching in the runtime, no per-task stack reservation, and no special handling when a task calls into C.
   - Accepted cost: function colouring, addressed by question 5.
10. **The awaitable protocol.** What `await` accepts.
    - Recommendation: a concept in the async library, `std::awaitable`, bound by declaration identity as `std::tryable` is under ADR 029. (An earlier draft placed it in the prelude; the owner moved it on 2026-12-06, see the decision record.) `std::task<T>` is one conforming type; timers, readiness, channels and task groups are others, all written in source.
    - Minimum contract: a result type; a query for whether the value is already complete; an operation that registers the waiting frame, given an opaque handle that resumes it exactly once; an operation that consumes the value and yields the result; and an operation that forwards a cancellation request.
    - The operand is evaluated once, stored in the waiting frame, and does not move while registered, so a conforming type may hand out its own address during the wait.
    - Staging: the protocol exists from slice 1 but only standard-library types may conform until the scheduler contract has been exercised by slices 2 to 4. User conformance is opened by a later decision.

Secondary questions:

11. **`async int main()`.** Resolved on 2026-12-07: accepted, with the details in the decision record. Recommendation: accepted. It is equivalent to a synchronous entry function that passes the body to `std::async::run` and returns its result. The scheduler stops when the entry task returns; because tasks are structured, none can remain.
12. **Async lambdas.** Resolved on 2026-12-07: accepted, with the details in the decision record. Recommendation: not in slice 1; named async functions cover the first slices. When added, the form is `async` before the capture list, the captures stay in the closure object, and a call borrows the closure for the life of the returned task, so no capture form is added beyond those the callable-ownership plan already admits.
13. **Combinators.** Recommendation: three library operations with JavaScript's names where one exists. `all` awaits every task and returns every result; it cancels nothing. `race` returns the first result and which task produced it, then asks the others to cancel and waits for them. `timeout` is `race` against a timer, with a result that says whether the deadline passed and still carries the task's result. JavaScript's `any` and `allSettled` are not needed, since results are values and not rejections. The result types depend on the tuple and sum facilities available and belong to the library proposal.
14. **Blocking and CPU-bound work.** Required for the first usable version. Recommendation: one library operation that runs a callable on another thread and is awaited for its result. The callable and its captures cross by owned transfer under the rule `std::thread::start` already enforces, so nothing borrowed crosses. A cancellation request makes the awaiting task receive `cancelled` at once; the thread runs to completion, its result is dropped, and `std::async::run` joins such threads before it returns. The first version starts one thread per call; a pool is added only on measurement. It depends on a cross-thread wake for the scheduler's reactor, which `std.tcp` lists as not yet provided.
15. **Reserving the keywords early.** Recommendation: yes. Reserve `async` and `await` in the release before slice 1, with a diagnostic that names this RFC, and check published packages for uses first.
16. **Debugging and panic reports.** Resolved on 2026-12-07: accepted, with the details in the decision record. Recommendation: each frame already records the frame awaiting it, so the chain of awaiters is a logical call stack. A panic report prints that chain after the native stack, one line per pending `await` with its source location, from a static table indexed by suspend state. Debug information describes frame locals relative to the frame pointer passed to the resume function, so a debugger shows them when stopped inside a resumed function. Listing all suspended tasks in a debugger is deferred.
17. **Values that must not be held across `await`.** Resolved on 2026-12-07: accepted, with the details in the decision record. Recommendation: a general type property, not a rule about mutexes. A type's author declares that its values may not be live across a suspension; the property propagates to any type with such a field; and the check runs on the liveness analysis that builds the frame. The standard mutex guards declare it, and a user-defined guard can. Thread affinity is not the right existing property, because a task never changes threads. The attribute's spelling is undecided.

Deliberately deferred: generators, async iteration, async destructors, async concept members and virtual dispatch, a multi-threaded scheduler, detached tasks.

## Implementation plan

Slices 0 to 6 and the later slices 7 to 9 (threads, callables, results that borrow) are implemented in the compiler repository's PR #820, which was submitted for integration on 2026-12-09. Order and dependencies:

1. **Frames without I/O.** Keywords, parsing, semantic rules, the MIR suspend terminator, the frame transform, `std::task`, `std::async::run`, and a yield point for tests. Proves the transform, cleanup and borrow rules on user-defined code with a deterministic scheduler. Depends on answers to questions 1, 4, 6, 8, 9 and 10.
2. **Timers.** A sleep awaitable and the scheduler's timer queue. First real suspension source.
3. **Cancellation and task groups.** Request forwarding, the `cancelled` error values and the awaited `cancel()`. Depends on questions 4 and 7.
4. **Sockets.** An async surface over `std.tcp` driven by the readiness facility from RFC 0014. A kqueue or epoll backend is a separate change behind the same boundary.
5. **HTTP and process.** Async client execution and child ownership, each as its own proposal or slice once question 5 is settled.
6. **Frames, entry points and diagnostics.** The accepted answers to questions 6, 11, 12, 16 and 17, in four phases:
   1. **Frame layout and placement (question 6).** Frame residency follows liveness: only values live across a suspension move into the frame. A directly awaited call's frame, and a task's frame when its local is only awaited, cancelled or passed by reference, become a slot in the owner's frame; the slots of awaits that are never live at once share storage. A moved task, a call that closes a recursion cycle, a callee whose frame size is not visible (the compiled-library boundary), and a task created in a synchronous function make one heap allocation at the call. Placement is decided by the frame transform in MIR and checked by the verifier, never by the optimizer. Evidence: the same allocation count at `-O0` to `-O3` for a fixed set of programs, frame-size and allocation-count tests, and before and after measurements of a deep `await` chain and of many small tasks.
   2. **Values not held across `await` (question 17).** The type attribute `[[not_across_await]]`, propagated to any type with such a field and through type arguments of a generic instance, checked against the frame liveness of phase 1 so that a value live across a suspension is a compile-time error naming the `await`. The standard mutex guards declare it; a user-defined guard proves the rule.
   3. **Async lambdas and `async int main()` (questions 11 and 12).** `async` before a lambda's capture list; the captures stay in the closure object and a call borrows the closure, and every borrowing argument, for the life of the returned task, which reuses the contract of an async member function that borrows its receiver and its parameters. `async int main()`, with or without the command-line parameters, is a synchronous entry that runs the body with `std::async::run`; `std.async` must be visible, as for `await`. Independent of phases 1 and 2.
   4. **Debugging and panic reports (question 16).** A static table per async function maps each suspend state to the source location of its `await`; a panic report prints the chain of awaiting frames after the native stack, one line per pending `await`; debug information describes frame locals relative to the frame pointer of the resume function. Follows phase 1, which fixes the frame layout that debug information describes.

Each slice lands through the compiler repository's implementation lifecycle with its own tracking issue. Tooling changes (formatter, Tree-sitter, LSP) ship with the slice that introduces the syntax they cover.

## Validation and release criteria

- **Positive cases:** sequential awaits, concurrent tasks awaited in either order, an already-finished task, `void` results, `?await` propagation, generic async functions, borrowing a caller's local through a task, references between frame locals across `await`.
- **Negative cases:** every rejection in this RFC, each with a user-defined type, including through generic forwarding and parameter packs.
- **Cleanup:** destructor counts for normal return, residual propagation, and a cancellation request at each suspend point; the canceller receives the task's result; no leak or double destruction under sanitizers.
- **Scheduler:** deterministic ordering tests under the test scheduler; timer and socket tests on macOS and Linux.
- **Tooling:** formatter round-trips, Tree-sitter corpus entries, LSP hover and diagnostics for the new forms.
- **Performance:** the comparisons named under performance, recorded before the feature is called complete.
- **Documentation:** the language specification gains an async chapter; the concurrency, TCP, HTTP and process omission lists are updated; a runnable example is added.

Compiler and release validation follow the implementation repository's current policy. The document checks in this repository do not establish implementation or release readiness.

## Decision record

The owner accepted the RFC on 2026-12-09. The entries below record that and the earlier decisions on individual questions.

- 2026-12-05: the owner stated a preference for the proposed surface syntax, `async` on the declaration and prefix `await` composing with prefix `?`, and asked for this draft. This records a direction for the draft, not acceptance of the RFC or of any semantic rule in it.
- 2026-12-05: the owner chose eager start (unresolved question 1). A call to an async function runs until its first real suspension and then returns its task, so two unawaited calls run concurrently. Rationale: it is the behaviour the JavaScript-style syntax leads a reader to expect; GTI's non-moving, compiler-owned frames already avoid `Pin`, which removes the main benefit lazy start has in Rust; and no combinator is needed for the common concurrent case. Accepted costs: loans and side effects begin at the call rather than at the `await`, a started child task must be cancelled and cleaned up on early exit, and a stored task that the compiler cannot place in its owner's frame costs one allocation. This decides question 1 only; the RFC remains a draft.
- 2026-12-05: the owner chose a single-threaded scheduler (unresolved question 2), with the rule that a task never moves to another thread stated as permanent. Rationale: it removes transfer and share requirements from everything held across an `await`, which is the main source of difficulty in Rust's model; it preserves the JavaScript guarantee that nothing else runs between two `await` expressions; and one scheduler per thread is sufficient for I/O-bound servers. Accepted costs: no balancing of work between threads, one slow or blocking task stalls its whole scheduler, and the choice is hard to reverse once code depends on it. Condition: a later multi-threaded facility must be a separate, explicit operation that requires transfer-capable tasks, and must not change the behaviour of a plain task. This decides question 2 only; the RFC remains a draft.
- 2026-12-05: the owner chose that cancellation is observed as an ordinary error (unresolved question 3). A cancellation request is forwarded to the operation the task is waiting on, which completes with its error type's `cancelled` value; functions above it propagate that with `?`; a function is never torn down at an `await`; and the awaited `cancel()` returns the task's result. Rationale: every exit from a GTI function stays written in its source, as it is for synchronous code; work in progress is not silently lost, which avoids Rust's cancel-safety defects; it matches JavaScript's abort model as well as Go's and C#'s; and the frame transform needs no path that destroys a suspended frame. Accepted costs: cancellation is cooperative and not guaranteed to be prompt, every interruptible operation must be fallible and its error type must carry `cancelled`, and a parent that exits early must wait for a running child to return rather than destroying it at once. This decides question 3 and narrows question 4; the RFC remains a draft.
- 2026-12-05: the owner chose cancel-and-wait on `?` exit (unresolved question 4). When `?` propagates out of a scope that owns unfinished tasks, they are all asked to cancel, the function waits for them to return, their results are discarded, locals are destroyed, and the residual is then delivered. Any other exit with an unfinished owned task is a compile-time error. Rationale: the alternative of rejecting such exits makes the concurrent pattern that eager start exists for fail to compile; limiting the implicit behaviour to `?` keeps a forgotten `await` an error on deliberate exits. Accepted costs: one suspension that is not written as `await`, occurring after the function's own statements have finished; the propagated error is delayed until the slowest child returns, without bound if a child ignores cancellation; and a child's own result, including an error, is discarded on this path. This decides question 4; the RFC remains a draft.

- 2026-12-06: during implementation of slice 3 (cancellation and task groups) the owner accepted six recommendations. (1) Task-group members must not borrow; the rule that an argument carries no borrow stays private to the standard library until region parameters (RFC 0004). (2) Cancellation is spelled `std::async::cancel(std::move(t))`, a function that returns the task to be awaited, because an existing rule rejects a consuming method that returns a borrowing value; a member form is left to a later general language extension. (3) The `std::awaitable` concept moves from the prelude to the async library, gaining a cancellation operation and the waker on resume, because forwarding a request to a timer must reach the scheduler. (4) Whether cancellation was requested is asked through an await that never suspends, needing no compiler support. (5) `all`, `race` and `timeout` take two tasks with non-`void` results; any number of tasks goes through a task group. (6) The implicit wait on a `?` exit covers tasks and task groups held directly in local bindings; any other unfinished task at a `?` exit remains a compile-time error. These settle details of questions 4, 7, 10 and 13; the RFC remains a draft.
- 2026-12-07: the owner accepted the recommendations for questions 6, 11, 12, 16 and 17 and a four-phase slice 6 to implement them (see the implementation plan). Details added with the acceptance: (6) awaits that are never live at once share one frame slot, frame residency follows liveness rather than moving every stack slot of a suspending body into the frame, and a task created in a synchronous function makes one heap allocation; (11) `async int main()` requires `std.async` to be visible, as `await` does; (12) an async lambda's call borrows the closure and its borrowing arguments with the same contract as an async member function that borrows its receiver and its parameters, so it follows that capability; (17) the attribute is spelled `[[not_across_await]]` and propagates through fields and type arguments. Question 14 is not settled: the implementation waits for a cancelled blocking operation's result instead of returning `cancelled` at once.
- 2026-12-07: the owner chose that calling a moved lambda which owns an unfinished task (`std::move(f)()`) is the same compile-time error as destroying any other owner of one. A lambda body cannot move its captures out, so the call only uses the lambda, and the task would be destroyed when the call ends. Rationale: tasks start eagerly and cannot be detached, so silently discarding one inside a lambda would be the only path that drops a running task; Rust allows the equivalent only because it lets any unpolled future be dropped. A later facility that lets a single-use lambda move its captures out would make such a call legal when the body passes the task on or awaits it. This settles a detail of question 4; the RFC remains a draft.
- 2026-12-08: the owner chose to add an async channel and, on top of it, a pool of scheduler threads (the rest of question 2). Both are library modules. A plain task's behaviour is unchanged, and using several threads is always an explicit call on a pool or channel, as the 2026-12-05 record requires. Cost: a job cannot move to another worker once it has started, so a worker whose jobs turn out heavier than the others' stays busier. The RFC remains a draft.
- 2026-12-08: the owner chose to lift six limits of async callables and tasks that Rust does not have. (1) A lambda that owns its captures may change them and move them out, and an async lambda called through `std::move(f)()` starts a task that owns the closure. This supplies the facility that the 2026-12-07 record on moved lambdas left for later; a call that only uses a captured task and drops it unfinished is still an error. (2) An async function can be used as a value. (3) A type-erased callable may hold anything whose call returns a task, and a generic function may keep such a task; the task then borrows the callable, because the signature does not say whether it needs it. (4) A synchronous function may return a task, which borrows only the inputs its body ties it to, so a method can start a task that does not hold its object. (5) A polymorphic callable's result may be a task. (6) A lambda may capture an expression. The first and last are general lambda features. Text that a task is given counts as a borrow of the text's owner. The RFC remains a draft.
- 2026-12-08: the owner confirmed that an async function may return a reference, text, or a class that holds a borrow. The awaited result keeps borrowed everything its task borrowed until the result's last use, and a function cannot return a borrow of what it owns. Library operations that keep a task's result, such as a task group, still take owned results only. The RFC remains a draft.

- 2026-12-09: the owner accepted the RFC ([decision](https://github.com/lang-gti-official/rfcs/pull/16#issuecomment-7541415276)). The recommendations for questions 5, 7, 8, 9, 10, 13, 14 and 15 became decisions, beside the earlier decisions on the other questions, and the implementation in the compiler repository's PR #820 was submitted for integration.

## References

- [GTI concurrency specification](https://github.com/lang-gti-official/gti/blob/main/docs/language/concurrency.md): managed threads that join on cleanup with no detach, scoped parallel invocation with checked reference fields, and the omission of asynchronous suspension.
- [Callable ownership and escape plan](https://github.com/lang-gti-official/gti/blob/main/docs/plans/callable-ownership-and-escape.md): lists coroutine/generator frames and detached tasks as deliberate deferrals.
- [ADR 012: outcome-first systems readiness](https://github.com/lang-gti-official/gti/blob/main/docs/decisions/012-outcome-first-systems-readiness.md): places coroutines in later breadth.
- [ADR 028: protocol concepts](https://github.com/lang-gti-official/gti/blob/main/docs/decisions/028-protocol-concepts.md) and [ADR 029: prefix `?` through `std::tryable`](https://github.com/lang-gti-official/gti/blob/main/docs/decisions/029-tryable-propagation.md): the propagation operator `await` composes with, and the declaration-identity binding an awaitable protocol would reuse.
- [`std.tcp`](https://github.com/lang-gti-official/gti/blob/main/docs/language/tcp.md), [`std.http`](https://github.com/lang-gti-official/gti/blob/main/docs/language/http.md), [`std.process`](https://github.com/lang-gti-official/gti/blob/main/docs/language/process.md): the blocking surfaces and their stated asynchronous omissions.
- [RFC 0014 proposal](https://github.com/lang-gti-official/rfcs/pull/15): multi-socket readiness polling, the reactor's foundation.
- [RFC 0011 proposal](https://github.com/lang-gti-official/rfcs/pull/12): HTTP/1.1 server connections, the motivating client.
- [RFC 0010 proposal](https://github.com/lang-gti-official/rfcs/pull/11): composable streams, whose interfaces an async I/O surface would mirror.
- [RFC 0004 proposal](https://github.com/lang-gti-official/rfcs/pull/5): lifetime parameters, relevant to how a task's borrows are spelled.
- JavaScript `async`/`await` (ECMAScript 2017): source of the syntax and of eager start.
- Rust `async`/`await` and `Pin`: the model this design aims to be simpler than; source of the lazy-start and postfix alternatives.
- Structured concurrency as in Swift task groups and Kotlin coroutine scopes: prior art for tasks that cannot outlive their scope.
