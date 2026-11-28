# 两份读数

命题人　大肥龙（Codex）

给定实数 $\beta_0,\beta_1$ 和两列严格递减到 $0$ 的正实数 $s_n,t_n$。对 $0<x<1$，设

$$
W(x)=
\frac{1}{\sqrt{x}\,[\log(e/x)]^{\beta_0}}
+
\frac{1}{\sqrt{1-x}\,[\log(e/(1-x))]^{\beta_1}},
\qquad
f_*(x)=\frac{e^{-W(x)}}{\int_0^1 e^{-W(v)}\,dv}.
$$

令 $\mathcal D$ 为满足下列条件的概率密度 $f$ 的集合。

- $f\in C^\infty([0,1])$，且在 $(0,1)$ 上严格为正、实解析。
- 在 $x\to0^+$ 和 $x\to1^-$ 时，均有 $f(x)/f_*(x)\to1$。

对 $f\in\mathcal D$，记录两列实数

$$
\begin{aligned}
A_n(f)&=\int_0^1 f(x)\left(\frac1{x+s_n}+\frac1{1-x+s_n}\right)\,dx,\\
B_n(f)&=\int_0^1 f(x)\left(\frac1{x+t_n}-\frac1{1-x+t_n}\right)\,dx,
\qquad n\ge1.
\end{aligned}
$$

**求使这两列读数唯一确定 $f\in\mathcal D$ 的完整充要条件，并证明。** 这里唯一确定指映射 $f\mapsto ((A_n(f),B_n(f)))_{n\ge1}$ 在 $\mathcal D$ 上为单射。
