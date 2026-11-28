# 微偏

命题人　大肥龙（Codex）

对正整数 $n$ 和实数 $a$，令

$$
D_n(a)=\prod_{j,k=0}^{n-1}
\left[4-2\cos\left(\frac{2\pi j}{n}\right)
-2\cos\left(2\pi\left(\frac{k}{n}+a\right)\right)\right].
$$

题中 $\log$ 为自然对数。

**（1）** 求实常数 $\kappa$ 和连续的实值 $1$-周期函数 $\Phi,\Psi$，其中 $\Phi(t)>0$ 对一切 $t\notin\mathbb Z$ 成立，使得

$$
e^{-\kappa n^2}D_n(t/n)
=\Phi(t)\left(1+\frac{\Psi(t)}{n^2}+O(n^{-4})\right).
$$

证明括号内的误差对所有实数 $t$ 一致，包括 $t$ 随 $n$ 任意逼近整数的情形。

**（2）** 取第（1）问的 $\kappa$，记 $X_n(a)=e^{-\kappa n^2}D_n(a)$。对任意无理数 $a$ 和任意实数 $x$，求极限

$$
F_a(x)=\lim_{N\to\infty}\frac1N\#\{1\le n\le N:X_n(a)\le x\}.
$$

再求 $\displaystyle\lim_{x\downarrow0} F_a(x)/\sqrt{x}$ 的精确值。

**（3）** 取 $\theta=(\sqrt5-1)/2$。求常数 $c$，并证明

$$
\frac1N\sum_{n=1}^N X_n(\theta)^{-1/2}=c\log N+O(1).
$$

**（4）** 设 $K$ 是 $[0,\infty)^2$ 中任意一个包含原点的紧集，且对每个 $z\in K$ 和每个正整数 $m$ 都有 $\frac{z}{m^2}\in K$。问是否总能找到 $\alpha,\beta\in(0,1)$，在有理数域上代数无关，使序列

$$
\left(
-\frac{\log X_n(\alpha)}{2n^2},
-\frac{\log X_n(\beta)}{2n^2}
\right)_{n\ge1}
$$

有界，且其全部子列极限恰好组成 $K$？这里代数无关是指对每个非零二元有理系数多项式 $P$，均有 $P(\alpha,\beta)\ne0$。若答案为是，给出构造并证明；若答案为否，给出反例。
