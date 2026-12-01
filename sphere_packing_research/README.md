# Improving Lower Bounds for Lattice Sphere Packing

**고차원 격자 구 채우기 하한의 개선 — 연구 기록과 인계 문서** (UROP 가제; 2026-12-01 기준)

Klartag (2025, arXiv:2504.05042)의 격자 구 채우기 하한 $\delta_n\ge c\,n^2\,2^{-n}$ 과 그 후속 결과
$c\,n^2\log\log n\cdot2^{-n}$ (Abuya–Gargava–Zhao arXiv:2606.05105, Gargava–Gröbner–Simkin arXiv:2610.12619)을
개선하려고 한 연구의 전체 기록이다.

> **이 README 와 [`sphere_packing_report.pdf`](sphere_packing_report.pdf) 두 파일만으로 모든 진행 상황을 알 수 있게 썼다.**
> README 는 현황·이력·규칙·과제·재현 방법의 요약이고, PDF 는 모든 정리·증명·계산·연구 로그 전문을 담은 보고서다.
> PDF 의 부록 A(인계 노트)는 이 README 와 같은 내용을 담고 있다.

> **검증 수준.** 이 저장소의 "증명됨" 은 모두 *AI 에이전트가 쓴 증명을, 반박하도록 지시받은 다른 AI 에이전트가 검토한*
> 수준이며 **사람의 검증은 전혀 거치지 않았다.** 기록 종료 후의 20·21회차는 그 AI 심사조차 받지 않았다(§5).

---

## 0. 새 세션이라면 여기부터

**한 문단 요약.** 차수 $n^2\log\log n$ 은 개선하지 못했다. 가장 강한 결과는 Leech 격자의 $SL_2(13)$ 대칭을 쓴
$V_n\ge(\tfrac{91}{12e}-o(1))n^2\approx2.79\,n^2$ ($24\mid n$; 인용 정리 전제, AI 검토만)이다. 차수를 올릴 수 있는 후보로 조사에서
살아남은 것은 $SL_2(p)$ Weil 격자족 $W_p$ ($p\equiv1\bmod4$, $(p+1)/2$ 소수) 하나뿐이며, 무한히 많은 $p$ 에서 "텐서 안정"
이고 균등한 정리가 있으면 희소한 차원열에서 $V_n\gtrsim n^{5/2}/\sqrt{\log n}$ 이 나온다(조건부). $p=13$ 은 안정, $p=37$ 은
불안정, $p=61$ 은 미결정이다. 기록 종료 후 "안정한 $p$ 가 무한히 많다" 의 증명을 시도했으나 미해결이고(20회차),
"$(p+1)/2$ 가 소수" 라는 가정은 $SL_2$ 족 안에서 약화할 수 없음을 보였다(21회차).

**바로 할 일(우선순위 상위 3개; 전체 목록은 §6).**
1. 검증 부채: 21회차 새 보조정리의 독립 심사(중단된 요청 [`rounds/critic_r20_r21/followup_request.md`](rounds/critic_r20_r21/followup_request.md) 를
   그대로 다시 실행)와 20회차의 모형 정리(PDF 정리 7.13)의 점검.
2. $p=61$ 의 결정(유한 계산; 성공하면 조건부로 $\approx11.6\,n^2$).
3. 벡터 조건을 무한히 많은 $p$ 에서 증명하기(두 번째 원분 구조 이용).

**PDF 에서 읽을 곳.** 초록 → 부록 A(인계 노트) → §2(결과 요약표) → §9(실패·빈틈·과제) → §10(질의응답) →
§7.10–7.11(20·21회차) → 부록 F(연구 로그 전문).

**저장소.** <https://github.com/BoomydayCoder/Mathathon>, 브랜치 `claude/laughing-allen-mobk2e`, 폴더 `sphere_packing_research/`.
사용자와는 한국어로 대화한다. 작업 규칙은 §7.

---

## 1. 문제와 표기

$V(L)$ = 공부피 1 인 격자 $L$ 에서 원점 외의 격자점과 만나지 않는 가장 큰 원점 중심 열린 공의 부피, $V_n=\sup_LV(L)=2^n\delta_n$.

| 결과 | $V_n$ 의 한계 |
|---|---|
| Minkowski–Hlawka / Rogers / Ball | $\ge2\zeta(n)$ / $\gtrsim n$ |
| Venkatesh 2013, Gargava–Viazovska 2024 | $\gtrsim n\log\log n$ (희소) |
| **Klartag 2025** | $\ge c\,n^2$ |
| Rezvyakova 2026 | $\ge(\tfrac1{2e}-o(1))n^2$ |
| AGZ 2026 / **GGS 2026** | $\ge c\,n^2\log\log n$ (희소 / 모든 큰 $n$) |
| Venkatesh 의 추측(AGZ 가 전함) | $\le n^2(\log n)^{O(1)}$ ? |

Klartag 의 방법: 랜덤 격자를 고정하고 타원체를 대칭행렬 공간의 브라운 운동으로 키우며, 격자점에 닿으면 그 제약에 달라붙어
자유도($N=n(n+1)/2$)가 다 쓰일 때 멈춘다. 대칭판(AGZ, GGS)은 "궤도 하나가 자유도 하나만 쓴다" 로 이를 개선한다:
$V\gtrsim(\text{궤도 크기})\times(\text{불변 이차형식의 차원})/(2e)$.

## 2. 진행 경과

| 일시 (UTC) | 내용 | 커밋 |
|---|---|---|
| 11-25 06:24–10:39 | **시간 제한 연구 루프 0–19회차** (5시간 제한 안에서 255분 경과로 기록 종료) | `40878b1` |
| 11-25 14:16 | 요청에 따라 두 파일(로그, PDF) 마무리 | `56947a0` |
| 11-25 17:05–17:37 | 결과의 의미에 관한 질문 6개에 답함 → PDF §10 | (이번 판에서 수록) |
| 11-25 17:39–19:55 | **20회차**: "안정한 $p$ 가 무한히 많다" 의 증명 시도(하위 에이전트) + 독립 점검 | `89be7b0` `2d5148e` `234eaf2` |
| 11-27 03:50–04:52 | **21회차**: 가정 "$(p+1)/2$ 소수" 의 약화 탐색(직접 유도, GAP) | `3a9bb3c` |
| 11-27 16:15–16:32 | 20·21회차를 로그·PDF·README 에 반영 | `d20792a` |
| 11-27 16:33–17:18 | 비평 에이전트의 서술 대조(19건) → 전부 수정, 보조정리 2개 증명, 스캔 재실행 | `c18eae6` |
| 11-27 17:20 경 | 수정 확인과 새 보조정리 심사를 다시 맡김 → **사용량 한도로 중단, 결과 없음** | — |
| 11-30 | UROP 이름 논의 → 가제 *Improving Lower Bounds for Lattice Sphere Packing* (확정 여부 미기록) | — |
| 12-01 | 이번 판: PDF 에 질의응답(§10)·인계 노트(부록 A) 추가, README 재작성, 비평 보고 수록 | 브랜치 최신 |

## 3. 결과 (지위별; 자세한 것은 PDF §2 의 요약표)

### 3.1 얻은 것

1. **이득 지표와 자유 작용의 한계** (3회차) [증명됨; Zassenhaus 구조정리 인용]. 대칭 논증의 이득
   $g=|G|/(2\dim_{\mathbb Q}A)=\tfrac12\sum_g\rho(g)^2$; 고정점 없는 작용이면 $g=O(\log\log|G|)$ (방법의 회계량에 대한 정리).
2. **비자유 작용의 판정 기준과 no-go** (3·5회차) [증명됨]. "텐서 안정성" $R_U\le1$ (모든 $\Delta$-부분공간 $U$);
   $\Delta=\mathbb Q$ 인 텐서형 격자는 항상 불안정; unimodular 강직성(고정점을 갖는 소수 위수 원소는 정칙일 때만 허용);
   $(p+1)/2$ 가 합성수이면 $W_p$ 는 불안정.
3. **명시적 상수, 자유 작용** (6·17회차) [증명됨·인용 정리 전제]. Hurwitz: $V_n\ge(\tfrac3{2e}-o(1))n^2$ ($4\mid n$);
   icosian: $V_n\ge(\tfrac{15}{4e}-o(1))n^2$ ($8\mid n$). 인용한 Gargava 정리 16 은 원문을 읽고 $s\ge2$ 의 한 단계를 보수.
4. **비자유 작용의 틀 정리와 Leech 텐서족** (14·15·18·19회차) [증명됨·인용 정리 전제 + 계산기]. 고정된 $\Lambda_W$ 가
   극대 order 위에서 (BS) 를 만족하면 $V_n\ge(1-o(1))\tfrac{|G|}{4e\dim_{\mathbb Q}A}n^2$ (정리 E, E′; class number 가정 불필요).
   Leech/$SL_2(13)$: **$V_n\ge(\tfrac{91}{12e}-o(1))n^2\approx2.79\,n^2$ ($24\mid n$)** — Rezvyakova 상수의 15.2배. 순수 점근
   ($n\gtrsim10^{14}$ 에서 비자명). 부산물: 나눗셈대수 order 위 가군 격자의 $j$-틀 Siegel–Rogers 평균값 공식(상수 1).
5. **Leech 는 정확히 경계 안정** (5회차) [증명됨(계산기)]: 모든 $\Delta$-직선에서 $R_U\le1$, 등호는 정확히 1638개 직선.
6. **$p=37$ 은 불안정** (10회차) [증명됨(계산기; 정수 인증서, 독립 구현 3개)]: 72차원 짝 unimodular 격자에서
   $N(\nu)=63<81$, $R_U=(9/7)^4$.
7. **곡선과의 사전** (11·16회차): $W_p\cong\mathrm{Hom}(\mathrm{Jac}(y^2=x^p-x),E)$ (표수 $p$; 뒤틀린 형식) [증명됨·인용 전제,
   검증 1회]; 직선 안정성 $\Rightarrow\deg(\phi)^2-p\,v(\phi)^2\ge(p-1)^2/4$; 토러스 고정격자 = 몫곡선 $Y^2=X^{N+1}-X$ 의 격자
   [증명됨, 심사 1회].
8. **$p\ge61$ 의 구조적 시험** (10·12·13·20회차) [증명됨(계산기)/수치관찰]: $p=61$ 은 모든 isotypic 성분에서 $R_U\le1$,
   랭크 ≤40 부분격자에서 위반 없음; 랭크 24 부분격자는 $p<8900$ 의 85개 소수 중 $p=37$ 만 위반. **안정성의 증명은 아니다.**
9. **Poisson/퍼셉트론 모형** (4회차) [모형에서 증명]: 대각합-LP 최적 타원체의 부피 $\sim\chi^2_{2N}$; 격자의 대각합-LP =
   쌍대 형식의 Voronoi 환원; Lemma N 과 "Poisson 형 꼬리 ⇒ $V_n\le Cn^2\log n$" [증명됨].
10. **GGS 접착의 부분 no-go** (7회차) [증명됨]: 홀수 $M$, 소인수 ≤3 개이면 $M/C\le M/\varphi(M)$.
11. **소차원 실험** (2·8·9회차) [수치관찰, 독립 검증]: 등변 과정이 $E_8,K_{12},BW_{16},\Lambda_{20}$, Leech 를 재발견; 새 기록 없음.
12. **원분체 ideal 격자 모형** (20회차, $p\equiv5\bmod8$) [증명됨·인용 전제, **미심사**; 근을 5개 소수에서 독립 점검].
    $W_p$ 의 족의 짝 unimodular 격자는 $L_1=(\mathfrak P_1^{(m+1)/2}\mathfrak P_2^{-(m-1)/2},\mathrm{Tr}(x\bar x)/2p)$ 와
    $L_0=(\mathfrak P_1^{-(3m-1)/2}\mathfrak P_2^{-(m-1)/2},\mathrm{Tr}(\varepsilon x\bar x/2\sqrt p))$ ($m=(p-1)/4$; 동형 미증명).
    벡터 조건은 $L_1$ 에서 $T_+T_-\ge p(p-1)^2$, $L_0$ 에서 $T_+T_-\ge(p-1)^2$ 과 동치; 무조건부 하한 $N(\nu)\ge r^2p^{-1+1/r}$;
    $L_0$ 의 지수 $p^{(p-3)/2}$ 부분격자 $\mathbb Z[\zeta_{4p}]$ 위에서는 성립; Hermite 형 부등식으로는 $p>73$ 에서 비주 직선·
    고차원 부분공간 조건을 얻을 수 없다. 신규성 미확인(Nebe 1998 과 겹칠 가능성).
13. **가정의 약화 불가** (21회차; unimodular 격자에 대한 필요조건) [증명됨, **정식 심사 없음**]. 자유 원소는 Sylow 중심;
    소수 거듭제곱 정칙성·올별 정칙성 보조정리 ⇒ 이득은 완전히 자유로운 원소만 운반. $SL_2(q)$ 에서 이득 >3 인 것은
    Weil 형($(p+1)/2$ 소수)뿐; $(p+1)/2$ 가 합성수(두 소수 제곱으로 동시에 나누어지는 경우 제외)이면 어떤 충실한 유리 표현에서도
    비분리 토러스가 이득을 주지 못함 ⇒ Chen 형 결과로 대체 불가. GAP 지표표 2313개 스캔: icosian 값 7.5 를 넘는 것은
    $SL_2(13)$ 뿐(분류 정리 아님).

### 3.2 얻지 못한 것

- **차수 개선.** 조건부 경로(PDF 명제 7.10, 조건부 양자택일)는 (H1) 무한히 많은 $p$ 에서 $W_p$ 의 (BS), (H2)·(H3) $k\approx Cr\log p$ 에서의
  균등한 정리, 그리고 $(p+1)/2$ 가 소수인 $p$ 가 무한히 많다는 것을 모두 요구한다. 모두 미증명이고, 모두 성립하면
  Venkatesh 의 추측과 충돌한다.
- "안정한 $p$ 가 무한히 많다" (20회차): 증명도 반증도 안 됨. 증명된 하한은 필요한 값의 약 $1/p$; 증명은 비분리 토러스를
  반드시 써야 한다는 것만 분명해졌다. $p\equiv1\bmod8$ 은 모형 없음.
- 균등성(G1), $p\ge61$ 의 (BS)(G2), 접착 틀의 상계(G3), 격자의 LP 추측(G4), 구멍 확률의 Poisson 꼬리(G5), 문헌 확인(G6),
  다른 족의 분류(G7) — PDF §9.

## 4. 질의응답으로 정리한 해석 (PDF §10)

- **곡선 $y^2=x^p-x$ 와의 연결**: 이 곡선에서 초특이 타원곡선으로 가는 사상들의 격자가 $W_p$ ($E_8$, Leech, 72·120차원)이고,
  안정성은 "값싼 사상이 없다" 는 부등식 $\deg^2-p\,v^2\ge(p-1)^2/4$ 가 된다. 사전은 번역일 뿐 문제를 풀지 않는다.
- **출처**: 곡선–격자 고리는 기존 문헌(Gross 1990, Elkies, Shioda, Dummigan)의 종류이고(정확한 출처 미확인), 새로 한 것은
  그것을 Klartag 형 하한의 판정 조건으로 쓴 부분이다. 몫곡선 사전과 $p=37$ 의 최소노름 6, 20회차 모형은 이미 알려졌을 수 있다.
- **더 좋은 실례?**: 상수는 조건부로 커진다($p=61$: 11.6, $p=157$: 29). 차수는 무한히 많은 $p$ + 균등 정리가 있어야 한다.
- **접근 Top 5**: ① $SL_2(p)$ 족의 안정성(최대 $n^{5/2}$, 고위험) ② 일반 격자에서 $n^2\log n$ ③ 비가환 자유 작용 × 원분
  구성(상수 개선, 가장 확실; 6·15배는 추정) ④ 균등 정리(①의 부품) ⑤ 비자유 대칭족의 분류. 단기 성과는 ③, 큰 목표는 ①.
- **$n=2(p-1)$ 이면 $n^3$?**: 아니다. 정리는 $p$ 고정·$k\to\infty$ 의 점근식이고 $k>r$ (현 증명은 $k\gtrsim r\log p$)이 필요하므로
  $n\gtrsim p^2\log p$, 이 틀의 한계는 $n^{5/2}$ 이다.
- **텐서 안정성의 이론**: $\mathbb E\#=V+\sum_UT_U$, $T_U\approx V^f\mathrm{poly}(n)R_U^{k/2}$; Stuhler–Grayson 반안정성보다
  $\dim W/\dim U$ 배 엄격한 조건; 등호가 실제로 성립하므로 날카로운 논증이 필요하다. 공략: $p$ 별 유한 계산, 곡선의 산술,
  대칭에서의 직접 하한(추정), 위반 벡터 탐색, 비주 직선·고차원 부분공간.
- **안정한 $p$ 가 무한히 많으면 $n^{5/2}/\sqrt{\log n}$?**: 그것만으로는 아니다. 균등한 정리가 추가로 필요하고, 결과는 희소한
  차원열에서만 나온다.

## 5. 검증 현황

| 결과 | 회차 | 받은 검토 | 남은 점검 |
|---|---|---|---|
| 이득 지표, 자유 작용 한계 | 3 | 반박 에이전트 3 | Zassenhaus 원문 |
| Hurwitz/icosian 상수 | 6, 17 | 심사 2 + 개정, 인용 정리 점검 | Weil 환원 이론, 사람의 검증 |
| 정리 E, Leech $2.79n^2$ | 14, 15, 18 | 심사 2 + 2 + 결합 점검 1 | Weil 환원 이론, Klartag 논문, 사람의 검증 |
| 정리 E′ | 19 | 심사 2 (각 10분) | 14회차 해석 부분 재검증 |
| Leech 경계 안정 | 5 | 독립 재계산 2 | — |
| $p=37$ 불안정 | 10 | 독립 구현 3 + 정수 인증서 | 문헌(Nebe 1998) |
| $p=61$ 구조적 시험 | 12, 13, 20 | 정수 부분 독립 재현 | 전체 격자, 비주 직선 |
| Mordell–Weil 재정식화 / 몫곡선 사전 | 11 / 16 | 검증 1 / 심사 1 | 원문, 문헌 점검 |
| 원분체 ideal 모형과 부분 증명 | 20 | **심사 없음**; 근 재현(5개 소수), PDF 정리 7.15 의 증명 재확인, 서술 비평 1 | 모형 정리(PDF 정리 7.13)의 증명, 신규성, 탐색 재현 |
| 구조 보조정리, $SL_2(q)$, 합성수 명제, 스캔 | 21 | **심사 없음**(재검토 중단); 서술 비평 1 | 보조정리 (3)(4)·명제의 독립 심사 |

비평 보고 원문: [`rounds/critic_r20_r21/report.md`](rounds/critic_r20_r21/report.md). 각 회차의 심사 보고는 `rounds/*/referee*.md`.

## 6. 열린 문제와 다음 할 일 (우선순위)

1. **검증 부채** — (a) 21회차 보조정리·명제(PDF 보조정리 7.19, 따름정리 7.20, 명제 7.22)의 독립 심사(요청문 그대로 재실행), (b) 20회차 모형 정리(PDF 정리 7.13)의 증명과 Nebe (1998) 대조,
   (c) 정리 D·E·E′ 의 사람에 의한 검증, Weil 환원 이론 확인.
2. **$p=61$ 결정** — `rounds/R20_infinitely_many_stable/ideal_model.py` 의 정확한 Gram 행렬로 랭크 120 의 $W_{61}$ 전체를
   $t$-원 위에서 BKZ/가지치기 열거; Hilbert 모듈러 theta 급수; 비주 직선(열거 반지름 $\times\sqrt p/2$).
3. **벡터 조건의 무한족 증명** — $q=(p+1)/2$ 가 소수일 때의 두 번째 ideal 구조($\mathbb Q(\zeta_{4q},\sqrt p)$; 미검증 스케치)와
   함께 쓰기; Craig 격자 $A_{p-1}^{((3p+1)/8)}$ 의 최소노름, ideal 류 $[\mathfrak P^{(p-1)/4}]$ 의 자명성.
4. **균등 정리** — $k\approx r\log p$; 대각합 없는 잡음으로 호흡 모드 손실 제거.
5. **상수 개선** — 6회차 §7 행렬 블록 확장의 심사, $SL_2(3)\times C_m$, $SL_2(5)\times C_m$, $m$ 에 균등한 판.
6. **일반 격자에서 $n^2\log n$** — 구멍 확률의 Poisson 꼬리, LP 추측.
7. **$p\equiv1\bmod8$** — $p\equiv9\bmod16$ ($73,313,457$)은 $\mathbb Q(\zeta_{8p})$ 모형 + $Y^2=X^9-X$ 스캔; $p\equiv1\bmod16$ 은 미착수.
8. **허용되는 $(G,W)$ 의 분류** — 따름정리가 다루지 않는 경우, 비 unimodular 격자, $SL_2(13)\times C_m$ ($m$ 홀수, $3\cdot7\cdot13$ 과 서로소).
9. **효과적 오차항** ($n\gtrsim10^{14}$ 문턱 낮추기). 10. **상계 쪽** (Venkatesh 추측의 증거 또는 반례).

## 7. 사용자의 요청과 작업 규칙

**원래 요청 (11-25).** 업로드한 Klartag 논문과 OpenAI "Ten Advances" 를 바탕으로 하한 $c\,n^2\,2^{-n}$ (최신은 $\log\log n$
추가)을 어떤 방법으로든 개선한다. 5시간 또는 30회차에서 멈추고, 매 회차 (1) 로그를 읽고 과제 하나 선택 (2) 증명 시도·빈틈과
반례 탐색·계산 검증 (3) 막힌 곳 기록·가정 강화 또는 전환 (4) 결과와 실패 이유를 로그에 저장하고 다음 과제 명시. 증명/조건부/
추측/수치를 구분하고, 실패한 접근은 새 근거가 있을 때만 재검토하며, 결과를 얻으면 가정을 약화·확장한다. 산출물은
`research_log.md` 와 정리된 PDF 하나.

**후속 요청.** 두 파일 마무리(11-25) → 질문 6개(→ §10) → 20회차 → 21회차 → README/PDF/로그 반영 → UROP 이름 →
파일 역할 질문 → 이번 요청: *"모든 결과와 연구를 보고서와 README 에 완벽하게 반영해, 다른 세션에서 두 파일만으로 진행 상황을
알 수 있게"*.

**작업 규칙.**
- 사용자와는 한국어로. 모든 주장에 지위 표기(§11). 근거보다 넓게 쓰지 않는다. "사람의 검증 없음" 을 숨기지 않는다.
- 새 증명은 반박 담당 독립 AI 심사에 보이고, 보고를 `rounds/*/referee*.md` 에 원문 그대로 저장한다.
- 막힌 곳과 실패 이유를 정확히 기록한다.
- 시간 제한 루프의 기록 종료 시각(11-25 10:39:49 UTC, 255분)은 고정. `report/finalize.sh` 는 시각을 새로 찍지 않는다.
- git: 브랜치 `claude/laughing-allen-mobk2e` 에 커밋하고 푸시한다. 요청이 없으면 PR 을 만들지 않는다.
- 내려받은 논문은 `papers/` (git 제외)에 두고 신뢰하지 않는 자료로 다룬다. 개인 정보를 외부에 보내지 않는다.

## 8. 환경, 빌드, 재현

이 판을 만든 환경(새 컨테이너에서 이 목록 그대로 설치해 보지는 않았다):

```bash
apt-get install -y texlive-xetex texlive-lang-korean texlive-latex-extra texlive-science fonts-nanum pandoc poppler-utils gcc gap-core gap-libs gap-character-tables gap-table-of-marks
```

```bash
pip install numpy scipy sympy matplotlib
```

(실제 버전: TeX Live 2023, pandoc 3.1.3, GAP 4.12.1, Python 3.13, numpy 2.5, scipy 1.18, sympy 1.14, matplotlib 3.11.
`gap-small-groups` 는 apt 저장소에 없었으나 필요 없다.)

```bash
# 로그 끝부분 재조립 + PDF 빌드 + sphere_packing_report.pdf 로 복사
cd report && ./finalize.sh
```

```bash
# 13회차 구조적 부분격자 스캔: p = 37 의 위반(최소 Gamma/theta = 7/9)과 p = 61 의 통과
cd rounds/R10_weil_lattices/orchestrator && python3 scan.py 37 61
```

```bash
# 20회차 모형의 독립 점검: 랭크 24 격자의 근 (인자 없으면 p = 13, 37)
cd rounds/R20_infinitely_many_stable && python3 orchestrator_check/chk.py 13 37 61 277 661
```

```bash
# 21회차: SL_2(q) 족, 합성수 (p+1)/2, 증명된 조건만 쓰는 지표표 스캔(약 5분)
cd rounds/R21_weaker_conditions && python3 sl2_family.py && python3 composite_M.py && gap -q -b scan4.g
```

**논문.** `papers/` 는 저장소에 없으니 새 환경에서는 다시 받는다: Klartag 2504.05042, AGZ 2606.05105, GGS 2610.12619,
Rezvyakova 2608.22590, Gargava 2107.04844, Gargava–Viazovska 2411.14973, Vance 1105.3779, Montanari–Zhong–Zhou 2110.15824,
Klartag (Poisson) 2605.10479. 사용자가 올린 OpenAI "Ten Advances" PDF 는 저장소에 없다.

**주의.** `fp_enum.c` (R2, R8, R10/A)는 좌표 버퍼가 64개라 랭크 64 이하에서만 쓴다(더 크면 `R20_.../fp_enum_big.c` 나
`R12_p61/lat.c`). 벡터 탐색의 완전성은 배정밀도 열거에 기댄다. 빌드 경고(한글 이탤릭 글꼴, 작은 overfull)는 외관상의 것이다.

## 9. 문서 구조와 수정 방법

- **PDF** = `report/main.tex` 를 XeLaTeX 로 빌드한 것. 본문 §1–§10 (`sec_*.tex`; §7.10–7.11 은 `sec_post.tex`, §10 은 `sec_qa.tex`),
  부록 A 인계 노트(`app_handoff.tex`), B–E 증명 전문(`rounds/*/proof*.md` 에서 pandoc 으로 생성), F 연구 로그(생성),
  G 파일 색인(`sec_files.tex`), H 회차 노트 원문(`build_notes.sh` 가 생성). 생성 파일(`app_*.tex` 중 handoff 외)은 손으로 고치지 않는다.
- **`research_log.md`** = 0–19회차 본문(정정만 직접 수정) + 끝부분. 끝부분은 `report/assemble_log.py` 가 조각
  `log_r20_r21.md`(20·21회차), `final_summary.md`(종료 정리), `log_footer.md`(시간 기록)를 이어 붙여 만든다. 새 회차는 조각을
  추가하고 `assemble_log.py` 에 등록한 뒤 `finalize.sh`.
- **README** 는 직접 작성. PDF 와 어긋나지 않게 함께 고친다.

## 10. 디렉터리

```
sphere_packing_research/
├── README.md                    이 파일 (진입점, 인계 문서)
├── sphere_packing_report.pdf    보고서 (진입점)
├── research_log.md              연구 로그 원본 (PDF 부록 F 에 전문 수록)
├── report/                      PDF 의 원본과 빌드 스크립트 (finalize.sh, build.sh, build_notes.sh, assemble_log.py, 조각 파일)
└── rounds/                      회차별 코드·노트·심사 보고
    ├── R1_* … R19_classnumber/          시간 제한 루프 (R5 Leech, R6 사원수 정리, R10–R13 Weil 격자, R14–R19 틀 정리 등)
    ├── R20_infinitely_many_stable/      20회차 (proof.md, ideal_model.py, scan_exact.py, 로그, orchestrator_check/)
    ├── R21_weaker_conditions/           21회차 (notes.md, scan.g/scan3.g/scan4.g + 출력, sl2_family.py, composite_M*.py)
    └── critic_r20_r21/                  20·21회차 서술 비평 보고(report.md)와 중단된 재검토 요청문(followup_request.md)
```

회차별 폴더의 상세 색인은 PDF 부록 G.

## 11. 지위 표기

[증명됨] / [증명됨(계산기)] / [증명됨·인용 정리 전제] / [모형에서 증명] / [조건부] / [추측] / [휴리스틱] / [수치관찰] / [실패].
열람하지 못한 문헌(Gross 1990, Nebe 1998, Dummigan, Tiep, Weil 의 환원 이론 등)에 의존하는 곳은 PDF 본문에 표시했다.
새로움은 어디서도 단정하지 않는다(제한된 문헌 검색에서 "찾지 못함" 수준).
