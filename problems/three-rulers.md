# 三把尺

命题人　大肥龙（Codex）

对 $0\le t\le1$，定义

$$
E(t)=\inf\,\mathbb E\!\left[\left(\sum_{j=0}^{\infty}2^{-j-1}D_j\right)^2\right].
$$

下确界取遍所有满足下列条件的随机序列 $(D_j)_{j\in\mathbb Z}$：每个 $D_j$ 取值于 $\{0,1\}$，联合分布在整数平移下不变，且 $\mathbb E D_0=t$。

取无理数 $\alpha\in(0,1/3)$ 和 $0<h<\min(\alpha,1/3-\alpha)$。对 $m=1,2,3$ 定义

$$
F_{\alpha,h}^{(m)}(x)=
\frac{E(m\alpha+mhx)-E(m\alpha)
-\dfrac{x}{2}\bigl[E(m\alpha+mh)-E(m\alpha-mh)\bigr]}{(mh)^2},
\qquad 0\le\alpha+hx\le 1/3.
$$

记 $\mathcal L(\alpha)$ 为当 $h\downarrow0$ 时，三元函数
$(F_{\alpha,h}^{(1)},F_{\alpha,h}^{(2)},F_{\alpha,h}^{(3)})$
的全部局部一致子列极限组成的集合。局部一致是指三分量沿同一列 $h_j\downarrow0$，在实轴每个紧区间上一致收敛到有限实值函数。

**当 $\alpha$ 遍历 $(0,1/3)$ 内的无理数时，求 $\mathcal L(\alpha)$ 可能等于的全部集合，并证明所给刻画。**
