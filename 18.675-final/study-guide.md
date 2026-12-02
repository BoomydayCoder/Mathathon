# 18.675 핵심 정리 노트

> 표기: $(\Omega,\mathcal F,P)$는 확률공간, $S_n=X_1+\dots+X_n$. "증명" 항목에는 시험에서 재현해야 할 핵심 단계만 적었다.
> 강의에서 쓴 가정이나 증명 순서가 여기와 다를 수 있으니 강의 노트와 대조할 것.

## 목차

1. [측도론 기초](#1-측도론-기초-914921)
2. [기댓값과 수렴 정리](#2-기댓값과-수렴-정리-923928)
3. [독립성](#3-독립성-930)
4. [수렴의 종류, Borel–Cantelli, WLLN](#4-수렴의-종류-borelcantelli-wlln-105)
5. [가우시안 꼬리, 최대 부등식, 랜덤 급수, SLLN](#5-가우시안-꼬리-최대-부등식-랜덤-급수-slln-107-1013)
6. [분포수렴과 조임](#6-분포수렴과-조임-1013-1014-1026-1028)
7. [특성함수, Lévy 연속성 정리, CLT](#7-특성함수-lévy-연속성-정리-clt-1019-1026-1028)
8. [$L^p$ 공간](#8-lp-공간-1028-112)
9. [조건부 기댓값](#9-조건부-기댓값-112-114)
10. [마팅게일, 마팅게일 변환, 정지 시간](#10-마팅게일-마팅게일-변환-정지-시간-119)
11. [정지된 마팅게일과 OST](#11-정지된-마팅게일과-선택-정지-정리-1116)
12. [상향횡단 보조정리와 마팅게일 수렴 정리](#12-상향횡단-보조정리와-마팅게일-수렴-정리-1118)
13. [$L^2$ 마팅게일과 랜덤 급수](#13-l2-마팅게일과-랜덤-급수-1118-1123)
14. [시험 직전 체크리스트](#14-시험-직전-체크리스트)

---

## 1. 측도론 기초 (9/14–9/21)

### 1.1 σ-대수와 확률측도
- $\mathcal F$는 $\Omega$를 포함하고 여집합과 가산 합집합에 닫혀 있다. $P$는 $P(\Omega)=1$이고 가산 가법적이다.
- 연속성: $A_n\uparrow A\Rightarrow P(A_n)\uparrow P(A)$, $A_n\downarrow A\Rightarrow P(A_n)\downarrow P(A)$.
- 가산 준가법성: $P(\bigcup_n A_n)\le\sum_n P(A_n)$.

### 1.2 Borel σ-대수와 Lebesgue 측도
- $\mathcal B(\mathbb R)=\sigma(\text{열린집합})=\sigma(\lbrace(-\infty,x]:x\in\mathbb R\rbrace)$.
  - 이유: $(a,b]=(-\infty,b]\setminus(-\infty,a]$, $(a,b)=\bigcup_n(a,b-\tfrac1n]$, 그리고 열린집합은 유리수 끝점 구간의 가산 합집합이다.
- Lebesgue 측도의 구성: 외측도 $\lambda^{\ast}(A)=\inf\lbrace\sum_i(b_i-a_i): A\subset\bigcup_i(a_i,b_i]\rbrace$를 정의한다. Carathéodory 가측집합($\lambda^{\ast}(E)=\lambda^{\ast}(E\cap A)+\lambda^{\ast}(E\cap A^c)$가 모든 $E$에 대해 성립하는 $A$)들은 Borel 집합을 포함하는 σ-대수를 이루고, 그 위에서 $\lambda^{\ast}$는 측도다.
- $([0,1],\mathcal B,\lambda)$가 "표준" 확률공간이다. 이 위에서 모든 것을 만들 수 있다(§1.3, §3).

### 1.3 확률변수, 분포, CDF
- $X$가 확률변수라는 것은 모든 Borel $B$에 대해 $\lbrace X\in B\rbrace\in\mathcal F$라는 뜻이다. 생성원만 확인하면 되므로 모든 $x$에 대해 $\lbrace X\le x\rbrace\in\mathcal F$이면 충분하다.
- 분포(law)는 $\mu_X(B)=P(X\in B)$, CDF는 $F(x)=P(X\le x)$이다. $F$는 비감소, 우연속이고 $F(-\infty)=0$, $F(\infty)=1$이다. 원자: $P(X=x)=F(x)-F(x-)$.
- **존재 정리.** 위 성질을 가진 $F$에 대해 $F^{-1}(u)=\inf\lbrace x:F(x)\ge u\rbrace$, $U\sim\mathrm{Unif}(0,1)$, $X=F^{-1}(U)$로 두면 $X$의 CDF는 $F$다.
  - **증명:** 우연속성 때문에 $F^{-1}(u)\le x\iff u\le F(x)$. 따라서 $P(X\le x)=P(U\le F(x))=F(x)$.

### 1.4 π-λ 정리와 분포의 유일성
- π-system: 유한 교집합에 닫힌 집합족. λ-system: $\Omega\in\mathcal L$이고, $A\subset B$가 모두 $\mathcal L$에 있으면 $B\setminus A\in\mathcal L$이며, 증가하는 합집합에 닫힌 집합족.
- **π-λ 정리 (Dynkin).** π-system $\mathcal P$가 λ-system $\mathcal L$에 포함되면 $\sigma(\mathcal P)\subset\mathcal L$이다.
- **따름정리.** 두 확률측도가 π-system $\mathcal P$에서 같으면 $\sigma(\mathcal P)$ 전체에서 같다.
  - **증명:** $\mathcal L=\lbrace A:\mu(A)=\nu(A)\rbrace$은 λ-system이므로 π-λ 정리를 적용한다.
- 결론: **CDF가 분포를 결정한다.** 반직선 $\lbrace(-\infty,x]\rbrace$는 $\mathcal B$를 생성하는 π-system이기 때문이다.

### 1.5 대표적인 분포

| 분포 | 밀도 / 확률질량 | 평균 | 분산 |
| --- | --- | --- | --- |
| Bernoulli($p$) | $P(1)=p$, $P(0)=1-p$ | $p$ | $p(1-p)$ |
| Binomial($n,p$) | $\binom nk p^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ |
| Geometric($p$), 값 $1,2,\dots$ | $(1-p)^{k-1}p$ | $1/p$ | $(1-p)/p^2$ |
| Poisson($\lambda$) | $e^{-\lambda}\lambda^k/k!$ | $\lambda$ | $\lambda$ |
| Uniform$[a,b]$ | $1/(b-a)$ | $(a+b)/2$ | $(b-a)^2/12$ |
| Exponential($\lambda$) | $\lambda e^{-\lambda x}$, $x>0$ | $1/\lambda$ | $1/\lambda^2$ |
| Normal($\mu,\sigma^2$) | $\frac{1}{\sqrt{2\pi}\sigma}e^{-(x-\mu)^2/(2\sigma^2)}$ | $\mu$ | $\sigma^2$ |
| Cauchy | $\frac{1}{\pi(1+x^2)}$ | 없음 | 없음 |

### 1.6 Cantor 집합 위의 균등한 점
- $X=\sum_{i\ge1}2\xi_i3^{-i}$, $\xi_i$ iid Bernoulli(1/2). 즉 3진 전개의 자릿수가 0 또는 2 중에서 동전 던지기로 정해진다.
- CDF는 Cantor 함수다. 연속이므로 원자가 없지만, 분포가 Lebesgue 측도 0인 Cantor 집합에 몰려 있으므로 **밀도가 없다** (특이 연속 분포).
- $EX=\sum_i 2\cdot\tfrac12\cdot3^{-i}=\tfrac12$, $\mathrm{Var}\,X=\sum_i 4\cdot\tfrac14\cdot9^{-i}=\tfrac18$.
- 교훈: "CDF가 연속이면 밀도가 있다"는 거짓이다.

---

## 2. 기댓값과 수렴 정리 (9/23–9/28)

### 2.1 구성
단순함수 $\sum_i a_i1_{A_i}$ → 비음수 $X$: $EX=\sup\lbrace Es: 0\le s\le X,\ s\text{는 단순함수}\rbrace$ → 일반 $X$: $EX=EX^+-EX^-$ (둘 중 하나가 유한할 때).

### 2.2 세 수렴 정리
- **MCT.** $0\le X_n\uparrow X$이면 $EX_n\uparrow EX$.
- **Fatou.** $X_n\ge0$이면 $E\liminf X_n\le\liminf EX_n$.
  - **증명:** $Y_n=\inf_{k\ge n}X_k\uparrow\liminf X_n$에 MCT를 쓰고 $EY_n\le EX_n$을 이용한다.
- **DCT.** $X_n\to X$ a.s.이고 $|X_n|\le Y$, $EY<\infty$이면 $EX_n\to EX$ (사실 $E|X_n-X|\to0$).
  - **증명:** $Y+X_n\ge0$과 $Y-X_n\ge0$에 각각 Fatou를 쓴다.
- 자주 쓰는 형태 (Tonelli): $X\ge0$이면 $EX=\int_0^\infty P(X>t)\,dt$. $X$가 비음수 정수값이면 $EX=\sum_{n\ge1}P(X\ge n)$.

### 2.3 변수변환 공식
$Eg(X)=\int g\,d\mu_X$ ($g\ge0$이거나 $g(X)$가 적분가능할 때). 밀도가 있으면 $\int g(x)f(x)\,dx$.
- **증명 ("표준 기계"):** 지시함수 → 단순함수(선형성) → 비음수(MCT) → 적분가능($g=g^+-g^-$).

### 2.4 부등식
- **Markov.** $X\ge0$, $a>0$이면 $P(X\ge a)\le EX/a$. 일반형: $\varphi\ge0$가 증가함수이면 $P(X\ge a)\le E\varphi(X)/\varphi(a)$.
- **Chebyshev.** $P(|X-EX|\ge a)\le\mathrm{Var}\,X/a^2$.
- **Chernoff형.** $\theta>0$이면 $P(X\ge a)\le e^{-\theta a}Ee^{\theta X}$.
- **Jensen.** $\varphi$가 볼록이고 $X,\varphi(X)$가 적분가능하면 $\varphi(EX)\le E\varphi(X)$.
  - **증명:** $EX$에서의 지지직선 $\ell\le\varphi$를 잡으면 $\varphi(EX)=\ell(EX)=E\ell(X)\le E\varphi(X)$.

---

## 3. 독립성 (9/30)

- $\sigma(X)=\lbrace X^{-1}(B):B\in\mathcal B\rbrace$. $Y$가 $\sigma(X)$-가측인 것은 어떤 Borel 함수 $g$에 대해 $Y=g(X)$인 것과 동치다 (Doob–Dynkin).
- σ-대수 $\mathcal F_1,\dots,\mathcal F_n$이 독립이라는 것은 모든 $A_i\in\mathcal F_i$에 대해 $P(\bigcap_iA_i)=\prod_iP(A_i)$라는 뜻이다. 무한한 족은 모든 유한 부분족이 독립일 때 독립이다. 확률변수들의 독립은 $\sigma(X_i)$들의 독립이다.
- **π-system 판정법.** $\mathcal P_1,\dots,\mathcal P_n$이 $\Omega$를 포함하는 π-system이고, 모든 $A_i\in\mathcal P_i$에 대해 $P(\bigcap_iA_i)=\prod_iP(A_i)$이면 $\sigma(\mathcal P_1),\dots,\sigma(\mathcal P_n)$은 독립이다.
  - **증명:** $A_2,\dots,A_n$을 고정하면 등식을 만족하는 $A_1$의 모임은 λ-system이므로 π-λ로 $\sigma(\mathcal P_1)$까지 확장한다. 이것을 한 자리씩 반복한다.
  - 따름: $X_1,\dots,X_n$이 독립인 것은 $P(X_1\le x_1,\dots,X_n\le x_n)=\prod_iF_i(x_i)$와 동치다.
- **묶음(grouping).** 독립인 σ-대수들을 서로소인 묶음으로 나누어 생성한 σ-대수들도 독립이다. 예: $f(X_1,X_2)$와 $g(X_3,X_4)$는 독립.
- 독립이고 적분가능하면 $E[XY]=EX\,EY$. 따라서 독립이면 $\mathrm{Var}(\sum X_i)=\sum\mathrm{Var}\,X_i$ (무상관이면 충분).
- **독립 수열의 구성.** $([0,1],\mathcal B,\lambda)$에서 이진 전개 $\omega=\sum_k\varepsilon_k(\omega)2^{-k}$의 자릿수 $\varepsilon_k$는 iid Bernoulli(1/2)이다. $\mathbb N$을 무한 부분집합 가산 개로 나누고($\mathbb N\cong\mathbb N\times\mathbb N$) $U_j=\sum_k\varepsilon_{n(j,k)}2^{-k}$로 두면, 묶음 성질에 의해 $U_1,U_2,\dots$는 iid Unif(0,1)이다. 여기에 $X_j=F_j^{-1}(U_j)$를 쓰면 원하는 분포를 갖는 독립 확률변수열을 얻는다.

---

## 4. 수렴의 종류, Borel–Cantelli, WLLN (10/5)

### 4.1 수렴의 종류
- a.s. 수렴: $P(X_n\to X)=1$. 확률수렴: 모든 $\varepsilon>0$에 대해 $P(|X_n-X|>\varepsilon)\to0$. $L^p$ 수렴: $E|X_n-X|^p\to0$. 분포수렴: §6.
- 관계:
  - a.s. ⇒ 확률 ⇒ 분포
  - $L^p$ ⇒ 확률 (Markov)
  - 확률 ⇒ 어떤 부분수열이 a.s. 수렴
  - 상수로 분포수렴 ⇒ 그 상수로 확률수렴
- 반례:
  - "타자기" 수열 $1_{[j2^{-k},(j+1)2^{-k}]}$: 확률수렴과 $L^p$ 수렴은 하지만 a.s. 수렴하지 않는다.
  - $n1_{(0,1/n)}$: a.s.로 0에 수렴하지만 $L^1$ 수렴하지 않는다.

### 4.2 약한 대수의 법칙 (WLLN)
$X_i$가 무상관이고 $EX_i=\mu$, $\mathrm{Var}\,X_i\le C$이면 $E(S_n/n-\mu)^2\le C/n\to0$이다. 따라서 $S_n/n\to\mu$가 $L^2$와 확률에서 성립한다 (Chebyshev).

### 4.3 i.o. 사건과 Borel–Cantelli
- $\lbrace A_n\text{ i.o.}\rbrace=\limsup A_n=\bigcap_n\bigcup_{k\ge n}A_k$ ("무한히 많은 $A_n$이 일어남"). $\liminf A_n=\bigcup_n\bigcap_{k\ge n}A_k$ ("결국 항상 일어남").
- $X_n\to X$ a.s.인 것은 모든 $\varepsilon>0$에 대해 $P(|X_n-X|>\varepsilon\text{ i.o.})=0$인 것과 동치다.
- **BC1.** $\sum P(A_n)<\infty$이면 $P(A_n\text{ i.o.})=0$. 독립성이 필요 없다.
  - **증명:** $P(\bigcup_{k\ge n}A_k)\le\sum_{k\ge n}P(A_k)\to0$. (또는 $N=\sum1_{A_n}$에 대해 $EN<\infty$이므로 $N<\infty$ a.s.)
- **BC2.** $A_n$이 **독립**이고 $\sum P(A_n)=\infty$이면 $P(A_n\text{ i.o.})=1$.
  - **증명:** $P(\bigcap_{k=n}^NA_k^c)=\prod_{k=n}^N(1-P(A_k))\le\exp(-\sum_{k=n}^NP(A_k))\to0$ ($N\to\infty$).
- 표준 응용:
  - $\sum_{n\ge1}P(|X|\ge n)\le E|X|\le1+\sum_{n\ge1}P(|X|\ge n)$. 따라서 $E|X|<\infty$와 $\sum_nP(|X|\ge n)<\infty$는 동치다.
  - iid이고 $E|X_1|=\infty$이면 BC2에 의해 $|X_n|\ge n$이 i.o.로 일어난다. 그러면 $S_n/n$은 유한한 값으로 수렴할 수 없다 ($X_n/n=S_n/n-\frac{n-1}{n}\cdot\frac{S_{n-1}}{n-1}$이 0으로 가야 하므로). 즉 SLLN에서 적분가능 조건은 필요하다.
  - $X_n$ iid Exp(1)이면 $P(X_n>c\log n)=n^{-c}$이므로 $\limsup_n X_n/\log n=1$ a.s.

---

## 5. 가우시안 꼬리, 최대 부등식, 랜덤 급수, SLLN (10/7, 10/13)

### 5.1 가우시안 꼬리
$\phi(x)=e^{-x^2/2}/\sqrt{2\pi}$, $Z\sim N(0,1)$, $x>0$일 때

$$\Big(\frac1x-\frac1{x^3}\Big)\phi(x)\le P(Z>x)\le\frac{\phi(x)}{x}.$$

- **위쪽:** $\int_x^\infty\phi(y)\,dy\le\int_x^\infty\frac yx\phi(y)\,dy=\frac{\phi(x)}x$.
- **아래쪽:** $\frac{d}{dy}\big[-(\tfrac1y-\tfrac1{y^3})\phi(y)\big]=(1-\tfrac3{y^4})\phi(y)\le\phi(y)$를 $x$부터 $\infty$까지 적분한다.
- 결과: $x\to\infty$에서 $P(Z>x)\sim\phi(x)/x$.
- **정리.** $Z_n$이 iid $N(0,1)$이면 $\limsup_nZ_n/\sqrt{2\log n}=1$ a.s.
  - $c>1$: $P(Z_n>c\sqrt{2\log n})\le n^{-c^2}$ (충분히 큰 $n$)이므로 합이 유한하다. BC1에 의해 $\limsup\le c$.
  - $c<1$: $P(Z_n>c\sqrt{2\log n})\ge\frac{C}{n^{c^2}\sqrt{\log n}}$이므로 합이 발산한다. 독립이므로 BC2에 의해 $\limsup\ge c$.
- **반복대수의 법칙 (LIL, 증명 없음).** $X_i$ iid, 평균 0, 분산 1이면 $\limsup_nS_n/\sqrt{2n\log\log n}=1$ a.s.

### 5.2 Kolmogorov 최대 부등식
$X_1,\dots,X_n$이 독립이고 $EX_i=0$, $EX_i^2<\infty$이면

$$P\Big(\max_{1\le k\le n}|S_k|\ge\lambda\Big)\le\frac{\mathrm{Var}(S_n)}{\lambda^2}.$$

- **증명:** $A_k=\lbrace|S_k|\ge\lambda,\ |S_j|<\lambda\ (j<k)\rbrace$ (처음으로 $\lambda$를 넘는 시각이 $k$). 이들은 서로소다.
  $$ES_n^2\ge\sum_kE[S_n^21_{A_k}]\ge\sum_kE[S_k^21_{A_k}]+2\sum_kE[S_k1_{A_k}(S_n-S_k)]\ge\lambda^2\sum_kP(A_k).$$
  가운데 교차항은 $S_k1_{A_k}$가 $\sigma(X_1,\dots,X_k)$-가측이고 $S_n-S_k$와 독립이며 $E[S_n-S_k]=0$이므로 0이다.
- Chebyshev는 $|S_n|$ 하나만 통제한다. 이 부등식은 같은 상한으로 **경로 전체의 최댓값**을 통제한다. (나중에 보면 $S_n^2$이 서브마팅게일이므로 Doob 최대 부등식의 특수한 경우다.)

### 5.3 랜덤 급수
- **정리.** $X_n$이 독립이고 $EX_n=0$, $\sum_n\mathrm{Var}\,X_n<\infty$이면 $\sum X_n$은 a.s. 수렴한다.
  - **증명:** 최대 부등식을 꼬리에 쓰고 $N\to\infty$로 보내면
    $P(\sup_{k>m}|S_k-S_m|>\varepsilon)\le\varepsilon^{-2}\sum_{n>m}\mathrm{Var}\,X_n\to0$.
    $W_m=\sup_{j,k>m}|S_j-S_k|\le2\sup_{k>m}|S_k-S_m|$는 $m$에 대해 감소하고 확률수렴으로 0에 가므로 a.s.로 0에 간다. 즉 $S_n$은 a.s. Cauchy다.
  - §13에서 $L^2$ 마팅게일로 다시 증명한다. 두 증명을 비교해 둘 것.
- **Kolmogorov 3-급수 정리.** $X_n$이 독립이고 $A>0$, $Y_n=X_n1_{\lbrace|X_n|\le A\rbrace}$일 때, $\sum X_n$이 a.s. 수렴하는 것은 다음 셋이 모두 성립하는 것과 동치다.
  1. $\sum P(|X_n|>A)<\infty$
  2. $\sum EY_n$이 수렴
  3. $\sum\mathrm{Var}\,Y_n<\infty$
  - 충분성: (1)과 BC1에 의해 결국 $X_n=Y_n$이다. (3)에 의해 $\sum(Y_n-EY_n)$이 수렴하고, (2)를 더한다. 필요성은 CLT류 논증이 필요하다 (강의에서 다뤘는지 확인할 것).
- 예 ($\varepsilon_n$ iid $\pm1$):
  - $\sum\varepsilon_n/n$ (랜덤 조화급수)은 a.s. 수렴한다.
  - $\sum\varepsilon_n/n^\alpha$는 $\alpha>1/2$일 때만 a.s. 수렴한다. $\alpha\le1/2$이면 3-급수의 (3)이 깨진다.
  - 일반적으로 $a_n$이 실수열일 때 $\sum\varepsilon_na_n$이 a.s. 수렴하는 것은 $\sum a_n^2<\infty$와 동치다.

### 5.4 Kronecker 보조정리와 SLLN
- **Kronecker 보조정리.** $0<b_n\uparrow\infty$이고 $\sum_nx_n/b_n$이 수렴하면 $\frac1{b_n}\sum_{k=1}^nx_k\to0$이다.
  - **증명:** $r_n=\sum_{k>n}x_k/b_k\to0$으로 두면 $x_k=b_k(r_{k-1}-r_k)$. 부분합 공식(summation by parts)으로
    $$\sum_{k=1}^nx_k=b_1r_0-b_nr_n+\sum_{k=1}^{n-1}(b_{k+1}-b_k)r_k.$$
    $b_n$으로 나누면 첫 두 항은 0으로 가고, 마지막 항은 합이 $b_n-b_1$인 비음수 가중치에 대한 $r_k$의 가중평균이므로 Cesàro 논법으로 0으로 간다.
- **SLLN.** $X_i$가 iid이고 $E|X_1|<\infty$이면 $S_n/n\to EX_1$ a.s.
  - **$L^2$ 가정 아래 증명:** $Y_n=(X_n-\mu)/n$은 독립, 평균 0이고 $\sum\mathrm{Var}\,Y_n=\sigma^2\sum1/n^2<\infty$이다. 따라서 $\sum(X_n-\mu)/n$이 a.s. 수렴하고, Kronecker($b_n=n$)에 의해 $\frac1n\sum_{k\le n}(X_k-\mu)\to0$.
  - $L^1$만 가정하는 일반적인 경우는 절단 $X_n1_{\lbrace|X_n|\le n\rbrace}$과 BC1이 추가로 필요하다 (강의 범위 밖일 수 있음).
- **"Lazy janitor" (갱신 이론류 응용).** 전구 수명 $X_i$가 iid이고 $0<EX_i=\mu<\infty$이다. $T_n=X_1+\dots+X_n$, $N_t=\#\lbrace n\ge1:T_n\le t\rbrace$로 두면 $N_t/t\to1/\mu$ a.s.
  - **증명:** $T_{N_t}\le t<T_{N_t+1}$이므로
    $$\frac{T_{N_t}}{N_t}\le\frac t{N_t}<\frac{T_{N_t+1}}{N_t+1}\cdot\frac{N_t+1}{N_t}.$$
    $N_t\to\infty$ a.s.이므로 SLLN에 의해 양 끝이 $\mu$로 간다.
  - 수업의 "게으른" 버전이 교체 지연 $Y_i$가 있는 경우라면(수명 $X_i$, 다음 교체까지 지연 $Y_i$), 같은 논리로 전구가 켜져 있는 시간의 장기 비율이 $EX/(EX+EY)$로 간다. ※ 강의에서 정확히 어떤 형태였는지 노트로 확인할 것.

---

## 6. 분포수렴과 조임 (10/13, 10/14, 10/26, 10/28)

### 6.1 정의와 동치 조건
- **정의.** $X_n\Rightarrow X$는 모든 유계 연속 함수 $f$에 대해 $Ef(X_n)\to Ef(X)$라는 뜻이다. 분포에 대한 성질이므로 $X_n$들이 서로 다른 확률공간에 있어도 된다.
- **동치 조건 (10/14).**
  1. 모든 $f\in C_b(\mathbb R)$에 대해 $Ef(X_n)\to Ef(X)$
  2. 모든 유계 Lipschitz $f$에 대해 $Ef(X_n)\to Ef(X)$
  3. $F$의 모든 연속점 $x$에서 $F_n(x)\to F(x)$
  4. 모든 닫힌집합 $C$에 대해 $\limsup P(X_n\in C)\le P(X\in C)$, 모든 열린집합 $G$에 대해 $\liminf P(X_n\in G)\ge P(X\in G)$
  5. $P(X\in\partial A)=0$인 모든 $A$에 대해 $P(X_n\in A)\to P(X\in A)$
- **증명의 핵심:**
  - (2 ⇒ 3): 연속점 $x$를 잡는다. $g_\delta$를 $(-\infty,x]$에서 1, $[x+\delta,\infty)$에서 0, 그 사이에서 선형인 함수로 두면 $\limsup F_n(x)\le\lim Eg_\delta(X_n)=Eg_\delta(X)\le F(x+\delta)$. 같은 방법으로 $\liminf F_n(x)\ge F(x-\delta)$. $\delta\to0$으로 보내고 연속성을 쓴다.
  - (3 ⇒ 1): **Skorokhod 표현.** 같은 $U$로 $Y_n=F_n^{-1}(U)$, $Y=F^{-1}(U)$를 만들면 $Y_n\overset d=X_n$, $Y\overset d=X$이고 $Y_n\to Y$ a.s.이다 ($F^{-1}$의 불연속점은 가산 개뿐). 그러면 유계수렴정리로 $Ef(Y_n)\to Ef(Y)$.
- 주의: $X_n=1/n\Rightarrow0$이지만 $F_n(0)=0\not\to1=F(0)$이다. 불연속점에서는 수렴하지 않아도 된다.
- **연속사상 정리.** $X_n\Rightarrow X$이고 $g$가 연속이면 $g(X_n)\Rightarrow g(X)$.
- **Slutsky (유용함).** $X_n\Rightarrow X$이고 $Y_n\to c$ (확률수렴)이면 $X_n+Y_n\Rightarrow X+c$, $Y_nX_n\Rightarrow cX$.

### 6.2 조임(Tightness)
- **정의.** $\lbrace\mu_n\rbrace$이 tight하다는 것은 모든 $\varepsilon>0$에 대해 $\sup_n\mu_n([-M,M]^c)<\varepsilon$인 $M$이 있다는 뜻이다. 질량이 무한대로 새어 나가지 않는다는 뜻이다.
- **Helly 선택 정리.** 임의의 CDF 열 $F_n$에는 부분수열 $F_{n_k}$와 비감소 우연속 함수 $F$ (값은 $[0,1]$)가 있어서 $F$의 연속점에서 $F_{n_k}\to F$이다. 단, $F$는 결손(defective)일 수 있다: $F(\infty)-F(-\infty)<1$.
  - **증명:** 유리수 점에서 대각선 논법으로 수렴하는 부분수열을 뽑고, 우연속이 되도록 수정한다.
- **정리 (ℝ에서의 Prokhorov).** tight인 것과 상대 컴팩트한 것(모든 부분수열이 어떤 확률측도로 분포수렴하는 부분수열을 갖는 것)은 동치다.
  - tight ⇒ Helly의 극한이 결손 없음: 연속점 $M$에서 $F(M)-F(-M)\ge1-\varepsilon$.
  - 역방향: tight가 아니면 질량 $\varepsilon$ 이상이 계속 $[-k,k]$ 밖으로 나가는 부분수열이 있고, 그 어떤 부분극한도 확률측도가 될 수 없다 (닫힌집합 $\lbrace|x|\ge k\rbrace$에 대한 limsup 부등식).
- 판정법: 어떤 $p>0$에 대해 $\sup_nE|X_n|^p<\infty$이면 tight (Markov).
- **부분수열 논법.** tight이고 수렴하는 모든 부분수열의 극한이 같은 $\mu$이면 전체 수열이 $\mu$로 분포수렴한다. Lévy 연속성 정리 증명의 뼈대다.
- tight가 아닌 예: $X_n=n$, $N(0,n)$, Unif$[-n,n]$.

---

## 7. 특성함수, Lévy 연속성 정리, CLT (10/19, 10/26, 10/28)

### 7.1 정의와 성질
$\varphi_X(t)=Ee^{itX}=E\cos tX+iE\sin tX$.
- $\varphi(0)=1$, $|\varphi(t)|\le1$, $\varphi(-t)=\overline{\varphi(t)}$.
- 균등연속: $|\varphi(t+h)-\varphi(t)|\le E|e^{ihX}-1|\to0$ (DCT, $t$와 무관한 상한).
- $\varphi_{aX+b}(t)=e^{ibt}\varphi_X(at)$.
- $X,Y$가 독립이면 $\varphi_{X+Y}=\varphi_X\varphi_Y$.
- $\varphi$가 실수값인 것은 $X\overset d=-X$와 동치다.
- **모멘트.** $E|X|^n<\infty$이면 $\varphi\in C^n$이고 $\varphi^{(k)}(0)=i^kEX^k$. 특히 $EX=0$, $EX^2=\sigma^2$이면 $\varphi(t)=1-\frac{\sigma^2t^2}2+o(t^2)$.
- **테일러 오차.**
  $$\Big|e^{ix}-\sum_{k=0}^n\frac{(ix)^k}{k!}\Big|\le\min\Big(\frac{|x|^{n+1}}{(n+1)!},\ \frac{2|x|^n}{n!}\Big).$$
  $n=2$이면 $\le\min(|x|^3/6,\ x^2)$. CLT에서 $o(t^2)$를 엄밀하게 만드는 도구다.

| 분포 | $\varphi(t)$ |
| --- | --- |
| Bernoulli($p$) | $1-p+pe^{it}$ |
| Rademacher ($\pm1$) | $\cos t$ |
| Binomial($n,p$) | $(1-p+pe^{it})^n$ |
| Poisson($\lambda$) | $\exp(\lambda(e^{it}-1))$ |
| Uniform$[-a,a]$ | $\sin(at)/(at)$ |
| Exponential($\lambda$) | $\lambda/(\lambda-it)$ |
| $N(\mu,\sigma^2)$ | $\exp(i\mu t-\sigma^2t^2/2)$ |
| Cauchy | $e^{-\lvert t\rvert}$ |

- $N(0,1)$의 경우: 미분 후 부분적분하면 $\varphi'(t)=-t\varphi(t)$, $\varphi(0)=1$이므로 $\varphi(t)=e^{-t^2/2}$.

### 7.2 반전 공식과 유일성 (10/26)
- **반전 공식 (증명 없음).** $a<b$이면
  $$\lim_{T\to\infty}\frac1{2\pi}\int_{-T}^T\frac{e^{-ita}-e^{-itb}}{it}\varphi(t)\,dt=\mu((a,b))+\tfrac12\mu(\lbrace a\rbrace)+\tfrac12\mu(\lbrace b\rbrace).$$
  $\int|\varphi|<\infty$이면 유계 연속 밀도 $f(x)=\frac1{2\pi}\int e^{-itx}\varphi(t)\,dt$가 있다.
- **유일성.** $\varphi_X=\varphi_Y$이면 $X\overset d=Y$. 반전 공식이 원자가 아닌 끝점을 갖는 구간의 확률을 결정하고, 그것으로 CDF가 결정되기 때문이다.

### 7.3 Lévy 연속성 정리 (10/26)
- **조임 추정 부등식.** $u>0$이면
  $$P(|X|>2/u)\le\frac1u\int_{-u}^u(1-\varphi(t))\,dt.$$
  - **증명:** Fubini로 $\frac1u\int_{-u}^u(1-\varphi(t))\,dt=E\big[2\big(1-\frac{\sin uX}{uX}\big)\big]$. 피적분함수는 항상 $\ge0$이고, $|uX|\ge2$이면 $|\sin y/y|\le1/2$이므로 $\ge1$이다. 따라서 우변 $\ge P(|uX|\ge2)\ge P(|X|>2/u)$.
- **Lévy 연속성 정리.**
  - (a) $X_n\Rightarrow X$이면 모든 $t$에서 $\varphi_n(t)\to\varphi_X(t)$. ($\cos tx$, $\sin tx$는 유계 연속.)
  - (b) 모든 $t$에서 $\varphi_n(t)\to\varphi(t)$이고 $\varphi$가 **0에서 연속**이면 $(X_n)$은 tight이고, $\varphi$는 어떤 $X$의 특성함수이며, $X_n\Rightarrow X$이다.
- **(b)의 증명:**
  1. 조임: $|1-\varphi_n|\le2$이므로 유계수렴정리로 $\limsup_nP(|X_n|>2/u)\le\frac1u\int_{-u}^u(1-\varphi(t))\,dt$. $\varphi$가 0에서 연속이므로 $u\to0$일 때 우변은 0으로 간다. 유한 개의 $n$은 따로 처리하면 tight.
  2. 임의의 부분수열은 tight이므로 어떤 $Y$로 분포수렴하는 부분부분수열을 갖는다. (a)에 의해 $\varphi_Y=\varphi$.
  3. 유일성에 의해 모든 부분극한의 분포가 같으므로 전체 수열이 수렴한다 (부분수열 논법).
- 0에서의 연속성이 필요한 예: $X_n\sim N(0,n)$이면 $\varphi_n(t)=e^{-nt^2/2}\to1_{\lbrace t=0\rbrace}$. 극한이 0에서 불연속이고, 수열은 tight가 아니다.

### 7.4 중심극한정리 (CLT, 10/19)
- **정리.** $X_i$가 iid이고 $EX_1=\mu$, $0<\mathrm{Var}\,X_1=\sigma^2<\infty$이면
  $$\frac{S_n-n\mu}{\sigma\sqrt n}\Rightarrow N(0,1).$$
- **증명:** $\mu=0$, $\sigma=1$로 놓아도 된다. $\varphi_{S_n/\sqrt n}(t)=\varphi(t/\sqrt n)^n$이다.
  1. 테일러 오차에 의해 $\big|\varphi(t/\sqrt n)-(1-\frac{t^2}{2n})\big|\le\frac{t^2}nE\big[\min\big(\frac{|t||X|^3}{6\sqrt n},X^2\big)\big]=o(1/n)$ (DCT, 지배함수 $X^2$).
  2. 보조정리: $|z_i|,|w_i|\le1$이면 $|\prod z_i-\prod w_i|\le\sum|z_i-w_i|$. 또는: 복소수 $c_n\to c$이면 $(1+c_n/n)^n\to e^c$.
  3. 따라서 $\varphi(t/\sqrt n)^n\to e^{-t^2/2}$이고, Lévy 연속성 정리로 결론.
- 응용: 이항분포의 정규 근사 (de Moivre–Laplace), Poisson($n$)의 정규 근사.

### 7.5 몬테카를로 적분의 오차 (10/28)
- $I=\int_{[0,1]^d}f(x)\,dx$, $f\in L^2$. $U_i$ iid Unif$([0,1]^d)$, $\hat I_n=\frac1n\sum_{i\le n}f(U_i)$.
- SLLN: $\hat I_n\to I$ a.s. CLT: $\sqrt n(\hat I_n-I)\Rightarrow N(0,\sigma_f^2)$, 여기서 $\sigma_f^2=\int f^2-I^2$.
- 오차 크기는 $\sigma_f/\sqrt n$로 **차원 $d$와 무관**하다 (격자 방법은 대략 $n^{-k/d}$).
- 근사 95% 신뢰구간: $\hat I_n\pm1.96\,\hat\sigma_n/\sqrt n$ (표본 표준편차를 넣어도 되는 이유는 Slutsky).

---

## 8. $L^p$ 공간 (10/28, 11/2)

- $\lVert X\rVert_p=(E|X|^p)^{1/p}$ ($1\le p<\infty$), $\lVert X\rVert_\infty$는 본질적 상한. a.s. 같은 것끼리는 같은 원소로 본다.
- **Hölder.** $\frac1p+\frac1q=1$이면 $E|XY|\le\lVert X\rVert_p\lVert Y\rVert_q$. $p=q=2$이면 Cauchy–Schwarz.
- **Minkowski.** $\lVert X+Y\rVert_p\le\lVert X\rVert_p+\lVert Y\rVert_p$.
- 확률공간에서는 $1\le p\le q$이면 $\lVert X\rVert_p\le\lVert X\rVert_q$이다 (볼록함수 $x^{q/p}$에 Jensen). 따라서 $L^q\subset L^p$.
- **완비성 (Riesz–Fischer).** $1\le p<\infty$이면 $L^p$는 완비 공간이다.
  - **증명:**
    1. Cauchy 수열 $(X_n)$에서 $\lVert X_{n_{k+1}}-X_{n_k}\rVert_p<2^{-k}$인 부분수열을 뽑는다.
    2. $W=\sum_k|X_{n_{k+1}}-X_{n_k}|$로 두면 Minkowski와 MCT로 $\lVert W\rVert_p\le\sum_k2^{-k}<\infty$. 따라서 $W<\infty$ a.s.이고, $X_{n_k}$는 a.s. 절대수렴하는 급수이므로 a.s. 극한 $X$가 있다.
    3. Fatou: $n\ge N(\varepsilon)$이면 $E|X-X_n|^p\le\liminf_kE|X_{n_k}-X_n|^p\le\varepsilon^p$. 따라서 $X\in L^p$이고 $X_n\to X$ ($L^p$).
  - 부산물: $L^p$ 수렴하면 어떤 부분수열이 a.s. 수렴한다.
- $L^2$는 내적 $\langle X,Y\rangle=E[XY]$를 갖는 Hilbert 공간이다.
- **사영 정리.** 닫힌 부분공간 $K$에 대해 $\lVert X-Y\rVert_2$를 최소화하는 $Y\in K$가 (a.s.) 유일하게 존재하고, $X-Y\perp K$로 특징지어진다.
  - 존재 증명: 최소화 수열이 평행사변형 법칙에 의해 Cauchy가 되고, 완비성으로 극한을 잡는다.

---

## 9. 조건부 기댓값 (11/2, 11/4)

### 9.1 동기
$P(A)>0$이면 $E[X|A]=E[X1_A]/P(A)$이다. 분할 $\lbrace A_i\rbrace$이 생성하는 $\mathcal G$에 대해서는 $E[X|\mathcal G]=\sum_iE[X|A_i]1_{A_i}$이다. 즉 "$\mathcal G$의 정보로 본 $X$의 최선의 추측"이고, **확률변수**다.

### 9.2 정의, 유일성, 존재
- **정의.** $X\in L^1$, $\mathcal G\subset\mathcal F$. $Y=E[X|\mathcal G]$는 다음을 만족하는 확률변수다.
  - (i) $Y$는 $\mathcal G$-가측이고 적분가능
  - (ii) 모든 $A\in\mathcal G$에 대해 $E[Y1_A]=E[X1_A]$
- (ii)는 표준 기계로 모든 유계 $\mathcal G$-가측 $Z$에 대해 $E[YZ]=E[XZ]$로 확장된다.
- **유일성.** $Y,Y'$이 모두 조건을 만족하면 $A=\lbrace Y-Y'>\varepsilon\rbrace\in\mathcal G$에 대해 $0=E[(Y-Y')1_A]\ge\varepsilon P(A)$.
- **존재 ($L^2$ 사영, 11/4).**
  1. $X\in L^2$: $K=L^2(\Omega,\mathcal G,P)$는 $L^2(\Omega,\mathcal F,P)$의 닫힌 부분공간이다 ($L^2$의 완비성이 여기서 쓰인다). $Y$를 $X$의 $K$ 위로의 사영이라 하면 $X-Y\perp1_A$ ($A\in\mathcal G$)이므로 (ii)가 성립한다.
  2. $X\ge0$, $X\in L^1$: $X\wedge n\uparrow X$이고 $Y_n=E[X\wedge n|\mathcal G]$는 단조성에 의해 증가한다. $Y=\lim Y_n$으로 두고 MCT로 (ii)를 확인한다.
  3. 일반적인 경우: $X=X^+-X^-$.
  - (다른 방법: Radon–Nikodym 정리.)

### 9.3 성질 (모두 a.s.)
1. 선형성.
2. 단조성: $X\le X'$이면 $E[X|\mathcal G]\le E[X'|\mathcal G]$. 따라서 $|E[X|\mathcal G]|\le E[|X|\,|\mathcal G]$.
3. $E[E[X|\mathcal G]]=EX$ ($A=\Omega$).
4. $X$가 $\mathcal G$-가측이면 $E[X|\mathcal G]=X$.
5. $X$가 $\mathcal G$와 독립이면 $E[X|\mathcal G]=EX$. ($E[X1_A]=EX\cdot P(A)$이므로.)
6. **Tower.** $\mathcal H\subset\mathcal G$이면 $E[E[X|\mathcal G]|\mathcal H]=E[X|\mathcal H]=E[E[X|\mathcal H]|\mathcal G]$. 작은 σ-대수가 이긴다.
   - **증명:** $A\in\mathcal H\subset\mathcal G$이면 $E[E[X|\mathcal G]1_A]=E[X1_A]$. 두 번째 등식은 $E[X|\mathcal H]$가 $\mathcal G$-가측이므로 성질 4.
7. **Taking out what is known.** $Z$가 $\mathcal G$-가측이고 $X$, $ZX\in L^1$이면 $E[ZX|\mathcal G]=ZE[X|\mathcal G]$.
   - **증명:** $Z=1_B$ ($B\in\mathcal G$)이면 $E[1_BX1_A]=E[X1_{A\cap B}]=E[E[X|\mathcal G]1_B1_A]$. 이후 단순함수 → 비음수(MCT) → 일반.
8. **조건부 Jensen.** $\varphi$가 볼록이면 $\varphi(E[X|\mathcal G])\le E[\varphi(X)|\mathcal G]$. 따라서 $\lVert E[X|\mathcal G]\rVert_p\le\lVert X\rVert_p$ (축소 사상).
9. 조건부 MCT, Fatou, DCT.
10. **최선 예측 ($L^2$).** $E[X|\mathcal G]$는 $\mathcal G$-가측 $Y\in L^2$ 중에서 $E(X-Y)^2$를 최소화한다.
    - 피타고라스: $EX^2=E(E[X|\mathcal G])^2+E(X-E[X|\mathcal G])^2$.
    - 분산 분해: $\mathrm{Var}\,X=E[\mathrm{Var}(X|\mathcal G)]+\mathrm{Var}(E[X|\mathcal G])$.

### 9.4 계산 예
- $E[X|Y]:=E[X|\sigma(Y)]=g(Y)$인 Borel 함수 $g$가 있다. 결합밀도 $f(x,y)$가 있으면 $g(y)=\int xf(x,y)\,dx\big/\int f(x,y)\,dx$.
- $X,Y$가 독립이면 $E[h(X,Y)|X]=g(X)$, 여기서 $g(x)=E[h(x,Y)]$ ("$X$를 얼려라").
- $X_1,\dots,X_n$이 iid이고 적분가능하면 $E[X_1|S_n]=S_n/n$ (대칭성: 모든 $E[X_i|S_n]$이 같고 합이 $S_n$).
- 이변량 정규분포이면 $E[X|Y]=EX+\frac{\mathrm{Cov}(X,Y)}{\mathrm{Var}\,Y}(Y-EY)$.

---

## 10. 마팅게일, 마팅게일 변환, 정지 시간 (11/9)

### 10.1 정의
- 필트레이션: $\mathcal F_0\subset\mathcal F_1\subset\cdots\subset\mathcal F$.
- 적합(adapted): $X_n$이 $\mathcal F_n$-가측. 가예측(predictable): $H_n$이 $\mathcal F_{n-1}$-가측.
- **마팅게일:** $X_n\in L^1$, 적합, $E[X_{n+1}|\mathcal F_n]=X_n$. 서브마팅게일은 $\ge$, 슈퍼마팅게일은 $\le$.
  - 기억법: 서브마팅게일은 위로 가는 경향이 있다. 슈퍼마팅게일은 이름과 달리 내려간다 (카지노에서 도박꾼의 재산).
- 결과: $m\ge n$이면 $E[X_m|\mathcal F_n]=X_n$ (tower), $EX_n=EX_0$.
- **볼록 변환.** $X$가 마팅게일이고 $\varphi$가 볼록, $\varphi(X_n)\in L^1$이면 $\varphi(X_n)$은 서브마팅게일이다 (조건부 Jensen). $X$가 서브마팅게일이면 $\varphi$가 볼록이면서 **비감소**여야 한다. 예: $|X_n|$, $X_n^2$, $X_n^+$, $(X_n-a)^+$.

### 10.2 대표적인 예
1. $S_n=\sum_{k\le n}\xi_k$, $\xi_k$는 독립이고 평균 0.
2. $S_n^2-\sum_{k\le n}\mathrm{Var}\,\xi_k$ ($\xi_k\in L^2$, 독립, 평균 0).
3. $M_n=\prod_{k\le n}\xi_k$, $\xi_k\ge0$는 독립이고 $E\xi_k=1$.
4. 지수 마팅게일: $\xi_k$ iid, $\psi(\theta)=Ee^{\theta\xi}<\infty$이면 $e^{\theta S_n}/\psi(\theta)^n$. 비대칭 랜덤워크($P(\xi=1)=p$, $q=1-p$)에서는 $(q/p)^{S_n}$.
5. Doob 마팅게일: $Z\in L^1$에 대해 $X_n=E[Z|\mathcal F_n]$.
6. Pólya 항아리에서 빨간 공의 비율.
7. Galton–Watson 과정: $Z_n/m^n$ ($m$은 자손 수의 평균).
8. $\xi_k$ iid, 평균 $\mu$일 때 $S_n-n\mu$.

### 10.3 마팅게일 변환
- $(H\cdot X)_n=\sum_{k=1}^nH_k(X_k-X_{k-1})$, $H$는 가예측. "$k$번째 판에 $H_k$만큼 건다."
- **정리.** $X$가 마팅게일이고 각 $H_n$이 유계이면 $H\cdot X$는 마팅게일이다. $X$가 슈퍼(서브)마팅게일이고 $0\le H_n\le c_n$이면 $H\cdot X$도 슈퍼(서브)마팅게일이다.
  - **증명:** taking out what is known으로 $E[H_{n+1}(X_{n+1}-X_n)|\mathcal F_n]=H_{n+1}E[X_{n+1}-X_n|\mathcal F_n]$.
- 해석: 공정한 게임에서는 예측 가능한 어떤 베팅 전략으로도 기대 이득을 만들 수 없다.

### 10.4 정지 시간
- $T:\Omega\to\lbrace0,1,2,\dots,\infty\rbrace$가 정지 시간이라는 것은 모든 $n$에 대해 $\lbrace T=n\rbrace\in\mathcal F_n$ (동치로 $\lbrace T\le n\rbrace\in\mathcal F_n$)이라는 뜻이다. 지금까지의 정보만으로 지금 멈출지 결정할 수 있어야 한다.
- 예: 첫 도달 시간 $T_A=\inf\lbrace n:X_n\in A\rbrace$, 상수, $S\wedge T$, $S\vee T$, $T+k$ ($k\ge0$).
- 정지 시간이 아닌 예: 마지막 방문 시각, 최댓값에 도달한 시각, $T-1$.
- $\mathcal F_T=\lbrace A:A\cap\lbrace T\le n\rbrace\in\mathcal F_n\ \forall n\rbrace$.

### 10.5 ABRACADABRA (보너스 문제 3)
원숭이가 26글자를 iid 균등하게 타이핑한다. $T$는 ABRACADABRA(11글자)가 처음 완성되는 시각이다.
- **$T<\infty$ a.s.** 서로소인 블록 $\lbrace11k+1,\dots,11k+11\rbrace$들은 독립이고, 각 블록이 정확히 그 단어일 확률은 $p=26^{-11}$이다. 따라서 $P(T>11k)\le(1-p)^k\to0$.
  - 더 나아가 $ET=\sum_nP(T>n)\le11\sum_k(1-p)^k=11/p<\infty$.
- **$ET=26^{11}+26^4+26$ (카지노 논증).**
  1. 매 시각 새 도박꾼이 \$1을 들고 와서 ABRACADABRA의 글자를 차례로, 공정한 배당(맞히면 26배)으로 전 재산을 건다.
  2. 카지노의 누적 순이익 $M_n$은 증분이 유계인 마팅게일이고 $ET<\infty$이므로 OST (c)에 의해 $EM_T=0$.
  3. 시각 $T$까지 카지노가 받은 돈은 $T$이다. 지불해야 하는 돈은 아직 살아 있는 도박꾼들의 재산으로, $26^{11}$ (전체 단어) $+26^4$ (ABRA) $+26$ (A)이다. 이 항들은 단어의 접두사이면서 접미사인 부분에 대응한다.
- 같은 방법으로 공정한 동전에서 HH의 대기시간 기댓값은 $2^2+2=6$, HT는 $2^2=4$이다.

---

## 11. 정지된 마팅게일과 선택 정지 정리 (11/16)

### 11.1 정지된 마팅게일
$$X^T_n=X_{T\wedge n}=X_0+\sum_{k=1}^n1_{\lbrace T\ge k\rbrace}(X_k-X_{k-1}).$$
$\lbrace T\ge k\rbrace=\lbrace T\le k-1\rbrace^c\in\mathcal F_{k-1}$이므로 $H_k=1_{\lbrace T\ge k\rbrace}$는 가예측이다. 따라서 $X^T$는 마팅게일이다 (서브/슈퍼도 보존). 특히 모든 $n$에 대해 $EX_{T\wedge n}=EX_0$.

### 11.2 선택 정지 정리 (OST)
$X$가 마팅게일이고 $T$가 정지 시간일 때, 다음 중 하나가 성립하면 $EX_T=EX_0$이다.
- **(a)** $T\le N$ (유계): $X_T=X_{T\wedge N}$이므로 바로 나온다.
- **(b)** $T<\infty$ a.s.이고 모든 $n$에 대해 $|X_{T\wedge n}|\le K$: $X_{T\wedge n}\to X_T$ a.s.이므로 유계수렴정리.
- **(c)** $ET<\infty$이고 $|X_n-X_{n-1}|\le K$: $|X_{T\wedge n}|\le|X_0|+KT\in L^1$이므로 DCT.

추가로:
- 슈퍼마팅게일이면 같은 조건에서 $EX_T\le EX_0$. 비음수 슈퍼마팅게일이고 $T<\infty$ a.s.이면 다른 조건 없이 Fatou로 $EX_T\le EX_0$.
- 유계 정지 시간 $S\le T\le N$이면 $E[X_T|\mathcal F_S]=X_S$ (확장판, 강의에서 했는지 확인할 것).
- **반례.** 단순 대칭 랜덤워크(SRW) $S_0=0$, $T=\inf\lbrace n:S_n=1\rbrace$. $T<\infty$ a.s.이지만 $ES_T=1\ne0$. 실패 원인은 $ET=\infty$이고 $S_{T\wedge n}$이 아래로 유계가 아니라는 것.
- **실전 요령.** 항상 $T\wedge n$에서 시작하고, $n\to\infty$ 극한을 DCT, MCT, 유계수렴정리 중 하나로 정당화한다.

### 11.3 응용
**1. 대칭 도박꾼의 파산.** $a,b>0$는 정수, $T=\inf\lbrace n:S_n\in\lbrace-a,b\rbrace\rbrace$.
- $T<\infty$ a.s.: $+1$이 $a+b$번 연속으로 나오면 반드시 탈출한다 (블록 논증).
- $S_{T\wedge n}$이 유계이므로 $ES_T=0$, 따라서 $P(S_T=b)=\frac a{a+b}$.
- $S_n^2-n$이 마팅게일이므로 $ES_{T\wedge n}^2=E(T\wedge n)$. 좌변은 유계수렴, 우변은 MCT로 극한을 취하면 $ET=ES_T^2=ab$.

**2. 비대칭 랜덤워크** ($p\ne q$).
- $(q/p)^{S_n}$으로부터 $P(S_T=b)=\dfrac{1-(q/p)^{-a}}{(q/p)^b-(q/p)^{-a}}$.
- $S_n-n(p-q)$로부터 $ET=\dfrac{ES_T}{p-q}$.

**3. Wald 항등식 (보너스 문제 4).** $\xi_i$가 iid이고 $E|\xi_1|<\infty$, $\mu=E\xi_1$, $T$는 정지 시간.
- **$T$가 유계일 때:** $S_n-n\mu$가 마팅게일이므로 OST (a)에 의해 $ES_T=\mu ET$.
- **$ET<\infty$일 때:** $T\wedge n$에 적용한 뒤 극한을 취한다. $|S_{T\wedge n}|\le\sum_{k\le T}|\xi_k|$이고, 비음수 경우에 MCT를 쓰면 $E\sum_{k\le T}|\xi_k|=E|\xi_1|\,ET<\infty$이므로 DCT.
- **직접 증명:** $S_T=\sum_k\xi_k1_{\lbrace T\ge k\rbrace}$이고 $\lbrace T\ge k\rbrace\in\mathcal F_{k-1}$은 $\xi_k$와 독립이므로 $ES_T=\sum_k\mu P(T\ge k)=\mu ET$. 합과 기댓값의 교환은 $|\xi|$로 정당화한다.
- **Wald 2.** $E\xi=0$, $E\xi^2=\sigma^2$, $ET<\infty$이면 $ES_T^2=\sigma^2ET$.
- 따름: SRW의 $T=\inf\lbrace n:S_n=1\rbrace$은 $ET=\infty$이다. 그렇지 않으면 $1=ES_T=0\cdot ET=0$이 되어 모순.

---

## 12. 상향횡단 보조정리와 마팅게일 수렴 정리 (11/18)

### 12.1 상향횡단
- $a<b$에 대해 $U_n[a,b]$는 $X_0,\dots,X_n$이 $[a,b]$를 아래($\le a$)에서 위($\ge b$)로 완전히 가로지른 횟수다.
- **상향횡단 보조정리.** $X$가 서브마팅게일이면
  $$(b-a)\,EU_n[a,b]\le E(X_n-a)^+-E(X_0-a)^+.$$
- **증명:**
  1. $Y_n=a+(X_n-a)^+$는 서브마팅게일이고 $[a,b]$의 상향횡단 횟수는 $X$와 같다.
  2. 전략 $H$: $Y$가 $a$에 닿으면 사기 시작하고, $Y\ge b$가 되면 판다. $H$는 0/1값의 가예측 과정이다.
  3. 완전한 횡단마다 이득이 $b-a$ 이상이고, 마지막 미완성 구간의 손익은 $Y_n-a\ge0$이다. 따라서 $(b-a)U_n\le(H\cdot Y)_n$.
  4. $1-H\ge0$이므로 $(1-H)\cdot Y$는 서브마팅게일이고 $E((1-H)\cdot Y)_n\ge0$. 따라서 $E(H\cdot Y)_n\le E(Y_n-Y_0)=E(X_n-a)^+-E(X_0-a)^+$.

### 12.2 수렴 정리
- **정리 (Doob).** $X$가 서브마팅게일이고 $\sup_nEX_n^+<\infty$이면 $X_n\to X_\infty$ a.s.이고 $E|X_\infty|<\infty$.
- **증명:**
  1. $EU_n[a,b]\le(EX_n^++|a|)/(b-a)$가 $n$에 대해 유계이므로, MCT로 $U_\infty[a,b]<\infty$ a.s.
  2. 따라서 $P(\liminf X_n<a<b<\limsup X_n)=0$. 유리수 $a<b$에 대한 가산 합집합을 취하면 $\lim X_n$이 $[-\infty,\infty]$에 a.s. 존재한다.
  3. Fatou: $EX_\infty^+\le\liminf EX_n^+<\infty$. 또 $EX_n^-=EX_n^+-EX_n\le EX_n^+-EX_0$이므로 $EX_\infty^-<\infty$. 따라서 $X_\infty$는 a.s. 유한하고 적분가능하다.
- 서브마팅게일에서는 $\sup EX_n^+<\infty$와 $\sup E|X_n|<\infty$가 동치다.
- **따름정리.** 비음수 슈퍼마팅게일은 a.s. 수렴하고 $EX_\infty\le EX_0$이다. ($-X$는 서브마팅게일이고 $(-X_n)^+=0$.)
- **a.s. 수렴이 $L^1$ 수렴을 뜻하지는 않는다:**
  - $\xi_i$ iid, $P(\xi=0)=P(\xi=2)=\frac12$, $M_n=\prod_{i\le n}\xi_i$: $M_n\to0$ a.s.이지만 $EM_n=1$.
  - $S_{T\wedge n}$ ($T$는 1에 처음 도달하는 시각): $\to1$ a.s.이지만 $ES_{T\wedge n}=0$.
  - 임계 Galton–Watson ($m=1$): $Z_n\to0$ a.s.이지만 $EZ_n=1$.
  - $L^1$ 수렴과 동치인 조건은 균등적분가능성(UI)이다. 이후 강의 주제일 가능성이 있다.
- 응용:
  - Pólya 항아리 비율은 a.s. 수렴한다 (빨강 1, 파랑 1로 시작하면 극한은 Unif(0,1)).
  - Galton–Watson: $Z_n/m^n\to W$ a.s.
  - SRW는 수렴하지 않으므로 $L^1$ 유계가 아니다 ($E|S_n|\asymp\sqrt n$).

---

## 13. $L^2$ 마팅게일과 랜덤 급수 (11/18, 11/23)

- **직교 증분.** $X$가 마팅게일이고 $EX_n^2<\infty$이면, $m<n$일 때
  $$E[(X_m-X_{m-1})(X_n-X_{n-1})]=E\big[(X_m-X_{m-1})\,E[X_n-X_{n-1}|\mathcal F_{n-1}]\big]=0.$$
  같은 이유로 $Y\in L^2(\mathcal F_m)$이면 $E[Y(X_n-X_m)]=0$.
- **피타고라스.** $EX_n^2=EX_0^2+\sum_{k=1}^nE(X_k-X_{k-1})^2$이고, $m\le n$이면 $E(X_n-X_m)^2=EX_n^2-EX_m^2$.
- **정리 ($L^2$ 마팅게일 수렴).** $\sup_nEX_n^2<\infty$ (동치로 $\sum_kE(\Delta X_k)^2<\infty$)이면 $X_n\to X_\infty$가 a.s.와 $L^2$에서 **모두** 성립한다. 또한 $EX_\infty^2=\lim EX_n^2$이고 $X_n=E[X_\infty|\mathcal F_n]$.
- **증명:**
  1. $L^2$ 유계이면 $L^1$ 유계이므로 §12에 의해 a.s. 수렴한다.
  2. $E(X_n-X_m)^2=\sum_{k=m+1}^nE(\Delta X_k)^2\to0$이므로 $L^2$-Cauchy다. 완비성으로 $L^2$ 극한이 있고, 그 부분수열이 a.s. 수렴하므로 $X_\infty$와 같다. (또는 Fatou: $E(X_\infty-X_m)^2\le\sum_{k>m}E(\Delta X_k)^2\to0$.)
  3. $X_n=E[X_\infty|\mathcal F_n]$: $A\in\mathcal F_n$이고 $N\ge n$이면 $E[X_n1_A]=E[X_N1_A]$. $N\to\infty$로 보내면 $L^2$ 수렴에 의해 $E[X_\infty1_A]$가 된다.
- **응용 (11/23): 랜덤 급수.** $\xi_n$이 독립이고 $E\xi_n=0$, $\sum\mathrm{Var}\,\xi_n<\infty$이면 $S_n$은 $L^2$ 유계 마팅게일이다. 따라서 $\sum\xi_n$은 a.s.와 $L^2$에서 수렴하고 $E(\sum\xi_n)^2=\sum\mathrm{Var}\,\xi_n$.
  - §5.3의 Kolmogorov 최대 부등식을 이용한 증명과 비교해 둘 것. "두 가지 방법으로 증명하라"는 시험에 잘 나오는 형태다.
  - Kronecker와 합치면 $L^2$ SLLN을 다시 증명할 수 있다.
  - 예: $\sum\varepsilon_n/n$은 수렴하고 $E(\sum\varepsilon_n/n)^2=\pi^2/6$.

---

## 14. 시험 직전 체크리스트

- [ ] 조건부 기댓값이나 마팅게일을 쓰기 전에 **적분가능성**을 확인했는가?
- [ ] OST: 조건 (a), (b), (c) 중 어느 것인지 명시했는가? 막히면 $T\wedge n$에서 시작하고 극한을 정당화한다.
- [ ] BC2를 쓸 때 독립성이 있는가?
- [ ] 분포수렴에서 CDF 수렴은 **연속점에서만** 요구된다.
- [ ] Lévy 연속성 정리: 극한 함수가 0에서 연속인지 (또는 tight인지) 확인했는가?
- [ ] 마팅게일이 a.s. 수렴한다고 해서 $EX_\infty=EX_0$이라고 결론 내리지 않았는가?
- [ ] 정지 시간: $\lbrace T\le n\rbrace\in\mathcal F_n$ — 미래를 보면 안 된다.
- [ ] Taking out what is known은 $Z$가 $\mathcal G$-가측일 때만 쓸 수 있다.
- [ ] 독립이면 무상관이지만 역은 거짓이다 (예: $X\sim N(0,1)$, $Y=X^2$).
- [ ] 서브마팅게일에 볼록함수를 합성할 때는 **비감소** 조건도 필요하다.

---

## 15. 노트에만 있는 내용 (11/23–11/30)

### 15.1 랜덤 급수 정리의 역 (11/23)
$X_k$가 독립이고 $EX_k=0$, $\sigma_k^2=\mathrm{Var}\,X_k$일 때:
- **(a)** $\sum\sigma_k^2<\infty$이면 $\sum X_k$는 a.s. 수렴한다 ($L^2$ 마팅게일).
- **(b)** 모든 $k$에서 $|X_k|\le K$이고 $\sum X_k$가 a.s. 수렴하면 $\sum\sigma_k^2<\infty$이다.

**(b)의 증명:**
1. $M_n=\sum_{k\le n}X_k$, $A_n=\sum_{k\le n}\sigma_k^2$로 두면 $N_n=M_n^2-A_n$은 마팅게일이다.
2. $T=\inf\lbrace n:|M_n|>c\rbrace$로 둔다. 급수가 a.s. 수렴하므로 $\sup_n|M_n|<\infty$ a.s.이고, $c$를 크게 잡으면 $P(T=\infty)>0$이다.
3. 유계 정지 시간 $n\wedge T$에 OST를 쓰면 $0=EN_{n\wedge T}$, 즉 $EA_{n\wedge T}=EM_{n\wedge T}^2\le(c+K)^2$. 넘어갈 때 한 걸음이 $K$ 이하이므로 $|M_{n\wedge T}|\le c+K$이다.
4. $\lbrace T=\infty\rbrace$ 위에서는 $A_{n\wedge T}=A_n$이므로 $A_n\,P(T=\infty)\le(c+K)^2$. 따라서 $A_\infty<\infty$.

**보조정리 (대칭화).** $X_k$가 독립이고 $|X_k|\le K$이며 $\sum X_k$가 a.s. 수렴하면, $\sum EX_k$와 $\sum\sigma_k^2$도 수렴한다.
- 독립 복사본 $\tilde X_k$를 잡고 $Z_k=X_k-\tilde X_k$로 두면, $Z_k$는 대칭이고 평균 0, $|Z_k|\le2K$, $\mathrm{Var}\,Z_k=2\sigma_k^2$이며 $\sum Z_k$가 수렴한다.
- (b)에 의해 $\sum\sigma_k^2<\infty$. 그러면 (a)에 의해 $\sum(X_k-EX_k)$가 수렴하므로 $\sum EX_k$도 수렴한다.

**따름정리.** $\varepsilon_k$가 iid 부호일 때 $\sum\varepsilon_k/k^\alpha$가 수렴하는 것은 $\alpha>\frac12$와 동치다.

### 15.2 균등적분가능성 (UI, 11/25)
- $X\in L^1$이면 모든 $\varepsilon$에 대해 $\delta$가 있어서 $P(A)\le\delta$이면 $E[|X|1_A]\le\varepsilon$이다. 또 $E[|X|1_{\lbrace|X|\ge K\rbrace}]\le\varepsilon$인 $K$가 있다.
- **정의.** $\mathcal C\subset L^1$이 UI라는 것은 모든 $\varepsilon>0$에 대해 $\sup_{X\in\mathcal C}E[|X|1_{\lbrace|X|\ge K\rbrace}]\le\varepsilon$인 $K$가 있다는 뜻이다.
- 성질:
  - UI이면 $\sup E|X|<\infty$. 역은 거짓이다 ($n1_{[0,1/n]}$).
  - 충분조건: 어떤 $p>1$에 대해 $\sup E|X|^p<\infty$, 또는 $|X|\le Y\in L^1$.
- **보조정리.** $X\in L^1$이면 $\lbrace E[X\mid\mathcal G]:\mathcal G\subset\mathcal F\rbrace$는 UI이다.
  - **증명:** $Y=E[X\mid\mathcal G]$로 두면 $P(|Y|\ge K)\le E|X|/K\le\delta$. 그리고 $\lbrace|Y|\ge K\rbrace\in\mathcal G$이므로 $E[|Y|1_{\lbrace|Y|\ge K\rbrace}]\le E[E[|X|\mid\mathcal G]1_{\lbrace|Y|\ge K\rbrace}]=E[|X|1_{\lbrace|Y|\ge K\rbrace}]\le\varepsilon$.
- **정리.** $X_n\to X$ ($L^1$) $\iff$ $X_n\to X$ (확률수렴)이고 $\lbrace X_n\rbrace$이 UI.

### 15.3 Doob 상향 수렴, Kolmogorov 0-1, Lévy 하향 수렴, SLLN (11/25)
- **Doob 상향 수렴.** $X\in L^1$이면 $M_n=E[X\mid\mathcal F_n]\to E[X\mid\mathcal F_\infty]$가 a.s.와 $L^1$에서 성립한다.
  - $L^1$ 유계 ⇒ a.s. 수렴, UI ⇒ $L^1$ 수렴. 극한은 π-system $\bigcup_n\mathcal F_n$ 위에서 정의를 확인해 식별한다.
- **Kolmogorov 0-1 법칙.** $X_n$이 독립이고 $\mathcal T=\bigcap_n\sigma(X_n,X_{n+1},\dots)$일 때, $A\in\mathcal T$이면 $P(A)\in\lbrace0,1\rbrace$.
  - 예: $\lbrace\sum X_n\text{ 수렴}\rbrace\in\mathcal T$이지만 $\lbrace\sum X_n=5\rbrace\notin\mathcal T$.
  - **증명:** $M_n=E[1_A\mid\mathcal F_n]=P(A)$ (독립성). Doob 상향 수렴으로 $M_n\to1_A$ a.s.이므로 $P(A)=1_A$ a.s.
- **Lévy 하향 수렴 (역방향 마팅게일).** $\mathcal G_{-1}\supset\mathcal G_{-2}\supset\cdots$, $\mathcal G_{-\infty}=\bigcap_n\mathcal G_{-n}$, $Y\in L^1$일 때 $M_{-n}=E[Y\mid\mathcal G_{-n}]\to E[Y\mid\mathcal G_{-\infty}]$가 a.s.와 $L^1$에서 성립한다.
- **SLLN ($L^1$) 증명:**
  1. $\mathcal G_{-n}=\sigma(S_n,S_{n+1},\dots)=\sigma(S_n,X_{n+1},X_{n+2},\dots)$로 둔다.
  2. 대칭성과, $X_{n+1},\dots$가 $(X_1,S_n)$과 독립이라는 사실로 $E[X_1\mid\mathcal G_{-n}]=S_n/n$.
  3. Lévy 하향 수렴으로 $S_n/n\to E[X_1\mid\mathcal G_{-\infty}]$ (a.s.와 $L^1$).
  4. 극한은 꼬리 가측이다 (유한 개의 항은 극한에 영향을 주지 않는다). 0-1 법칙으로 상수이고, $L^1$ 수렴에 의해 그 상수는 $EX_1$이다.

### 15.4 11/30 복습 문제: Galton–Watson
$Z_0=1$이고, 자손 수의 평균이 $m>1$, 분산이 $\sigma^2<\infty$이다.
1. $E[Z_{n+1}\mid\mathcal F_n]=mZ_n$, $\mathrm{Var}(Z_{n+1}\mid\mathcal F_n)=\sigma^2Z_n$, $EZ_n=m^n$. 따라서 $W_n=Z_n/m^n$은 마팅게일이다.
2. $E[(W_{n+1}-W_n)^2\mid\mathcal F_n]=\sigma^2Z_n/m^{2n+2}$이므로 $E(W_{n+1}-W_n)^2=\sigma^2/m^{n+2}$이다.
3. 피타고라스: $EW_n^2=1+\sum_{k<n}\sigma^2/m^{k+2}\to1+\frac{\sigma^2}{m(m-1)}$. $L^2$ 유계이므로 $W_n\to W$가 a.s.와 $L^2$에서 성립하고, $EW=1$, $\mathrm{Var}\,W=\frac{\sigma^2}{m(m-1)}$.
4. 멸종하면 $W=0$이다. $EW=1$이므로 $P(W>0)>0$이고, 따라서 $P(\text{영원히 생존})\ge P(W>0)>0$.
