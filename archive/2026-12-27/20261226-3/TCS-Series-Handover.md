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

## 3a. Restructure decided 12 Dec 2026
- **New Book 5 = "Introduction to Research: Projects and Advanced Electives"** (title decided by Gaurav, 12 Dec). Content: advanced electives plus guided research projects, with companion solutions: worked solutions for the defined tasks, a model write-up for the open-ended part, a referee-style marking guide, and dated pointers to the literature. The electives: about 10 more electives in Book 4's format, built from the 23 promises in Books 1–3 that Book 4 didn't land (e.g. Kolmogorov complexity and pseudorandomness, quantum information, proof complexity and circuit lower bounds, Boolean function analysis, parameterised/fine-grained algorithms, HoTT/cubical types, substructural types and Iris, set theory and forcing, KAT/program algebra, SAT/SMT). Likely 2 volumes (5A/5B). Do NOT soften those promises; they land here.
- **Old Book 5 (Frontiers: 22 solved + 29 open problems) is now Book 6** (6A/6B). Its plan is in claude/book5-plan.md, and its trajectory cover is in claude/book5-cover.md; both now apply to Book 6.
- **Projects:** they are part of Book 5 (see above).
- **Series:** now 12 volumes (1A–6B). Book 4A/4B print "of 10" and need a rebuild for "of 12" when convenient.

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
- **Book 5** (/home/claude/book5; plan in claude/book5-research-plan.md): batches 0–4 delivered 14–19 Dec (5A complete: 535 pp, companion 457 pp); batch 5 (R7, R22: Ch 17–20) delivered 20 Dec; batch 6 (R8, R9: Ch 21–24) delivered 21 Dec; batch 7 (R12, R20: Ch 25–28) delivered 21 Dec; batch 8 (R23 Computational topology, Ch 29–30; R24 Algebraic complexity theory, Ch 31–32) delivered 22 Dec. 5B so far 676 pp, companion 568 pp. Book 5A rebuilt 22 Dec (Ch 3, Section 3.5 now has a dated VP ≠ VNP note).
- **Book 5 now has 26 electives (decided 19 Dec):** R24 Algebraic complexity theory (Ch 31–32), R25 Combinatorial optimisation and polyhedra (Ch 33–34), R26 Continuous optimisation for algorithms (Ch 35–36) added to 5B; 5C renumbered to Ch 37–52 (units.txt, electives, front matter, BRIEFS updated). 5B planned ~710 pp, 5C ~565 pp. 5B's subtitle 'Algorithms, Games and Topology' needs revising when 5B is finished. New batch plan: 6 R8+R9, 7 R12+R20, 8 R23+R24, 9 R25+R26 (5B complete), 10 R21+R14, 11 R13+R15, 12 R16+R17, 13 R18+R19, 14 Appendix B and front-matter re-check.
- **Project findings:** R4 (min max influence of balanced functions): m(1..6) = 1,2,2,4,6,10 settled; open n = 7–10. R5 (max RS list sizes): settled q ≤ 11 (k ≤ 3); open q = 13, 16, (11,4,5). R2 (max quantum/classical bias ratio of m×n XOR games): certified exactly for m ≤ n ≤ 6 (R(6,6) = √2); open: 7×7, 8×8, smallest n with ratio > √2 (between 7 and about 100). R10 (exact spectral gaps of hard-core Glauber dynamics on small tori and cubic graphs): tables computed; open: growth near the thresholds and whether n·gap decreases in fugacity (true on all 1,252 graphs up to 7 vertices; proved for complete graphs, C4, disjoint unions). Book-computed values sit in the companion, marked unpublished as of Dec 2026.
- **Status updates made in batch 3:** Ch 6 and Ch 11 cite Achlioptas–Vorobyev (arXiv:2612.21251, Dec 2026, unrefereed) claiming the exact k-SAT threshold for all k ≥ 3 (≈ 4.26678 for k = 3).
- **Batch 4 project findings:** R11 (exact minimax privacy–accuracy optima for small histograms): computed by exact LPs; the 0–1 packing bound fails on some graphs (7-vertex tree B_2, a defined task) but held on every histogram graph computed; open: is it always tight on histograms, plus ℓ1/ℓ2 optima for 3+ categories. R6 (minor obstructions of k-Vertex Cover = α-critical graphs without isolated vertices): k ≤ 7 counts known; for k = 8 the 11- and 16-vertex layers are settled (56; 32 by Andrásfai 1967); companion gives a book-computed lower bound c(8) ≥ 26,744 (27,920 verified graphs exist in the union of runs, not yet broken down by layer); open: layers 12–15 (Small's 2015 thesis may settle 12–13; unread).
- **Status updates in batch 4:** Alman–Vassilevska Williams (arXiv:2610.06783, Oct 2026, unrefereed) claim to refute APSP and 3SUM (Ch 16, Remark 16.5); US Commerce order DAO 216-26 (June 2026) bars noise infusion from Census products (Ch 14).
- **Batch 5 project findings:** R7 (optimal one-sided monotonicity testers on small cubes, exact LPs): several cases settled by short arguments (defined tasks); 'least violated edges at distance d is d' follows from Chakrabarty–Seshadhri 2013 + König; open: larger n, adaptive q ≥ 4. R22 (randomised 2-server on 3-point metrics, exact LPs over work-function states): (1,1,2) = 3/2 is a defined task; isosceles covered by Karlin et al. 1994; the 3-4-5 triangle's LP upper bound 1652/1069 equals Karlin et al.'s lower bound (companion only, conditional); open: non-isosceles triangles, 4-point spaces, whether every triangle is ≥ 3/2. All book-computed values in companions, marked unpublished as of Dec 2026.
- **Status updates in batch 5:** Coester–Koutsoupias–Zbysiński (arXiv:2609.15979, Sept 2026, unrefereed) claim the deterministic k-server conjecture (Ch 19); if it stands, Book 6, Ch 30 moves from 6B (open) to 6A (solved). Levin (arXiv:2609.20610) online set cover lower bound; bandit convex optimisation n^1.5 preprint (arXiv:2611.33531).
- **Batch 6 project findings:** R8 (exact LOCAL rounds to 3-colour oriented cycles): input-colour thresholds 3, 4, 7 known (Rorabaugh et al. 2018); b(3,4) = 235 computed for this book (companion only; closes the one-round gap in Rybicki–Suomela's C(n,3) bounds for n ≤ 65,536); identifiers: u(3,1) = 4 (defined task), u(3,2) = 6 (companion); open: u(3,3) ∈ [13, 84]. R9 (largest subset of the n×n grid with no three collinear, no four concyclic): g(2..11) = 3,5,6,8,10,12,14,15,17,19 computed for this book (g(10), g(11) by independent exhaustive searches; companion only); open: n ≥ 12, structure, shape of g.
- **Status updates in batch 6:** bipartite matching in NC claimed (ECCC TR26-100, July 2026, unrefereed; Ch 21; check what Books 2–3 say at the final rebuild); strongly polynomial LP claimed by OpenAI (GitHub preprint 24 Nov 2026; follow-up arXiv:2612.15390; MOSEK report; unrefereed; Ch 24; affects Book 6 Ch 33 and R26's brief); Erdős unit-distance conjecture disproved (OpenAI announcement 20 May 2026, Sawin arXiv:2605.20579 n^1.014, best exponent ≈1.048 by Dec; O(n^{4/3−δ}) upper bound presented at IAS 23 Nov 2026; unrefereed; Ch 23); Khoury–Schild randomised MIS lower bound preprint (arXiv:2610.18215; Ch 22).
- **Batch 7 project findings:** R12 (EFX on small instances): monotone m ≤ n+4 settled by Cui–Wang–Wei preprint (arXiv:2612.20620, 13 Dec 2026, unrefereed; Ch 25 has a dated note); open: four additive agents with ≥ 10 goods; book-computed EFX counts in companion. R20 (renaming in r rounds of immediate snapshots = chromatic number of conflict graphs): R(3,2)=5, R(4,2)=7, R(5,2)=9, R(3,3)=5, R(4,3)=7 computed for this book (companion only); open: 10 ≤ R(6,2) ≤ 14 (lower bound Attiya–Castañeda–Herlihy–Paz 2019; 14 by the book's TabuCol); deciding 10 would decide Kozlov's sb(6).
- **Status updates in batch 7:** EFX can fail for monotone valuations (Akrami et al. 2026, 3 agents 8 goods); core of approval committee elections non-empty (Becker–Greger–Peters 2026); MMS 7/9 (Huang–Zhou, arXiv:2511.13056); Ethereum Glamsterdam/ePBS on Hoodi testnet 15 Dec 2026; DISC 2026 approximate agreement on graphs (Rybicki–Verbitsky); Kemeny hard with three voters (two July 2026 preprints).
- **Batch 8 project findings:** R23 (max degree-1 total persistence of edge-by-edge flag filtrations of K_n; Beers–Botnan SoCG 2025 Conj. 34): M(4..9) = 1,5,16,37,74,134 computed (archive flag-persistence-research, Dec 2026, unrefereed, reports M = M_T for n ≤ 9 and a K_12 counterexample 520 > 519, both independently verified); open: n = 10, 11. Beers–Botnan's Conjecture 3 looks false (1,260 seven-vertex counterexamples under the wording seen only via a summary); not mentioned in the book; Gaurav to check the paper. R24 (product rank of e_{n,3} over GF(2)): values to n = 11 (= 5) and det_3 = 5 computed with DRAT-certified UNSAT proofs; e_{12,3} ≥ 5; open: n ≥ 12 and growth; companion only.
- **Status updates in batch 8:** VP ≠ VNP claimed by Anthropic and OpenAI (23 Nov 2026, Lean formalisations; not independently verified as of 17 Dec; Book 5 Ch 3 and Ch 32 dated notes; affects Book 6 Ch 49); ω ≤ 9/4 claimed by OpenAI Oct 2026 and reproved by Doğan–Lysikov–Sakabe–Walter (arXiv:2611.09716), lower bound claim unverified (Ch 31; check Ch 16 and Book 6 Ch 36); 3×3 matrix multiplication over GF(2) rank 23 (Tomar); determinantal complexity claims (Sheshadri, Ju, Kumar–Volk); universality conjecture for random persistence contested (Heo, arXiv:2610.08257). Also seen in passing: a Lean proof of the Riemann hypothesis announced by Alpöge, 20 Nov 2026 (outside TCS; note for Book 6 context only).
- **Batch 9 project findings (Book 5B complete, 23 Dec):** R25 (Chvátal rank of fractional stable-set polytopes of small graphs): r(K_n) = 1+⌊log₂(n−2)⌋ is in Chvátal 1975 (STAN-CS-75-505; report text not opened, values n = 5–8 checked); book-computed (companion only): no rank-4 graph on ≤ 7 vertices, edge additions that lower the rank (5 on 6 vertices, 101 on 7), the 5-cycle with two adjacent hubs has rank 3, 7-vertex rank counts 88/539/409/8; open: smallest rank-4 graph (8–10 vertices), all 8-vertex ranks, whether K_n has the largest rank, monotonicity. R26 (max Kemeny's constant of connected n-vertex graphs, barbell conjecture of Breen et al.): maxima for n ≤ 9 confirmed; n = 10 settled by an exhaustive search of 133,411,880 extensions (two independent programs): K_max(10) = 1999/66, attained only by the barbell B(3,3,4) (companion only; optional Task PR26.11 with B5PR26Ten.hs, ~10 min); open: n ≥ 11 and the conjecture.
- **Status updates in batch 9:** OpenAI's strongly polynomial LP claim and a Hirsch-type claim (Ch 35, dated, unrefereed); Edmonds' perfect matching polytope proved in full (Ch 33). 5B subtitle now 'Algorithms, Optimisation, Games and Topology' (title pages, copyright pages of 5A–5C, STYLE.md). refchk's two TYPE lines (lr11:218 Theorem 14.20; c36-part3:41 Theorem 35.23) are false positives: a theorem and an exercise share the number.
- **Batches 10 and 11 delivered 23 Dec** (Gaurav asked for both together). 5C so far: R21, R14, R13, R15 (Ch 37–44), 317 pp + 260 pp companion; refchk clean apart from the two known false positives.
- **Batch 10 findings:** R21 (straight-line complexity τ of integers and factorials): Markström's Fig. 2 marks τ′ 12 (n=20–22) and 14 (23–28) optimal, but OEIS A217031 (Dogon 2013; Siddiqui Zenodo 1 Dec 2026, unopened) has τ′(20!)=11, τ′(21..27!)=12; companion: 12 ≤ τ′(28!) ≤ 13 computed for this book; open: τ(20!) ∈ {13,14}, τ′(n!) for n ≥ 28, monotonicity of τ(n!). R14 (Laver tables): companion: π_773873(1)=27, π_763911(1)=29 (seed 2026 sample of 1,632 N), full scan to 150,000 finds none of 27, 29, 31, 33, 35, 37–40; open: least N for each value, Aguilera–Iannella Conjecture 2. Friedberg–Muchnik was already proved in Book 3's companion (Ex 3.29), so Ch 37 proves Sacks splitting, a low simple set and the minimal pair theorem.
- **Batch 11 findings:** R13 (2-WL refinement rounds): dimension ≤ 2 and round tables for n ≤ 9 (two independent codes); companion: WL2(10)=3 (one exhaustive run, plus 1/100 cross-check) and a 14-vertex graph with 4 rounds; open: least n with WL2(n) ≥ 4, now in [11,14]. R15 (max Zielonka calls): Z(1..5)=2,5,9,14,19; companion: Z*(5)=21 (any distinct priorities; four patterns), Z′(5)=19, Z(6) ≥ 31 at out-degree ≤ 2 (exhaustive), one-successor Z1(n) to n=9; open: Z(6), Z′(6), Z*(6), formula for Z1. Ch 44 proves Z(Gⁿ)=6·2ⁿ−5 for the Gazda–Willemse family.
- **Status updates in batches 10–11:** Hwang (Oct 2026, ResearchGate, unrefereed) claims Π¹₁ conservation of RT²₂ over BΣ⁰₂ (Ch 37); Woodin 2017 BSL §7: V = Ultimate-L implies CH (Ch 40); planar graphs WL dimension 2 (arXiv:2612.02788, Lean, unrefereed; Ch 41); OpenAI's strongly polynomial LP preprint (Nov 2026) also claims polynomial-time mean-payoff games via a fixed-point strategy search, hence parity games in P; Lean covers only the LP part; Comin arXiv:2612.09645 refines it (Ch 44; affects Book 6); van der Heijden arXiv:2511.03752 still v1; Place–Zeitoun dot-depth decidable to level 3 and 7/2 (arXiv:2612.08408; Ch 43).
- **Batch 12 delivered 24 Dec ~15:50** (R16, R17; 5C so far 559 pp / 448 pp companion, includes final Ch 49–52 of batch 13). Findings: R16 (two-generator one-relator HITs up to equivalence): six isomorphic-not-automorphic pairs at length ≤ 9 (one Tietze move each), companion: N(≤8)=59, N(9)=124, 325–328, 791–806, 2147–2186 for L = 10–12; open: N(10) onwards. R17 (precision of security type systems): exact census n ≤ 17 (enumeration and summaries: 125/3/13/25 kinds), companion: estimated limits T/P ≈ 0.8612, H/T ≈ 0.0503, A/T ≈ 0.0711, V/T → 0 (singularity ρ = 0.224736; existence of limits not proved); open part moved to a three-variable language (53,518 maps at size ≤ 13, roughly doubling). Ch 47's graded effect system was fixed (subeffecting unsound as first written).
- **Batch 13 delivered 26 Dec** (R18, R19; 5C now has all 8 electives, 603 pp + 513 pp companion). Ch 50's e-graph repair bug fixed (parents kept on merge; Thm 50.14 fact (P)). R18 (shortest regular expressions): N(1..17) (A211941 to 10), minimal-DFA counts 2, 24, 1028, 56014, R(2)=14, companion: 19 ≤ R(3) ≤ 38, 19 ≤ ℓ(L3) ≤ 21, 66 three-state languages at 18 and 34 at exactly 19 (696 settled / 332 open); open: R(3), the distribution. R19 (smallest CNF encodings of at-most-one): 2-CNF E₂(n)=3n−6 for n ≤ 7 fully certified (LRAT); no 14-clause n=7 / 17-clause n=8 encoding without auxiliaries; open: E(7), E(8), P(9), whether 3n−6 can be beaten for 5 ≤ n ≤ 8. B5PR19Cegis.hs now deletes its /tmp CNF and LRAT files after use (proofs reached ~7 GB). Restarts on 24–26 Dec repeatedly stopped agents; several could not be resumed and were re-created from the drafts.
- **Batch 14 delivered 26 Dec: BOOK 5 COMPLETE.** Appendix B (34 pp: X1 natural and unconventional computing 10, X2 combinatorics on words 8, X3 numerical and scientific algorithms 8, X4 history and philosophy of computation 8; companion 22 pp with drills, faded examples, solutions; code B5APB*.hs). Book 5C 640 pp + 538 pp companion; 5A 535 + 457; 5B 817 + 688. Companion chapter heading fixed in book5/tcsbook.sty (\companionchapter printed the number twice in the contents and running heads: "52 52 ..."); 5A/5B companions rebuilt.
- **Final-rebuild item (found 26 Dec):** the same doubled number ("Chapter 5. 5 Sets ...") is in the companions of Books 1A, 1B, 2, 3, 4: each tcsbook.sty has \chapter[#1\quad #2]{#2} in \companionchapter; change to \chapter{#2} (Book 2 is frozen: ask Gaurav).
- **Next:** Book 6 (Frontiers) setup batch: fresh status check of all 51 problems (several 2026 claims may move problems from 6B open to 6A solved: deterministic k-server, strongly polynomial LP and polynomial mean-payoff/parity games, VP ≠ VNP, UGC claim, APSP/3SUM refutation, ω ≤ 9/4, bipartite matching in NC, unit-distance), decide the 6A/6B layout, then 9 batches. Plan: claude/book5-plan.md (now Book 6), cover claude/book5-cover.md. Analysis volumes 1C–3C wait for Gaurav.
- **Order:** 5A = R1, R3, R4, R5, R2, R10, R11; 5B = R6, R7, R22, R8, R9, R12, R20, R23, R24, R25, R26 (complete, 817 / 688 pp); 5C = R21, R14, R13, R15 (done), R16, R17, R18, R19 + Appendix B. Two electives per batch.
- **Per batch:** prompts are generated from the templates writer-b5-*.txt and review-b5-*.txt, now kept in /home/claude/prompts (scratch files in /home/claude/prompts/scratch; the old /tmp scratchpad is retired).
  1. Four chapter writers, then four chapter reviewers.
  2. Per elective, one agent writes the lab, project and check-up; one reviewer checks all three.
  3. Build, refchk, deliver.
- **Book 5 sizes and cover:** chapters 20 pp (max 23), labs 8, projects 12, check-ups 6. Cover is deep teal with the sixth spiral turn; title pages say "VOL. 9–11 OF 13".
- **Analysis volumes (decided 19 Dec):** add 1C, 2C and 3C, about 450 pp in total, one analysis volume per level, so the series becomes 16 volumes. The plan is in claude/analysis-volumes-plan.md. Gaurav will say when to build them; do not start them before then.
- **Then Book 6** (Frontiers; plan claude/book5-plan.md; trajectory cover claude/book5-cover.md).
- **Final-rebuild check (found 23 Dec):** SWI-Prolog 11.1's set_random(seed(N)) gives the same sequence for every N (seeds 1, 2, 2026 identical). Printed outputs stay correct (programs were run), but any text claiming that another seed gives a different run is wrong. 10 files use it: book1b c25-bench.pl; book3 c20-workbench.pl, l05-scenarios.pl, l04-lp.pl; book5 lr13-consistency.pl, lr25-match.pl, c40-exercises.pl, lr14-posets.pl, pr11-graphs.pl, c33-workbench.pl. Check their texts (Book 2 is frozen; Book 1B and 3 at the final rebuild). STYLE.md updated.
- **Then a final series rebuild:** volume numbers "of 13", the Book 1 "emphFoundations" typo, a GHC/QuickCheck rerun for Books 1–3A, and Book 4's "Book 5, Ch n" pointers changed to "Book 6". Check Books 2–3 statements on bipartite matching in NC (claimed in NC, July 2026). Book 3, Section 26.7 needs a dated note that Alman–Vassilevska Williams (arXiv:2610.06783, Oct 2026, unrefereed) claim to refute the APSP and 3SUM hypotheses (Book 5, Remark 16.5 already says so). Also at the end (Gaurav, 18 Dec): a public code repository for readers (all books' code, README, run/test instructions); decide repo (TheoryOfCS public or separate) and code licence; put its URL in every volume's "How to use" and copyright page.
- **Open decision:** merge R20 + R23? Default is to keep them separate.
