# Four Ways to Abstract an SMT Solver

A source-level comparative study of the four main open-source libraries that put
a single API over many SMT solvers:

| Library | Language | Revision studied | Lines | Backends |
|---|---|---|---|---|
| [`pysmt/pysmt`](https://github.com/pysmt/pysmt) | Python | `2d3c023` | 42,475 | 8 + SMT-LIB + BDD |
| [`sosy-lab/java-smt`](https://github.com/sosy-lab/java-smt) | Java | `6815ff9` | 128,615 | 11 |
| [`stanford-centaur/smt-switch`](https://github.com/stanford-centaur/smt-switch) | C++ | `c5f91ba` | 43,418 | 6 |
| [`formalsec/smtml`](https://github.com/formalsec/smtml) | OCaml | `a8e1e94` | 22,273 | 5 + portfolio |

**[Read the study →](smt-abstraction-layers.md)** (~8,000 words)

## The finding

Four teams solved one problem and arrived at four architectures — and in each
case the branch point was a *language feature*, not a disagreement about SMT.

- OCaml has functors, so `smtml` states the contract once as a module type and
  gets a compile-time guarantee in 22k lines.
- Java has generics but no functors, so `JavaSMT` reaches the same guarantee by
  multiplying types — eleven theory managers, one formula type per theory, 128k
  lines.
- C++ has templates, but `smt-switch` chose runtime dispatch: one abstract class,
  sorts checked at runtime.
- Python has neither, so `pysmt` does not attempt a static guarantee and
  optimises for how the code reads instead.

Two findings generalise beyond SMT:

**Abstraction leaks come from below and from within.** `smtml` must publish
`caches_consts : bool` in its backend signature because solvers genuinely differ
on whether they intern constants, and the difference is observable — a leak
forced from below. Separately, its result cache silently breaks `model()`,
because a cache hit means the solver never ran and has no model to return — a
leak created *within* the design, by two individually sound features interacting.
The second kind is the more dangerous, since each feature passes review alone.

**Naming is part of the contract.** `smt-switch` calls it
`get_unsat_assumptions`, not `get_unsat_core`, and the narrower name is a
narrower and therefore keepable promise. `pysmt`'s `model_completion=True`
default is the counterexample: it silently invents values for unconstrained
variables, so a returned `False` cannot be distinguished from "never
constrained."

## Method

Every claim is traced to a file and line at the pinned revision above. The study
closes with a 24-entry source map so any assertion can be checked against the
code. Where a stated line number could not be confirmed, the claim was cut.

Written with AI assistance; every claim was verified against the cited source
before inclusion. Findings and errors are my own.

## Licence

[CC BY 4.0](LICENSE) — reuse with attribution.
