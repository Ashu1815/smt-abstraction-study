# Four Ways to Abstract an SMT Solver

A comparative study of `pysmt`, `JavaSMT`, `smt-switch`, and `smtml`

---

## Scope and method

This document compares four open-source libraries that solve the same problem in
four different languages: presenting one API over many SMT solvers, so that a
program written against the library can run on Z3, cvc5, Bitwuzla, MathSAT,
Yices, and others without being rewritten.

Every claim here is derived from reading the source at a pinned commit. The
libraries and revisions studied are:

| Library | Language | Revision | Source files | Lines | Backends |
|---|---|---|---|---|---|
| [`pysmt/pysmt`](https://github.com/pysmt/pysmt) | Python | `2d3c023` (2026-08-14) | 176 | 42,475 | 8 native + SMT-LIB + BDD |
| [`sosy-lab/java-smt`](https://github.com/sosy-lab/java-smt) | Java | `6815ff9` (2026-08-10) | 554 | 128,615 | 11 |
| [`stanford-centaur/smt-switch`](https://github.com/stanford-centaur/smt-switch) | C++ | `c5f91ba` (2026-08-27) | 245 | 43,418 | 6 |
| [`formalsec/smtml`](https://github.com/formalsec/smtml) | OCaml | `a8e1e94` (2026-08-24) | 131 | 22,273 | 5 + portfolio |

Where this document quotes an interface, the file and line are given so any
claim can be checked against the source.

---

## 1. The problem all four are solving

An SMT solver answers one question: is this logical formula satisfiable, and if
so, what values make it true. The solvers that answer it well — Z3, cvc5,
Bitwuzla, MathSAT, Yices — are separate C and C++ projects with incompatible
APIs, different term representations, different memory ownership rules, and
different opinions about what a "sort" is.

A program that commits to one solver's API is married to that solver. This
matters more than it sounds. Solvers have wildly different performance profiles
per problem class: a bitvector problem that Bitwuzla closes in a second can hang
Z3 for an hour, and the reverse happens too. Solvers also disappear — Boolector
was superseded by Bitwuzla, CVC4 by cvc5 — and each migration is a rewrite for
anyone bound to the old API.

So the abstraction layer earns its keep. But it faces a hard constraint that
makes it more interesting than a typical adapter: **the abstraction cannot be
allowed to cost much**. SMT calls dominate the runtime of the tools built on
them. A wrapper that copies terms, or that re-checks types the solver will check
anyway, or that forces an allocation per subterm, gets thrown away. Every design
decision in these four libraries is shaped by wanting expressiveness and safety
without paying for it at the term-construction hot path.

Each of the four resolves that tension differently, and — this is the finding
the rest of the document develops — **each resolution is a direct consequence of
what its host language's type system makes cheap.**

---

## 2. The central comparison

The four libraries make four different choices on the same four axes:

| | `pysmt` | `JavaSMT` | `smt-switch` | `smtml` |
|---|---|---|---|---|
| **Abstraction mechanism** | Single façade object | Interfaces + generics | Abstract base class, pure virtual | Module type + functors |
| **Term representation** | One `FNode` for everything | Distinct types per theory | One `Term` for everything | Abstract `term` per backend |
| **Type checking** | Runtime | Compile time | Runtime (sorts) | Compile time |
| **Structural split** | Manager / Solver | Context / Manager / Prover | One fat interface | Module `M` / Solver |
| **Cost of a wrong term** | Exception at build | Does not compile | Exception at build | Does not compile |

### 2.1 `smt-switch` — one fat interface, runtime sorts

`smt-switch` declares a single abstract base class, `AbsSmtSolver`, and every
backend inherits from it. The interface is broad and almost entirely pure
virtual (`include/solver.h`):

```cpp
virtual void assert_formula(const Term & t) = 0;      // :63
virtual Result check_sat() = 0;                        // :69
virtual Result check_sat_assuming(const TermVec & assumptions) = 0;  // :78
virtual void push(std::uint64_t num = 1) = 0;          // :88
virtual void pop(std::uint64_t num = 1) = 0;           // :94
virtual Term get_value(const Term & t) const = 0;      // :110
virtual Sort make_sort(const SortKind sk) const = 0;   // :143
virtual Term make_symbol(const std::string name, const Sort & sort) = 0;  // :271
virtual Term make_term(const Op op, const Term & t) const = 0;           // :304
```

One class carries solver configuration, the assertion stack, sort construction,
term construction, model queries, and datatype declaration. There is exactly one
term type, `Term`; a bitvector term and a boolean term have the same static
type, and mixing them is caught at runtime when the backend rejects the sort.

The design leans on C++ virtual dispatch, which costs one indirect call per
operation — negligible next to the solver work behind it. Note the small number
of non-pure virtuals, such as `pop_all` at `:103` and `check_sat_assuming_list`
at `:80`: these are *derived* operations given default implementations in terms
of the pure ones, so a backend author implements the minimal core and inherits
the conveniences. That is the pattern worth naming — the interface is wide for
callers but narrow for implementers.

### 2.2 `JavaSMT` — split by theory, typed by generics

`JavaSMT` makes the opposite choice on every axis. Where `smt-switch` has one
class, JavaSMT has three distinct concepts
(`src/org/sosy_lab/java_smt/api/`):

- `SolverContext` — the solver instance and its lifecycle (`SolverContext.java:23`)
- `FormulaManager` — term construction (`FormulaManager.java`)
- `ProverEnvironment` — the assertion stack and solving (`BasicProverEnvironment.java`)

`SolverContext` is deliberately small — it is a factory and nothing more:

```java
FormulaManager getFormulaManager();                                   // :26
ProverEnvironment newProverEnvironment(ProverOptions... options);     // :71
InterpolatingProverEnvironment<?> newProverEnvironmentWithInterpolation(...);  // :82
OptimizationProverEnvironment newOptimizationProverEnvironment(...);  // :91
```

That three-way split buys something concrete. Interpolation and optimization are
not universally supported, and JavaSMT expresses that in the type system: you
ask the context for an interpolating prover, and a backend that cannot provide
one fails at that boundary rather than at some later call. Contrast
`smt-switch`, where every capability is a method on the one interface and
unsupported ones throw.

Term construction is then split again, by theory — eleven separate managers
(`FormulaManager.java:45-109`):

```java
IntegerFormulaManager getIntegerFormulaManager();      // :45
BooleanFormulaManager getBooleanFormulaManager();      // :57
BitvectorFormulaManager getBitvectorFormulaManager();  // :71
FloatingPointFormulaManager getFloatingPointFormulaManager();  // :78
QuantifiedFormulaManager getQuantifiedFormulaManager();        // :95
StringFormulaManager getStringFormulaManager();                // :102
// ... and ArrayFormulaManager, RationalFormulaManager, UFManager,
//     SLFormulaManager, EnumerationFormulaManager
```

Each returns terms of a distinct Java type — `BooleanFormula`,
`BitvectorFormula`, `IntegerFormula`, `ArrayFormula` — all extending `Formula`.
Passing a `BitvectorFormula` where a `BooleanFormula` is required is a
compile error, not a runtime exception. This is the strongest static guarantee of
the four, and it is bought with the largest interface surface: 554 source files
and 128,615 lines, roughly three times `smt-switch` for the same job.

### 2.3 `pysmt` — one façade, one node type, runtime everything

`pysmt` takes the route Python makes cheapest. There is a single
`FormulaManager` with 113 construction methods covering every theory in one flat
namespace (`pysmt/formula.py`):

```python
def Symbol(self, name, typename=types.BOOL) -> FNode   # :151
def ForAll(self, variables, formula) -> FNode          # :159
def Not(self, formula) -> FNode                        # :203
def Implies(self, left, right) -> FNode                # :213
def Equals(self, left, right) -> FNode                 # :288
def And(self, *args) -> FNode                          # :422
def BV(self, value, width=None) -> FNode               # :639
```

Every one returns `FNode`. There is no `BooleanFNode`. Type information lives on
the value, reachable at runtime through predicates (`pysmt/fnode.py`):

```python
def get_type(self) -> PySMTType     # :138
def is_bool_constant(self, value=None) -> bool   # :179
def is_bv_constant(self, value=None, width=None) -> bool  # :200
def is_symbol(self, type_=None) -> bool          # :222
```

This is the least safe design of the four and by some distance the most
convenient. `And(x, y)` works whatever `x` and `y` are until it does not, and the
error surfaces when the type checker runs over the built term rather than when
you write it. In exchange, `pysmt` reads like the mathematics it encodes, and
adding a theory means adding methods rather than adding a manager, a term type,
and a set of generic bounds.

### 2.4 `smtml` — a module signature every backend must satisfy

`smtml` uses OCaml's module system. `src/smtml/mappings_intf.ml` declares a
module type `M` (`:15`) that each backend implements, and the library is then
written once against `M` rather than against any solver:

```ocaml
module type M = sig                      (* :15 *)
  val true_ : term                       (* :41 *)
  val const : string -> ty -> term        (* :54 *)
  val not_ : term -> term                 (* :60 *)
  val and_ : term -> term -> term         (* :63 *)
  val logand : term list -> term          (* :69 *)
  val eq : term -> term -> term           (* :82 *)
  val ite : term -> term -> term -> term  (* :88 *)
  val forall : term list -> term -> term  (* :91 *)
  ...
```

The `term` and `ty` types are abstract in the signature, so each backend supplies
its own representation and the compiler guarantees no caller can depend on it.
This achieves what `JavaSMT` gets from generics — a compile-time guarantee — with
a fraction of the code: 22,273 lines, the smallest of the four.

Two details in the signature are worth pulling out because they show the design
absorbing practical reality rather than staying pure. Backends advertise their
own capabilities as values:

```ocaml
val name : string              (* :99  *)
val is_available : bool        (* :102 *)
val caches_consts : bool       (* :105 *)
val was_interrupted : bool ref (* :108 *)
```

`is_available` exists because OCaml bindings to a C++ solver may be absent at
build time; `caches_consts` exists because backends disagree about whether
constructing the same constant twice yields the same object, and the library
above has to know. That last one is a genuine leak — an implementation detail of
the underlying solver that could not be abstracted away, and was instead made
explicit and queryable. Every abstraction layer accumulates these; `smtml` is
unusual in naming them in the signature rather than hiding them.

---

## 3. What the comparison shows

Stated plainly: **the type system available to the author determined the
architecture, more than the problem did.**

- OCaml has functors, so `smtml` states the contract once as a module type and
  gets a compile-time guarantee for 22k lines.
- Java has generics but no functors, so `JavaSMT` reaches the same guarantee by
  multiplying types — eleven managers, one formula type per theory, 128k lines.
- C++ has templates but the authors chose runtime dispatch, so `smt-switch`
  states the contract as one abstract class and checks sorts at runtime.
- Python has neither, so `pysmt` does not attempt a static guarantee at all and
  optimises for how the code reads instead.

Four teams, one problem, four architectures — and the branch point in each case
is a language feature, not a difference of opinion about SMT.

The backend counts follow the same logic, and this is the part worth dwelling on.
`JavaSMT` supports 11 backends, the most of any of the four, despite the highest
per-backend cost — because its rigid interface makes each new backend a
fill-in-the-blanks exercise the compiler supervises. `smt-switch` supports 6 with
a much thinner interface. There is a real trade here: the cost of adding the
*first* backend is highest for JavaSMT and lowest for pysmt, and the cost of
adding the *eleventh* runs the other way, because a loose interface gives a new
backend author no checklist and no compiler telling them what they missed.

`smtml` is the one case where the pattern needs qualifying. It reaches 5 backends
(`Z3`, `Bitwuzla`, `Colibri2`, `cvc5`, `Alt-Ergo` — `src/smtml/solver_type.ml`)
on the smallest codebase of the four, which the argument above would not predict
from interface rigidity alone. The functor gives it JavaSMT's compile-time
guarantee at pysmt's line count, so on this axis OCaml's module system is simply
a better tool for the job than either alternative. `solver_type.ml` also lists a
sixth variant, `Smtzilla_solver`, which is not a backend but a portfolio
dispatcher selecting among the real ones — worth separating when counting, since
it consumes the abstraction rather than implementing it.

---

## 4. Term construction and memory ownership

Section 2 compared the four interfaces as they appear to a caller. This section
goes underneath them, to the question every wrapper around a C or C++ solver has
to answer: **when the library hands you a term, what do you actually hold, and
who frees it?**

The four answers are genuinely different, and one of them exposes a leak the
abstraction could not close.

### 4.1 What a term is, in each library

| | Representation | Owner | Freed when |
|---|---|---|---|
| `smt-switch` | `std::shared_ptr<AbsTerm>` | reference count | last reference drops |
| `pysmt` | `FNode` wrapping an interned tuple | the `FormulaManager` | never, within an environment |
| `JavaSMT` | `AbstractFormula<TFormulaInfo>` | the JVM, plus the backend | GC, plus native cleanup |
| `smtml` | abstract `term`, backend-defined | the backend | backend's own rules |

`smt-switch` is the most direct. `include/smt_defs.h` makes every handle a shared
pointer:

```cpp
using Sort  = std::shared_ptr<AbsSort>;       // :29
using Term  = std::shared_ptr<AbsTerm>;       // :32
using SmtSolver = std::shared_ptr<AbsSmtSolver>;  // :35
```

A `Term` is refcounted, so a caller can hold one past the statement that made it
without thinking about lifetimes. The cost is an atomic increment per copy —
which is why the interface in §2.1 passes `const Term &` everywhere rather than
by value.

`pysmt` takes the opposite approach: terms are never freed, by design. The
`FormulaManager` interns every node it has ever built (`pysmt/formula.py`):

```python
self.formulae: Dict[FNodeContent, FNode] = {}   # :67
self._next_free_id = 1                          # :72

def create_node(self, node_type, args, payload=None) -> FNode:   # :95
    content = FNodeContent(node_type, args, payload)
    if content in self.formulae:                # :97
        n = self.formulae[content]              # :98
        self._do_type_check(n)
        return n
    ...
    n = FNode(content, self._next_free_id)      # :102
```

This is hash-consing, and it has a consequence worth stating plainly, because it
is the sort of thing that surprises people in production: **two structurally
identical formulas are the same object**. `And(a, b)` built twice returns one
`FNode` with one id. Equality is pointer equality, sharing is automatic, and
memoised traversals key on the id for free. In exchange, the dictionary only ever
grows — a long-running process that builds millions of throwaway terms leaks all
of them until the environment is discarded. The module docstring says as much at
`formula.py:20`: *"All objects are memoized so that two syntactically equivalent
formulae are represented by the same object."*

`JavaSMT` wraps rather than interns. `AbstractFormula<TFormulaInfo>` holds one
field — the solver's own term object (`basicimpl/AbstractFormula.java`):

```java
@Immutable(containerOf = "TFormulaInfo")                     // :33
abstract sealed class AbstractFormula<TFormulaInfo> implements Formula {  // :35
  private final TFormulaInfo formulaInfo;                    // :37
  final TFormulaInfo getFormulaInfo() { ... }                // :55
```

`TFormulaInfo` is the generic parameter carrying the backend's native type, and
the wrapper is `sealed` and `@Immutable`. This is where JavaSMT's static typing
from §2.2 is actually implemented: `FormulaCreator.encapsulate` is the single
choke point that turns a raw backend term into a typed Java one
(`basicimpl/FormulaCreator.java:221`):

```java
public <T extends Formula> T encapsulate(FormulaType<T> pType, TFormulaInfo pTerm)
```

Every term crossing into JavaSMT's typed world goes through that one method. The
`FormulaType<T>` argument is what makes the cast sound — the caller states the
type, and the creator is expected to have checked it.

### 4.2 The leak: `caches_consts`

`smtml` faces a problem the other three sidestep, and its solution is the most
interesting artefact in this comparison.

Some solvers intern constants and some do not. Ask Z3 twice for a constant named
`x` of sort `Int` and you get the same object; ask Bitwuzla and you get two. Any
library that sits above both has to know which it is talking to, because the
difference is observable — it changes whether term equality works.

`smtml` does not hide this. It puts it in the module signature every backend
must satisfy (`src/smtml/mappings_intf.ml:105`):

```ocaml
val caches_consts : bool   (* [caches_consts] indicates whether
                              the solver caches constants. *)
```

The backends declare their reality:

```ocaml
z3_mappings.default.ml:14        let caches_consts = true
bitwuzla_mappings.default.ml:13  let caches_consts = false
mappings.nop.ml:10               let caches_consts = false
```

And the shared code branches on it (`src/smtml/mappings.ml:56`):

```ocaml
let make_symbol (ctx : symbol_ctx) (s : Symbol.t) : symbol_ctx * M.term =
  let name = match s.name with Simple name -> name | _ -> assert false in
  if M.Internals.caches_consts then
    let sym = M.const name (get_type s.ty) in     (* solver dedupes; just build it *)
    (Smap.add s sym ctx, sym)
  else
    match Smap.find_opt s ctx with                (* solver does not; we must *)
    | Some sym -> (ctx, sym)
    | None ->
      let sym = M.const name (get_type s.ty) in
      (Smap.add s sym ctx, sym)
```

Read the two branches against each other. When the backend caches, `smtml` calls
`M.const` unconditionally and lets the solver deduplicate. When it does not,
`smtml` **reimplements the solver's caching itself**, consulting its own `Smap`
before constructing.

This is worth dwelling on because it is a textbook abstraction leak handled
about as well as it can be. The ideal interface would say "give me a constant"
and never mention caching. That interface is not implementable: the two
behaviours differ in ways callers can observe, and no amount of wrapping erases
the difference. So `smtml` promotes the leak to a documented boolean in the
signature, forces every backend author to answer it, and confines the
consequences to one `if`.

The alternative designs pay for this elsewhere. `pysmt` avoids the question by
interning everything itself and never trusting the backend (§4.1) — which is why
its dictionary grows without bound. `smt-switch` pushes it to the backend
implementations, where each `make_symbol` override handles its own solver's
semantics behind the pure virtual at `solver.h:271`. `JavaSMT` routes everything
through `encapsulate`, so identity is whatever the backend gives it.

Four libraries, one unavoidable difference between solvers, four different places
to absorb it — and only one that names it in public.

### 4.3 Two caches that are not the same cache

A note on vocabulary, because the word "cache" does two unrelated jobs here and
conflating them is easy.

`pysmt`'s `self.formulae` and `smtml`'s `Smap` are **term** caches: they
deduplicate syntax so that identical expressions share storage.

`smtml` also has a second, unrelated cache — `src/smtml/cache_intf.ml` — keyed
on something quite different:

```ocaml
module type S = sig
  type key = Expr.Set.t     (* a SET of expressions, not one expression *)
  val find_opt : 'a t -> key -> 'a option
  val hits : 'a t -> int
  val misses : 'a t -> int
```

The key is a *set* of expressions — an assertion stack — so this caches solver
**results**: ask whether this set of constraints is satisfiable, and if the same
set has been asked before, skip the solver call entirely. That is a far larger
win than term sharing when a tool repeatedly queries similar constraint sets, and
the `hits`/`misses` counters exist so callers can tell whether they are getting
it.

Term caching saves memory. Result caching saves solver calls. Only `smtml` has
both as first-class, inspectable machinery.

---

## 5. The assertion stack

Everything so far has been about building terms. This section is about the other
half of an SMT API: accumulating constraints and asking whether they hold.

The operations are nearly universal — assert, push, pop, check — so this is the
place where the four libraries look most similar on the surface and turn out to
differ most in what they promise.

### 5.1 Two ways to ask a hypothetical question

Every SMT tool needs to ask *"is this satisfiable if I also assume X?"* without
permanently committing to X. There are two mechanisms, and all four libraries
expose both:

**Scoped assertions** — `push`, assert, check, `pop`:

```cpp
// smt-switch, include/solver.h
virtual void push(std::uint64_t num = 1) = 0;   // :88
virtual void pop(std::uint64_t num = 1) = 0;    // :94
virtual std::uint64_t get_context_level() const = 0;  // :100
```

**Assumptions** — pass the hypothesis to the check itself:

```cpp
virtual Result check_sat_assuming(const TermVec & assumptions) = 0;  // :78
```

The distinction matters for performance, not expressiveness. A `push`/`pop` pair
forces most solvers to discard learned clauses on `pop`; assumptions let the
solver keep everything it learned, because the hypothesis was never part of the
permanent assertion set. For a tool making thousands of near-identical queries —
exactly the shape of a bounded model checker or an equivalence checker —
assumptions are often the difference between tractable and not.

Each library spells this differently:

| | Scoped | Assumptions |
|---|---|---|
| `smt-switch` | `push(n)` / `pop(n)`, `get_context_level()` | `check_sat_assuming(TermVec)` |
| `pysmt` | `push(levels=1)` / `pop(levels=1)` | `solve(assumptions=...)` |
| `smtml` | `push` / `pop t n` | `check : t -> Expr.t list -> ...` |
| `JavaSMT` | `push()` / `pop()` | `isUnsatWithAssumptions(...)` |

`smt-switch` is the only one of the four exposing `get_context_level()`
(`solver.h:100`) — the current stack depth as an observable. That sounds minor
until you write a tool with a bug that leaves the stack unbalanced, at which
point it is the only way to notice. It also lets `pop_all()` be a derived method
rather than a primitive (`solver.h:103`), which is the §2.1 pattern again: a wide
interface for callers, a narrow one for implementers.

`pysmt` folds assumptions into the main entry point rather than giving them a
separate method (`pysmt/solvers/solver.py:52`):

```python
def solve(self, assumptions: Optional[Iterable[FNode]] = None) -> bool
```

One method, optional argument. `smtml` goes the other way and makes assumptions
mandatory — there is no zero-argument check (`src/smtml/solver_intf.ml:81`):

```ocaml
val check : t -> Expr.t list -> [ `Sat | `Unsat | `Unknown ]   (* :81 *)
val check_set : t -> Expr.Set.t -> [ `Sat | `Unsat | `Unknown ] (* :86 *)
```

Passing `[]` is how you ask the unconditional question. Note also the return
type: a three-valued polymorphic variant. `Unknown` is a first-class outcome the
type system forces every caller to handle — you cannot write `if check s [] then`
and accidentally treat a timeout as unsatisfiable. `pysmt`'s `solve` returns a
plain `bool`, which cannot represent `Unknown` at all and must raise instead.
That is a real difference in how hard it is to write a wrong tool.

### 5.2 Capability negotiation: four strategies

Now the harder problem. Not every backend supports every operation. Some cannot
do unsat cores, some cannot do interpolation, some cannot solve incrementally at
all. Where does that fact live?

**`pysmt` — capability as a subclass.** The base `Solver`
(`pysmt/solvers/solver.py:31`) defines the common surface, and optional
capabilities arrive by inheriting extra classes:

```python
class Solver(object):                         # :31
class IncrementalTrackingSolver(Solver):      # :277
class UnsatCoreSolver(Solver):                # :395
```

A backend that supports unsat cores inherits `UnsatCoreSolver`; one that does not
simply does not. Capability becomes a runtime `isinstance` question.

`IncrementalTrackingSolver` is the more interesting of the two, because it is not
just a marker — it is a **reusable implementation** of the bookkeeping backends
would otherwise each repeat. Its docstring (`:279`) says it "keeps track of the
assertions that are stored inside the solver, the last executed command and the
last solving result," and it inverts the usual arrangement: the subclass
implements five underscore-prefixed primitives —

```
_reset_assertions   _add_assertion   _solve   _push   _pop
```

— and inherits the tracking on top. This is the same narrow-for-implementers idea
as `smt-switch`'s derived virtuals, reached through Python's mixin idiom instead
of C++ inheritance.

**`JavaSMT` — capability as a return type.** From §2.2, the context does not
have an `interpolate()` method that might throw. It has separate factory methods
whose *return types* differ (`SolverContext.java`):

```java
ProverEnvironment newProverEnvironment(ProverOptions... options);                  // :71
InterpolatingProverEnvironment<?> newProverEnvironmentWithInterpolation(...);      // :82
OptimizationProverEnvironment newOptimizationProverEnvironment(...);               // :91
```

You cannot call an interpolation method on a plain prover, because a plain prover
does not have one. The failure moves from the call site to the acquisition site —
you find out you cannot interpolate when you ask for an interpolating prover, not
several hundred lines later.

**`smt-switch` — capability as a runtime exception.** One interface, every
method present, unsupported ones throw. `include/exceptions.h` exists for exactly
this. The cost is that a caller cannot tell from types what a solver can do; the
benefit is that `AbsSmtSolver` stays one class and adding a capability does not
fork the type hierarchy.

**`smtml` — capability as data.** From §2.4, backends declare themselves in the
module signature (`mappings_intf.ml:102`):

```ocaml
val is_available : bool
```

This is not about SMT features but about whether the backend was compiled in at
all — OCaml bindings to a C++ solver may simply be absent. It is a build-time
fact surfaced as a queryable value, which is the same instinct as `caches_consts`
in §4.2: when something cannot be abstracted away, name it in the signature.

### 5.3 Instrumentation is part of the interface

One asymmetry worth recording. `smtml` puts measurement in the solver signature
itself (`solver_intf.ml`):

```ocaml
val solver_time : float ref      (* :23 *)
val solver_count : int ref       (* :26 *)
val pp_statistics : t Fmt.t      (* :30 *)
val get_statistics : t -> Statistics.t   (* :76 *)
```

Every `smtml` solver reports how much time went into solving and how many calls
were made. Combined with the `hits`/`misses` counters on the result cache from
§4.3, a tool built on `smtml` can answer "where did my runtime go" without
instrumenting anything itself.

It also has two capabilities the others lack outright:

```ocaml
val clone : t -> t          (* :50 *)
val interrupt : t -> unit   (* :43 *)
val was_interrupted : t -> bool   (* :47 *)
```

`clone` duplicates a solver with its assertion stack intact — the natural
primitive for parallel exploration, where several workers share a common prefix
of constraints and diverge. Doing that without `clone` means replaying the prefix
into a fresh solver every time. `interrupt` plus the `was_interrupted : bool ref`
that backends must expose (`mappings_intf.ml:108`) gives cooperative cancellation,
so a caller can bound a query without killing the process.

The pattern across §4 and §5 is consistent: `smtml` treats operational reality —
caching, availability, timing, cancellation — as part of the contract rather than
as something to be hidden behind it, and its signature is longer and more honest
for it.

---

## 6. Models and unsat cores

A solver's answer is rarely just yes or no. `sat` is useful because you can ask
*which assignment*; `unsat` is useful because you can ask *which constraints
conflicted*. Both follow-ups are where the abstraction gets awkward, because both
return solver-owned data with solver-specific lifetimes.

### 6.1 Reading a model

The four designs line up exactly with their term-typing choices from §2.

**`JavaSMT`** carries its static typing all the way through. `Evaluator` declares
one overload per formula type (`api/Evaluator.java`):

```java
@Nullable <T extends Formula> T eval(T formula);              // :50
@Nullable Object   evaluate(Formula formula);                 // :65
@Nullable BigInteger evaluate(IntegerFormula formula);        // :72
@Nullable Rational   evaluate(RationalFormula formula);       // :79
@Nullable Boolean    evaluate(BooleanFormula formula);        // :86
@Nullable BigInteger evaluate(BitvectorFormula formula);      // :93
@Nullable String     evaluate(StringFormula formula);         // :100
@Nullable FloatingPointNumber evaluate(FloatingPointFormula formula);  // :114
```

Ask a `BooleanFormula` for its value and you get a `Boolean`; ask an
`IntegerFormula` and you get a `BigInteger`. No cast, no runtime check — the
formula's static type selects the overload. This is the dividend of the eleven
typed managers from §2.2: type information invested at construction pays out at
extraction.

Two details are easy to miss. Every method is `@Nullable`, because a variable may
be unconstrained and have no value — the API forces the caller to confront that
rather than returning a silent default. And `eval` differs from `evaluate`:
`eval` returns a `Formula` (still symbolic, partially evaluated), while
`evaluate` returns a Java value. Two different operations that many APIs conflate.

**`pysmt`** has one `get_value` and a parameter that deserves a warning label
(`pysmt/solvers/solver.py:445`):

```python
def get_value(self, formula, model_completion: bool = True) -> FNode
```

The docstring is explicit: *"If model_completion is True, then variables not
appearing in the assignment are given a default value."* The default is `True`,
so by default **`pysmt` invents values for unconstrained variables**. That is
usually what you want — you asked for a satisfying assignment and you get a total
one — but it means `get_value(x)` returning `False` does not distinguish "the
solver proved `x` must be false" from "`x` was never constrained and got a
default." A tool that reports the former when the latter is true is reporting a
fiction. `JavaSMT` makes the same situation a `null` you cannot ignore.

**`smt-switch`** returns terms and handles arrays specially
(`include/solver.h`):

```cpp
virtual Term get_value(const Term & t) const = 0;          // :110
virtual UnorderedTermMap get_array_values(const Term & arr,
                                          Term & out_const_base) const;  // :120
```

The array method exists because a model for an array is not a value but a
function — some finite set of index/value pairs plus a default for everything
else, which is what `out_const_base` carries. Most APIs make you discover this;
`smt-switch` gives it a signature.

**`smtml`** returns an option, forcing the caller to handle absence
(`solver_intf.ml:100`):

```ocaml
val model : ?symbols:Symbol.t list -> t -> Model.t option
```

The optional `?symbols` argument filters the model to variables you care about —
worth having when a model over thousands of internal variables is produced to
answer a question about three of them.

### 6.2 A feature interaction: caching breaks `model`

`smtml`'s documentation for `model` contains a caveat that is the most
instructive single sentence in any of the four codebases (`solver_intf.ml:98`):

> *Not compatible with cached solver mode — use `get_sat_model` instead.*

Trace why. §4.3 described `smtml`'s result cache, keyed on a *set* of expressions,
which lets a repeated query skip the solver entirely. That is a large win. But
`model` is defined as "retrieve the model from the last `check`" — and if the
last `check` was answered from cache, **the solver never ran**, so there is no
model inside it to retrieve.

Two independently reasonable features — result caching, and separating `check`
from `model` — combine into a broken state. `smtml`'s answer is a second entry
point that fuses the two operations (`solver_intf.ml:113`):

```ocaml
val get_sat_model :
     ?symbols:Symbol.t list
  -> t
  -> Expr.Set.t
  -> [ `Model of Model.t | `Unsat | `Unknown ]
```

Passing the constraints and the model request together lets the cache store and
return the model alongside the verdict. The return type is a three-way variant,
so `Unsat` and `Unknown` are not conflated with "no model available."

Worth generalising. §4.2's `caches_consts` was a leak from *below* — a backend
difference the abstraction could not hide. This is a leak from *within* — two
features of the abstraction itself interacting badly. The first kind is forced on
you; the second you build yourself, and it is the kind that survives review
because each feature is defensible alone. The tell is in the documentation: an
API whose docs say "not compatible with X mode" is describing a design that has
two modes where it wanted one.

### 6.3 Unsat cores, and a distinction in the naming

When the answer is `unsat`, the useful follow-up is which constraints were
responsible. Here `smt-switch`'s method name is more careful than it first
appears (`include/solver.h:129`):

```cpp
virtual void get_unsat_assumptions(UnorderedTermSet & out) = 0;
```

Not `get_unsat_core` — `get_unsat_assumptions`. The distinction is real. An
*unsat core* is a subset of everything asserted; *unsat assumptions* are a subset
of the literals passed to `check_sat_assuming`. Most solvers implement the second
natively and cheaply, and only some offer the first. By naming the narrower
operation, `smt-switch` promises exactly what backends can deliver.

`JavaSMT` promises the broader one (`api/BasicProverEnvironment.java:135`):

```java
List<BooleanFormula> getUnsatCore();
```

which is why it belongs to a prover environment obtained with explicit
`ProverOptions` — you must ask for core generation up front, since solvers need
configuring for it before assertions arrive.

`pysmt` again uses inheritance (`pysmt/solvers/solver.py:395`):

```python
class UnsatCoreSolver(Solver):
```

A backend that can produce cores inherits it; capability is an `isinstance`
check, exactly as with `IncrementalTrackingSolver` in §5.2.

Note also that the C++ signature returns `void` and fills an out-parameter, while
Java returns a `List` and OCaml returns an option. That is not stylistic — it is
ownership, the §4.1 question again. Filling a caller-provided `UnorderedTermSet`
means the caller owns the container and the `shared_ptr` elements manage
themselves.

### 6.4 Models own native memory

One last thread from §4.1. `JavaSMT`'s `Model` is `AutoCloseable`
(`api/Model.java:36`):

```java
public interface Model extends Evaluator, Iterable<ValueAssignment>, AutoCloseable {
  ImmutableList<ValueAssignment> asList();   // :75
  void close();                              // :100
}
```

Three capabilities in one interface: evaluate individual formulas (from
`Evaluator`), enumerate every assignment (from `Iterable`), and release native
resources (from `AutoCloseable`). That third one is the reminder that a `Model`
is not a Java data structure — it is a handle onto memory the backend owns, and
garbage collection alone will not reclaim it in time.

The comment at `:91` is precise about what survives: *"Free resources associated
with this model (existing `ValueAssignment` instances stay valid)."* So the
enumerated assignments are copies that outlive the model, while the live
evaluation capability does not. Getting that boundary wrong — holding a `Model`
past its prover, or expecting `eval` to work after `close` — is a common way to
crash a JVM through an SMT binding, and the interface documents it rather than
leaving it to be discovered.

---

## 7. Sorts and type inference

Sections 2 and 6 established that `pysmt` and `smt-switch` check types at runtime
while `JavaSMT` and `smtml` check at compile time. That framing is not quite
complete, and this section corrects it: **the runtime-checked libraries do not
skip type checking — they reimplement it**, and both ended up building a full
type inference engine to do so.

### 7.1 `smt-switch`: sort inference as a free function library

`include/sort_inference.h` is a header of free functions — not methods on
`AbsSmtSolver`, which is itself a design statement:

```cpp
bool check_sortedness(Op op, const TermVec & terms);          // :34
bool check_sortedness(Op op, const SortVec & sorts);          // :41
Sort compute_sort(Op op, const AbsSmtSolver * solver, const TermVec & terms);  // :50
Sort compute_sort(Op op, const AbsSmtSolver * solver, const SortVec & sorts);  // :59
bool check_quantifier_terms(const TermVec & terms);           // :82
bool check_quantifier_sorts(const SortVec & sorts);           // :93
bool equal_sorts(const SortVec & sorts);                      // :99
```

Two things stand out.

First, each operation comes in a `TermVec` form and a `SortVec` form. You can ask
whether an application would be well-sorted using only sorts, without having
terms — which is what a tool doing synthesis or search needs, when it wants to
know whether a candidate operation is legal before paying to construct it.

Second, `compute_sort` is the interesting half. `check_sortedness` answers
yes/no; `compute_sort` answers *what sort would result*. Together they are the
typing judgement written out as a library: given an operator and argument sorts,
is the application legal, and what is its type. This is exactly the judgement
`JavaSMT` gets from the Java compiler and `smtml` from the OCaml one — written by
hand, because C++ virtual dispatch on a single `Term` type erased it.

The quantifier-specific entries (`:82`, `:93`) mark where the general machinery
stops. Quantifiers bind variables, so their arguments are not uniformly typed the
way an `AND`'s are, and they need their own rule.

### 7.2 `pysmt`: type checking as a graph walk

`pysmt` reaches the same place by a different route. `pysmt/type_checker.py`
defines a walker over the term DAG:

```python
class SimpleTypeChecker(walkers.DagWalker):      # :37
    def get_type(self, formula: FNode) -> PySMTType:   # :48
```

and then one method per typing rule, named after the judgement it encodes:

```python
def walk_type_to_type(self, formula, args, type_in, type_out)  # :61
def walk_bool_to_bool(self, formula, args, **kwargs)           # :69
def walk_real_to_bool(self, formula, args, **kwargs)           # :73
def walk_int_to_real(self, formula, args, **kwargs)            # :78
def walk_realint_to_realint(self, formula, args, **kwargs)     # :92
def walk_bv_to_bv(self, formula, args, **kwargs)               # :103
def walk_str_to_int(self, formula, args, **kwargs)             # :118
```

`walk_bool_to_bool` is the rule for operators taking booleans and returning one;
`walk_str_to_int` for string length and its relatives. The method names *are* the
typing rules, which makes this the most readable of the four type systems even
though it is the least enforced.

That it extends `DagWalker` matters, and connects back to §4.1. Because `pysmt`
hash-conses, a formula is a DAG, not a tree — a shared subterm is one node with
many parents. A naive recursive type check would revisit shared subterms
exponentially; the `DagWalker` base memoises on node id, so each node is typed
once. **Hash-consing and efficient type checking are the same design decision
seen from two sides.**

Recall from §4.1 that `create_node` calls `self._do_type_check(n)` on the cache
hit path (`formula.py:99`). Combined with the walker's memoisation, a term is
type-checked when first built and never fully re-checked. The runtime cost of
`pysmt`'s dynamic typing is therefore paid once per distinct subterm, not once
per use — which is why the design is viable at all.

### 7.3 What this says about the trade

The claim in §3 was that the host language's type system determined the
architecture. §7 sharpens it: the type system determined **who writes the type
checker**, not whether one exists.

- `JavaSMT` and `smtml` delegate to their compilers. Zero runtime cost, errors at
  compile time, and the cost is paid in interface surface (§2.2) or in
  requiring a module system (§2.4).
- `smt-switch` and `pysmt` write their own. Full flexibility, errors at
  construction, and roughly a file each of hand-maintained typing rules that the
  other two get for free.

Neither is wrong. But "dynamically typed" undersells what `pysmt` and
`smt-switch` actually built: both contain a complete, hand-written implementation
of the SMT-LIB typing judgement, and both have to keep it correct as theories are
added. That is the real recurring cost of the runtime-checked designs — not
slower execution, but a type checker to maintain.

---

## 8. Testing a layer whose job is to be invisible

An abstraction layer has an unusual testing problem. Its correctness condition is
not "does this function return the right value" but "does every backend behave
identically through this interface." The interesting bugs are *disagreements*.

The test suites reflect this, and their sizes are revealing:

| | Test source files | Ratio to source files |
|---|---|---|
| `smt-switch` | 123 | 0.50 |
| `JavaSMT` | 87 | 0.16 |
| `pysmt` | 68 | 0.39 |
| `smtml` | 23 | 0.18 |

`smt-switch` has by far the highest test-to-source ratio of the four — one test
file for every two source files.

### 8.1 The shared pattern: parameterise over backends

Both `smt-switch` and `JavaSMT` converge on the same solution despite having
nothing else in common: write each test once, run it against every backend
compiled in.

`smt-switch` does it with a discovery layer, `tests/available_solvers.h`:

```cpp
std::vector<smt::SolverEnum> available_solver_enums();                 // :49
std::vector<SolverConfiguration> available_solver_configurations();    // :55
std::vector<smt::SolverEnum> available_interpolator_enums();           // :61
std::vector<SolverConfiguration> filter_solver_configurations(...);    // :75
```

Tests ask which solvers exist in *this* build and parameterise over the answer.
The separate `available_interpolator_enums()` is §5.2's capability negotiation
appearing in the test harness: a test for interpolation must run only against
backends that interpolate, and the harness makes that a query rather than a
hand-maintained list. `filter_solver_configurations` lets a test narrow further —
"every solver supporting arrays" — so a capability gap stays a skip rather than a
failure.

Alongside this, `tests/` holds per-backend directories (`btor`, `bzla`, `cvc5`,
`msat`) for tests that are genuinely backend-specific. The split is the point:
shared tests assert the *contract*, per-backend tests cover what only that
backend does.

`JavaSMT` does the same with JUnit parameterisation
(`test/SolverBasedTest0.java`):

```java
public abstract class SolverBasedTest0 {          // :97
  protected Solvers solverToUse();                // :128
  @Parameters(name = "{0}")                       // :653
  public Solvers solver;                          // :659
}
```

Every test class extending `SolverBasedTest0` runs once per solver, and the
`@Parameters(name = "{0}")` annotation puts the solver name in the test report,
so a failure identifies the disagreeing backend directly.

The test classes then mirror the eleven managers from §2.2 one-for-one:
`BooleanFormulaManagerTest`, `BitvectorFormulaManagerTest`,
`ArrayFormulaManagerTest`, `FloatingPointFormulaManagerTest`,
`EnumerationFormulaManagerTest`. The architecture is visible in the test tree,
which is a property worth having — a new theory manager has an obvious place for
its tests, and a missing test file is conspicuous.

`JavaSMT` also carries `SolverConcurrencyTest` and `ExceptionHandlerTest`, both
of which exist because it wraps native libraries in a JVM. Concurrency because
backends differ on thread safety; exception handling because a C++ abort inside a
JNI call must not take the JVM with it.

### 8.2 The cross-checking idea

The deepest test available to a multi-backend library is differential: run the
same query through two backends and require the same answer. Neither backend need
be trusted — a disagreement localises a bug without an oracle.

`smt-switch` builds the machinery for this into the library rather than the
tests. From §2.1's header listing:

```
include/logging_solver.h      // wraps a solver, records what it was asked
include/portfolio_solver.h    // runs several solvers, takes the first answer
include/printing_solver.h     // emits SMT-LIB for what it was asked
```

`LoggingSolver` and `PrintingSolver` are the `AbsSmtSolver` interface implemented
by something that is not a solver — a decorator wrapping a real one. That is what
a single fat interface (§2.1) buys: anything satisfying it can stand in for a
solver, so instrumentation, logging, and portfolio dispatch are all just more
implementations rather than special cases.

`smtml`'s `Smtzilla_solver` from §3 is the same idea in OCaml — a module
satisfying `M` that dispatches to real backends. And `PrintingSolver` doubles as
a bug-reporting tool: capture the exact SMT-LIB that triggered a disagreement and
hand it to the backend's maintainers, who need no knowledge of the wrapper.

---

## 9. Adding a backend

The clearest way to compare four abstractions is to ask what each demands of
someone integrating a new solver.

**`smtml` — implement a module type.** Satisfy `M` from `mappings_intf.ml`
(1,047 lines of signature). The compiler enumerates what is missing; when it
stops complaining, the backend is complete. Also declare the §4.2 and §5.2
facts — `caches_consts`, `is_available`, `was_interrupted` — which are values,
not functions, and cannot be forgotten because the signature demands them. This is
the most guided path of the four: the type checker is the checklist.

**`JavaSMT` — implement the interfaces, get typing free.** Provide a
`SolverContext`, a `FormulaCreator` (§4.1), and per-theory managers. Larger in
volume than `smtml` — this is where the 128k lines go — but the generics mean a
misrouted term does not compile. `encapsulate` (`FormulaCreator.java:221`) is the
one place where soundness rests on the implementer rather than the compiler: it
casts a backend term to a typed `Formula` on the strength of a `FormulaType<T>`
argument, so a backend that misreports a type introduces an unsound cast the
compiler cannot catch.

**`smt-switch` — inherit and override.** Subclass `AbsSmtSolver` and implement
the pure virtuals. Fewer of them than the interface suggests, since derived
operations like `pop_all` (`:103`) and `check_sat_assuming_list` (`:80`) come
free. Then add a factory header — `cvc5_factory.h`, `bitwuzla_factory.h` — and
register with `available_solvers` so the §8.1 tests pick it up. Sortedness comes
from `sort_inference.h` rather than being reimplemented, which is the payoff for
putting it in free functions (§7.1).

**`pysmt` — subclass what applies.** Extend `Solver`, plus
`IncrementalTrackingSolver` if the backend is incremental and `UnsatCoreSolver`
if it produces cores (§5.2). Write a `Converter` (`solvers/solver.py:552`)
translating `FNode` to the backend's terms. The least ceremony and the least
guidance: nothing tells you what you failed to implement until it is called.

The ordering by *guidance* is the reverse of the ordering by *ceremony*, and
that is the trade in one line:

```
guidance:  smtml > JavaSMT > smt-switch > pysmt
ceremony:  JavaSMT > smtml > smt-switch > pysmt
```

`smtml` is the outlier — the most guidance for near the least ceremony — which is
the §3 observation again: OCaml's module system is simply a better fit for this
problem than Java's generics or C++'s virtuals. `JavaSMT` reaches a comparable
guarantee but pays roughly six times the lines to do it, and supports 11 backends
partly *because* that rigidity makes each one a supervised exercise.

---

## 10. Synthesis

### 10.1 What the four agree on

Despite four architectures, some decisions were unanimous — and unanimity across
independent teams is the strongest available evidence that a design is forced by
the problem rather than chosen.

1. **Terms are immutable.** No library offers term mutation. `JavaSMT` marks it
   with `@Immutable` (`AbstractFormula.java:33`); the others achieve it by
   construction. Sharing is safe only if nothing mutates.
2. **Both hypothesis mechanisms are needed.** All four expose `push`/`pop` *and*
   assumptions (§5.1), because the performance difference is too large to make
   callers choose one.
3. **`unknown` is a real answer.** None models satisfiability as a boolean at the
   solver layer. `smtml` is strictest, making it a variant the compiler forces
   you to handle (§5.1).
4. **Capability varies and must be expressible.** Four different mechanisms
   (§5.2), zero libraries assuming a uniform backend.
5. **Term construction goes through one choke point.** `create_node`,
   `encapsulate`, `make_term`, `M.const` — every library funnels construction
   through a single place, because that is where interning, type checking, and
   backend translation must happen.

### 10.2 Choosing

| If you need… | Reach for | Because |
|---|---|---|
| Fastest path from idea to working script | `pysmt` | 113 methods on one manager, one term type, no ceremony (§2.3) |
| Compile-time guarantees on a large codebase | `JavaSMT` | Typed formulas make whole error classes unrepresentable (§2.2, §6.1) |
| To embed in a C++ tool, or to decorate solvers | `smt-switch` | Refcounted terms, and one interface anything can implement (§4.1, §8.2) |
| Smallest honest abstraction, or OCaml | `smtml` | Compile-time guarantees at 22k lines; operational reality in the signature (§2.4) |

### 10.3 The finding

Four teams, one problem, four architectures — and in each case the branch point
was a language feature rather than a disagreement about SMT.

The evidence accumulated across the sections:

- **§2, §3** — the abstraction mechanism follows the type system: functors,
  generics, virtuals, or duck typing.
- **§4** — ownership follows the memory model: refcounting, GC, or interning
  forever.
- **§7** — the libraries that could not delegate type checking to a compiler
  wrote one by hand. Both of them. The judgement gets implemented either way; the
  only question is by whom.
- **§9** — the amount of guidance a backend author receives is exactly the amount
  of the contract the compiler can see.

And two findings that are about abstraction generally rather than about SMT:

**Leaks come from below and from within.** `caches_consts` (§4.2) is forced —
backends genuinely differ, the difference is observable, and no wrapping hides
it. The `model`-versus-cache incompatibility (§6.2) is self-inflicted — two
sound features that interact badly. The first kind you can only name honestly;
the second you can design away, and it is the more dangerous because each feature
passes review alone.

**Naming is part of the contract.** `smt-switch` calls it
`get_unsat_assumptions`, not `get_unsat_core` (§6.3), and the narrower name is a
narrower and therefore keepable promise. `pysmt`'s `model_completion=True`
(§6.1) is the counterexample: a default that silently invents values, where a
name like `invent_missing_values` would have made callers think. An interface is
a set of promises, and the words are how the promises get made.

---

## Appendix: source map

Every claim above traces to one of these:

| Claim | File |
|---|---|
| Single fat interface, derived virtuals | `smt-switch/include/solver.h` |
| Terms are `shared_ptr` | `smt-switch/include/smt_defs.h:29-45` |
| Hand-written sort inference | `smt-switch/include/sort_inference.h` |
| Decorator solvers | `smt-switch/include/{logging,printing,portfolio}_solver.h` |
| Backend-parameterised tests | `smt-switch/tests/available_solvers.h` |
| Three-way context/manager/prover split | `java-smt/…/api/SolverContext.java` |
| Eleven theory managers | `java-smt/…/api/FormulaManager.java:45-109` |
| Typed model extraction | `java-smt/…/api/Evaluator.java:50-114` |
| Model owns native memory | `java-smt/…/api/Model.java:36-100` |
| Wrapping, not interning | `java-smt/…/basicimpl/AbstractFormula.java:33-55` |
| The one unsound-able cast | `java-smt/…/basicimpl/FormulaCreator.java:221` |
| JUnit parameterisation | `java-smt/…/test/SolverBasedTest0.java:97,653` |
| Hash-consing | `pysmt/pysmt/formula.py:67,95-102` |
| One `FNode`, runtime predicates | `pysmt/pysmt/fnode.py:98-241` |
| Type checking as a DAG walk | `pysmt/pysmt/type_checker.py:37-118` |
| Capability by subclass | `pysmt/pysmt/solvers/solver.py:31,277,395` |
| `model_completion` default | `pysmt/pysmt/solvers/solver.py:445` |
| Module type every backend satisfies | `smtml/src/smtml/mappings_intf.ml:15` |
| `caches_consts` declared | `smtml/src/smtml/mappings_intf.ml:105` |
| `caches_consts` branched on | `smtml/src/smtml/mappings.ml:56-68` |
| Result cache keyed on expression sets | `smtml/src/smtml/cache_intf.ml` |
| `model` incompatible with caching | `smtml/src/smtml/solver_intf.ml:98,113` |
| Instrumentation in the signature | `smtml/src/smtml/solver_intf.ml:23-30,76` |
| Backend list | `smtml/src/smtml/solver_type.ml` |
