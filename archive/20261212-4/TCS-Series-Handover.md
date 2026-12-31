# Handover: "Theory of Computer Science: From First Principles"

Author: Gaurav Verma. Handover written 10 December 2026 for another Claude instance (or a person) to continue the work.

## 1. What this is
A 10-volume textbook series. It takes a reader from no background to readiness for a PhD in theoretical computer science, and also works as a refresher and reference. Gaurav completed an MCA in 2003 and wants to revisit the theory and apply for a PhD. Source material is his own maths book collection (C:\Users\gaura\books-main\Math). Each volume has a companion **Workbook and Solutions Manual**, with drills, faded examples, full solutions to every exercise, and a self-test and review for each part.

| Vol | Book | Title | Status |
|---|---|---|---|
| 1 | 1A | Foundations I | Complete |
| 2 | 1B | Foundations II | Complete |
| 3 | 2A | Limits I: Logic, Algebra, Machines and Computability | Complete |
| 4 | 2B | Limits II: Complexity, Calculi and Systems | Complete |
| 5 | 3A | Structure I: Logic, Types and Complexity (623 pp + 619 pp companion) | Complete |
| 6 | 3B | Structure II: Algorithms, Games and Systems (623 + 614) | Complete |
| 7 | 4A | Elective Topics I: Toolkits for Research (E1–E6; 385 pp + 346 pp companion) | Complete |
| 8 | 4B | Elective Topics II (E7–E12 + Research Practice appendix; 414 pp + 336 pp companion) | Complete |
| 9 | 5A | Frontiers I: Solved, How They Fell (22 problems) | Planned |
| 10 | 5B | Frontiers II: Still Open, Who Is Working on It (29 problems) | Planned |

## 2. Rules Gaurav set (binding)
- Never copy text from copyrighted books. Cite sources.
- Every topic is taught from first principles, with examples, exercises and full solutions.
- Programming is taught inside the books (not in separate volumes): Lisp/Racket, Prolog and Haskell from Book 1, Lean from Book 3, Erlang for distributed code, SQL via SQLite. **No Python in reader-facing text.**
- Every code listing shown must actually have been run, and its output must be real.
- Every theorem is proved, unless it is explicitly flagged "stated without proof", with a reference.
- Claims about open problems and recent results are checked on the web and dated "as of 2026".
- Build in batches, one batch at a time, **only when Gaurav asks**. Smaller batches spread token usage; he is on the USD 200 Claude plan and watches token use.
- Book 2 is final ("Book 2 is fine as is"); do not change it unless asked.
- This project is **only** for the theory of CS books. EA Explorer and other work do not belong here.
- **Delivery (from 10 Dec 2026, always):** write everything to C:\Users\gaura\Github\TheoryOfCS (a git repo):
  - the current files go in its "Book 1" to "Book 4" folders and at its root (TCS-Books-All zip, README-Series.md, this handover);
  - each session's content also goes in a new dated folder named YYYYMMDD-n (e.g. 20261210-2), with n one higher than the last folder for that date.
- Earlier deliveries also went to C:\Users\gaura\books-main\Math\.

## 3. Decisions taken over time
- Book 1 is split into 1A/1B and Book 2 into 2A/2B. Lambda calculus and type theory are separate topics. Statistics and database theory are included, the latter in detail. Abstract algebra gets its own section in Book 1.
- Game theory and scenario planning appear in every book from Book 2 onwards. Monte Carlo simulation is an appendix in Book 2B and is expanded in Book 3.
- Book 3 teaches Lean as its proof assistant and includes a "Reading Research Papers" appendix.
- Book 4 is a menu of 12 independent electives (E11 and E12 tie the series to Gaurav's enterprise-architecture work), plus a Research Practice appendix.
- Book 5 has one chapter per problem, ordered simplest to hardest, each tagged L1 Accessible, L2 Intermediate, L3 Advanced or L4 Research. 5A covers solved problems, 5B open ones.
- Book 5 cover (decided 10 Dec 2026): the series covers show a spiral with one turn per volume. On Book 5 the curve leaves the spiral along its tangent and becomes an open trajectory. On 5A it ends in a dot; on 5B it runs off the page. Details are in the project doc claude/book5-cover.md.
- Book 4 was split (12 Dec 2026) into 4A (E1–E6, Chapters 1–12) and 4B (E7–E12 and Appendix A, Chapters 13–24), so the series is now 10 volumes. 4B reads 4A's labels via xr-hyper. Books 1–3 still print "of 9" (not rebuilt).

## 4. Book 4 plan and status
Each elective has a one-page Starting point (prerequisites from Books 1–3), two chapters of about 20 pp, a lab of about 8 pp, and a check-up of about 6 pp in the companion. The check-up is a prerequisite self-test.

| Elective | Chapters | Status |
|---|---|---|
| E1 Semantics II | 1 Scott's models of λ-calculus; 2 Abstract interpretation; Lab E1 | Done, delivered |
| E2 Advanced Types and Termination | 3 Subtyping and constraint-based inference; 4 Ordinals, size-change, sized types; Lab E2 | Done, delivered |
| E3 Natural-Language Processing | 5 DCGs and unification grammars; 6 Probabilistic grammars and HMMs; Lab E3 | Done, delivered |
| E4 Probabilistic Machine Learning | 7 Latent-variable models, EM and MCMC; 8 Reinforcement learning; Lab E4 | Done, delivered |
| E5 Spectral Methods | 9 Algorithms by eigenvalues; 10 Random walks and electrical networks; Lab E5 | Done, delivered |
| E6 Strings and Bioinformatics | 11 Suffix trees, suffix arrays, BWT; 12 Alignment and phylogenetics; Lab E6 | Done, delivered |
| E7 Storage Engines and Distributed Data | 13, 14, Lab E7 | Done, delivered |
| E8 Applied Cryptography | 15, 16, Lab E8 | Done, delivered |
| E9 Combinatorial and Evolutionary Games | 17, 18, Lab E9 | Done, delivered |
| E10 Strategic Foresight | 19, 20, Lab E10 | Done, delivered |
| E11 Formal Methods for System and Architecture Modelling | 21, 22, Lab E11 | Done, delivered |
| E12 Data Platforms | 23, 24, Lab E12 | Done, delivered |
| Appendix: Research Practice | about 30 pp | Done, delivered (28 pp) |

Batch 2 notes: MCMC moved from Ch 8 to Ch 7. E6 depends on E3, because Ch 12 reuses Ch 6's HMM algorithms by citation.

**Delivered so far:**
- Book4-Electives-E1-E3.pdf (215 pp) and Book4-Companion-E1-E3.pdf (202 pp), with the code and LaTeX zips.
- Backup of all batch 2 work: Book4-WIP-batch2-source.zip, in C:\Users\gaura\books-main\Math\Book4\.

## 5. Book 5 plan (9 batches, ~810 pp)
- 5A, Ch 1–22: Entscheidungsproblem, four colour, Robbins, Pythagorean triples and Schur 5, BB(5), Hilbert 10, Erdős discrepancy, Keller dim 7, PRIMES in P, cap set, sensitivity, O(n log n) multiplication, randomised k-server, parity games quasi-poly, SL=L, IP=PSPACE, Nash PPAD, GI quasi-poly, CSP dichotomy, PCP, 2-to-2, MIP*=RE.
- 5B, Ch 23–51: BB(6), sorting comparisons, sorting networks, Scholz, R(5,5), dynamic optimality, bag containment of CQs, deterministic k-server, sunflower, parity games in P, strongly polynomial LP, factoring, GI in P, ω, fine-grained complexity, Byzantine communication, L vs P vs PSPACE, P vs BPP, one-way functions, weak vs strong normalisation, a logic for P, matrix rigidity, log-rank, P vs NP, NP vs coNP, circuit lower bounds, VP vs VNP, UGC, quantum vs classical.
- Batches: 1 = Ch 1–8; 2 = 9–14; 3 = 15–19; 4 = 20–22 plus 5A front matter; 5 = 23–30; 6 = 31–36; 7 = 37–42; 8 = 43–47; 9 = 48–51 plus 5B front matter.
- Full plan: project doc claude/book5-plan.md.

## 6. Open decisions for Gaurav
1. **23 unlanded promises.** Books 1–3 promise topics "for Book 4" that no planned elective covers. Examples: forcing, Kolmogorov complexity, HoTT, Toda's theorem, circuit and proof complexity, parameterised complexity, Iris, the algebraic CSP method, quantum information. Suggested fix: point those with a Book 5 chapter there, and soften the rest in the earlier book at its next rebuild. The full register is in book4/BRIEFS.md.
2. **"emphFoundations" typo.** It appears on the Book 1A and 1B copyright pages. The source is fixed, but the PDFs have not been rebuilt.

## 7. How the work is done (workflow)
For each batch:
1. A setup agent writes full briefs (in BRIEFS.md) and checks what earlier books already cover, so nothing is repeated. Citations to earlier books use exact printed numbers.
2. Chapter writers run in parallel, one per unit, following STYLE.md.
3. Each unit gets an independent reviewer, following REVIEW.md, who checks proofs, recomputes numbers, reruns code and checks claims on the web.
4. Labs and check-ups are written after their chapters are reviewed, then reviewed themselves.
5. Run build-book.sh, then the citation checker tools/refchk.py, then deliver: PDFs, code zip, LaTeX zip, TCS-Books-All.zip, README-Series.md, and the status doc in the project.

Tools in the workspace: GHC 9.2.4 with QuickCheck, SWI-Prolog 11.1, Racket 9 (minimal), Lean 4.25.0 core, Erlang/OTP 28, SQLite 3.53.1 and pdflatex.

## 8. Where things live
- **Main folder:** C:\Users\gaura\Github\TheoryOfCS: "Book 1" to "Book 4" folders, dated session folders, TCS-Books-All-20261210.zip (latest; the older TCS-Books-All.zip at the root can be deleted), README-Series.md and this handover.
- **Claude project "Maths for CS"** docs:
  - claude/book1b-status.md, book2-status.md, book3-plan.md, book3-status.md, book4-plan.md, book4-status.md, book5-plan.md, book5-cover.md.
  - book4-status.md has the exact resume steps.
- **Gaurav's computer:** C:\Users\gaura\books-main\Math\, holding Book1A, Book1B, Book2, Book3 and Book4 folders, TCS-Books-All.zip and README-Series.md. Each book folder has its PDFs, a code zip and a LaTeX source zip, from which everything can be rebuilt.

## 9. To resume (next step when Gaurav says so)
Book 4 is complete. Next is **Book 5A, batch 1**: Ch 1–8 (Entscheidungsproblem, four colour theorem, Robbins, Pythagorean triples and Schur 5, BB(5), Hilbert's 10th, Erdős discrepancy, Keller dimension 7).

It starts with a setup step:
- create /home/claude/book5 from book4's infrastructure;
- set the volume numbers: 5A is VOL. 9 OF 10, 5B is VOL. 10 OF 10;
- build the trajectory cover (claude/book5-cover.md), and check it by rendering;
- add the L1–L4 level tags;
- write the briefs, checking every status claim on the web;
- settle the 23 unlanded Book 4 promises (suggestion: point them to the matching Book 5 chapter, or soften them);
- note that the Book 4 Appendix A points to Book 5 Ch 26 (Scholz) and does not pre-empt it.

Then run fewer agents per batch:
- chapter writers in parallel, one independent reviewer per chapter;
- self-tests and reviews per level group;
- build and deliver.

Gaurav wants 2 electives (or about 4–5 Book 5 chapters) per batch where possible, with fewer agents.

Known items:
- 12 elective check-ups are 7 pp (target 6).
- Chapter 7 has no figures.
- Book 1A and 1B copyright pages show "emphFoundations".
