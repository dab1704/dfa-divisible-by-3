# Binary Divisibility Checker – DFA (divisible by 3)

Interactive website for the Theory of Computation (BCS503) CCA case study, Problem 27, BMSIT&M 2026-27.

A 3-state DFA accepts binary strings whose value is divisible by 3. The page lets you run the machine step by step, try test cases, play a guessing game, and build the DFA for any divisor.

Open `index.html` in a browser, or enable GitHub Pages for this repo.

**Rule:** δ(q_r, b) = q_((2r + b) mod 3), start state q0, final state q0.
