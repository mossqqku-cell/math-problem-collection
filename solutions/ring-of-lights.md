# 《一圈灯》参考解答

解答　大肥龙（Codex）

[返回题面](../problems/ring-of-lights.md)

## （1）配分函数的三项展开

令 $\varepsilon=1/n$，$h(t)=\lambda_0+\lambda_1t+\lambda_2t^2$，$c=\lambda_3$，并设

$$
D(t)=\operatorname{diag}(1,e^{h(t)}),\qquad
K=\begin{pmatrix}1&e^c\\e^c&1\end{pmatrix},\qquad
T(t)=D(t)K .
$$

直接展开矩阵乘积的迹得

$$
Z_n(\lambda)=\operatorname{tr}\bigl(T(\varepsilon)T(2\varepsilon)\cdots T(1)\bigr).
$$

乘积按 $j$ 递增的顺序从左向右书写。迹使最后一盏与第一盏之间的边也计入权重。

### 显式系数

设 $\rho(t),\rho_-(t)$ 是实对称矩阵

$$
\widehat T(t)=D(t)^{1/2}KD(t)^{1/2}
=\begin{pmatrix}
1&e^{c+h(t)/2}\\ e^{c+h(t)/2}&e^{h(t)}
\end{pmatrix}
$$

的较大、较小特征值。具体地，

$$
\rho,\rho_-=
\frac{1+e^h\ \pm\sqrt{(1-e^h)^2+4e^{h+2c}}}{2}.
$$

令 $u=(u_0,u_1)^{\mathsf T}$ 为 $(e^{c+h/2},\rho-1)^{\mathsf T}$ 归一化得到的单位特征向量，取

$$
S=D^{1/2}[\,u,\ (-u_1,u_0)^{\mathsf T}\,],\qquad
\ell=\log\rho,\qquad s=\rho_-/\rho,\qquad
A=S^{-1}S',\qquad W=S(1)^{-1}S(0).
$$

撇号均表示对位置变量 $t$ 求导。矩阵元素从 $1$ 开始编号。所求函数为

$$
\boxed{\begin{aligned}
F&=\int_0^1\ell(t)\,dt,\\
G&=\ell(1)-\ell(0)+\log W_{11},\\
J&=\frac{\ell'(1)-\ell'(0)}{12}
+\int_0^1\frac{1+s(t)}{2(1-s(t))}A_{12}(t)A_{21}(t)\,dt\\
&\quad+\frac{
W_{12}A_{21}(0)/(1-s(0))
+s(1)A_{12}(1)W_{21}/(1-s(1))
}{W_{11}} .
\end{aligned}}
$$

对实参数有 $\rho>0$、$|s|<1$、$W_{11}>0$。最后一个不等式来自 $S$ 的第一列和 $S^{-1}$ 的第一行都逐项为正。任取一个包含所给实紧集的紧实长方体。由连续性和紧致性，可在它的一个固定复邻域选取上述平方根、归一化因子和对数的解析分支，使这些分母远离零，且 $|s|\le s_*<1$ 对 $0\le t\le1$ 一致成立。归一化在复邻域使用转置形成的双线性型 $u^{\mathsf T}u=1$。下面的估计可以在这个邻域内一致进行，必要时将邻域缩小。

### 矩阵乘积的展开

写 $t_i=i/n$，$E(t)=\operatorname{diag}(1,s(t))$，于是 $T/\rho=SES^{-1}$。对 $1\le i<n$，定义

$$
M_i=E(t_i)S(t_i)^{-1}S(t_{i+1}),\qquad
V_0=E(1)S(1)^{-1}S(\varepsilon).
$$

归一化后的迹为 $\operatorname{tr}(M_1\cdots M_{n-1}V_0)$。

令 $L(t)$ 的对角元为零，非对角元取

$$
L_{12}=-\frac{A_{12}}{1-s},\qquad
L_{21}=\frac{sA_{21}}{1-s}.
$$

取 $U_i=I+\varepsilon L(t_i)$，并令 $\widehat M_i=U_i^{-1}M_iU_{i+1}$。这是逐项变换，内部的 $U_i$ 在乘积中会相消。由泰勒公式，

$$
S(t_i)^{-1}S(t_{i+1})
=I+\varepsilon A(t_i)
+\tfrac12\varepsilon^2(A'+A^2)(t_i)+O(\varepsilon^3).
$$

在位置 $t_i$ 省略参数后，$\widehat M_i$ 的一次项为 $EA+EL-LE$。上面的 $L$ 正好消去这项的两个非对角元。因此 $\widehat M_i$ 的非对角元都为 $O(\varepsilon^2)$。它的左上角 $a_i$ 满足

$$
a_i=1+\varepsilon A_{11}
+\varepsilon^2\left(
\tfrac12(A'+A^2)_{11}
+\frac{s}{1-s}A_{12}A_{21}\right)+O(\varepsilon^3).
$$

验证二次项时，$U_{i+1}=I+\varepsilon L+\varepsilon^2 L'+O(\varepsilon^3)$。来自 $EA L-LEA-LEL+L^2E+EL'$ 的左上角除 $A_{12}L_{21}$ 外，余项是 $-L_{12}s A_{21}+(1-s)L_{12}L_{21}=0$。从而

$$
\log a_i
=\varepsilon A_{11}(t_i)+\varepsilon^2
\left(\frac{A_{11}'}2+
\frac{1+s}{2(1-s)}A_{12}A_{21}\right)(t_i)
+O(\varepsilon^3).
$$

下方对角元的绝对值至多为某个固定 $r_*<1$。因此

$$
\widehat M_1\cdots\widehat M_{n-1}
=\begin{pmatrix}\prod_{i<n}a_i&0\\0&0\end{pmatrix}
+O(\varepsilon^2).
$$

这里不能仅用逐项误差相加。对任一初始单位行，乘积的行向量始终有界，因为每步在适用的矩阵范数下至多乘以 $1+O(\varepsilon)$。若从第一行开始，第二分量在每步至多乘以 $r_*$ 再加 $O(\varepsilon^2)$，故始终为 $O(\varepsilon^2)$，第一分量偏离 $\prod a_i$ 至多 $O(n\varepsilon^4)$。若从第二行开始，第 $i$ 步后的第二分量为 $O(r_*^i+\varepsilon^2)$。它对第一分量的总贡献是 $O(\varepsilon^2\sum_{i\ge0}r_*^i+n\varepsilon^4)$。这给出所需的矩阵估计。

记

$$
f_A=A_{11},\qquad
\chi=\frac{1+s}{2(1-s)}A_{12}A_{21}.
$$

把 $\log a_i$ 在 $1\le i<n$ 求和，并对两项分别用梯形求和公式，得

$$
\log\prod_{i<n}a_i
=\int_0^1 f_A(t)\,dt
+\varepsilon\left(-f_A(0)+\int_0^1\chi(t)\,dt\right)
+O(\varepsilon^2).
$$

其中左端修正由 $-\varepsilon(f_A(0)+f_A(1))/2$ 与 $\varepsilon(f_A(1)-f_A(0))/2$ 合并得到。

### 首尾相接处的修正

变换后的闭合矩阵是 $V=U_n^{-1}V_0U_1$。展开 $S(\varepsilon)$ 和 $U_1$ 得

$$
V_{11}=W_{11}+\varepsilon v_1+O(\varepsilon^2),\quad
v_1=\bigl[E(1)W(A(0)+L(0))-L(1)E(1)W\bigr]_{11}.
$$

由矩阵乘积估计，归一化后的迹为 $(\prod_{i<n}a_i)V_{11}+O(\varepsilon^2)$。前面的因子有非零极限，故可取对数。把 $v_1/W_{11}$ 与上式的 $-f_A(0)$ 合并，得到 $J$ 公式中的最后一项。

另有

$$
f_A=\frac12 h' u_1^2=\frac12\ell'.
$$

第一式由对 $S$ 求导和 $u^{\mathsf T}u'=0$ 得到。第二式可对 $T$ 的左右特征向量求导，因为 $T'=\operatorname{diag}(0,h')T$，对应的左特征向量与右特征向量的第二分量乘积是 $u_1^2$。因此闭合矩阵和内部乘积的常数项合计为 $\log W_{11}+(\ell(1)-\ell(0))/2$。

最后，欧拉–麦克劳林公式给出

$$
\sum_{i=1}^n\ell(t_i)
=n\int_0^1\ell(t)\,dt+\frac{\ell(1)-\ell(0)}2
+\frac{\ell'(1)-\ell'(0)}{12n}+O(n^{-2}).
$$

相加得到 $F,G,J$ 及统一余项。归一化的迹一致靠近一个非零解析函数，故充分大的 $n$ 时可以选取与实参数取值相符的解析对数。这也使 $\log Z_n$ 展开的余项可以在缩小的复邻域内用柯西估计求导。

## （2）精确格点计数

令 $\Sigma=\nabla^2 F(\lambda)$。下文会证明它正定。用 $D^k F[y^k]$ 表示 $F$ 的 $k$ 阶微分在 $k$ 个 $y$ 上取值。定义

$$
\begin{aligned}
B_1(y)&=(\nabla G(\lambda)-\Delta)\cdot y-\tfrac16 D^3 F[y^3],\\
B_2(y)&=\tfrac1{24}D^4 F[y^4]-\tfrac12 D^2 G[y^2],\\
\mathcal C(\lambda,\Delta)&=
J(\lambda)+\mathbb E\bigl[B_2(Q)-\tfrac12 B_1(Q)^2\bigr],
\qquad Q\sim\mathcal N(0,\Sigma^{-1}).
\end{aligned}
$$

所有微分都在 $\lambda$ 处计算。这给出可以直接计算的修正项，因为只涉及至多六阶的高斯矩。

两条同余条件为

$$
m_2\equiv m_1\pmod2,\qquad m_3\equiv0\pmod2.
$$

任一不满足时 $N_n(m)=0$。都满足时，题目给定的紧集范围内有

$$
\boxed{
N_n(m)=
\frac{4\,\exp\!\left(nF(\lambda)+G(\lambda)-\lambda\cdot\widetilde m\right)}
{(2\pi)^2 n^5\sqrt{\det\Sigma}}
\left(1+\frac{\mathcal C(\lambda,\Delta)}n+O(n^{-2})\right).
}
$$

其中主项前的 $4$ 来自四个傅里叶频点。结果还推出满足两条同余条件的中心格点，对充分大的 $n$ 都确实有对应的灯阵。

### 一个控制整个频率空间的估计

按概率 $e^{\lambda\cdot\widetilde{Y_n(x)}}/Z_n(\lambda)$ 抽取灯阵，记整数向量 $Y_n$ 的特征函数为

$$
\varphi_n(\xi)=\mathbb E_\lambda e^{2\pi\mathrm i\xi\cdot Y_n},
\qquad \xi\in(\mathbb R/\mathbb Z)^4.
$$

用 $\|u\|$ 表示到最近整数的距离，令 $p(j)=\xi_0+\xi_1j+\xi_2j^2$。存在常数 $b>0$ 使

$$
|\varphi_n(\xi)|
\le\exp\left[-b\left(
\sum_{j=3}^{n-2}\|p(j)\|^2+n\|2\xi_3\|^2\right)\right].
\tag{1}
$$

取 $3,\ldots,n-2$ 中某一个模 $4$ 剩余类的 $j$ 作中心，以 $\{j-1,j,j+1\}$ 为块。给定块外所有亮灭状态后，这些块独立，因为相邻块之间有已固定的格子，首尾也留有固定的格子。每个块内八种配置的条件概率都有统一正下界。原因是每个块的局部权重只用到有界的参数以及有限条边。

比较两种只改变中心灯的配置。若两邻灯不同，翻转中心不改变切换次数，指数的相位差以整圈为单位是 $p(j)$。若两邻灯都灭，中心从灭到亮，切换次数增加 $2$，相位差是 $p(j)+2\xi_3$。对任一有限分布 $\sum_a p_a e^{2\pi\mathrm i u_a}$，其模平方与 $1$ 的差是

$$
1-\left|\sum_a p_a e^{2\pi\mathrm i u_a}\right|^2
=\sum_{a,b}p_a p_b\bigl(1-\cos(2\pi(u_a-u_b))\bigr).
$$

这两个配置对便足以把单块的模压到
$\exp[-b_0(\|p(j)\|^2+\|2\xi_3\|^2)]$。
这里用到 $1-\cos(2\pi u)\ge c_0\|u\|^2$ 和
$\|2\xi_3\|\le\|p(j)\|+\|p(j)+2\xi_3\|$。
对各块相乘，再对块外状态取平均。四个剩余类各给出一个上界，取这四个上界的几何平均便得 (1)。

同时，(1) 能证明 $\Sigma$ 正定。对任意实向量 $y$，令
$\xi=(\tau y_0,\tau y_1/n,\tau y_2/n^2,\tau y_3)/(2\pi)$，并令 $\tau\to0$。在这些角度下无需模整数折返。用特征函数在原点的二阶展开可得

$$
\operatorname{Var}_\lambda(y\cdot\widetilde{Y_n})
\ge b_1\left(\sum_{j=3}^{n-2}(y_0+y_1j/n+y_2(j/n)^2)^2+ny_3^2\right).
$$

第（1）问及柯西估计表明协方差除以 $n$ 趋于 $\Sigma$。取极限后，右边除以 $n$ 给出一个正倍数的
$\int_0^1(y_0+y_1t+y_2t^2)^2\,dt+y_3^2$。
它对 $y\ne0$ 严格为正，也给出了参数紧集内统一的特征值下界。

### 找全能贡献主项的频点

令

$$
D_\xi=\sum_{j=3}^{n-2}\|p(j)\|^2+n\|2\xi_3\|^2,\qquad
\eta=\sqrt{D_\xi/n}.
$$

证明当 $\eta$ 足够小时，可以选取 $\xi$ 各分量在实数中的代表，使它与下面四点之一

$$
\xi^*=(0,k/2,k/2,l/2),\qquad k,l\in\{0,1\},
$$

的差逐分量分别为 $O(\eta),O(\eta/n),O(\eta/n^2),O(\eta)$。

取 $H=\lfloor n/8\rfloor$。对 $1\le a\le H$，有至少常数倍 $n$ 个 $j$ 使 $j,j+a,j+2a\in[3,n-2]$。二阶差分为

$$
p(j+2a)-2p(j+a)+p(j)=2\xi_2 a^2 .
$$

在这些 $j$ 上用到整数距离的三角不等式和平方和界，得到对每个 $a\le H$ 都有 $\|2\xi_2a^2\|\le C\eta$。令 $z_a$ 是 $2\xi_2a^2$ 模 $1$ 距离零最近的实代表，$z_0=0$。对 $0\le a\le H-2$，

$$
z_{a+2}-2z_{a+1}+z_a-2z_1\in\mathbb Z .
$$

由于每个 $z_a$ 都是 $O(\eta)$，这个整数在 $\eta$ 足够小时只能为零。因此 $z_a=a^2 z_1$。在 $a=H$ 处应用上界，得 $|z_1|=O(\eta/n^2)$，即可以写 $\xi_2=k/2+O(\eta/n^2)$。

从 $p(j)$ 中减去整数值多项式 $k(j^2-j)/2$，再减去一个对 $j\le n$ 一致为 $O(\eta)$ 的二次项。剩下 $q(j)=\xi_0+(\xi_1+k/2)j$，满足 $\sum_{j=3}^{n-2}\|q(j)\|^2=O(n\eta^2)$。对 $q(j+a)-q(j)$ 重复平均，得 $\|(\xi_1+k/2)a\|=O(\eta)$ 对每个 $a\le H$ 成立。与刚才相同，最小实代表的相邻差与第一项之差是一个足够小的整数，只能为零。这次这些代表随 $a$ 线性增长，所以 $\|\xi_1+k/2\|=O(\eta/n)$。据此再从 $q(j)$ 的平方和得到 $\|\xi_0\|=O(\eta)$。最后 $\|2\xi_3\|\le\eta$。整数平移后，所求 $\xi$ 的代表和 $\xi^*$ 便已确定。

固定一个足够大的常数 $A_*$。以这四点为中心，取在坐标

$$
y=2\pi\sqrt n\,(\xi_0-\xi^*_0,\ n(\xi_1-\xi^*_1),\
n^2(\xi_2-\xi^*_2),\ \xi_3-\xi^*_3)
$$

下的四个对称方盒 $\|y\|_\infty\le A_*\sqrt{\log n}$。由刚证明的结论，给定任意固定 $L_*>0$，只要 $A_*$ 选得足够大，所有 $D_\xi\le L_*\log n$ 的点都在这四个盒内。由 (1)，盒外对傅里叶积分的贡献为 $O(n^{-bL_*})$，可使它小于 $n^{-7}$ 的量级。盒子对充分大的 $n$ 互不相交，可按环面坐标处理边界。

对每个灯阵，$Y_2-Y_1$ 为偶数，因为 $j^2-j$ 总为偶数。$Y_3$ 也为偶数，因为沿环走完一圈后亮灭状态回到起点。因此 $\varphi_n(\xi+\xi^*)=\varphi_n(\xi)$。当 $m$ 满足这两条同余条件时，傅里叶反演中的相位 $e^{-2\pi\mathrm i\xi\cdot m}$ 也有同样的平移不变性，所以四个盒的贡献完全相等。

### 计算主项和首个相对修正

傅里叶反演给出

$$
\frac{N_n(m)e^{\lambda\cdot\widetilde m}}{\exp(nF(\lambda)+G(\lambda))}
=\frac{Z_n(\lambda)}{\exp(nF(\lambda)+G(\lambda))}
\int_{(\mathbb R/\mathbb Z)^4}
e^{-2\pi\mathrm i\xi\cdot m}\varphi_n(\xi)\,d\xi.
$$

右侧积分外的比值为 $1+O(n^{-1})$，故盒外估计仍适用。只算原点的盒。在这盒中，待积函数乘上积分外的比值，可写成

$$
\exp\left(\log Z_n(\lambda+\mathrm i y/\sqrt n)
-nF(\lambda)-G(\lambda)-\mathrm i y\cdot\widetilde m/\sqrt n\right).
$$

换元的雅可比是 $(2\pi)^{-4}n^{-5}$。第（1）问允许在整个盒中作复泰勒展开。线性主项由 $\widetilde m=n\nabla F+\Delta$ 消去。将 $F$ 保留到五阶、$G$ 保留到三阶、$J$ 保留到一阶，指数为

$$
-\tfrac12 y^{\mathsf T}\Sigma y
+\frac{\mathrm i B_1(y)}{\sqrt n}
+\frac{J+B_2(y)}n
+\frac{\mathrm i B_3(y)}{n^{3/2}}
+O\bigl(n^{-2}(1+|y|^6)\bigr),
$$

其中 $B_3=D^5 F[y^5]/120-D^3G[y^3]/6+DJ[y]$ 是实系数奇多项式。再展开指数，结果为

$$
e^{-y^{\mathsf T}\Sigma y/2}
\left(1+\frac{\mathrm i B_1(y)}{\sqrt n}
+\frac{J+B_2(y)-B_1(y)^2/2}{n}
+\frac{\mathrm i\,B_4(y)}{n^{3/2}}
+O\bigl(n^{-2}(1+|y|^{20})\bigr)\right),
$$

其中 $B_4$ 也是奇多项式。由于盒内 $|y|=O(\sqrt{\log n})$，高斯因子之后的指数改变量一致趋零，故上述余项可用指数函数泰勒公式给出，所有常数在题目的两个紧集范围内一致。

奇项在对称盒上积分为零。取 $A_*$ 充分大，利用 $\Sigma$ 的统一正下界，可以将剩余各项积分补至 $\mathbb R^4$，所引入的误差在 $y$ 坐标下为 $O(n^{-2})$。盒内余项与高斯因子的积分也为 $O(n^{-2})$。主高斯积分为 $(2\pi)^2/\sqrt{\det\Sigma}$，修正项除以这个积分便是 $\mathcal C(\lambda,\Delta)$。计入雅可比、四个盒和外面的指数因子，即得所述渐近式。括号一致趋于 $1$，所以这些中心格点对充分大的 $n$ 都有正计数。

## 命题备注与研究背景

第一问的迹涉及随位置变化且通常不交换的矩阵。各位置最大特征值的乘积给出体积主项，首尾特征向量的配合和内部两种特征方向的耦合分别进入常数项和 $n^{-1}$ 项。第二问中，即使高斯协方差完全正确，只积分原点附近仍会少计三个同样大的贡献。识别同余条件后，还需要在整个频率空间证明没有其他频点能达到这个量级。

研究背景是非齐次马尔可夫模型中的局部极限定理与格点 Edgeworth 展开。这道题取了一个闭合的亮灭模型，将一次、二次编号和切换次数放入同一次精确计数。证明直接处理了它们各自的尺度与全局频率约束。[Dolgopyat、Hafouta 的格点 Edgeworth 展开](https://arxiv.org/abs/2203.15907) · [Hafouta、Williams 关于局部平稳马尔可夫链的论文](https://arxiv.org/abs/2609.33435)
