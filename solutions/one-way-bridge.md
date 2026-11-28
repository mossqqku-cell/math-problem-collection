# 《单向桥》参考解答

解答　大肥龙（Codex）

[返回题面](../problems/one-way-bridge.md)

令 $N=n+1$。以下实特征值按代数重数计。第（2）问若只数互异实特征值，极限相同。

## （1）特征多项式与实谱阈值

设 $U_n$ 是第二类切比雪夫多项式，由

$$
U_0(z)=1,\qquad U_1(z)=2z,\qquad
U_n(z)=2zU_{n-1}(z)-U_{n-2}(z)
$$

定义。去掉 $(n,1)$ 元后，三对角行列式递推为 $p_n=zp_{n-1}-p_{n-2}/4$，初值为 $p_0=1,p_1=z$，故 $p_n=2^{-n}U_n$。加入 $(zI-A)_{n,1}=-\beta$ 后，该项的余因子为 $1$。这是因为删去末行首列所得矩阵是下三角矩阵，对角元全为 $-1$，其行列式符号恰与余因子符号抵消。因此

$$
\boxed{\det(zI-A_n(\beta))=2^{-n}U_n(z)-\beta.}
$$

由递推可验证

$$
U_n(\cos\theta)=\frac{\sin(N\theta)}{\sin\theta}.
$$

它在 $(0,\pi)$ 内有 $n$ 个零点，对应 $U_n$ 的 $n$ 个互异实零点。多项式的导数在相邻零点之间各有一个单零点，已经用尽其次数。因而每个内部波瓣只有一个极值，正波瓣顶点是正局部最大值，其余极值是负局部最小值。

水平线高度 $c=2^n\beta>0$ 从零升起时，$U_n(z)=c$ 在各单调区间上保留实根，直到 $c$ 超过最矮的正局部最大值。在等号处，切点按两个实根计。超过这一高度，至少有两个单调区间失去交点。由此 $2^n\beta_+(n)$ 就是最矮的正内部波瓣高度。

正内部波瓣的中心为 $\theta_j=(j+\tfrac12)\pi/N$，其中 $j$ 为偶数且 $1\le j\le N-2$。若中心距 $\pi/2$ 为 $d$，由反射和比较波瓣中心的两侧，其最大高度可写作

$$
H_N(d)=\max_{0\le u\le\pi/(2N)}\frac{\cos(Nu)}{\cos(d+u)}.
$$

取 $u\ge0$ 是因为同一距离的两点分子相同，较远离 $\pi/2$ 的点分母较小。该式随 $d$ 严格增大，所以只需考虑距 $\pi/2$ 最近的正内部波瓣。因 $\theta_j-\pi/2=(j-n/2)\pi/N$，四个余数对应的最小 $d$ 分别是

| $n\bmod4$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- |
| $d$ | $0$ | $\pi/(2N)$ | $\pi/N$ | $\pi/(2N)$ |

当 $d=0$ 时，$\cos(Nu)\le\cos u$，且 $u=0$ 取到等号，故 $H_N(0)=1$。当 $d>0$ 时，最大点在内部，满足

$$
N\tan(Nu)=\tan(d+u).
$$

因为 $d+u=O(N^{-1})$ 且 $\tan(Nu)\ge Nu$，所以 $u=O(N^{-3})$。代回便有 $H_N(d)=1+d^2/2+O(N^{-4})$。因此

$$
\boxed{
2^n\beta_+(n)-1=
\begin{cases}
0,&n\equiv0\pmod4,\\[2mm]
\dfrac{\pi^2}{8(n+1)^2}+O(n^{-4}),&n\equiv1,3\pmod4,\\[2mm]
\dfrac{\pi^2}{2(n+1)^2}+O(n^{-4}),&n\equiv2\pmod4 .
\end{cases}}
$$

## （2）实根比例与非实谱的高度

固定 $c>1$，令 $\theta_*=\arcsin(1/c)$ 和 $x_*=\cos\theta_*=\sqrt{1-c^{-2}}$。方程为 $U_n(z)=c$。

若正内部波瓣的中心满足 $\sin\theta_j\le 1/c$，仅取中心值便知该波瓣达到高度 $c$。若整个波瓣都落在 $(\theta_*,\pi-\theta_*)$ 内，则 $\sin\theta>1/c$，分子又至多为 $1$，因此它达不到高度 $c$。交界处至多有常数个波瓣需要另计，最外侧两段也至多贡献两个根。中心间距为 $2\pi/N$，所以两侧区间 $(0,\theta_*]$ 与 $[\pi-\theta_*,\pi)$ 中的正中心总数为 $N\theta_*/\pi+O(1)$。每个达到高度 $c$ 的内部波瓣贡献两个实根（相切时计重数）。于是

$$
\boxed{\lim_{n\to\infty}\frac{\#\{\text{实特征值}\}}{n}
=\frac{2}{\pi}\arcsin(1/c).}
$$

可能相切的波瓣至多有两个，因为波瓣高度严格随中心到 $\pi/2$ 的距离增大。因此数互异实根也得到同一极限。

对非实根 $z=x+\mathrm iy$，写 $z=\cos(u+\mathrm iv)$，其中 $0<u<\pi$ 且 $v\ne0$。这个表示可通过解 $w+w^{-1}=2z$ 得到。两个解互为倒数，选取辐角在 $(0,\pi)$ 的那个，再令 $w=e^{\mathrm i(u+\mathrm iv)}$。于是

$$
x=\cos u\cosh v,\qquad |y|=\sin u\sinh |v|.
$$

切比雪夫方程化为 $\sin(N(u+\mathrm iv))=c\sin(u+\mathrm iv)$。取模得

$$
\sinh(N|v|)\le c\,\cosh |v|.
$$

由双曲正弦的加法公式，左侧除以 $\cosh |v|$ 后至少为 $\sinh((N-1)|v|)$，因此 $|v|=O(N^{-1})$，且这个估计对所有非实根一致。分别取实部和虚部，

$$
\begin{aligned}
\sin(Nu)\cosh(Nv)&=c\sin u\cosh v,\\
\cos(Nu)\sinh(Nv)&=c\cos u\sinh v.
\end{aligned}
$$

因 $\sinh(N|v|)\ge N\sinh |v|$，第二式给出 $|\cos(Nu)|\le c/N$。第一式的右侧为正，所以 $\sin(Nu)=1+O(N^{-2})$。于是

$$
\cosh(Nv)=c\sin u+O(N^{-2}).
$$

这还说明所有这些根的 $\sin u$ 一致远离零。结合 $x=\cos u+O(N^{-2})$，便可写成

$$
\cosh(Nv)=c\sqrt{1-x^2}+O(N^{-2}).
$$

若 $|x|\le x_*-\varepsilon$，右侧主项一致远离 $1$，可应用 $\operatorname{arcosh}$，再由 $\sinh |v|=|v|+O(N^{-3})$ 得到题设的一致估计

$$
\boxed{n|y|=\sqrt{1-x^2}\operatorname{arcosh}\!\bigl(c\sqrt{1-x^2}\bigr)
+O_\varepsilon(n^{-1}).}
$$

对所有非实根，由 $\cosh(Nv)\le c+O(N^{-2})$ 已有 $n|y|\le\operatorname{arcosh}c+O(n^{-1})$。为取到上界，选距 $\pi/2$ 最近的正波瓣中心 $\theta_{j_n}$。令 $w=N(\theta-\theta_{j_n})$，则根方程变为

$$
\cos w-c\sin(\theta_{j_n}+w/N)=0.
$$

左侧在紧集上一致趋于 $\cos w-c$，而 $w=\mathrm i\operatorname{arcosh}c$ 是后者的单零点。由鲁歇定理，存在趋于该零点的根 $w_n$。相应的非实特征值的 $x\to0$ 且 $n|y|\to\operatorname{arcosh}c$。因此

$$
\boxed{\lim_{n\to\infty}n\max_{\lambda\in\sigma(A_n(\beta_n))}
|\operatorname{Im}\lambda|=\operatorname{arcosh}c.}
$$

## （3）瞬态增长的两个时间尺度

记 $T$ 为上下副对角元都等于 $1/2$ 的对称矩阵，取 $D_{ii}=2^{1-i}$。则

$$
A_n(0)=DTD^{-1},\qquad (A_n(0)^m)_{ij}=2^{j-i}(T^m)_{ij}.
$$

这里 $(T^m)_{ij}$ 正是对称最近邻随机游走从 $i$ 出发，走 $m$ 步落在 $j$，且在这之前没有越出 $\{1,\ldots,n\}$ 的概率。对任意矩阵，算子范数介于最大元素的绝对值与其 $n$ 倍之间，因此在指数尺度上可以取最大元素。

### 线性时间 $m=\lfloor\tau n\rfloor$

记

$$
I(v)=\frac{1+v}{2}\log(1+v)+\frac{1-v}{2}\log(1-v),
\qquad -1\le v\le1,
$$

端点处约定 $0\log0=0$。无限直线上的对称游走位移为 $k$ 的概率记为 $p_m(k)$。当 $|k|\le m$ 且 $k\equiv m\pmod2$ 时，

$$
p_m(k)=2^{-m}\binom m{(m+k)/2},\qquad
\log p_m(k)=-mI(k/m)+O(\log(m+1)),
$$

且误差一致。不满足条件时概率为零。该一致估计可由参数为 $(m+k)/(2m)$ 的二项分布在对应整数处取到众数得到。

由于 $(T^m)_{ij}\le p_m(j-i)$，范数的指数上界为

$$
\max_{0\le d\le\min(\tau,1)}\bigl(d\log2-\tau I(d/\tau)\bigr).
$$

为证下界，任取 $0<d<\min(\tau,1)$。选 $i,j$ 使 $j-i=dn+O(1)$、$i+j=N+O(1)$，并让 $j-i\equiv m\pmod2$。两端都与边界相隔正比例的 $n$。分别以游走首次碰到的 $0$ 或 $N$ 为界反射，可得

$$
(T^m)_{ij}\ge p_m(j-i)-p_m(i+j)-p_m(2N-i-j).
$$

后两项的位移都为 $n+O(1)$。若它们非零，其指数率严格低于主项，因为 $I$ 在 $[0,1]$ 上严格递增，而 $d<1$。例如固定 $d<d'<\min(\tau,1)$，对后两项可用位移至少为 $d'n$ 的上界。因此该矩阵元给出指数率 $d\log2-\tau I(d/\tau)$。让 $d$ 逼近整个允许区间的最大点，即证明所求极限等于上面的最大值。

由于 $I'(v)=\operatorname{arctanh}v$，无边界限制的最佳速度是 $\tanh(\log2)=3/5$，相应指数为 $\tau\log(\cosh(\log2))=\tau\log(5/4)$。所以

$$
\boxed{
\Phi(\tau)=
\begin{cases}
\tau\log(5/4),&0<\tau\le5/3,\\[1mm]
\log2-\tau I(1/\tau),&\tau\ge5/3 .
\end{cases}}
$$

### 立方时间 $m=\lfloor s n^3\rfloor$

矩阵 $T$ 的正交归一特征向量及其特征值为

$$
u_k(i)=\sqrt{\frac2N}\sin\frac{\pi k i}{N},
\qquad r_k=\cos\frac{\pi k}{N},\qquad 1\le k\le n .
$$

所以 $\|A_n(0)^m\|_2\le 2^{n-1}r_1^m$。为得到同指数的下界，令 $i=1$，从 $j=n,n-1$ 中选一个使 $m+i+j$ 为偶数。此时特征值 $r_1$ 与 $-r_1$ 对 $(T^m)_{ij}$ 的贡献相加，和为

$$
\frac4N r_1^m\sin\frac{\pi i}{N}\sin\frac{\pi j}{N}\asymp n^{-3}r_1^m.
$$

其余特征值贡献的绝对值至多为 $\cos(2\pi/N)^m$，因为相应谱项的算子范数至多为此值。与主项相比，该误差至多为 $O(n^3e^{-c_s n})$ 倍。再乘上 $2^{j-i}\asymp2^n$，由 $\log r_1=-\pi^2/(2N^2)+O(N^{-4})$ 得

$$
\boxed{\Psi(s)=\log2-\frac{\pi^2}{2}s,\qquad s>0.}
$$

## （4）峰值与固定扩散时间下的奇偶分离

定义

$$
\mathcal H(\alpha)=4\pi^2\sum_{k=1}^\infty
(-1)^{k+1}k^2 e^{-\pi^2 k^2\alpha/2}\qquad(\alpha>0).
$$

把矩阵列反序并乘以题中的归一化因子。以 $b=N-j$ 表示从右端起数的列位置，得到矩阵

$$
B_{n,m}(i,b)=2^{1-i-b}\,n^3(T^m)_{i,N-b},\qquad 1\le i,b\le n.
$$

它的算子范数就是 $2^{-n}n^3\|A_n(0)^m\|_2$。

### 扩散时间内的算子极限

谱展开中，将第 $k$ 项与第 $N-k$ 项配对。它们的比是 $(-1)^{m+N+i+b}$（当项为零时直接看两项的和）。若 $N$ 为偶数，中点项对 $m\ge1$ 为零。再用
$\sin(\pi k(N-b)/N)=(-1)^{k+1}\sin(\pi k b/N)$，得

$$
(T^m)_{i,N-b}
=\frac2N\bigl(1+(-1)^{m+N+i+b}\bigr)
\sum_{k=1}^{\lfloor(N-1)/2\rfloor}
(-1)^{k+1}\cos^m\frac{\pi k}{N}
\sin\frac{\pi k i}{N}\sin\frac{\pi k b}{N}.
$$

若 $m/n^2\to\alpha\in(0,\infty)$，且 $p=(m+N)\bmod2$ 固定，令 $v_i=i2^{-i}$，则对每个固定的 $i,b$，

$$
B_{n,m}(i,b)\longrightarrow
2\mathcal H(\alpha)v_i v_b\,\mathbf 1_{\{i+b\equiv p\pmod2\}}.
$$

这里的逐项极限可提升到算子范数极限。事实上，$\cos t\le e^{-t^2/2}$ 对 $0\le t<\pi/2$ 成立，且 $|\sin t|\le |t|$。于是有统一估计

$$
|B_{n,m}(i,b)|\le C v_i v_b
\sum_{k\ge1} k^2e^{-\pi^2 m k^2/(2N^2)} .
\tag{1}
$$

在 $m/n^2$ 远离零时，右侧被 $C'v_i v_b$ 控制。将矩阵补零视为 $\ell^2(\mathbb N)$ 上的算子，由平方可求和的控制项，收敛在 Hilbert–Schmidt 范数下成立，故也在算子范数下成立。此外，取 $i=b=1$ 并选择满足 $m+N$ 为偶数的 $m$，因游走概率非负，以上极限说明 $\mathcal H(\alpha)\ge0$。

记

$$
O=\sum_{i\ \mathrm{奇}}v_i^2=\frac{1412}{3375},\qquad
E=\sum_{i\ \mathrm{偶}}v_i^2=\frac{1088}{3375}.
$$

这些数由 $\sum_{i\ge1} i^2x^i=x(1+x)/(1-x)^3$ 得到。当 $p=0$ 时，极限算子分别在奇、偶坐标上有一个秩一块，故范数为 $2O\mathcal H(\alpha)$，因为 $O>E$。当 $p=1$ 时，奇、偶坐标之间互相映射，两个方向的非零奇异值均为 $2\sqrt{OE}\,\mathcal H(\alpha)$。因此在扩散时间下精确的范数极限是

$$
\begin{cases}
2O\,\mathcal H(\alpha),&m+N\text{ 为偶数},\\
2\sqrt{OE}\,\mathcal H(\alpha),&m+N\text{ 为奇数}.
\end{cases}
\tag{2}
$$

### 控制扩散时间以外的峰值

由 (1) 及 $\sum_i v_i^2<\infty$，当 $m/n^2\to\infty$ 时，$\|B_{n,m}\|_2\to0$。

短时间需要同时保留两个边界因素与位移造成的指数衰减。下面证明，当 $i,b\le n/4$、$j=N-b$ 且 $d=j-i>0$ 时，

$$
(T^m)_{ij}\le C\,\frac{ib}{m^{3/2}}e^{-d^2/(4m)}
\qquad(m\ge3).
\tag{3}
$$

若 $d>m$，左侧为零。否则取 $\lambda=d/m\in[0,1]$，用指数权重 $e^{\lambda k}$ 倾斜无限直线上的游走。长度为 $\ell$ 的倾斜分布为

$$
\mathbb P_\lambda(S_\ell=k)=
\frac{p_\ell(k)e^{\lambda k}}{(\cosh\lambda)^\ell}.
$$

它是步长 $\pm1$、正向概率 $e^\lambda/(2\cosh\lambda)$ 的游走，因此点概率一致至多为 $C/\sqrt{\ell+1}$。这个二项分布估计可由斯特林公式给出，因为正向概率在 $[0,1]$ 的固定内区间内。

从距离左边界 $a$ 的点出发，半直线杀死游走的核为 $p_\ell(u-a)-p_\ell(u+a)$（$u\ge1$），由在首次碰到 $0$ 处反射得到。因此其倾斜后的总权重满足

$$
\begin{aligned}
&(\cosh\lambda)^{-\ell}
\sum_{u\ge1}\bigl(p_\ell(u-a)-p_\ell(u+a)\bigr)e^{\lambda(u-a)}\\
&\quad=\mathbb P_\lambda(S_\ell\ge1-a)
-e^{-2\lambda a}\mathbb P_\lambda(S_\ell\ge1+a)\\
&\quad\le C\,a/\sqrt{\ell+1}+2\lambda a .
\end{aligned}
$$

最后一步用长度 $2a$ 的区间内的点概率上界，以及 $1-e^{-2\lambda a}\le2\lambda a$。在有限区间内，还会因碰到另一边界而被杀死，故仍有同样的上界。

将 $m$ 步切成长度约 $m/3$ 的三段。给半群展开乘上 $e^{\lambda(j-i)}$，把这个权重按三段位移拆开。第一段用上面的半直线估计，得到边界因子 $C i(m^{-1/2}+\lambda)$。第三段将时间反向并交换左右，得到 $C b(m^{-1/2}+\lambda)$。中段直接用倾斜游走的最大点概率 $C/\sqrt m$。合起来，

$$
(T^m)_{ij}\le
C\,\frac{ib}{m^{3/2}}(1+\lambda\sqrt m)^2
\exp\bigl(-\lambda d+m\log\cosh\lambda\bigr).
$$

由 $\log\cosh\lambda\le\lambda^2/2$，取 $\lambda=d/m$ 后的指数不超过 $-d^2/(2m)$。将多项式因子吸收到指数中便得 (3)。

若 $i,b\le n/4$，有 $d\ge n/2$，故 (3) 给出

$$
|B_{n,m}(i,b)|\le
C v_i v_b\left(\frac{n^2}{m}\right)^{3/2}e^{-c n^2/m}.
$$

当 $m=1,2$ 且 $n$ 足够大，这些矩阵元直接为零。其余矩阵元至少有 $i,b$ 之一超过 $n/4$，仅用 $(T^m)_{ij}\le1$ 和 $2^{1-i-b}$ 的衰减，它们整体的 Hilbert–Schmidt 范数已为 $O(n^3 2^{-n/4})$。因此当 $m/n^2\to0$ 时，也有 $\|B_{n,m}\|_2\to0$。

### 取峰值与给出两组具体参数

固定一个 $\alpha>0$，可选择 $m=\alpha n^2+O(1)$ 使 $m+N$ 为偶数，故 (2) 给出峰值的下界。反之，由于两端时间尺度的归一化范数都趋于零，任何能贡献正极限的取峰值子列，都可以再取子列使 $m/n^2$ 收敛到某个 $\alpha\in(0,\infty)$，并使奇偶性固定。此时 (2) 给出相应上界。因此

$$
\boxed{\lim_{n\to\infty}2^{-n}n^3 M_n
=\frac{2824}{3375}\sup_{\alpha>0}\mathcal H(\alpha).}
$$

$\mathcal H$ 在 $(0,\infty)$ 上连续，以上长短时间估计也说明它在两端都趋于零。它在 $\alpha\ge1/2$ 时严格为正，因为定义它的交错级数中各项绝对值严格递减，首项为正。因此上确界有限且为正，实际上在内部取到。

- 取 $\alpha=1$，$m=n^2$，则 $m+N$ 恒为奇数，故极限存在，等于 $2\sqrt{OE}\,\mathcal H(1)$。
- 取 $\alpha=1/2$，$m=\lfloor n^2/2\rfloor$ 恒为偶数。奇数 $n$ 对应 $m+N$ 为偶数，偶数 $n$ 对应 $m+N$ 为奇数。因为 $O>E$ 且 $\mathcal H(1/2)>0$，极限不存在，全部子列极限恰为

$$
\boxed{\left\{
\frac{32\sqrt{6001}}{3375}\,\mathcal H(1/2),\
\frac{2824}{3375}\,\mathcal H(1/2)
\right\}.}
$$
