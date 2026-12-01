# Critic pass on the round-20/21 text (2026-11-27)

Saved by the orchestrator, verbatim, from the hand-back of an AI critic agent (one agent, about 21 minutes). The agent was
asked to compare the new text about rounds 20 and 21 in README.md, the report and the research-log pieces (state of commit
d20792a) with the raw sources, and not to edit files. All items were acted on in commit c18eae6 (see the "비평과 개정"
bullet of the round-21 log entry and the paragraph "비평 이후의 수정" in report §7.11). This was a check of the *text*
against the sources; it was not a referee report on the proofs.

---

Proofreading report: new round-20/21 text vs. sources. Root for every path below: /home/user/Mathathon/sphere_packing_research/ (so `report/sec_post.tex` means /home/user/Mathathon/sphere_packing_research/report/sec_post.tex, etc.). No files were edited.

Overall: `report/sec_post.tex` and `report/log_r20_r21.md` follow the sources closely. Most real errors are in the compressed restatements (README, `sec_summary.tex`, `final_summary.md`, `sec_conclusion.tex`, abstract, `sec_p61.tex`). Since `final_summary.md` and `log_r20_r21.md` are embedded verbatim in `research_log.md` (and `app_log.tex`), fixes there must be propagated.

## Findings

1. **HIGH — two non-equivalent models conflated (c, d).**
   - Anchors:
     - `README.md` item 4: "…'그 ideal 의 모든 x≠0 에서 T_+T_- ≥ p(p-1)^2' 과 동치이고, 지수 p^{(p-3)/2} 인 부분격자 Z[ζ_4p] 위에서는 성립한다".
     - `report/sec_summary.tex` row C6: "지수 p^{(p-3)/2} 인 부분격자 Z[ζ_4p] 위에서는 (A) 성립".
     - `report/final_summary.md` A.12 (same wording) and B (G2): "유한 지수 부분격자 위에서만 완전하다".
     - `report/sec_conclusion.tex`: "증명된 것은 … 부분격자 Z[ζ_4p] 위에서의 성립뿐이다".
     - Vaguer versions: `report/main.tex` abstract (7), `report/sec_intro.tex` ("부등식 T_+T_-≥p(p-1)^2 으로 환원하고, 유한 지수 부분격자 위에서 증명"), `report/sec_leech.tex` status box.
   - What is wrong: the inequality T_+T_- ≥ p(p-1)^2 is (A') on the ideal A_p = P1^{(m+1)/2}P2^{-(m-1)/2} (model L_1). The sublattice Z[ζ_4p] of index p^{(p-3)/2} lives in the other model L_0 = P1^{-(3m-1)/2}P2^{-(m-1)/2}, where the condition is (A''): T_+T_- ≥ (p-1)^2.
   - Hand check: 1 ∉ A_p (v_{P1}(1) = 0 < (m+1)/2), and T_+(1)T_-(1) = (p-1)^2 < p(p-1)^2. So the README sentence is false as written.
   - Source: proof.md Theorem 5 ("Work in the model L_0 … contains O_L with index p^{2m-1}") and Theorem 3 ("I did not prove that (A') and (A'') are equivalent").
   - `sec_post.tex` Theorem 7.15(3) and the log bullet state it correctly ("L_0 의 … 부분격자"); the summaries contradict them.

2. **HIGH — "composite (p+1)/2 ⇒ mixing gives O(1) / vanishing gain" is claimed for all composite M (b, e).**
   - Anchors: `sec_post.tex` title of Prop. 7.21 "(p+1)/2 가 합성수이면 표현을 섞어도 이득이 사라진다" (\tagP); abstract (7) and `sec_intro.tex` "표현을 섞어도 이득이 O(1)"; `sec_conclusion.tex` "표현을 섞으면 이득이 O(1) 로 떨어진다"; `README.md` "표현을 어떻게 섞어도 이득이 O(1)".
   - Source support (notes.md §4.2, `out_composite_M.txt`):
     - Only M = ℓ1·ℓ2 with ℓ1 < ℓ2 is handled (exact for p = 29, 41, 109, 173, 281, 409, 1009).
     - For three or more prime factors the only data are prime-order-condition maxima 2.757 (p = 389) and 17.548 (p = 2729); the cyclic conditions were never applied there ("in the two-prime case").
     - M = ℓ² is not treated, yet the bold Chen-type conclusion says "소수 둘 이하의 곱".
     - "Mixing" means mixtures of odd discrete series only, plus a one-line remark on principal series / Steinberg.
   - The notes' own §0 verdict has the same overreach; the report inherits it. The body of Prop. 7.21(3) is correctly limited.
   - Related, same proposition: "이는 순환부분군 조건을 넣기 전의 값이다" suggests the 17.5 would drop; nothing was computed.

3. **HIGH (one-line fix) — `report/sec_p61.tex` conjecture: "랭크 24 는 p<8900 의 57개 소수 전부에서 … 위반이 없다".**
   - p = 37 is one of the 57 and is the violator (proof.md §8: "violators: [37]").
   - For the conjecture's range p ≥ 61 the count is 55 (57 minus 13 and 37).

4. **HIGH (one-line fix) — "gain > 2.4 only for Weil characters".**
   - Anchors: `report/sec_summary.tex` row C2′; `report/final_summary.md` A.13(ii).
   - `out_sl2_family.txt` line 2: "3 DS(4) 2 1 3.0" — SL_2(3) passes with gain 3.0.
   - notes §3 says so ("the remaining one is SL_2(3)"), as do `sec_post.tex` Prop. 7.20 and the log. The slip comes from notes §0.

5. **MEDIUM — "W_p ≅ (P1^{(m+1)/2}P2^{-(m-1)/2}, Tr/2p)" stated as an identification.**
   - Anchors: C5, abstract (7), README item 4, `final_summary.md` A.12.
   - Theorem 7.13 itself gives two unimodular lattices L_0, L_1 with "L_0≅L_1 은 증명되지 않았다". The Rounds 10–13 lattice is L_0, and only via step (v), which was not re-derived (proof.md Caveats).
   - Supported statement: (BS) may be tested on L_1 because R_U is constant on the family. The source verdict also writes "W_p ~ …", so this is inherited.

6. **MEDIUM — "0.055" contradicts "(p/72.9)^{4j}" on the same line.**
   - Anchors: `sec_post.tex` after Prop. 7.17 ("c≈0.055 p r^2"); log bullet 명제 5.1·5.2.
   - R_U ≤ (p r²/(π²e² c))^{4j} with π²e² = 72.93 gives the needed c = p r²/72.9 = 0.0137 p r². 0.055 = 4/72.9 corresponds to γ_n ~ n/(πe), not the n/(2πe) used for 72.9.
   - Inherited from proof.md Prop. 5.2, but Prop. 7.17 says "(ii) 의 산술은 저자가 확인".
   - Also, row C6's "증명은 저자가 손으로 재확인" covers the Hermite no-go, whereas `orchestrator_check/README.md` lists only "the arithmetic of Proposition 5.2(ii)" (not 5.1 or 5.2(i)).

7. **MEDIUM — wrong inequality direction "R_U ≤ e^4".**
   - Anchors: `sec_post.tex` after Prop. 7.21 "위반은 유계(R_U≤e^4)"; log 21회차 (i); `sec_conclusion.tex` "유계지만".
   - Source (notes §4.1; report Prop. 7.3(1)): R_U ≥ ((M-1)/(M-ℓ))^{4(M/ℓ-1)}, and that lower bound is ≤ e^4. Nothing bounds R_U from above.

8. **MEDIUM — cyclic-subgroup step is thinner than stated.**
   - Anchors: Prop. 7.21(3) "균등한 c 만 남아 G_T'=0 (… 격자 탐색과 단조성 논증)"; C2′ and A.13(iii) "(순환부분군 조건까지 넣으면 0)" under \tagP / [증명됨].
   - `out_composite_M_cyclic.txt`: six values of M only (3·5, 3·7, 5·11, 3·29, 7·11, 11·13). Five show "[] count 0"; only 5·11 shows the uniform point (1.0, 0.0). The uniform point lies on the 2000-step grid only when ℓ1 | 2000.
   - The "monotonicity argument in the comments" does not exist: `grep monoton` in R21 hits only notes.md.
   - C2′ and A.13(iii) do not mark this part as numerical.

9. **MEDIUM — headline stronger than the source verdict (b).**
   - Anchors: abstract (7) "약화되지 않음을 보였다"; `sec_leech.tex` box "약화되지 않으며"; `final_summary.md` A.13 bold title under "A. 확실한 결과" with [증명됨…]; `final_summary.md` B "더 약한 조건으로 바꿀 수 없다".
   - Source: "cannot be weakened inside the SL_2 family … No other family was found … evidence, not a classification".
   - `sec_post.tex` itself says "방법을 찾지 못했다". A.13 contains heuristic Claim E-dependent counts and numerics, and sits directly beside (G7).

10. **MEDIUM — `report/sec_p61.tex` "위 표의 식별은 모두 재현되었고".**
    - R20 code and logs contain only root counts, |s| multisets and norm-4 counts (jsonl keys: n_roots, roots_pairs_by_abs_s, norm4_pairs). There is no root-system or Niemeier identification (grep for D_4/Niemeier/component in `ideal_model.py`, `scan_exact.py`: nothing).
    - 144 roots fits D_4^6 and A_5^4D_4; 720 fits E_8^3 and D_16E_8. So N(D_4^6), N(E_8^3) are "consistent with", not re-identified.

11. **MEDIUM/LOW — hypotheses dropped in summaries (e).**
    - `sec_summary.tex` A7 and `final_summary.md` A.13(i) state Sylow-centrality without the standing hypothesis "all prime-order elements free or regular", and the order-4 statement without "Λ unimodular" (both present in Lemma 7.19).
    - `final_summary.md` C.9 and `sec_conclusion.tex`: "m 이 6 과 서로소"; notes §6.3 also need m odd and prime to 7·13.
    - `final_summary.md` C.8 lists p = 193 with the Y²=X⁹−X scan, and `sec_conclusion.tex` says "p≡1 mod 8 은 Q(ζ_8p) 모형". Source §7: both only for p ≡ 9 mod 16 (73, 313, 457); 193 ≡ 1 mod 16.

12. **LOW/MEDIUM — p = 29.**
    - Anchors: `sec_conclusion.tex` and `final_summary.md` (G2) "같은 꼴의 명제가 p=37 (과 p=29)에서 거짓", stated flatly.
    - Source §6: the in-model p = 29 check timed out; the claim "rests on Round 10".
    - Round 10's violator is in the L_0-type lattice, so it refutes (A'')/(BS), and (A') only if (A') ⇔ (A''), which is unproved. `sec_post.tex` and the log do attribute it to Round 10.

13. **LOW/MEDIUM — additions not in the sources.**
    - `sec_post.tex` Leech×C_3 bullet "(s=±2 에서는 정확히 경계, s=0 에서는 여유.)": the arithmetic for det(O_K' w) is right (1296, 1521), but that is a sublattice determinant, so it gives only R_U ≥ 1 resp. no conclusion.
    - Prop. 7.20 third bullet "작은 예외 q=3,5,7": the output shows no exceptions (q=3 → DS(4), q=7 → DS(8) are the Mersenne type; q=5 → HD is the Weil type). "이득≈2" is wrong for q=3 (3.0).
    - "2^{1+2a}_-.C_q (… 가환자가 작아 탈락)": an inference from notes §5.2, not stated there.

14. **LOW — Prop. 7.20 "완전한 분석 … q<2000 은 정확한 정수 연산으로 확인".**
    - `sl2_family.py` skips HD/HP for prime powers ("handled by hand in notes") and omits them for square q.
    - notes §3 gives a written reason only for HD; PS/HP/St/DS are one-line assertions.

15. **LOW — numbers and time.**
    - "약 83분" (`sec_post.tex`, log) vs "18:25–19:55 UTC" in the same documents (90 min) vs source "~90 min". proof.md mtime is 19:48:25 (= 83 min); 19:55 is the orchestrator's last check commit.
    - `sec_post.tex` "(M 이 소수였다면 2731)" compares the T'-gain 17.5 with a total gain (the output's total bound is 19.549).

16. **LOW — `sec_post.tex` / log "'위반 없음' 결론은 모두 랭크 40 이하이거나 버퍼가 200 인 다른 열거기".**
    - True only for rounds ≤ 19. The same section reports "위반 없음" at rank 56 and 72 from R20 (fp_enum / fp_enum_big).
    - The rank-72 logs have mtimes 19:29–19:45, after the 19:10 switch, consistent with proof.md.

17. **LOW — inherited or loose wording.**
    - "위반이 없는 모든 경우 … 강제된 12쌍에서만": false at p = 13 (k = 1: hits 26208, "19656 borderline pairs mod units"). Inherited from proof.md §6.
    - Log: "p<3750 에서의 근계" lacks "(p+1)/2 소수" (composite-type primes are omitted from the lists).
    - Log: "5회차의 … 경계 19656쌍": the source attributes 19656 to Round 10, "mod units".
    - Prop. 7.16: "(1−ζ)^{−D}Z[ζ_4p]" drops "∩ A_0".
    - "Leech 격자가 Q(ζ_52) 의 ideal 격자라는 알려진 사실": the source says "quoted from memory".
    - Obs. 7.22: "나머지는 (a) 에서 이미 탈락": `scan3.g` skips pairs with gain < 1 untested.
    - Log heading "((B)·(C) 는 (A) 에서 나오지 않는다)" omits "Hermite 형 부등식으로" (the body is correct).
    - "순환 시험" for the 25/117 counts: these are scan3's `strong` flag. `scan_out.txt`'s `cyclic_ok` is a different test (155 pass, including the gain-60/24/12/8 candidates).

18. **LOW — cross-references.**
    - `sec_post.tex` "§sec:leech 의 11회차 한계 ((p+3)/(4b√p))^2": no such formula in `sec_leech.tex` or the Round-11 log (only deg ≥ (p+3)/4), and b is never defined.
    - `sec_summary.tex` C3″ "(…; C6)": the scan is not in C6.

19. **NOTE — commit d20792a also touched three R20 source files** (`ideal_model.py`, `scan_exact.py`, `orchestrator_check/chk.py`; path-portability edits only, which I did not inspect for `scan_exact.py`). `chk.py` as committed loops only over (13,12), (37,12), so `out_p61_p277_p661.txt` is not reproducible without editing. README and `sec_files.tex` correctly say p = 13, 37.

## By category
- **(a) Numbers:** errors are items 3, 4, 6, 15; everything else recounted matched.
- **(b) Status:** no place calls round 20 or 21 refereed, and row tags match the sources except items 2, 6, 8, 9, 10. "독립 점검" in the summary rows omits that the lattice-construction code is the agent's (`sec_post.tex` says it).
- **(c) Mathematics:** items 1, 5, 7, 12.
- **(d) Contradictions:** items 1, 3, 4, 9, 16.
- **(e) Dropped limitations:** items 2, 8, 11, 17.

## Checked and found correct
- **GAP scan counts** (recounted from `scan3_lib.txt`): 181 admissible, 117 `strong`, 25 with `strong` and gain ≥ 1.9 (2+6+2+3+1+6+3+2). All 181 are Sylow-central; gains, degrees and free/regular primes in the table match; the gain formula holds on all rows; 2320/2313/7 tables; the listed excluded groups are absent from the output.
- **Order-4 exclusion** (my own GAP run): 2.(2^4:A5), twd5a, 2.2^4.2^4.S3, 2.U4(2)N2, 2(L2(7)x4).2 and Co3N2 all fail at order-4 classes with a regular square and nonzero trace. So "above 7.5 only SL_2(13)" rests on the proved order-4 statement, not on Claim E.
- **Prime lists** (recomputed): 34 primes < 2000; 35 pairs / 34 of Weil type; 85 = 57 + 28, both lists complete; N = 20/28/36 lists; root-system lists for p < 3750 (17/6/6); N(ν') values 7, 15/13, 55 and near-miss 12.
- **Theorem 7.13–7.15, re-derived by hand:** exponents, forms, index p^{(p-3)/2}, N(ν) = T_+T_-/(16p), T_± = 4Tr(x_+), AM–GM steps, thresholds p(p-1)² and (p-1)², bound r²p^{-1+1/r}, the equality case, |N(x)| < 1, and sanity values 1.63 / 3.27.
- **Round 21 mathematics, by hand:** G_T' formula, multiplicity S − c_λ, "free impossible / regular ⇔ uniform push-forward", Lemma 7.19(1)–(4) (the concavity step in (4) needs an endpoint check, but the conclusion holds), E_8/Hurwitz det 4 < 16, 729 < 1296 and 16/9.
- **Constants:** 15.17, 7.5, 11.6 n², 2.79 n², 15.2×, p/72.9.
- **Orchestrator check numbers** match `out_*.txt`.
- **Logistics:** 255 min; R21 file times 04:27–04:52; 143 pages; §7.10/§7.11, §2, §9, appendices A–G; proof.md 554 lines; all \ref labels resolve; README paths exist; fp_enum buffers 64 (R2, R8, R10/A) and 200 (R10/B, R12); the log pieces are embedded verbatim in `research_log.md`.

## Not checked
- GAP/CTblLib version and "2.L2(37), 2.L2(61) not in library" (my GAP calls timed out); the identity of the 7 skipped tables; a full re-run of `scan3.g` or `composite_M.py`.
- The proof of Theorem 1, Cor. 4.2 / Prop. 4.3, Remark 4.1; the t-circle scans.
- Claim E hand checks (orders 6, 15, ℓ²) and the mechanism examples.
- The Nebe and Bayer-Fluckiger citations.
- `app_log.tex`, `app_notes.tex` and the PDF rendering; README items 1–3 and 5 beyond the constants.
