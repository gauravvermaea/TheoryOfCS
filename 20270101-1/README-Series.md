# Theory of Computer Science: From First Principles

Author: Gaurav Verma. Draft edition, December 2026.

A sixteen-volume series, from foundations to research level, complete as of 1 January 2027. Book 0, a 20-page Guide to the Series, maps the whole series. Each volume has a companion
Workbook and Solutions Manual (drills, faded examples, full solutions to every exercise,
and a self-test and cumulative review for each part). Code is in Racket, Prolog and
Haskell throughout, with Lean from Book 3 onwards, Erlang in Book 2B Appendix B and SQL
via SQLite; the analysis volumes 1C, 2C and 3C use Racket. Every code listing shown in the books was run.
The whole series is licensed CC BY-NC-SA 4.0. In all, 18,055 printed pages (9,164 in the books, 8,891 in the companions).

## What is in this zip

The whole series comes as two zips, each under GitHub's 100 MB file limit: TCS-Books-All-1.zip (Books 0–3 including 1C, 2C and 3C, this README and the handover) and TCS-Books-All-2.zip (Books 4–6 and this README).

| Folder | Contents | Pages (book / companion) | Status |
|---|---|---|---|
| Book0 | Guide to the Series: the volumes at a glance, dependency map, reading paths, how the books work, a glossary of about 130 terms with where each is defined, Haskell/Prolog/Racket/Lean cribs, setup and code, citing; PDF, code, LaTeX source | 20 / none | Complete |
| Book1A | Foundations I: book, companion, code, LaTeX source | 875 / 1094 | Complete |
| Book1B | Foundations II: book, companion, code, LaTeX source | 811 / 874 | Complete |
| Book1C | Analysis I: Real Numbers and Limits (read after Book 1A, Ch 11A): self-test, Ch 1–6 (real numbers from Dedekind cuts, sequences, series, continuity, differentiation, the Riemann integral), Lab L1 (exact real arithmetic in Racket), cumulative review | 178 / 154 | Complete |
| Book2 | Limits I (2A) and Limits II (2B): books, companions, code, LaTeX source | 883 + 996 / 891 + 1118 | Complete |
| Book2C | Analysis II: Spaces and Convergence (read after Book 2A, Ch 9A): self-test, Ch 1–6 (sequences and series of functions, power series and approximation, metric spaces, compactness, several variables and convexity, Fourier series), Lab L1 (iteration and approximation in Racket), cumulative review | 164 / 164 | Complete |
| Book3 | Structure I (3A) and Structure II (3B): books, companions, code, LaTeX source | 627 + 623 / 619 + 614 | Complete |
| Book3C | Analysis III: Measure, Hilbert Spaces and Functional Analysis (read after Book 3): self-test, Ch 1–7 (measure, the Lebesgue integral, L^p spaces, Hilbert spaces, Banach spaces and operators, measure-theoretic probability, conditional expectation and martingales), Lab L1 (finite to infinite in Racket), cumulative review | 194 / 182 | Complete |
| Book4 | Elective Topics I (4A: E1–E6) and II (4B: E7–E12, Appendix A): books, companions, code, LaTeX source | 385 + 414 / 346 + 336 | Complete |
| Book5 | Introduction to Research: 5A, 5B and 5C (26 electives with research projects, Appendix B): books, companions, code, LaTeX source | 535 + 817 + 642 / 457 + 688 + 538 | Complete |
| Book6 | Frontiers: 6A Solved, How They Fell (Chapters 1–22) and 6B Still Open (Chapters 23–51), each in four levels with self-tests and cumulative reviews; 2026 claims in dated claimboxes | 440 + 580 / 349 + 467 | Complete |

Each folder's `*-code.zip` holds every program from that book; each `*-latex-source.zip`
rebuilds the PDFs.

## The series

| Vol | Book | Title | Status |
|---|---|---|---|
| 0 | 0 | Guide to the Series | Complete |
| 1 | 1A | Foundations I | Complete |
| 2 | 1B | Foundations II | Complete |
| 3 | 1C | Analysis I: Real Numbers and Limits | Complete |
| 4 | 2A | Limits I: Logic, Algebra, Machines and Computability | Complete |
| 5 | 2B | Limits II: Complexity, Calculi and Systems | Complete |
| 6 | 2C | Analysis II: Spaces and Convergence | Complete |
| 7 | 3A | Structure I: Logic, Types and Complexity | Complete |
| 8 | 3B | Structure II: Algorithms, Games and Systems | Complete |
| 9 | 3C | Analysis III: Measure, Hilbert Spaces and Functional Analysis | Complete |
| 10 | 4A | Elective Topics I: Toolkits for Research (E1–E6) | Complete |
| 11 | 4B | Elective Topics II: Toolkits for Research (E7–E12, Research Practice appendix) | Complete |
| 12 | 5A | Introduction to Research I: Complexity, Randomness and Information (7 electives with research projects) | Complete |
| 13 | 5B | Introduction to Research II: Algorithms, Optimisation, Games and Topology (11 electives) | Complete |
| 14 | 5C | Introduction to Research III: Logic, Semantics and Verification (8 electives + Appendix B, Further Areas) | Complete |
| 15 | 6A | Frontiers I: Solved, How They Fell (22 problems) | Complete |
| 16 | 6B | Frontiers II: Still Open (29 problems) | Complete |

Every volume's title page says "of 16".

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
- This is a draft. Every unit was independently reviewed (by AI reviewers), but the series should have human
  expert readers before formal publication, especially the research-level parts of Books 3, 5 and 6.
- Status claims about open problems are dated "as of December 2026" and should be rechecked at
  publication. 2026 claims (for example the claimed proofs of the Unique Games Conjecture, of the
  Riemann hypothesis in Lean, and the refutations of ETH and SETH) are reported strictly as unrefereed claims.
- Some status notes rest on secondary sources, because the primary pages could not be reached on
  31 Dec 2026 (they say so in the text): e.g. Book 6A Ch 18 (Roberson conjectures, via MathWorld) and
  Book 6B Ch 29 (one preprint's title and date).
- Haskell versions differ by volume and are stated on each copyright page and in each file header
  (MicroHs in parts of Books 1B–3B, GHC 9.2.4 and 9.4.7 later).
- Book 2, Exercise 33.15(a) overlooks the eta-short term Lambda a. lambda f. f; Book 3
  Corollary 7.14(e) records the correction.
- A few chapters run one page over their planned length because of the December 2026 dated notes
  (Book 5 Ch 3, 11, 16, 36, 42; Book 6 Ch 9, 23, 41).

## Errata

None recorded as of December 2026. Corrections will be listed here, by volume and page.
