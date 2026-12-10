# PLE electrical harness

An agent harness for the electrical tasks of [Physical-Engineering's Last Exam](https://ple-bench.com)
(Google Research, Kaggle, deadline 5 Jan 2027).

## Why
In the PLE paper, the best agent satisfies about 91% of design constraints on average, yet only about 41% of its designs pass
**every** hard constraint, and one failed hard constraint caps a task's score. Most lost points come from arithmetic and
code checks the model gets almost right.

## Idea: hard-constraint gating
1. **Constraint register.** Read the task documents and pull every hard and soft constraint (ampacity, derating, voltage drop,
   code clauses) into a structured register.
2. **Deterministic calculations.** `eecalc/` does the electrical engineering maths in plain, tested Python. The model never does
   arithmetic itself, it calls the library.
3. **Verify before done.** The harness refuses to finish until every hard constraint in the register passes. Only then does it
   optimise cost.

## Layout
- `harness/`: the WebSocket entry (started from the kit's `plan-verify` sample, Apache 2.0, modified)
- `eecalc/`: electrical calculations with unit tests
- `tests/`: tests for `eecalc` and the constraint register
- `docs/`: notes, failure analysis, results

## Status
Work in progress. Results on the 9 public electrical dev tasks (3 runs each) will be reported here as they come in, failures included.
