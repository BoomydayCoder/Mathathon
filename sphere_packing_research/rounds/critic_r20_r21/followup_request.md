# Follow-up verification request (2026-11-27) — STOPPED, no result

Status: this second check was sent to the same critic agent right after commit c18eae6 (about 17:20 UTC on 2026-11-27).
The agent stopped on an API usage limit before returning anything; the stop was reported to the orchestrator on
2026-11-30. **No result was received, so the two new lemmas of round 21 (prime-power regularity, fibrewise regularity),
their corollary and the composite-(p+1)/2 proposition have had no independent check of their proofs.**

**How to re-run it in a later session.** Give the request below to a fresh independent agent, with these adjustments:

1. The request was addressed to the agent that wrote the first critic report. A new agent must first read that report:
   `rounds/critic_r20_r21/report.md` (findings 1-19).
2. Replace the absolute path `/home/user/Mathathon/sphere_packing_research` by the actual checkout path if it differs
   (in Claude Code cloud sessions the repository is normally cloned at `/home/user/Mathathon`).
3. Numbering: `report.md` uses the numbering of commit d20792a. Commit c18eae6 inserted a corollary, so d20792a's
   Prop. 7.20 ($SL_2(q)$ analysis) is now Prop. 7.21, Prop. 7.21 (composite $(p+1)/2$) is now Prop. 7.22, and
   Obs. 7.22 (GAP scan) is now Obs. 7.23; Lemma 7.19 is unchanged and the new Corollary is 7.20. The LaTeX labels
   (`lem:sylow`, `cor:tracezero`, `prop:sl2q`, `prop:composite`, `obs:gapscan`) locate them in `report/sec_post.tex`.
4. Part A compares d20792a with c18eae6, as the request says. Later commits (21a4ded and after) rewrote README.md and
   added report section 10 and appendix A; they did not change the round-21 mathematics.

The request as sent (verbatim):

---

Follow-up to your proofreading report on rounds 20/21: please verify the fixes and referee two new lemmas (budget 15 minutes, do not edit files).

Repo root: /home/user/Mathathon/sphere_packing_research . Your 19 findings were acted on in commit c18eae6 (`git diff d20792a c18eae6 --stat` and `git diff d20792a c18eae6 -- <file>` show the changes; README.md, report/sec_post.tex, report/log_r20_r21.md, report/final_summary.md, report/sec_summary.tex, report/sec_conclusion.tex, report/main.tex, report/sec_intro.tex, report/sec_leech.tex, report/sec_p61.tex, report/sec_files.tex, rounds/R21_weaker_conditions/notes.md, rounds/R21_weaker_conditions/scan4.g + scan4_lib.txt, rounds/R20_infinitely_many_stable/orchestrator_check/chk.py).

Part A (verification of fixes). For each of your items 1-19 say FIXED / PARTLY / NOT FIXED / NEW PROBLEM, with a quoted anchor when not fully fixed. Pay particular attention to: item 1 (L_0 vs L_1 in every summary sentence, including README, sec_summary C5/C6, final_summary A.12 and (G2), sec_conclusion, abstract (7), sec_intro, sec_leech box); item 2 and 8 (the composite case is now derived from new lemmas instead of the LP/grid computation - is any remaining sentence still broader than what is proved, e.g. about representations containing principal series, or M divisible by two prime squares?); item 6 (the constant is now stated as p r^2 gamma_{8j}^2/(16 j^2) >= p r^2/72.9 ~ 0.014 p r^2 - check); items 3, 4, 7, 10. Also check that nothing now contradicts the raw outputs (scan4_lib.txt: counts 181 / 117 / 25, `rigorous` vs `strong`, `unres`).

Part B (referee the new mathematics; this is the part that matters most). In rounds/R21_weaker_conditions/notes.md Section 2 (English) and report/sec_post.tex, Lemma `lem:sylow` items (3),(4) and Corollary `cor:tracezero` (Korean), under the standing hypothesis (U): Lambda a unimodular G-lattice in a rational representation V, n = dim V, with R_U <= 1 for U = ker f(g) and their complements, where R_U = (n/dim U)^{dim U} / det(Lambda cap U) and det(Lambda cap U) equals the glue index [Lambda : (Lambda cap U) + (Lambda cap U^perp)].
  L1 (used as input, from an earlier round): an element x of prime order l is free (no eigenvalue 1) or regular (V|<x> a multiple of the regular representation), and in the regular case the glue index of Fix(x) is exactly l^{n/l}.
  L4 (prime-power regularity): y of order l^i whose power of order l is regular => V|<y> is a multiple of the regular representation.
  L5 (fibrewise regularity): x regular of prime order l, h commuting with x of order prime to l => the eigenspaces of x are pairwise isomorphic <h>-modules, hence tau(x^a h^b) = 0 when x^a != 1.
  Corollary: tau(g) = 0 if some prime l divides ord(g) exactly once with regular power of order l, or ord(g) is a prime power with regular power of order l.
  Proposition (notes Section 4.2 / `prop:composite`): for SL_2(p), p = 1 mod 4, M = (p+1)/2 composite and not divisible by the squares of two distinct primes, and any faithful rational representation V with a lattice satisfying (U): chi_V = 0 on the non-split torus minus {+-1}; for sums of odd discrete series the gain is <= 1 + (p+1)/(p-1).
Try to break each proof: check every step (the Galois-conjugacy claim for extensions of characters in L4; the bounds glue <= |det(1-y | U^perp)| and glue <= |det(Phi_l(y) | U'^perp)| and their evaluation; the concavity/endpoint argument; in L5 the identifications of the glue group with Lambda_U / l Lambda_U and with M'/(1-zeta)M', their h-equivariance, the Brauer-character step, the Galois step; in the Proposition the claim that every irreducible constituent of every faithful rational representation, restricted to T', contains a character trivial on an element of prime order l | M, and the case analysis on ord(b), including the use of x = -1). Test on small cases if you can (e.g. cyclic groups acting on Z[C_m], or character data from scan4_lib.txt / GAP). State for each of L4, L5, Corollary, Proposition: CORRECT / CORRECT MODULO (what) / GAP (where) / WRONG (counterexample).

Return a numbered list for Part A and a verdict per statement for Part B, then what you could not check.
