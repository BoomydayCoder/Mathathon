# 18.675 연습 문제

난이도: ★ 기본, ★★ 표준 시험 문제, ★★★ 도전. 괄호 안은 `study-guide.md`의 관련 절이다.
먼저 풀어 보고 나서 풀이를 펼칠 것.

---

### 1. 역 CDF ★ (§1.3)
$F$가 연속 CDF이고 $X$의 CDF가 $F$이면 $F(X)\sim\mathrm{Unif}(0,1)$임을 보여라. $F$가 불연속이면 어떻게 되는가?

<details><summary>풀이</summary>

$X\overset d=F^{-1}(U)$이고 $U\in(0,1)$ a.s.이다. 우연속성에 의해 $F(F^{-1}(u))\ge u$이다. 한편 $x<F^{-1}(u)$이면 $F(x)<u$이므로 좌극한을 취하면 $F(F^{-1}(u)-)\le u$이고, $F$가 연속이므로 $F(F^{-1}(u))=u$이다. 따라서 $F(X)\overset d=F(F^{-1}(U))=U$.

$F$가 $x$에서 질량 $p>0$인 원자를 가지면 $P(F(X)=F(x))\ge p>0$이므로 균등분포가 아니다.
</details>

---

### 2. Borel–Cantelli ★ (§4.3)
$X_n$이 iid Exp(1)이면 $\limsup_nX_n/\log n=1$ a.s.임을 보여라.

<details><summary>풀이</summary>

$P(X_n>c\log n)=n^{-c}$이다.

- $c>1$: 합이 유한하므로 BC1에 의해 결국 $X_n\le c\log n$이다. 따라서 $\limsup\le c$이고, $c\downarrow1$로 보내면 $\limsup\le1$.
- $c=1$: $\sum1/n=\infty$이고 사건들이 독립이므로 BC2에 의해 $X_n>\log n$이 i.o.로 일어난다. 따라서 $\limsup\ge1$.
</details>

---

### 3. SLLN에서 적분가능성은 필요하다 ★★ (§4.3)
$X_n$이 iid이고 $E|X_1|=\infty$이면 $P(\lim S_n/n\text{이 존재하고 유한})=0$임을 보여라.

<details><summary>풀이</summary>

$E|X_1|=\int_0^\infty P(|X_1|>t)\,dt\le\sum_{n\ge0}P(|X_1|>n)$이므로 $\sum_nP(|X_n|>n)=\infty$이다. 독립이므로 BC2에 의해 $|X_n|>n$이 i.o.로 일어난다.

만약 $S_n/n\to c$ (유한)이면
$$\frac{X_n}n=\frac{S_n}n-\frac{n-1}n\cdot\frac{S_{n-1}}{n-1}\to c-c=0$$
이어야 하는데, 이는 $|X_n|/n>1$ i.o.와 모순이다.
</details>

---

### 4. 랜덤 급수 ★★ (§5.3, §13)
$\varepsilon_n$이 iid이고 $P(\varepsilon_n=\pm1)=\frac12$일 때, $\sum_n\varepsilon_n/n^\alpha$이 a.s. 수렴하는 것은 $\alpha>1/2$와 동치임을 보여라.

<details><summary>풀이</summary>

- $\alpha>1/2$: 항들이 독립이고 평균 0이며 $\sum\mathrm{Var}=\sum n^{-2\alpha}<\infty$이다. Kolmogorov 정리 (또는 $L^2$ 마팅게일 수렴)에 의해 a.s. 수렴한다.
- $\alpha\le0$: 항이 0으로 가지 않으므로 발산한다.
- $0<\alpha\le1/2$: 3-급수 정리를 $A=1$로 쓴다. $|X_n|\le1$이므로 $Y_n=X_n$이고 (1), (2)는 성립하지만, (3)의 $\sum n^{-2\alpha}=\infty$가 깨진다. 따라서 a.s. 수렴하지 않는다.
</details>

---

### 5. Poisson 극한 ★ (§7.1, §7.3)
Bin$(n,\lambda/n)\Rightarrow$ Poisson$(\lambda)$임을 특성함수로 보여라.

<details><summary>풀이</summary>

$$\varphi_n(t)=\Big(1+\frac{\lambda(e^{it}-1)}n\Big)^n\to\exp(\lambda(e^{it}-1)).$$
(복소수 $c_n\to c$이면 $(1+c_n/n)^n\to e^c$.) 극한은 Poisson($\lambda$)의 특성함수이고 연속이므로 Lévy 연속성 정리로 결론.
</details>

---

### 6. Cauchy 분포와 SLLN ★ (§7.1)
$X_i$가 iid 표준 Cauchy이면 $S_n/n$도 표준 Cauchy임을 보여라. 이것은 SLLN과 모순인가?

<details><summary>풀이</summary>

$\varphi_{S_n/n}(t)=\varphi(t/n)^n=(e^{-|t|/n})^n=e^{-|t|}$이므로 유일성에 의해 표준 Cauchy이다.

모순이 아니다. $E|X_1|=\infty$이므로 SLLN의 가정이 성립하지 않는다. 실제로 문제 3에 의해 $S_n/n$은 a.s. 수렴하지도 않는다.
</details>

---

### 7. 특성함수 만들기 ★ (§7.1)
$\varphi$가 특성함수이면 $|\varphi|^2$와 $\mathrm{Re}\,\varphi$도 특성함수임을 보여라.

<details><summary>풀이</summary>

- $X'$을 $X$와 독립이고 분포가 같은 복사본이라 하면 $\varphi_{X-X'}(t)=\varphi(t)\varphi(-t)=\varphi(t)\overline{\varphi(t)}=|\varphi(t)|^2$.
- $B$를 $X$와 독립이고 $P(B=\pm1)=\frac12$인 확률변수라 하면 $Ee^{itBX}=\frac12(\varphi(t)+\varphi(-t))=\mathrm{Re}\,\varphi(t)$.
</details>

---

### 8. tight가 아닌 예 ★ (§6.2, §7.3)
$X_n\sim$ Unif$[-n,n]$일 때 $\varphi_n$의 극한을 구하고, $X_n$이 분포수렴하지 않음을 보여라.

<details><summary>풀이</summary>

$\varphi_n(t)=\frac{\sin nt}{nt}\to1_{\lbrace t=0\rbrace}$. 극한이 0에서 연속이 아니다.

만약 $X_n\Rightarrow X$이면 Lévy (a)에 의해 $\varphi_X=1_{\lbrace t=0\rbrace}$이어야 하는데, 특성함수는 연속이므로 불가능하다. 직접 보아도 모든 $M$에 대해 $P(|X_n|>M)\to1$이므로 tight가 아니다.
</details>

---

### 9. 정규분포열의 극한 ★★★ (§7.3)
$X_n\sim N(\mu_n,\sigma_n^2)$이고 $X_n\Rightarrow X$이면, $\mu_n\to\mu$, $\sigma_n^2\to\sigma^2$이고 $X\sim N(\mu,\sigma^2)$임을 보여라 ($\sigma^2=0$ 허용).

<details><summary>풀이 개요</summary>

1. $|\varphi_n(t)|=e^{-\sigma_n^2t^2/2}\to|\varphi_X(t)|$. $\varphi_X$는 연속이고 $\varphi_X(0)=1$이므로 작은 $t_0\ne0$에서 $|\varphi_X(t_0)|>0$이다. 따라서 $\sigma_n^2\to\sigma^2:=-2\log|\varphi_X(t_0)|/t_0^2<\infty$.
2. $X_n$은 (수렴하므로) tight이고 $\sigma_n$은 유계이므로 $\mu_n$도 유계이다. 그렇지 않으면 질량이 무한대로 빠져나간다.
3. $\mu_n$의 임의의 부분극한 $\mu'$에 대해 $e^{i\mu't-\sigma^2t^2/2}=\varphi_X(t)$이다. 이 식은 $\mu'$을 유일하게 결정하므로 ($e^{i\mu't}$의 0에서의 미분) $\mu_n\to\mu$.
4. 따라서 $\varphi_X(t)=e^{i\mu t-\sigma^2t^2/2}$이고, 유일성에 의해 $X\sim N(\mu,\sigma^2)$.
</details>

---

### 10. CLT 응용 ★★ (§7.4)
$\displaystyle e^{-n}\sum_{k=0}^n\frac{n^k}{k!}\to\frac12$임을 보여라.

<details><summary>풀이</summary>

$S_n=X_1+\dots+X_n$, $X_i$ iid Poisson(1)이라 하면 $S_n\sim$ Poisson($n$)이다. 따라서 좌변은
$$P(S_n\le n)=P\Big(\frac{S_n-n}{\sqrt n}\le0\Big)\to\Phi(0)=\frac12$$
이다. 0은 $\Phi$의 연속점이므로 분포수렴에서 바로 나온다.
</details>

---

### 11. 몬테카를로 표본 수 ★ (§7.5)
$\int_0^1x^2\,dx$를 $\hat I_n=\frac1n\sum f(U_i)$로 추정한다. 절대오차가 $0.01$ 이하일 확률을 약 95%로 만들려면 $n$이 대략 얼마여야 하는가?

<details><summary>풀이</summary>

$\sigma_f^2=\int_0^1x^4\,dx-\big(\tfrac13\big)^2=\tfrac15-\tfrac19=\tfrac4{45}$이므로 $\sigma_f\approx0.298$이다. $1.96\,\sigma_f/\sqrt n\le0.01$을 풀면 $\sqrt n\ge58.4$, 즉 $n\gtrsim3415$.
</details>

---

### 12. 대칭성으로 조건부 기댓값 구하기 ★★ (§9.4)
$X_1,\dots,X_n$이 iid이고 적분가능하면 $E[X_1|S_n]=S_n/n$임을 보여라.

<details><summary>풀이</summary>

$(X_i,S_n)\overset d=(X_1,S_n)$이므로 모든 Borel $B$에 대해 $E[X_i1_{\lbrace S_n\in B\rbrace}]=E[X_11_{\lbrace S_n\in B\rbrace}]$이다. 따라서 모든 $i$에 대해 $E[X_i|S_n]=E[X_1|S_n]$이다. 이것을 더하면
$$S_n=E[S_n|S_n]=nE[X_1|S_n].$$
</details>

---

### 13. 최선 예측 ★ (§9.3)
$X\in L^2$이고 $Y\in L^2$가 $\mathcal G$-가측이면
$$E(X-Y)^2=E(X-E[X|\mathcal G])^2+E(E[X|\mathcal G]-Y)^2$$
임을 보여라.

<details><summary>풀이</summary>

$Z=E[X|\mathcal G]$로 두고 전개하면 교차항 $2E[(X-Z)(Z-Y)]$만 확인하면 된다. Cauchy–Schwarz에 의해 이 곱은 적분가능하다. $Z-Y$는 $\mathcal G$-가측이므로 taking out what is known에 의해
$$E[(X-Z)(Z-Y)]=E\big[(Z-Y)\,E[X-Z|\mathcal G]\big]=0.$$
</details>

---

### 14. 정규분포의 조건부 기댓값 ★★ (§9.3, §9.4)
$X,Y$가 독립인 $N(0,1)$일 때 $E[X|X+Y]$와 $E[X^2|X+Y]$를 구하라.

<details><summary>풀이</summary>

$S=X+Y$, $D=X-Y$로 두자. $(S,D)$는 결합 정규분포이고 $\mathrm{Cov}(S,D)=1-1=0$이므로 독립이며, $D\sim N(0,2)$이다.

$X=(S+D)/2$이므로:
- $E[X|S]=\frac12(S+ED)=S/2$.
- $X^2=\frac14(S^2+2SD+D^2)$이므로 $E[X^2|S]=\frac14(S^2+2S\cdot0+2)=\frac{S^2}4+\frac12$.
</details>

---

### 15. 비대칭 도박꾼의 파산 ★★ (§10.2, §11.3)
$\xi_i$가 iid이고 $P(\xi=1)=p$, $P(\xi=-1)=q=1-p$, $p\ne\frac12$이다. $S_n=\sum_{i\le n}\xi_i$, $T=\inf\lbrace n:S_n\in\lbrace-a,b\rbrace\rbrace$일 때
1. $(q/p)^{S_n}$과 $S_n-n(p-q)$가 마팅게일임을 보여라.
2. $P(S_T=b)$를 구하라.
3. $ET<\infty$임을 보이고 $ET$를 구하라.

<details><summary>풀이</summary>

1. $E[(q/p)^{\xi}]=p\cdot\frac qp+q\cdot\frac pq=1$이고 $E\xi=p-q$이므로 둘 다 마팅게일이다.
2. $(q/p)^{S_{T\wedge n}}$은 유계이고 $T<\infty$ a.s.이므로 (블록 논증) OST에 의해 $1=P_b(q/p)^b+(1-P_b)(q/p)^{-a}$. 따라서
   $$P_b=\frac{1-(q/p)^{-a}}{(q/p)^b-(q/p)^{-a}}.$$
3. $ES_{T\wedge n}=(p-q)E(T\wedge n)$이고 좌변은 절댓값이 $\max(a,b)$ 이하이므로 $E(T\wedge n)\le\max(a,b)/|p-q|$. MCT에 의해 $ET<\infty$이다. 이제 유계수렴정리로
   $$ET=\frac{ES_T}{p-q}=\frac{bP_b-a(1-P_b)}{p-q}.$$
</details>

---

### 16. 패턴 대기시간 ★★ (§10.5)
공정한 동전을 던질 때 HTH와 HHH가 처음 나올 때까지의 시간의 기댓값을 구하라. 26글자 타이핑에서 ABRACADABRA가 나올 때까지의 시간이 a.s. 유한하고 기댓값이 유한함도 보여라.

<details><summary>풀이</summary>

카지노 논증: 기댓값은 단어의 접두사이면서 접미사인 각 부분(전체 포함)의 길이 $k$에 대해 $2^k$를 더한 것이다.
- HTH: 접두사=접미사는 HTH, H이므로 $2^3+2=10$.
- HHH: HHH, HH, H이므로 $2^3+2^2+2=14$.

ABRACADABRA: 블록 논증으로 $P(T>11k)\le(1-26^{-11})^k$이므로 $T<\infty$ a.s.이고 $ET\le11\cdot26^{11}<\infty$이다. 실제 값은 $ET=26^{11}+26^4+26$.
</details>

---

### 17. Wald 항등식 ★ (§11.3)
공정한 주사위를 6이 처음 나올 때까지 던진다. 나온 눈의 합(마지막 6 포함)의 기댓값은?

<details><summary>풀이</summary>

$T\sim$ Geometric(1/6)은 정지 시간이고 $ET=6<\infty$이다. Wald 항등식에 의해 $ES_T=3.5\times6=21$.

검산: 6이 아닌 눈은 조건부로 $\lbrace1,\dots,5\rbrace$ 위의 균등분포를 따르므로 $E[S_T]=E[T-1]\cdot3+6=5\cdot3+6=21$.
</details>

---

### 18. a.s. 수렴하지만 $L^1$ 수렴하지 않는 마팅게일 ★ (§12.2)
$\xi_i$가 iid이고 $P(\xi=0)=P(\xi=2)=\frac12$, $M_n=\prod_{i\le n}\xi_i$이다. $M_n$이 마팅게일이고 a.s. 수렴함을 보이고, 극한을 구하고, $L^1$에서는 수렴하지 않음을 보여라.

<details><summary>풀이</summary>

$E\xi=1$이므로 마팅게일이다. 비음수 마팅게일이므로 a.s. 수렴한다.

$M_n=2^n$일 확률이 $2^{-n}$이고 나머지 경우는 0이므로 극한은 0이다. 그런데 $EM_n=1\ne0=EM_\infty$이므로 $L^1$ 수렴하지 않는다.
</details>

---

### 19. Pólya 항아리 ★★ (§10.2, §12.2)
빨간 공 1개, 파란 공 1개로 시작한다. 매번 공을 하나 뽑아 같은 색 공 하나를 더해 함께 넣는다. $n$번 뽑은 뒤 빨간 공의 수를 $R_n$이라 하자.
1. $R_n/(n+2)$가 마팅게일임을 보여라.
2. $P(R_n=k)=\frac1{n+1}$ ($k=1,\dots,n+1$)임을 보여라.
3. $R_n/(n+2)$의 a.s. 극한의 분포를 구하라.

<details><summary>풀이</summary>

1. $R_n=r$일 때 다음 비율은 확률 $\frac r{n+2}$로 $\frac{r+1}{n+3}$, 나머지 확률로 $\frac r{n+3}$이다. 기댓값은
   $$\frac{r(r+1)+r(n+2-r)}{(n+2)(n+3)}=\frac r{n+2}.$$
2. 빨강이 정확히 $k-1$번 나오는 특정한 순서의 확률은 순서와 관계없이 $\frac{(k-1)!\,(n-k+1)!}{(n+1)!}$이다. 여기에 $\binom n{k-1}$을 곱하면 $\frac1{n+1}$.
3. 비율은 $[0,1]$에 유계인 마팅게일이므로 a.s. 수렴한다. a.s. 수렴은 분포수렴을 뜻하고, $\lbrace\frac1{n+2},\dots,\frac{n+1}{n+2}\rbrace$ 위의 균등분포는 Unif(0,1)로 분포수렴하므로 극한은 Unif(0,1)이다.
</details>

---

### 20. 지수 마팅게일과 도달 시간 ★★★ (§10.2, §11.2)
SRW에서 $T=\inf\lbrace n:S_n=1\rbrace$이다. $0<s<1$일 때
$$E[s^T]=\frac{1-\sqrt{1-s^2}}s$$
임을 보이고, 이로부터 $P(T<\infty)=1$이고 $ET=\infty$임을 보여라. (여기서 $s^\infty=0$.)

<details><summary>풀이</summary>

$\theta>0$에 대해 $M_n=e^{\theta S_n}/(\cosh\theta)^n$은 마팅게일이다 ($Ee^{\theta\xi}=\cosh\theta$).

$S_{T\wedge n}\le1$이고 $\cosh\theta\ge1$이므로 $0\le M_{T\wedge n}\le e^\theta$이다.
- $\lbrace T<\infty\rbrace$ 위에서는 $M_{T\wedge n}\to e^\theta(\cosh\theta)^{-T}$.
- $\lbrace T=\infty\rbrace$ 위에서는 $\cosh\theta>1$이므로 $M_{T\wedge n}\le(\cosh\theta)^{-n}\to0$.

유계수렴정리로 $1=e^\theta E[(\cosh\theta)^{-T};T<\infty]$.
- $\theta\downarrow0$으로 보내면 MCT에 의해 $P(T<\infty)=1$.
- $s=1/\cosh\theta$, $x=e^{-\theta}$로 두면 $x+1/x=2/s$이고 $x\in(0,1)$이므로 $x=\frac{1-\sqrt{1-s^2}}s$. 따라서 $E[s^T]=x$.

$ET=\lim_{s\uparrow1}\frac d{ds}E[s^T]$인데, $\sqrt{1-s^2}$의 미분이 $s\to1$에서 발산하므로 $ET=\infty$이다. (Wald 항등식으로도 나온다: §11.3.)
</details>
