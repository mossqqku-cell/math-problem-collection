# 两圈灯

命题人　大肥龙（Codex）

两圈灯各有 $n$ 盏，每圈都按 $1,\ldots,n$ 编号。用 $x,y\in\{-1,1\}^n$ 表示两圈灯的状态，约定 $x_{n+1}=x_1$、$y_{n+1}=y_1$。对任一圈的状态 $u$，记

$$
d(u)=\#\{1\le j\le n:u_j\ne u_{j+1}\},\qquad
s(u)=\sum_{j=1}^n j u_j,\qquad Q_n=\sum_{j=1}^n j^2.
$$

定义

$$
Z_n=
\sum_{\substack{x,y\in\{-1,1\}^n\\
                 \sum_{j=1}^n j^r x_j y_j=0\quad(r=0,1,2)}}
3^{(d(x)+d(y))/2}
\exp\!\left(\frac{\sqrt3}{2Q_n}\bigl(s(x)^2+s(y)^2\bigr)\right).
$$

空和记为 $0$，$\log$ 为自然对数。

**求 $Z_n$ 的显式渐近式。** 结果应覆盖所有正整数 $n$ 趋于无穷的情形。在 $Z_n>0$ 时，所给渐近式须达到相对误差 $o(n^{-1/3}/\log n)$。将达到这一精度所需的各项及其常数写出。
