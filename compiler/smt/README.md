# Contract proofs with an outside solver

> Status: normative — invariants and rationale only; inspect live definitions with `blood map compiler/smt --sig --deps` and `blood show`.

`blood proof [FILE|DIR|SYM...]` asks an SMT solver whether a `requires` or `ensures` clause can fail for
any input. `compiler/smt` turns one BIR function into SMT-LIB 2 text (`encode.blood`) and reads the
answer (`script.blood`). It is pure: `compiler/drive/profile/contracts.blood` finds the functions and
`solvers.blood` runs the solvers.

## Invariants and trust boundaries

- **Advice, not a guard.** No check is removed and no build reads a verdict.
  `requires` and `ensures` stay runtime contracts. `compiler/prove` keeps its no-SMT rule and never
  depends on this package.
- **Solvers race.** The first one installed gets each function's questions with a short limit, and the
  second gets what that leaves open. The rest goes to all of them at once: the first definite answer
  wins and the others are killed. So one wrong solver is enough for a wrong verdict. `--solver A,B`
  picks them.
- **Settled answers are kept.** `proof_cache.blood` keeps a function's verdicts in the store, under
  everything its solvers are told, the solvers themselves and the compiler. A question that ran out of
  time is not kept. A finished report is kept whole, under the sources, library, settings and targets
  it was made from, so repeating an unchanged run reads no function. `BLOOD_NO_VERDICT_CACHE=1` asks
  everything again.
- **A solver is a trusted outside program.** Blood ships none and `check`, `test` and `build` never
  start one. `--list` shows the clauses without a solver.
- **Unknown code only adds behaviours.** Whatever the encoder does not follow (`Val.Lost`) can take any
  value. So `proved` still holds, and an input that depends on such a value is reported as `unknown`
  with the reason, never as `refuted`. An op the encoder has no rule for may write every local.
- **Only a clean `unsat` proves.** Any unexpected solver error, a timeout or a cut-off answer is
  `unknown`. The exception is a violation whose condition folds to `false`, which no solver is asked about.
- **A proof must be reached.** A check no input reaches is `unreachable`, because a contradictory
  `requires` would otherwise prove anything. One question asks for an input that reaches all of a
  function's checks, which settles each of them. When there is none, each is asked about alone.
- **Rewrites keep every value.** `fold.blood` may only replace a term with one that is equal for every
  input, and `fold_tests.blood` tries each rule on every value of a small width. Slicing a script
  drops definitions no question uses, and never an `assert`.
- **Skip only on a clear answer.** Most functions have no contract and are never linked. One whose body,
  closures or callees could not be read is kept, so the list never misses a clause to save time.

## What a verdict covers

- `ensures` is proved for the function's own body, assuming its `requires` and its parameters' refined
  types. `requires` is proved at each direct call in the function's body. Calls are followed into their
  bodies up to a limit, so a callee's `ensures` is not needed and not assumed.
- Integers are exact at machine width: wrapping, overflow traps, shifts and division. A path that traps
  ends there. Other traps, such as an overflow in the body, are not reported.
- **Not followed yet:** loops (a local a loop writes becomes unknown), recursion, floating point, the
  elements of arrays and slices (lengths are exact), calls through function values, and generic
  functions.
- **Struct inputs are any field values.** A counterexample may name a value that no public function can
  build. State the invariant in `requires`, or read the verdict as "this function alone does not
  ensure it".
- A closure is checked under the function that holds it. What it is called with is not tracked, so its
  clauses are `proved` or `unknown`.
- A clause called through a function value is not listed, and neither is a trap inside an `ensures`.
