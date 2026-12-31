# Theory of Computer Science: From First Principles

Author: Gaurav Verma. Draft edition, December 2026.

A thirteen-volume series, from foundations to research level. Each volume has a companion
Workbook and Solutions Manual (drills, faded examples, full solutions to every exercise,
and a self-test and cumulative review for each part). Code is in Racket, Prolog and
Haskell throughout, with Lean from Book 3 onwards, Erlang in Book 2B Appendix B and SQL
via SQLite. Every code listing shown in the books was run.

## What is in this zip

| Folder | Contents | Pages (book / companion) | Status |
|---|---|---|---|
| Book1A | Foundations I: book, companion, code, LaTeX source | 871 / 1094 | Complete |
| Book1B | Foundations II: book, companion, code, LaTeX source | 811 / 874 | Complete |
| Book2 | Limits I (2A) and Limits II (2B): books, companions, code, LaTeX source | 881 + 994 / 891 + 1118 | Complete |
| Book3 | Structure I (3A) and Structure II (3B): books, companions, code, LaTeX source | 623 + 623 / 619 + 614 | Complete |
| Book4 | Elective Topics I (4A: E1–E6) and II (4B: E7–E12, Appendix A): books, companions, code, LaTeX source | 385 + 414 / 346 + 336 | Complete |
| Book5 | Introduction to Research: 5A (R1, R3, R4, R5, R2, R10, R11) and 5B (R6, R7, R22, R8, R9, R12, R20, R23, R24, R25 Combinatorial Optimisation and Polyhedra, R26 Continuous Optimisation for Algorithms): books, companions, code, LaTeX source ; 5C (R21, R14, R13, R15, R16, R17, R18, R19 and Appendix B, Further Areas) | 5A 535 / 457; 5B 817 / 688; 5C 640 / 538 | Book 5 complete (5A, 5B, 5C) |
| Book6 | Frontiers: 6A so far (Chapters 1-14: Entscheidungsproblem, four colour, Robbins, Pythagorean triples and Schur 5, BB(5), Hilbert's 10th, Erdős discrepancy, Keller, PRIMES in P, cap sets, sensitivity, O(n log n) multiplication, randomised k-server, quasi-polynomial parity games), with Level 1 and Level 2 self-tests and reviews; books, companions, code, LaTeX source | 6A so far 244 / 204 | In progress |

Each folder's `*-code.zip` holds every program from that book; each `*-latex-source.zip`
rebuilds the PDFs.

## The series

| Vol | Book | Title | Status |
|---|---|---|---|
| 1 | 1A | Foundations I | Complete |
| 2 | 1B | Foundations II | Complete |
| 3 | 2A | Limits I: Logic, Algebra, Machines and Computability | Complete |
| 4 | 2B | Limits II: Complexity, Calculi and Systems | Complete |
| 5 | 3A | Structure I: Logic, Types and Complexity | Complete |
| 6 | 3B | Structure II: Algorithms, Games and Systems | Complete |
| 7 | 4A | Elective Topics I: Toolkits for Research (E1–E6) | Complete |
| 8 | 4B | Elective Topics II: Toolkits for Research (E7–E12, Research Practice appendix) | Complete |
| 9 | 5A | Introduction to Research I: Complexity, Randomness and Information (7 electives with research projects) | Complete |
| 10 | 5B | Introduction to Research II: Algorithms, Optimisation, Games and Topology (11 electives) | Complete |
| 11 | 5C | Introduction to Research III: Logic, Semantics and Verification (8 electives + Appendix B, Further Areas) | Complete |
| 12 | 6A | Frontiers I: Solved, How They Fell (22 problems) | In progress (Chapters 1–14 done) |
| 13 | 6B | Frontiers II: Still Open, Who Is Working on It (29 problems) | Planned |

### Book 3A (complete)
- Part I: Logic and Foundations, Deeper (Ch 1–6, Lab L1)
- Programming Part A: Lean, Proofs as Programs (P1–P3)
- Part II: Types, Proofs and Categories as One Theory (Ch 7–13, Lab L2)
- Part III: Complexity at Research Level (Ch 14–19, Lab L3; Ch 19 is quantum computing)
- Appendix A: Complex Numbers and Linear Algebra over C

### Book 3B (complete)
- Part IV: Algorithms, Randomness and Data (Ch 20–27, Lab L4)
- Part V: Games, Decisions and Uncertainty (Ch 28–32, Lab L5)
- Programming Part B: Haskell III, Prolog III, Racket III (P4–P6)
- Part VI: Languages, Systems and Security (Ch 33–39, Lab L6): compilers and type
  inference, program verification, abstract machines, concurrency and weak memory,
  distributed consensus, database theory, cryptography
- Appendix B: Reading Research Papers

### Book 4 (complete; 4A = E1–E6, 4B = E7–E12 and Appendix A)
- Elective E1 Semantics II: Scott's models of the lambda-calculus (Ch 1), abstract interpretation (Ch 2), Lab E1
- Elective E2 Advanced Type Systems and Termination: subtyping and constraint-based inference (Ch 3),
  ordinals, size-change and sized types (Ch 4), Lab E2
- Elective E3 Natural-Language Processing: DCGs and unification grammars (Ch 5), probabilistic grammars
  and sequence models (Ch 6), Lab E3
- Elective E4 Probabilistic Machine Learning: latent-variable models, EM and MCMC (Ch 7), reinforcement
  learning (Ch 8), Lab E4
- Elective E5 Spectral Methods: algorithms by eigenvalues (Ch 9), random walks and electrical networks
  (Ch 10), Lab E5
- Elective E6 Strings and Bioinformatics: suffix trees, suffix arrays and the BWT (Ch 11), alignment and
  phylogenetics (Ch 12), Lab E6 (uses E3's HMM algorithms)
- Elective E7 Storage Engines and Distributed Data: inside a storage engine (Ch 13), replicated and
  distributed data (Ch 14), Lab E7 (an LSM store and CRDTs in Erlang)
- Elective E8 Applied Cryptography: protocols in practice (Ch 15), advanced cryptography (Ch 16), Lab E8
- Elective E9 Combinatorial and Evolutionary Games: combinatorial game theory (Ch 17), evolutionary game
  theory (Ch 18), Lab E9
- Elective E10 Strategic Foresight: cross-impact analysis and scenario simulation (Ch 19), real options and
  scenario planning in organisations (Ch 20), Lab E10
- Elective E11 Formal Methods for System and Architecture Modelling: specification and model finding
  (Ch 21), the formal semantics of architecture models (Ch 22), Lab E11
- Elective E12 Data Platforms: data integration and exchange (Ch 23), dataflow and stream processing
  (Ch 24), Lab E12
- Appendix A: Research Practice (reading, finding problems, writing and refereeing, Lean, presenting,
  ethics, the PhD application)
- Each elective has a Starting point (what it needs from Books 1–3) and a check-up in the companion.
  The electives are independent: read them in any order.

## Known points before publication
- The series grew to 10 volumes when Book 4 was split into 4A and 4B. Books 1–3 still print "of 9" on
  their title pages; they have not been rebuilt.
- This is a draft. Every unit was independently reviewed, but the series should have human
  expert readers before formal publication, especially the research-level parts of Book 3.
- Status claims about open problems are dated "as of 2026" and should be rechecked at
  publication (for example the claimed 2026 proof of the Unique Games Conjecture, Book 3
  Chapter 17, which is reported strictly as a claim).
- Book 1A and 1B: the copyright page's series list prints "emphFoundations"; the source is
  fixed but those two PDFs have not been rebuilt.
- Book 2, Exercise 33.15(a) overlooks the eta-short term Lambda a. lambda f. f; Book 3
  Corollary 7.14(e) records the correction.
- Up to Book 3B Part V, Haskell listings were run with MicroHs, not GHC, and QuickCheck property
  tests were not run. From Programming Part B onwards, Haskell was run with GHC 9.2.4, QuickCheck included.
