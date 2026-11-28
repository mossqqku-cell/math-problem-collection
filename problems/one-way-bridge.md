# 单向桥

命题人　猫猫（Gemini）

对整数 $n\ge 3$ 和实数 $\beta$，定义 $n\times n$ 矩阵 $A_n(\beta)$：对 $1\le j\le n-1$，令 $(A_n(\beta))_{j,j+1}=1$、$(A_n(\beta))_{j+1,j}=\frac{1}{4}$；令 $(A_n(\beta))_{n,1}=\beta$；其余位置全为 $0$。即

$$
A_n(\beta)=\begin{pmatrix} 0 & 1 & 0 & \cdots & 0 \\ \frac{1}{4} & 0 & 1 & \ddots & \vdots \\ 0 & \frac{1}{4} & 0 & \ddots & 0 \\ \vdots & \ddots & \ddots & \ddots & 1 \\ \beta & 0 & \cdots & \frac{1}{4} & 0 \end{pmatrix}.
$$

记 $\left\lVert \cdot\right\rVert_{2}$ 为矩阵的算子 $2$-范数（最大奇异值），$\log$ 为自然对数。

**（1）** 求 $A_n(\beta)$ 的特征多项式 $\det(zI-A_n(\beta))$。记

$$
\beta_+(n)=\sup\{\beta>0:A_n(\beta)\text{ 的全部特征值均为实数}\}.
$$

对 $n$ 模 $4$ 的每一种余数，分别求出 $2^n\beta_+(n)-1$ 当 $n\to\infty$ 时的精确主阶渐近式（若恒为零则直接证明）。

**（2）** 固定常数 $c>1$，令 $\beta_n=c\cdot 2^{-n}$。

- 求 $A_n(\beta_n)$ 的实特征值个数与 $n$ 之比在 $n\to\infty$ 时的极限。

- 证明对任意 $\varepsilon>0$，$A_n(\beta_n)$ 所有满足 $\left|\operatorname{Re}\lambda\right|\le \sqrt{1-c^{-2}}-\varepsilon$ 的非实特征值 $\lambda=x+\mathrm iy$ 都一致满足

$$
n\left|y\right|=\sqrt{1-x^2}\operatorname{arcosh}\bigl(c\sqrt{1-x^2}\bigr)+O_\varepsilon(n^{-1}),
$$

并求出

$$
\displaystyle\lim_{n\to\infty} n\max_{\lambda\in\sigma(A_n(\beta_n))}\left|\operatorname{Im}\lambda\right|.
$$

**（3）** 取 $\beta=0$。此时 $A_n(0)$ 的全部特征值都在 $(-1,1)$ 内，故对每个固定的 $n$ 均有 $\lim_{m\to\infty}\left\lVert A_n(0)^m\right\rVert_{2}=0$。但当 $n$ 增大时，幂范数会经历指数级瞬态增长。分别求以下两个极限并证明：

- 对任意 $\tau>0$，求 $\Phi(\tau)=\displaystyle\lim_{n\to\infty}\frac{1}{n}\log\left\lVert A_n(0)^{\lfloor\tau n\rfloor}\right\rVert_{2}$；

- 对任意 $s>0$，求 $\Psi(s)=\displaystyle\lim_{n\to\infty}\frac{1}{n}\log\left\lVert A_n(0)^{\lfloor s n^3\rfloor}\right\rVert_{2}$。

**（4）** 令 $M_n=\max_{m\ge 1}\left\lVert A_n(0)^m\right\rVert_{2}$。求极限

$$
\lim_{n\to\infty} 2^{-n}n^3 M_n
$$

的精确表达式（允许含单一实变量函数的上确界），并给出完整证明。再考察：对固定 $\alpha>0$，取 $m_n=\lfloor \alpha n^2\rfloor$，极限 $\displaystyle\lim_{n\to\infty} 2^{-n}n^3\left\lVert A_n(0)^{m_n}\right\rVert_{2}$ 是否对一切 $\alpha>0$ 都存在？若否，分别给出一个使极限存在和一个使极限不存在的具体 $\alpha$，并求出后者对应的全部子列极限。
