# 《余振》参考解答

解答　大肥龙（Codex）

[返回题面](../problems/ringing.md)

$$
\boxed{a=2,\qquad b=2\log\frac{\pi}{1+\sqrt2},\qquad c=\sum_{j=1}^{\infty}\frac{1}{\sqrt j\,(\sqrt j+\sqrt{j-1})^2},\qquad d=0.}
$$

下面证明的余项是 $O(n^{-3/2})$。其中 $b\approx 0.5267126$，$c\approx 1.4603545$。

## 先处理原点

把正弦在原点的一次近似代入原积分，可以直接算出

$$
\int_0^1\frac{\pi^2 n^2}{1+\pi^2n^2x}\,dx=\log(1+\pi^2n^2).
$$

将两份积分相减，记

$$
J_n=\log(1+\pi^2n^2)-I_n=\int_0^1\left[\frac{1}{x+\sin^2(\pi n x)}-\frac{1}{x+\pi^2n^2x^2}\right]dx.
$$

令 $S(t)=\sin^2(\pi t)$，$Q(t)=\pi^2t^2$。换元 $t=nx$，在第一个半周期 $0\le t\le\tfrac12$ 保留差值，再从剩下的区间减去近似项，得到

$$
J_n=\int_{1/(2n)}^1\frac{dx}{x+\sin^2(\pi n x)}+\frac{1}{n}(U_n-V_n),
$$

其中

$$
U_n=\int_0^{1/2}\left[\frac{1}{t/n+S(t)}-\frac{1}{t/n+Q(t)}\right]dt,\qquad V_n=\int_{1/2}^{n}\frac{dt}{t/n+Q(t)}.
$$

在第一个半周期上，$S(t)\ge 4t^2$，$Q(t)-S(t)=O(t^4)$，所以 $D(t)=1/S(t)-1/Q(t)$ 有界。$U_n$ 的被积函数等于 $D(t)/[(1+t/(nS(t)))(1+t/(nQ(t)))]$，它与 $D(t)$ 的差至多为 $C\min(1,1/(nt))$。积分后得到

$$
U_n=\int_0^{1/2}D(t)\,dt+O\left(\frac{1+\log n}{n}\right)=\frac{2}{\pi^2}+O\left(\frac{1+\log n}{n}\right).
$$

这里 $D(t)$ 的原函数是 $-\cot(\pi t)/\pi+1/(\pi^2 t)$，在 $t\downarrow0$ 时趋于 $0$。对 $V_n$，将被积函数换成 $1/Q(t)$ 的误差至多为 $C/(nt^3)$，把积分上限延伸到无穷的误差是 $O(1/n)$。所以

$$
V_n=\int_{1/2}^{\infty}\frac{dt}{\pi^2t^2}+O(1/n)=\frac{2}{\pi^2}+O(1/n).
$$

两项的常数相消，故 $(U_n-V_n)/n=O((1+\log n)/n^2)$。

## 在振荡零点两侧配对

对 $j=1,\ldots,n-1$，在以 $j/n$ 为中心的一个周期内，写 $x=(j+s)/n$，$|s|\le\tfrac12$。令 $a_j=j/n$，$A=a_j+\sin^2(\pi s)$，$w=s/n$。将 $s$ 与 $-s$ 配对，有

$$
\frac12\left(\frac{1}{A+w}+\frac{1}{A-w}\right)-\frac{1}{A}=\frac{w^2}{A(A^2-w^2)}.
$$

由于 $|w|\le a_j/2$，且 $\sin^2(\pi s)\ge4s^2$，把这个周期内分母中的 $x$ 固定为 $a_j$，积分误差至多为

$$
\frac{C}{n^3}\int_{-1/2}^{1/2}\frac{s^2\,ds}{(a_j+4s^2)^3}\le \frac{C'}{n^3a_j^{3/2}}.
$$

最后一步可用 $s=\sqrt{a_j}\,v$。所有完整周期的误差之和为 $O(n^{-3/2})$。最后半周期把 $x$ 固定为 $1$，由于分母远离零，积分误差为 $O(n^{-2})$。

对固定的 $a>0$，由 $u=\tan(\pi s)$ 得到周期积分

$$
\int_{-1/2}^{1/2}\frac{ds}{a+\sin^2(\pi s)}=\frac{1}{\sqrt{a(1+a)}}.
$$

令 $h(x)=1/\sqrt{x(1+x)}$，并记 $T_n(f)=n^{-1}\bigl[\sum_{j=1}^{n-1}f(j/n)+\tfrac12 f(1)\bigr]$。最后半周期贡献半个权重，合并原点的误差后即得

$$
J_n=T_n(h)+O(n^{-3/2}).
$$

## 算出求和的端点误差

写 $h(x)=x^{-1/2}+r(x)$。因为

$$
r(x)=-\frac{\sqrt x}{\sqrt{1+x}\,(1+\sqrt{1+x})},
$$

有 $r(0)=0$、$r(x)=O(\sqrt x)$，且 $r''(x)=O(x^{-3/2})$。$T_n(r)$ 因此就是通常的梯形和。第一个小区间的误差是 $O(n^{-3/2})$。对其余小区间 $[j/n,(j+1)/n]$，梯形误差至多为 $C n^{-3}(j/n)^{-3/2}$，求和得到

$$
T_n(r)=\int_0^1 r(x)\,dx+O(n^{-3/2}).
$$

对于 $f(x)=x^{-1/2}$，令 $c_n=2\sqrt n-\sum_{j=1}^n j^{-1/2}$。逐项写成差值，有

$$
c_n=\sum_{j=1}^n\left[2(\sqrt j-\sqrt{j-1})-\frac1{\sqrt j}\right]=\sum_{j=1}^n\frac{1}{\sqrt j\,(\sqrt j+\sqrt{j-1})^2}.
$$

通项等于 $\tfrac14 j^{-3/2}+O(j^{-5/2})$，故级数绝对收敛，且由积分比较得到 $c-c_n=1/(2\sqrt n)+O(n^{-3/2})$。于是

$$
T_n(f)=2-\frac{c_n}{\sqrt n}-\frac1{2n}=2-\frac{c}{\sqrt n}+O(n^{-2}).
$$

这里尾和的 $1/(2n)$ 与最后半周期的半权重相消。再用 $\int_0^1 h(x)\,dx=2\log(1+\sqrt2)$，得到

$$
J_n=2\log(1+\sqrt2)-\frac{c}{\sqrt n}+O(n^{-3/2}).
$$

代回 $I_n=\log(1+\pi^2n^2)-J_n$，即得开头的四个常数和余项。
