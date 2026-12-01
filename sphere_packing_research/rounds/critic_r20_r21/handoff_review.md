# Review of the handoff documents (2026-12-01)

Saved by the orchestrator, verbatim, from the hand-back of an independent AI proofreading agent (about 18 minutes). The
agent was asked to compare the new README.md, report section 10 (Q&A) and report appendix A (handoff notes) of commit
21a4ded with the rest of the record and not to edit files. All 23 findings were acted on in the commit that follows
21a4ded/8008fed (README rewritten again; report §10 and appendix A corrected; §9 and the log's closing summary now list the
verification debt first; the stopped follow-up request got re-run instructions; this file added). Like the earlier critic
pass, this was a check of the *text* against the sources, not a referee report on the proofs.

---

## Proofreading report on commit 21a4ded (README.md and PDF §10 / appendix A)

I edited nothing in the repo; the working tree is still clean. Since my review began, one more commit landed on the branch: 8008fed (02:27 UTC, "left-align the handoff tables"). It only changes table layout in app_handoff.tex plus the PDF and does not affect anything below. Line numbers refer to the current files.

### Findings

**1. HIGH: `report/sec_qa.tex` l.82, §10.4 item 3, the 갱신(21회차) sentence "자유 작용인 $SL_2(3)$, $SL_2(5)$ 에는 6회차의 틀이 그대로 적용된다".**
- The item is about $SL_2(3)\times C_m$ and $SL_2(5)\times C_m$. For those groups the record says the round-6 result does **not** apply as it stands:
  - The proved Theorem C′ covers only $D_\mathbb R\cong\mathbb K^s$, i.e. "D = Q, a cyclotomic field, or a totally definite quaternion algebra" (`rounds/R6_quaternionic/proof_revised.md` l.7 and l.53).
  - A product with $C_m$ ($m\ge3$) gives $M_2(\mathbb C)$ blocks at infinity. That is the matrix-block §7, which is un-refereed (summary table B3 is [조건부](미심사)).
  - Letting $m$ vary is an "[Unverified remark, NOT part of the theorems]" (proof_revised.md l.263).
- The same paragraph says "필요한 것: 6회차 정리의 행렬 블록 확장(미심사)의 검증", so it contradicts itself.
- No source contains this sentence (R21 notes §6 does not have it).
- If it means $SL_2(3)$ and $SL_2(5)$ alone, it is true but irrelevant here. Either way it should be reworded: no stability problem arises, but the un-refereed §7 and an $m$-uniform version are still needed.

**2. MEDIUM: timeline in README l.65–66 and app_handoff.tex l.23–24.**
- They give "11-25 17:39–19:55 | 20회차" and "11-27 03:50–04:52 | 21회차".
- The record says round 20 ran 18:25–19:55: research_log.md l.443, proof.md l.3, log_footer, final_summary, sec_intro, and the c18eae6 README all agree.
- The record says round 21 ran "04:25–04:55 UTC 경" (log l.473). The critic report gives R21 file times 04:27–04:52.
- 17:38 and 03:50 are the request times (App A.3). Nothing in the repo records work between 17:39–18:25 or 03:50–04:25.

**3. MEDIUM: the verification caveat is too broad and both verification tables are incomplete.**
- README l.13 and App A.1 say every "증명됨" except rounds 20–21 had an AI referee. Both tables (README §5, App A.5) give the same picture.
- sec_intro §1.5 lists items from rounds 0–19 that had no AI review:
  - the literature checks of rounds 1 and 14;
  - the revised §7 of round 6;
  - the round-11 T2 derivations (명제 7.3(4) is tagged [증명됨] with "별도 심사 없음", sec_leech.tex l.31);
  - the round-13 scans for p = 397, 421, 613, 661, 733, 757 and p = 541 rank 40.
- The 19회차 덧붙임 "(BS) 둘째 조건 자동" is also [증명됨] and was never refereed.
- None of these appear in either table. App A.5 even gives "비자유 작용의 기준 … | AI 심사 | 남은 점검 ---", while summary table A3 rates the criterion [증명됨·인용 정리 전제] with "증명은 스케치 + 수치 검산".

**4. MEDIUM: a missing caveat on the p = 61 payoff.**
- README l.30, §6.2, App A.6 item 2 and §10.3 say "성공하면 조건부로 ≈11.6 n²".
- p = 61 has class number > 1, so it needs Theorem E′ (AI-reviewed only) plus maximality of $\mathcal O(W_{61})$. That maximality rests only on the round-10 builder's report (sec_conclusion §9.3 item 1; summary B5; final_summary A.4; the round-19 log says "확인하지 않음").
- The maximality dependence appears nowhere in README or App A, including the task lists (sec_conclusion 2(iii) has "$\mathcal O(W_p)$ 의 극대성 확인").

**5. MEDIUM: an open task is missing from README §6 and App A.6.**
- The closing summary C.3 (research_log.md l.556) lists: the law deciding whether $L_{24}(p)$ is Leech or Niemeier (p = 13, 277, …: Leech; 37, 157: $D_4^6$; 61: $E_8^3$; 397, 613: 720 roots), and a proof of $N(q')\ge9$ for $p\ge61$.
- Also missing: sec_conclusion 1(i), independent reproduction of the round-12 floating-point Γ search.
- Every other item of C.1–C.10 is in the handoff lists.

**6. MEDIUM: re-running the stopped review "그대로" (README l.28–29 and l.158, App A.6(1a), sec_files) will not work verbatim.**
- `followup_request.md` is addressed to the same agent ("your proofreading report", "your items 1-19"). It never says the 19 items are in `rounds/critic_r20_r21/report.md`.
- It hard-codes `/home/user/Mathathon/sphere_packing_research`.
- report.md uses the d20792a numbering: its Prop. 7.20, 7.21 and Obs. 7.22 are now 7.21, 7.22 and 7.23.
- Its header claims "files have changed only by additions". In fact the README was rewritten and the title changed (most of the 116 deleted lines are in README).

**7. MEDIUM: §10 brings back an overstatement the record had already corrected.**
- sec_qa l.97 says "$R_U>1$ 이면 … 공을 비울 수 없다"; l.18 says "…비워야 할 공을 채운다".
- The record's round-5 correction (iii): tensor instability is an obstruction to the first-moment method, not a proof that the family has no dense lattice (a deterministic contradiction needs $R_U>4^{\dim U}$).
- Fix: add "1차 모멘트 논증으로는".

**8. MEDIUM: the App H intro is now stale.**
- main.tex l.64 says "맨 끝의 세 항목은 기록 종료 후의 20·21회차 것으로(…)".
- This commit appended H.28 (the critic report) and H.29 (the stopped request) after those three. The post-record, unreviewed items are now H.25–H.29.

**9. MEDIUM/LOW: the "남은 점검" lists for rounds 20–21 are incomplete (README §5, App A.5).**
- Round 20 omits 명제 7.16 (prop:poly). The author explicitly did not check it (sec_post l.82: "점검하지 않은 것: … 명제 poly …").
- Round 21 omits 명제 7.21 (the $SL_2(q)$ analysis, [증명됨] with no formal review). Critic items 13–14 note that most character types there rest on one-line assertions.
- Round 21 also omits Lemma 7.19(1)(2), which only the text critic checked by hand.

**10. MEDIUM/LOW: the referee-report pointer is wrong for most early rounds.**
- README l.154 says "각 회차의 심사 보고는 `rounds/*/referee*.md`"; the rule at l.185 uses the same pattern.
- That pattern matches only R14, R15, R16, R17 and R19.
- Rounds 3, 4, 5, 7 and 10 keep their reports in `referee/` sub-folders, and round 6 in `referee1/` and `referee2/` (about 100 files in total). Round 18's report is `R18_integration/report.md`.

**11. LOW/MEDIUM: README l.10–11 overstates what the PDF contains.**
- It says the PDF holds "모든 정리·증명·계산·연구 로그 전문". The PDF has the full log and 29 selected notes.
- Not included: the R1 literature notes, the R2, R4-numerics, R8 and R9 notes, the referee notes of rounds 3, 5, 7 and 10, and the R6 referee reports.
- "부록 A 는 이 README 와 같은 내용" is also not quite true: A.5 has four rows that README §5 lacks, and A.9 has four caveats that README §8 lacks.

**12. LOW/MEDIUM: priorities disagree across the places a reader is sent.**
- README §6 and A.6 put verification debt first and p = 61 second.
- PDF §9.3 (not updated in this commit) starts with p = 61 and does not mention the stopped review.
- The log's "C … (우선순위)" puts the new "최우선" item at position 10.

**13. LOW/MEDIUM: the README reproduction command at l.213 has side effects.**
- `scan.py` writes `scan_results.json` into the working directory, overwriting the tracked file (which currently holds the p = 757 results).
- It imports `proto.py`, which hard-codes `sys.path.insert(0,'/home/user/Mathathon/sphere_packing_research/rounds/R2_voronoi_descent')`, so it fails in any other checkout path. About 20 scripts in `rounds/` hard-code `/home/user/Mathathon`.
- Neither point is in README §8 or A.9.

**14. LOW: an interpretive point is missing.**
- §0 and §3.2 list "infinitely many p with (p+1)/2 prime" as an unproved requirement.
- They leave out the record's view: such primes are not rare (34 below 2000; Hardy–Littlewood predicts it), so the real bottleneck is (BS) (final_summary B, last bullet; sec_post).

**15. LOW: a formal conjecture is missing.**
- sec_p61 has the [추측] "(p+1)/2 소수, p≡5 mod 8, p≥61 ⇒ $W_p$ 벡터 수준 경계 안정".
- It is the only one of the three report conjectures that is absent from README and App A; the other two appear as G3 and G4.

**16. LOW: hypotheses dropped in the round-21 summaries.**
- README l.107 says "보조정리 ⇒ 이득은 완전히 자유로운 원소만 운반". The case the corollary does not cover is only [휴리스틱] (sec_post l.107).
- README l.25 ("약화할 수 없음을 보였다") and App A.1 drop three qualifiers that the abstract keeps: unimodular lattices only, the two-prime-squares exception, and no formal review.

**17. LOW: §10.3 l.57 gives a false either/or.**
- "이 족이 결국 실패하거나 그 추측이 틀리거나 둘 중 하나다" leaves out failure of (H2)/(H3), or finiteness of such primes.
- §10.7 and 명제 7.10 state it correctly.

**18. LOW: status label for the stability criterion.**
- README l.79 marks "판정 기준" as [증명됨]. Summary table A3 gives [증명됨·인용 정리 전제] with "스케치 + 수치 검산".
- README follows final_summary A.2, so this is an inherited inconsistency.

**19. LOW: two loose phrases in App A.1.**
- l.6 "극대 order 에 대한 틀 정리(정리 7.11, 정리 E′)": Theorem E assumes class number 1 (h1), not maximality.
- l.7 "차수 개선의 유일한 후보" drops "조사 범위에서".

**20. LOW: sec_qa l.18 understates the degree condition.**
- It says "특히 $v=0$ 이면 모든 사상의 차수가 … 이상이어야".
- 정리 7.4 says deg ≥ (p−1)/2 for every non-constant φ, regardless of v.

**21. LOW: unsourced facts and a novelty wording.**
- §10 adds facts not in the record and not tagged "from memory": the 72-dimensional extremal lattice with minimum 8, three URLs, and the Elkies attribution.
- README l.126 "새로 한 것은 …" reads as a novelty claim. The record only supports "선행 연구를 찾지 못함(초록 검색 수준)".

**22. LOW: two small accuracy points in README.**
- "PDF 명제 7.10" (l.114) sits in §7.8, while "§7.10" elsewhere means round 20; a section pointer would avoid confusion.
- l.100 "근을 5개 소수에서 독립 점검" omits that the check reused the agent's lattice-construction code.

**23. LOW: font package.**
- The apt line has no DejaVu package, but the notes appendix uses DejaVu Sans Mono (preamble l.58). In this container the font comes from fonts-dejavu-core/-mono, which were already installed.

### Checked and found correct
- **PDF numbers (main.aux, main.toc):** every number README and App A cite exists:
  - sections §2, §7.10, §7.11, §9, §10 (10.1–10.7) and appendices A–H;
  - theorems and propositions 명제 7.10, 정리 7.11, 7.12, 7.13, 7.15, 7.17, 7.18, 보조정리 7.19, 따름정리 7.20, 명제 7.21, 7.22, 7.23, 정리 6.2, 보조정리 5.7, 8.7.
  - The 156-page PDF has no unresolved references, and main.pdf is identical to sphere_packing_report.pdf.
- **Commits:** all hashes and times in the timeline match `git log`; c18eae6 is the parent of 21a4ded.
- **Constants and counts:** all match the record:
  - 91/(12e) ≈ 2.79, 15.2×, 11.6 (p = 61), 29 (p = 157), 63×, about 4×;
  - (9/7)⁴, 63 < 81, 7/9, 1638, 2313/181/117/25, 85 primes;
  - $p^{(p-3)/2}$, $r^2p^{-1+1/r}$, 72.9;
  - the p ≡ 9 mod 16 list, the degree-19 map for p = 37, k > r, $D_k$ ≈ 4k², the 10-minute limit on each round-19 review.
- **Other content:** model formulas for L₀/L₁ and status labels for rounds 20–21 match sec_post and the summary table. The Suzuki and $SL_2(p^f)$ exclusions are [H] in sec_leech. The stopped review and its 11-30 notification are stated the same way everywhere.
- **Paths and tools:** every path named in README and App A exists. The fp_enum buffer sizes are as stated (64; 1024 in fp_enum_big; 200 in lat.c). The build pipeline described matches build.sh, finalize.sh, assemble_log.py and build_notes.sh.
- **Environment versions:** all exactly as stated — TeX Live 2023, pandoc 3.1.3, GAP 4.12.1, Python 3.13, numpy 2.5, scipy 1.18, sympy 1.14, matplotlib 3.11. The listed apt packages are installed, `gap-small-groups` has no candidate, and the scans only load ctbllib.
- **Reproduction commands (all run on scratch copies):**
  - `scan.py 37` gives min Γ/θ = 0.777778.
  - `chk.py 13` gives a rank-24 lattice with no roots (Leech).
  - `sl2_family.py` and `composite_M.py` reproduce their committed outputs exactly.
  - `gap -q -b scan4.g` reproduces scan4_lib.txt byte for byte in 288 s.

### Not checked
- Times that only the chat can confirm: Q&A at 17:05–17:37, the 17:38 request, the UROP discussion on 11-30 at 18:51–18:54, and 12-01 at 02:09–02:12.
- The §10.2 URLs and the literature attributions.
- The PDF's visual layout beyond text extraction.
- Whether the apt list works in a fresh container.
- `scan.py 61`.
- The mathematics itself.
