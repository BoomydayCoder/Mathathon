# Improving Lower Bounds for Lattice Sphere Packing

**고차원 격자 구 채우기 하한의 개선 — 연구 기록과 인계 문서** (UROP 가제; 2026-12-02 기준)

Klartag (2025, arXiv:2504.05042)의 하한 $\delta_n\ge c\,n^2\,2^{-n}$ 과 후속 결과 $c\,n^2\log\log n\cdot2^{-n}$
(Abuya–Gargava–Zhao arXiv:2606.05105, Gargava–Gröbner–Simkin arXiv:2610.12619)을 개선하려 한 연구의 기록이다.
이 README 와 [`sphere_packing_report.pdf`](sphere_packing_report.pdf) 두 파일로 모든 진행 상황을 알 수 있다. README 는 요약과
이어 가는 방법이고, PDF 는 정리·증명·계산·연구 로그 전문(부록 F)·인계 노트(부록 A)를 담는다.

> **검증 수준.** [증명됨] 은 기껏해야 AI 에이전트 사이의 교차 검토이며 **사람의 검증은 없다.** 그 검토도 받지 않은 것:
> 20·21회차 전부와, 기록 중의 1·14회차 문헌 점검, 6회차 §7, 11회차 T2 의 유도, 13회차 스캔의 일부, 19회차 뒤의 덧붙임(§3).

## 0. 요약과 바로 할 일

차수 $n^2\log\log n$ 은 개선하지 못했다. 가장 강한 결과는 Leech 격자의 $SL_2(13)$ 대칭을 쓴
$V_n\ge(\tfrac{91}{12e}-o(1))n^2\approx2.79\,n^2$ ($24\mid n$; 인용 정리 전제, AI 검토만)이다. 조사 범위에서 차수를 올릴 수 있는
후보로 남은 것은 $SL_2(p)$ Weil 격자족 $W_p$ ($p\equiv1\bmod4$, $(p+1)/2$ 소수) 하나다. 무한히 많은 $p$ 에서 "텐서 안정" 이고
균등한 정리가 있으면 희소한 차원열에서 $V_n\gtrsim n^{5/2}/\sqrt{\log n}$ (조건부). $p=13$ 안정, $p=37$ 불안정, $p=61$ 미결정.
그런 소수 자체는 드물지 않으므로(2000 미만 34개) 실제 병목은 안정성의 증명이다. 기록 종료 후 "안정한 $p$ 가 무한히 많다" 는
증명하지 못했고(20회차), "$(p+1)/2$ 가 소수" 라는 가정은 $SL_2$ 족 안에서 약화할 수 없었다(21회차; unimodular 격자에 대한
필요조건, 한 가지 예외 경우 제외, 정식 심사 없음).

**바로 할 일** (전체는 §2):
1. 검증 부채 — 21회차 새 보조정리의 독립 심사(멈춘 요청문 [`rounds/critic_r20_r21/followup_request.md`](rounds/critic_r20_r21/followup_request.md) 재실행:
   새 에이전트에게 먼저 같은 폴더의 `report.md` 를 읽게 하고, 그때의 번호 7.20–7.22 를 지금의 7.21–7.23 으로 읽게 한다), 20회차 모형 정리(PDF 정리 7.13)의 점검, $\mathcal O(W_p)$ 의 극대성 확인.
2. $p=61$ 의 결정(유한 계산; 성공하면 정리 E′ 와 order 의 극대성 아래에서 $\approx11.6\,n^2$).
3. 벡터 조건을 무한히 많은 $p$ 에서 증명(두 번째 원분 구조 이용).

**PDF 읽는 순서**: 초록 → 부록 A → §2(요약표) → §9 → §10(질의응답) → §7.10–7.11 → 부록 F(로그).
**저장소**: <https://github.com/BoomydayCoder/Mathathon>, 브랜치 `claude/laughing-allen-mobk2e`, 폴더 `sphere_packing_research/`.

## 1. 결과

**얻은 것** (PDF §2 의 요약표가 지위별 전체 목록)
1. **방법의 한계** (3회차) [증명됨; Zassenhaus 인용]: 이득 $g=|G|/(2\dim_{\mathbb Q}A)=\tfrac12\sum_g\rho(g)^2$; 고정점 없는 작용이면 $O(\log\log|G|)$.
   비자유 작용의 판정 기준 "텐서 안정성" $R_U\le1$ (일반형은 스케치, 정확한 형태는 14·15회차) 과 no-go; GGS 접착의 부분 no-go (7회차).
2. **명시적 상수** (6·17회차) [증명됨·인용 정리 전제]: Hurwitz $V_n\ge(\tfrac3{2e}-o(1))n^2$ ($4\mid n$), icosian $(\tfrac{15}{4e}-o(1))n^2$ ($8\mid n$).
3. **틀 정리와 Leech 텐서족** (14·15·18·19회차) [증명됨·인용 정리 전제 + 계산기]: (BS) 아래 $V_n\ge(1-o(1))\tfrac{|G|}{4e\dim A}n^2$
   (정리 E: class number 1; 정리 E′: 극대 order); Leech: **$\approx2.79\,n^2$** (Rezvyakova 상수의 15.2배, 순수 점근). 부산물: $j$-틀 평균값 공식.
4. **Leech 는 정확히 경계 안정** (5회차, 등호 1638개 직선); **$p=37$ 은 불안정** (10회차, 정수 인증서, $R_U=(9/7)^4$) [증명됨(계산기)].
5. **곡선 사전** (11·16회차): $W_p\cong\mathrm{Hom}(\mathrm{Jac}(y^2=x^p-x),E)$; 직선 안정성 ⇒ $\deg^2-p\,v^2\ge(p-1)^2/4$ (모든 비상수 사상의
   차수 ≥ 종수); 토러스 고정격자 = 몫곡선 $Y^2=X^{N+1}-X$ 의 격자 [증명됨·인용 전제, 검증 1회 / 심사 1회].
6. **$p\ge61$ 의 구조적 시험** (10·12·13·20회차) [증명됨(계산기)/수치관찰]: $p=61$ 의 모든 isotypic 성분에서 $R_U\le1$; 랭크 24 부분격자는
   $p<8900$ 의 85개 소수 중 $p=37$ 만 위반. 안정성의 증명은 아니다.
7. **원분체 ideal 격자 모형** (20회차, $p\equiv5\bmod8$) [증명됨·인용 전제 + 수치관찰; 미심사]: 짝 unimodular 격자는 $L_1=(\mathfrak P_1^{(m+1)/2}\mathfrak P_2^{-(m-1)/2},\mathrm{Tr}(x\bar x)/2p)$
   와 $L_0$ 둘; 벡터 조건은 $L_1$ 에서 $T_+T_-\ge p(p-1)^2$ ($L_0$ 에서 $\ge(p-1)^2$); 무조건부 하한은 필요한 값의 약 $1/p$;
   $L_0$ 의 부분격자 $\mathbb Z[\zeta_{4p}]$ 위에서는 성립. 신규성 미확인(Nebe 1998).
8. **가정의 약화 불가** (21회차; unimodular 격자에 대한 필요조건) [증명됨, 정식 심사 없음]: 자유 원소는 Sylow 중심, 따름정리의 원소는 대각합 0; $SL_2(q)$ 에서 이득 >3 은
   Weil 형뿐; $(p+1)/2$ 합성수이면(서로 다른 두 소수의 제곱으로 동시에 나누어지는 경우 제외) 비분리 토러스가 이득을 주지 못함(Chen 형 대체 불가); 지표표 2313개 스캔에서 7.5 초과는 $SL_2(13)$ 뿐.
9. **모형과 실험** (2·4·8·9회차): Poisson 모형의 $V_{LP}\sim\chi^2_{2N}$ [모형에서 증명]; 소차원 등변 탐색으로 알려진 격자 재발견(새 기록 없음) [수치관찰].

**얻지 못한 것과 추측**
- 차수 개선: PDF §7.8 의 명제 7.10 은 (H1) 무한히 많은 $p$ 에서 (BS), (H2)·(H3) $k\approx Cr\log p$ 의 균등한 정리를 요구한다(모두 미증명;
  성립하면 Venkatesh 의 추측 $V_n\le n^2(\log n)^{O(1)}$ 과 충돌).
- 20회차의 증명 시도는 미해결이며, 증명에는 비분리 토러스의 구조가 반드시 들어가야 한다. $p\equiv1\bmod8$ 은 모형이 없다.
- 남은 빈틈 G1–G7 은 PDF §9. 추측: 7.8 ($p\ge61$, $p\equiv5\bmod8$ 의 벡터 수준 안정; 근거 약함), 5.11 (접착 상계), 8.6 (격자의 LP 값).

## 2. 다음 할 일 (우선순위)

1. **검증 부채** — (a) 21회차 보조정리 7.19(3)(4)·따름정리 7.20·명제 7.22 의 독립 심사, (b) 20회차 정리 7.13 과 Nebe (1998) 대조,
   (c) 정리 D·E·E′ 의 사람에 의한 검증과 Weil 환원 이론 확인, (d) $\mathcal O(W_p)$ 의 극대성 확인(10회차 보고에만 의존).
2. **$p=61$ 결정** — 12회차의 부동소수 탐색 재현; `rounds/R20_infinitely_many_stable/ideal_model.py` 의 정확한 Gram 행렬로 $W_{61}$ 전체를
   BKZ/가지치기 열거; theta 급수; 비주 직선.
3. **벡터 조건의 무한족 증명** — $\mathbb Q(\zeta_{4q},\sqrt p)$ 의 두 번째 구조; Craig 격자의 최소노름; ideal 류 $[\mathfrak P^{(p-1)/4}]$.
4. **몫곡선 격자의 산술** — $L_{24}(p)$ 가 Leech/Niemeier 인 법칙, $p\ge61$ 에서 $N(q')\ge9$.
5. **균등 정리** ($k\approx r\log p$, 대각합 없는 잡음). 6. **상수 개선** (6회차 §7 심사, $SL_2(3)\times C_m$ 등).
7. **일반 격자에서 $n^2\log n$**. 8. **$p\equiv1\bmod8$** (73, 313, 457 부터). 9. **허용되는 $(G,W)$ 의 분류**.
10. **효과적 오차항** ($n\gtrsim10^{14}$). 11. **상계 쪽** (Venkatesh 추측).

## 3. 검증 현황

| 결과 | 회차 | 받은 검토 | 남은 점검 |
|---|---|---|---|
| 이득 지표·자유 작용 한계 / no-go | 3, 5 | 반박 에이전트 3 / AI 심사 | Zassenhaus 원문 |
| 텐서 안정성 기준의 일반형 | 3 | 스케치 + 수치 검산 | (정확한 형태는 14·15회차) |
| Hurwitz/icosian 상수 | 6, 17 | 심사 2 + 개정, 인용 정리 점검 | Weil 환원 이론, 사람 검증 |
| 정리 E, Leech $2.79n^2$ | 14, 15, 18 | 심사 2 + 2 + 결합 점검 1 | Weil 환원 이론, Klartag 논문, 사람 검증 |
| 정리 E′ | 19 | 심사 2 (각 10분) | 14회차 해석 부분, $\mathcal O(W_p)$ 극대성 |
| Leech 경계 안정 / $p=37$ 불안정 | 5 / 10 | 재계산 2 / 독립 구현 3 + 정수 인증서 | 문헌(Nebe 1998) |
| 곡선 사전 / 몫곡선 사전 | 11 / 16 | 검증 1 / 심사 1 | 원문, 문헌 점검 |
| $p=61$ 구조적 시험 | 12, 13, 20 | 정수 부분 독립 재현 | 부동소수 탐색 재현, 전체 격자 |
| **심사 없음**: 문헌 점검(1, 14), 6회차 §7, 11회차 T2, 13회차 추가 스캔, (BS) 둘째 조건(19 덧붙임) | — | — | 심사 또는 재현 |
| 원분체 ideal 모형과 부분 증명 | 20 | **심사 없음**; 근 재현(5개 소수), 정리 7.15 재확인 | 정리 7.13, 명제 7.16, 신규성, 탐색 재현 |
| 구조 보조정리, $SL_2(q)$, 합성수 명제, 스캔 | 21 | **심사 없음**(재검토 중단) | 보조정리 7.19, 따름정리 7.20, 명제 7.21·7.22 |

심사 보고는 각 회차 폴더의 `referee*.md` 또는 `referee/` 하위 폴더(18회차는 `report.md`; 6회차의 판정은 연구 로그에만 있다)에 있고,
20·21회차 서술 비평과 인계 문서 검토는 `rounds/critic_r20_r21/` 에 있다. 결과별 자세한 표는 PDF 부록 A.5.

## 4. 진행 경과

| 일시 (UTC) | 내용 | 커밋 |
|---|---|---|
| 11-25 06:24–10:39 | 시간 제한 연구 루프 0–19회차 (5시간 제한, 255분 경과로 종료) | `40878b1` |
| 11-25 14:16 | 두 파일 마무리 | `56947a0` |
| 11-25 17:05–17:37 | 질문 6개에 답함(→ PDF §10, 12-01 판에서 수록) | — |
| 11-25 18:25–19:55 | 20회차: "안정한 $p$ 가 무한히 많다" 증명 시도(하위 에이전트) + 점검 | `89be7b0`–`234eaf2` |
| 11-27 04:25–04:52 | 21회차: 가정의 약화 탐색(직접 유도, GAP) | `3a9bb3c` |
| 11-27 16:15–17:20 | 로그·PDF·README 반영, 서술 비평(19건) 반영; 재검토는 사용량 한도로 중단 | `d20792a`, `c18eae6` |
| 11-30 | UROP 가제 논의 (확정 여부 미기록) | — |
| 12-01 | 인계 문서화(PDF §10·부록 A, README), 검토(23건) 반영 | `21a4ded`–`c43dfc8` |
| 12-02 | 저장 점검과 정리(긴 서술 축약, 과정 기록은 저장소로) | 브랜치 최신 |

## 5. 이어서 작업하기

**요청과 규칙** (요지와 전체 목록은 PDF 부록 A.3–A.4): 원래 요청은 Klartag 하한을 어떤 방법으로든 개선하는 회차형 연구(5시간/30회차
제한, 매 회차 로그 읽기 → 과제 선택 → 증명·반례·계산 검증 → 막힌 곳 기록 → 저장; 증명/조건부/추측/수치 구분; 산출물은 로그와 PDF).
- 사용자와는 한국어로. 모든 주장에 지위 표기, 근거보다 넓게 쓰지 않기, "사람의 검증 없음" 을 숨기지 않기.
- 새 증명은 반박 담당 독립 AI 심사에 보이고 보고를 회차 폴더에 원문 그대로 저장.
- 시간 제한 루프의 종료 시각(11-25 10:39:49 UTC)은 고정 기록이다(`report/finalize.sh` 는 시각을 새로 찍지 않는다).
- git: 브랜치 `claude/laughing-allen-mobk2e` 에 커밋·푸시. 요청 없이 PR 을 만들지 않는다. 내려받은 논문은 `papers/` (git 제외).

**환경** (이 판을 만든 환경; 새 컨테이너에서 그대로 시험하지는 않음):

```bash
apt-get install -y texlive-xetex texlive-lang-korean texlive-latex-extra texlive-science fonts-nanum fonts-dejavu-core fonts-dejavu-mono pandoc poppler-utils gcc gap-core gap-libs gap-character-tables gap-table-of-marks
```

```bash
pip install numpy scipy sympy matplotlib
```

(TeX Live 2023, pandoc 3.1.3, GAP 4.12.1, Python 3.13.) `rounds/` 의 스크립트 약 20개가 절대 경로 `/home/user/Mathathon` 을 쓰므로
저장소를 그 위치(클라우드 세션의 기본 위치)에 두거나 경로를 고친다. 논문(`papers/`)은 저장소에 없으니 다시 받는다(arXiv 번호는
PDF 부록 A.7); 사용자가 올린 OpenAI "Ten Advances" PDF 도 저장소에 없다.

**빌드와 재현**

```bash
# research_log.md 끝부분 재조립 + PDF 빌드 + sphere_packing_report.pdf 로 복사
cd report && ./finalize.sh
```

```bash
# 13회차 스캔: p = 37 의 위반(최소 Gamma/theta = 7/9)과 p = 61 의 통과 (커밋된 scan_results.json 을 덮어쓴다)
cd rounds/R10_weil_lattices/orchestrator && python3 scan.py 37 61
```

```bash
# 20회차 모형의 점검(랭크 24 격자의 근)
cd rounds/R20_infinitely_many_stable && python3 orchestrator_check/chk.py 13 37 61
```

```bash
# 21회차: SL_2(q) 족, 합성수 (p+1)/2, 지표표 스캔(약 5분)
cd rounds/R21_weaker_conditions && python3 sl2_family.py && python3 composite_M.py && gap -q -b scan4.g
```

**문서 구조**: PDF 는 `report/main.tex` 의 빌드 결과다(본문 `sec_*.tex`, 부록 A `app_handoff.tex`; 증명·로그·노트 부록은 `build.sh`,
`build_notes.sh` 가 생성하므로 손으로 고치지 않는다). `research_log.md` 의 0–19회차는 직접(정정만), 끝부분은 조각
`report/log_r20_r21.md`·`final_summary.md`·`log_footer.md` 를 고친 뒤 `finalize.sh`. README 는 PDF 부록 A 와 함께 고친다.
알려진 주의: `fp_enum.c` (R2, R8, R10/A)는 랭크 64 이하 전용; 벡터 탐색의 완전성은 배정밀도 열거에 기댄다.

## 6. 디렉터리

```
sphere_packing_research/
├── README.md                    진입점 (이 파일)
├── sphere_packing_report.pdf    보고서
├── research_log.md              연구 로그 원본 (PDF 부록 F)
├── report/                      PDF 원본과 빌드 스크립트
└── rounds/                      회차별 코드·노트·심사 보고 (R1_* … R21_weaker_conditions, critic_r20_r21)
```

회차별 폴더의 색인은 PDF 부록 G. 지위 표기: [증명됨] / [증명됨(계산기)] / [증명됨·인용 정리 전제] / [모형에서 증명] / [조건부] /
[추측] / [휴리스틱] / [수치관찰] / [실패]. 새로움은 어디서도 단정하지 않는다(제한된 검색에서 "찾지 못함" 수준).
