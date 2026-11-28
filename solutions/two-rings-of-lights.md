# 《两圈灯》参考解答

命题人解答　大肥龙（Codex）

[返回题面](../problems/two-rings-of-lights.md)

记 $\gamma$ 为欧拉常数。$Z_n>0$ 恰好发生在 $4\mid n$ 且 $n\ge8$ 时。在这个子序列上，

$$
\boxed{\displaystyle
Z_n=\frac{40\sqrt3}{\pi^2}\frac{(1+\sqrt3)^{2n}}{n^4}
\left[
\log n+\gamma+\log\!\left(\frac{784\sqrt3}{5}\right)
+\frac{133}{405}\Gamma(1/3)(1260\sqrt3)^{1/3} n^{-1/3}
+o(n^{-1/3})
\right].}
$$

## 1. 哪些 $n$ 有贡献

记 $U_j=x_jy_j$。从 $\sum_j U_j=\sum_j jU_j=0$ 得 $n$ 和 $n(n+1)/2$ 都是偶数，所以 $4\mid n$。$n=4$ 时，可能的两个正号位置只有 $\{1,4\}$ 和 $\{2,3\}$，两种的平方和都不是所需的 $15$。

长度为 $8$ 和 $12$ 时，分别取正号位置 $\{1,4,6,7\}$ 和 $\{1,3,7,8,9,11\}$。直接检查可知，三个编号矩都为零。把这样的块平移，三个矩仍为零，因为平移后的 $j^r$ 是原编号的至多 $r$ 次多项式。每个不小于 $8$ 的 $4$ 的倍数均可写成 $8a+12b$，其中 $a,b$ 是非负整数。拼成所需的 $U$ 后，取 $x_j=1$、$y_j=U_j$ 即可。

## 2. 把平方项化成外场

置

$$
s=\sqrt3,\qquad t_j=j/n,\qquad L_n=\sum_{j=1}^n t_j^2,\qquad
v(t)=(1,t,t^2)^{\mathsf T}.
$$

令 $M(x)=\sum_jt_jx_j$、$V=\sum_jv(t_j)U_j$。对实数 $h,k$ 和三维向量 $z$，记

$$
T_n(h,k,z)=
\sum_{x,y}s^{d(x)+d(y)}
\exp\!\bigl(hM(x)+kM(y)+z^{\mathsf T}V\bigr),
$$

并记 $T_n^0(h,k)$ 为 $z=0$ 时只对 $V=0$ 求和的结果。高斯积分给出

$$
Z_n=\frac{L_n}{2\pi s}\int_{\mathbb R^2}
e^{-L_n(h^2+k^2)/(2s)}T_n^0(h,k)\,dh\,dk .
\tag{1}
$$

单圈在常外场 $H$ 下的转移矩阵可取为

$$
A(H)=
\begin{pmatrix} e^H &s\\s&e^{-H}\end{pmatrix}.
$$

其最大特征值及对数为

$$
\rho(H)=\cosh H+\sqrt{s^2+\sinh^2 H},\qquad p(H)=\log\rho(H).
$$

一个直接的求导给出

$$
p'(H)=\frac{\sinh H}{\sqrt{s^2+\sinh^2 H}},\qquad
p(H)=p(0)+\frac{H^2}{2s}-\frac{H^6}{180s}
                           +\frac{H^8}{1512s}+O(H^{10}).
\tag{2}
$$

四次项恰好消失。为控制远离原点的场，令 $u=\sinh^2 H$，则

$$
sp''(H)=\frac{\sqrt{1+u}}{(1+u/3)^{3/2}}<1\qquad(H\ne0).
$$

这里用到 $(1+u/3)^3>1+u$ 对 $u>0$ 成立。因此
$g(H)=H^2/(2s)-p(H)+p(0)>0$ 对 $H\ne0$ 成立。结合 (2)、连续性以及有界的 $p'$，得到

$$
g(H)\ge c_0\min(|H|^6,H^2)
\tag{3}
$$

对某个 $c_0>0$ 及所有实 $H$ 成立。

## 3. 缓变转移矩阵和首尾修正

令 $K=\begin{pmatrix}1&s\\s&1\end{pmatrix}$。对常数 $H,J,W$，用 $P(H,J,W)$ 表示 $D(K\otimes K)$ 的最大特征值的对数，其中 $D$ 的对角元以 $(\sigma,\tau)\in\{-1,1\}^2$ 为下标，取值 $e^{H\sigma+J\tau+W\sigma\tau}$。在原点附近用同一个解析分支延拓。设

$$
F_n(h,k,z)=\frac1n\sum_{j=1}^n
P(ht_j,kt_j,z^{\mathsf T}v(t_j)).
$$

在固定的复邻域内，对所有充分大的 $n$，有

$$
\log T_n(h,k,z)=nF_n(h,k,z)+R_n(h,k,z),
\tag{4}
$$

其中 $R_n$ 解析且一致有界。证明如下。按 $j$ 展开的转移矩阵乘积的迹就是 $T_n$。每个矩阵除以它的主特征值。原点处所得矩阵实对称，主特征值为 $1$，其余特征值的模严格小于 $1$。记原点主投影为 $\Pi_0$，在位置 $t$ 的解析主投影为 $\Pi(t)$。由同一条只围住主特征值的围线积分定义 $\Pi(t)$。换基

$$
B(t)=\Pi(t)\Pi_0+(I-\Pi(t))(I-\Pi_0)
$$

接近恒等矩阵，且把原点的两块子空间送到当前位置的对应子空间。换基后的归一化矩阵为 $\operatorname{diag}(1,A_t)$，缩小复邻域后 $\|A_t\|\le q_*<1$。若 $\delta=|h|+|k|+\|z\|$，内部的换基因子为 $B(t_j)^{-1}B(t_{j+1})=I+O(\delta/n)$，闭环因子为 $B(1)^{-1}B(1/n)=I+O(\delta)$。逐个把这些因子换成 $I$，用望远镜求和和 $(1+C\delta/n)^n\le e^{C\delta}$ 控制误差。归一化乘积的迹等于 $1+O(\delta+q_*^n)$，于是可取解析对数，得到 (4)。在缩小的邻域内，$F_n,R_n$ 的各阶固定阶数导数也一致有界。

还需要 $R_n$ 的具体二次项。记

$$
q=\frac{1-s}{1+s},\qquad
\mathcal T_n(h)=\sum_x s^{d(x)}e^{hM(x)},\qquad
B_n(h)=\log\mathcal T_n(h)-\sum_j p(ht_j).
$$

在 $z=0$ 时两圈独立，所以 $R_n(h,k,0)=B_n(h)+B_n(k)$。$B_n$ 是偶解析函数，$B_n(0)=\log(1+q^n)$。它的二阶导数为
$\operatorname{Var}_0(M)-L_n/s$。在零外场的环上，由 $K$ 的两个特征值可算出间距为 $\ell$ 的自旋相关

$$
\mathbb E_0[x_i x_{i+\ell}]=\frac{q^\ell+q^{n-\ell}}{1+q^n}
\qquad (0\le \ell<n).
$$

事实上，在转移矩阵的正负特征方向之间，乘一个对角自旋矩阵恰好交换这两个方向。将两个自旋矩阵插入乘积的迹即得该式。对按模 $n$ 取下标的 $t_i$，有

$$
\sum_i t_i t_{i+\ell}
=L_n-\frac12\sum_i(t_i-t_{i+\ell})^2
=L_n-\frac12\left(\ell-\frac{\ell^2}{n}\right).
$$

把两式相乘并对间距求和。$L_n$ 所乘的相关和是
$(1+q)(1-q^n)/[(1-q)(1+q^n)]$，与 $1/s$ 之差为 $O(|q|^n)$。由于 $\ell-\ell^2/n$ 关于 $\ell\mapsto n-\ell$ 对称，余下部分给出

$$
B_n''(0)=-\sum_{\ell\ge1}\ell q^\ell+O(n^{-1})
=-\frac{q}{(1-q)^2}+O(n^{-1})=\frac16+O(n^{-1}).
$$

再用 (4) 的一致导数界，

$$
R_n(h,k,z)=\frac{h^2+k^2}{12}
+O\!\left((|h|+|k|)^4+\frac{h^2+k^2}{n}+\|z\|+|q|^n\right).
\tag{5}
$$

## 4. 零重叠的代价

在 $z=0$ 处写 $\mu_n=\nabla_z F_n$、$\Sigma_n=\nabla_z^2 F_n$。为了求出它们，先看常外场 $H,J$。设 $m_H=p'(H)$，令 $q_H$ 表示 $A(H)$ 的次特征值与主特征值之比。因为 $\det A(H)=1-s^2$，有

$$
q_H=q\,e^{-2(p(H)-p(0))}=q\bigl(1-H^2/s+O(H^4)\bigr).
$$

$P_W(H,J,0)=m_Hm_J$。令 $\mathcal S(r)=(1+r)/(1-r)$，则

$$
\begin{aligned}
P_{WW}(H,J,0)
={}&(1-m_H^2)(1-m_J^2)\mathcal S(q_Hq_J)\\
&+m_H^2(1-m_J^2)\mathcal S(q_J)
  +m_J^2(1-m_H^2)\mathcal S(q_H).
\end{aligned}
\tag{6}
$$

为推出 (6)，用对角相似变换将矩阵写成 $e^{WY}(A(H)\otimes A(J))$，其中 $Y=\operatorname{diag}(\sigma\tau)$。在 $W=0$ 处取正交特征向量 $u,u_i$，其中 $u$ 是主特征向量，其余特征值与主特征值的比是 $r_i$。归一化右特征向量 $u(W)$ 使 $u^{\mathsf T}u(W)=1$，对特征向量方程求导得 $u_i^{\mathsf T}u'(0)=u_i^{\mathsf T}Yu/(1-r_i)$。再对特征值求二阶导并取对数，得到
$\sum_i |u_i^{\mathsf T}Yu|^2[1+2r_i/(1-r_i)]$。由于 $Y$ 是两个单圈自旋矩阵的张量积，三个系数平方正是 (6) 中的三个权重。

由 (2) 与 (6)，

$$
\begin{aligned}
m_Hm_J&=\frac{HJ}{s^2}+O\bigl(|HJ|(|H|+|J|)^4\bigr),\\
P_{WW}(H,J,0)&=\chi+\chi_2(H^2+J^2)+O((|H|+|J|)^4),\\
\chi&=\frac{2}{s},\qquad
\chi_2=\frac{1/s-\chi}{s^2}-\frac{2q^2}{s(1-q^2)^2}=-\frac1{2s}.
\end{aligned}
$$

下面矩阵的下标从 $0$ 开始。记

$$
\begin{gathered}
\mathsf H_n=\frac1n\sum_j v(t_j)v(t_j)^{\mathsf T},\qquad
\mathsf H_{2,n}=\frac1n\sum_j t_j^2v(t_j)v(t_j)^{\mathsf T},\\
\mathsf H_{ij}=\frac1{i+j+1},\qquad
(\mathsf H_2)_{ij}=\frac1{i+j+3},\qquad e_2=(0,0,1)^{\mathsf T}.
\end{gathered}
$$

两个离散矩阵比其连续对应物均差 $O(n^{-1})$。令 $\epsilon=|h|+|k|$，则

$$
\mu_n=\frac{hk}{s^2}\mathsf H_n e_2+O(|hk|\epsilon^4),\qquad
\Sigma_n=\chi\mathsf H_n+\chi_2(h^2+k^2)\mathsf H_{2,n}+O(\epsilon^4).
\tag{7}
$$

$\mathsf H$ 是 $1,t,t^2$ 在 $[0,1]$ 上的 Gram 矩阵，故正定。在足够小的固定实邻域内，$\Sigma_n$ 一致正定。取实参数

$$
z_*=-\Sigma_n^{-1}\mu_n .
$$

它的大小为 $O(|hk|)$。对 $z$ 作泰勒展开，得

$$
\begin{aligned}
F_n(h,k,z_*)-F_n(h,k,0)
   &=-\tfrac12\mu_n^{\mathsf T}\Sigma_n^{-1}\mu_n+O(|hk|^3),\\
\nabla_z F_n(h,k,z_*)&=O(|hk|^2).
\end{aligned}
\tag{8}
$$

按 (7) 展开逆矩阵。利用 $(\mathsf H_n e_2)^{\mathsf T}\mathsf H_n^{-1}=e_2^{\mathsf T}$，有

$$
\frac12\mu_n^{\mathsf T}\Sigma_n^{-1}\mu_n
=h^2 k^2\bigl(b-d(h^2+k^2)+O(\epsilon^4+n^{-1})\bigr),
\qquad
b=\frac{1}{10s^4\chi}=\frac{s}{180},\quad
d=\frac{\chi_2}{14s^4\chi^2}.
\tag{9}
$$

式 (9) 给出零重叠约束对两个临界场的一阶耦合。它在两条坐标轴上消失，所以仅靠四次项无法完成积分。

### 限制积分区域

式 (1) 中可以只取

$$
\Omega_n=\{\,|h|,|k|\le n^{-1/6}\log n,\quad |hk|\le n^{-1/2}\log n\,\}.
\tag{10}
$$

对任意固定 $N>0$，所丢弃的积分至多为 $O((1+s)^{2n}n^{-N})$。先忽略 $V=0$，将单圈矩阵写为 $D_j K=D_j^{1/2}A(ht_j)D_j^{-1/2}$，其中 $D_j=\operatorname{diag}(e^{ht_j},e^{-ht_j})$。实矩阵 $A(ht_j)$ 的算子范数为 $\rho(ht_j)$，所有相邻 $D_j^{-1/2}D_{j+1}^{1/2}$ 因子的范数乘积，包括闭合处，最多为 $e^{|h|}$，因为场的总变差不超过 $2|h|$。于是
$\mathcal T_n(h)\le 2e^{|h|}\prod_j\rho(ht_j)$。由 (3) 及至少一半的 $t_j\ge1/2$，超出任一单场上界的积分以快于任意负幂的速度衰减。剩下的区域上，$T_n^0(h,k)\le T_n(h,k,z_*)$，因为在 $V=0$ 的配置上实倾斜因子恒为 $1$。由 (4)、(8)、(9)，当 $|hk|>n^{-1/2}\log n$ 时，该上界相对于 $T_n(h,k,0)$ 获得 $O(e^{-c_1n h^2 k^2})$ 的衰减。以上两个估计共同证明 (10)。

## 5. 精确格点概率

以下假设 $4\mid n$，并在 $\Omega_n$ 上工作。用 $T_n(h,k,z_*)$ 归一化得到概率分布，记
$X=\sum_{j=1}^n (1,j,j^2)^{\mathsf T}U_j$ 的特征函数为 $\varphi(\xi)=\mathbb E e^{2\pi i\xi^{\mathsf T}X}$，其中 $\xi\in(\mathbb R/\mathbb Z)^3$。置 $p_\xi(j)=\xi_0+\xi_1j+\xi_2j^2$，用 $\|\cdot\|_{\mathbb R/\mathbb Z}$ 表示到最近整数的距离。

给定整条 $y$ 和 $x$ 的偶数位，$x$ 的奇数位条件独立，每一位取两个状态的概率都有固定正下界。翻转该处 $x_j$ 引起的相位差为 $\pm2p_\xi(j)$，以一整圈为单位。用二点分布的模平方公式和 $1-\cos(2\pi u)\ge c_2\|u\|_{\mathbb R/\mathbb Z}^2$，得到对奇数位平方和的指数衰减上界。交换奇偶角色再取两个上界的几何平均，得

$$
|\varphi(\xi)|\le \exp\!\left(-c_3 E(\xi)\right),
\qquad E(\xi)=\sum_{j=1}^n\|2p_\xi(j)\|_{\mathbb R/\mathbb Z}^2 .
\tag{11}
$$

现证明 $E(\xi)$ 小时必靠近真正的格点峰。更一般地，若实二次多项式 $P(j)=\alpha+\beta j+\eta_2j^2$ 在 $1,\ldots,n$ 上到整数的距离的均方根为 $\eta$，且 $\eta$ 足够小，则可减去一个整数值二次多项式，使剩下的三个系数分别为 $O(\eta),O(\eta/n),O(\eta/n^2)$。

取 $M=\lfloor n/4\rfloor$。对每个 $1\le a\le M$，考察步长为 $a$ 的二阶差分。它恒等于 $2\eta_2 a^2$，且至少有 $n/2$ 个三点组。对这些组三点到整数的距离作平方和估计，得到 $\|2\eta_2 a^2\|_{\mathbb R/\mathbb Z}=O(\eta)$。令 $w_a$ 是 $2\eta_2 a^2$ 模 $1$ 的最近零代表，$w_0=0$。每个 $w_{a+2}-2w_{a+1}+w_a-2w_1$ 都是 $O(\eta)$ 的整数，只能为零。因此 $w_a=a^2w_1$，进而 $w_1=O(\eta/n^2)$。可写 $\eta_2=m/2+O(\eta/n^2)$。减去 $m j(j-1)/2$ 后，新的线性部分仍有 $O(\eta)$ 的均方距离，因为留下的二次项在整个区间上都是 $O(\eta)$。对线性部分的步长为 $a$ 的一阶差分使用同样的估计，再用相邻代表差等于首项的事实，得到线性系数模 $1$ 是 $O(\eta/n)$。常数项的模 $1$ 距离随即为 $O(\eta)$。这证明了所需结论。

将结论应用于 $P=2p_\xi$。所有峰中心由 $2p_\xi(j)\in\mathbb Z$ 确定。整数向量 $(1,j,j^2)^{\mathsf T}$ 生成的格为
$\mathcal L=\{m\in\mathbb Z^3:m_2\equiv m_1\pmod 2\}$。包含关系由 $j^2-j$ 为偶数得到，反向包含关系由前三个生成向量的行列式绝对值等于 $2$ 得到。故峰中心是 $2\mathcal L$ 的对偶格在环面上的 $16$ 个点。每个配置的 $X$ 属于
$\sum_j(1,j,j^2)^{\mathsf T}+2\mathcal L$。由于已经构造了 $X=0$ 的配置，这个陪集就是 $2\mathcal L$。因此对所有峰中心的环面平移，$\varphi$ 严格不变。

由刚证明的系数控制，若 $E(\xi)\le A\log n$，则 $\xi$ 在某个峰中心 $\xi^*$ 附近，其第 $i$ 个坐标的距离为 $O(n^{-i-1/2}\sqrt{\log n})$。取 $A$ 足够大，并用 (11)，得到在这些盒子以外的反演积分是 $O(n^{-10})$。

在原点的盒中，换元 $\xi_i=y_i/(2\pi n^{i+1/2})$，其中 $\|y\|_\infty\le C\sqrt{\log n}$。特征函数为

$$
\varphi(\xi)=\frac{T_n(h,k,z_*+iy/\sqrt n)}{T_n(h,k,z_*)}.
$$

式 (4) 给出其对数的泰勒展开。由 (8) 及 $|hk|\le n^{-1/2}\log n$，来自 $nF_n$ 的线性项的模至多为 $C\sqrt n\,|hk|^2\|y\|$。二次项与 $-y^{\mathsf T}\Sigma_n y/2$ 之差是 $O(|hk|\|y\|^2)$。三阶余项是 $O(n^{-1/2}\|y\|^3)$，$R_n$ 的增量是 $O(n^{-1/2}\|y\|)$。因此该盒内

$$
\varphi(\xi)=e^{-y^{\mathsf T}\Sigma_n y/2}
\left(1+O(n^{-1/2}(\log n)^C)\right)
$$

对某个固定 $C$ 一致成立。由 $\Sigma_n$ 的一致正定性，取盒子足够大可把高斯积分延拓到全空间，所添误差吸收入上式。计入 $16$ 个峰以及雅可比 $(2\pi)^{-3}n^{-9/2}$，得到

$$
\frac{T_n^0(h,k)}{T_n(h,k,z_*)}
=\frac{16\,n^{-9/2}}{(2\pi)^{3/2}\sqrt{\det\Sigma_n}}
\left(1+O(n^{-1/2}(\log n)^C)\right).
\tag{12}
$$

## 6. 提取临界积分

由 (2) 和里曼和估计，

$$
nF_n(h,k,0)=2n\log(1+s)+\frac{L_n}{2s}(h^2+k^2)
-na(h^6+k^6)+nc(h^8+k^8)+O(n\epsilon^{10}+\epsilon^6),
\qquad a=\frac1{1260s},\quad c=\frac1{13608s}.
$$

另由 (7)，

$$
\frac1{\sqrt{\det\Sigma_n}}=
\frac{1-\frac{\chi_2}{2\chi}\operatorname{tr}(\mathsf H^{-1}\mathsf H_2)(h^2+k^2)
+O(\epsilon^4+n^{-1})}{\sqrt{\det(\chi\mathsf H)}} .
$$

置

$$
\begin{gathered}
\mathcal W_n(h,k)=e^{-na(h^6+k^6)-nbh^2k^2},\qquad
D_0=\frac{16}{(2\pi)^{3/2}\sqrt{\det(\chi\mathsf H)}},\\
u=\frac1{12}-\frac{\chi_2}{2\chi}\operatorname{tr}(\mathsf H^{-1}\mathsf H_2).
\end{gathered}
$$

将 (4)、(5)、(8)、(9)、(12) 代入 (1) 的被积函数。在 $\Omega_n$ 上得到

$$
\begin{aligned}
e^{-L_n(h^2+k^2)/(2s)}T_n^0(h,k)
={}&(1+s)^{2n}D_0n^{-9/2}\mathcal W_n(h,k)\\
&{}\times\left[1+u(h^2+k^2)+cn(h^8+k^8)
         +dn h^2k^2(h^2+k^2)+O(n^{-1/2}(\log n)^{C'})\right].
\end{aligned}
\tag{13}
$$

这里 $C'$ 为固定常数。例如 $n\epsilon^{10}$、$n h^2k^2\epsilon^4$ 均为 $O(n^{-2/3}(\log n)^{10})$，$n|hk|^3$ 为 $O(n^{-1/2}(\log n)^3)$。三个写出的修正项各自最多为 $O(n^{-1/3}(\log n)^8)$，它们的平方可并入余项。由 (10) 和 $\mathcal W_n$ 的指数衰减，可以把 (13) 中写出的各项的积分补到 $\mathbb R^2$。具体地，在 $\Omega_n$ 外至少有一个 $n h^6,n k^6,n h^2k^2$ 大于相应的对数幂，保留一半指数用于积分便得到任意阶负幂的误差。

### 主积分的两项

记 $I_0=\int_{\mathbb R^2}\mathcal W_n(h,k)\,dh\,dk$。在正象限令 $U=(an)^{1/6}h,\ V'=(an)^{1/6}k$，再置

$$
\Lambda=\sqrt b\,a^{-1/3}n^{1/6},\qquad z=\Lambda UV',\qquad t=U^6.
$$

由反射对称性和雅可比，

$$
I_0=\frac{2}{3\sqrt{bn}}\int_0^\infty e^{-z^2}
\mathcal J((z/\Lambda)^6)\,dz,\qquad
\mathcal J(q')=\int_0^\infty e^{-t-q'/t}\frac{dt}{t}.
$$

在 $t=\sqrt{q'}$ 处分割并换元 $t\mapsto q'/t$，得

$$
\mathcal J(q')=2\int_{\sqrt{q'}}^\infty e^{-t-q'/t}\frac{dt}{t}
=-\log q'-2\gamma+O(\sqrt{q'})\qquad (0<q'\le1).
$$

第二式中，去掉 $e^{-q'/t}$ 所造成的差至多为 $2q'\int_{\sqrt{q'}}^\infty t^{-2}dt$。剩下的指数积分利用
$\int_0^1(e^{-t}-1)\,dt/t+\int_1^\infty e^{-t}\,dt/t=\Gamma'(1)=-\gamma$，这个等式可由对 $\Gamma(1+x)=x\Gamma(x)$ 在 $x=0$ 展开得到。

对 $z>\Lambda$，$\mathcal J((z/\Lambda)^6)\le\mathcal J(1)$，所以该段及相应对数近似的积分都是指数小量。对 $z\le\Lambda$，余项的积分是 $O(\Lambda^{-3})=O(n^{-1/2})$。用
$\int_0^\infty e^{-z^2}dz=\sqrt\pi/2$ 和
$\int_0^\infty e^{-z^2}\log z\,dz=\Gamma'(1/2)/4$，由伽马倍角公式在 $1/2$ 处取对数导数得到 $\Gamma'(1/2)/\Gamma(1/2)=-\gamma-2\log2$。于是

$$
I_0=\frac{2\sqrt\pi}{\sqrt{bn}}
\left[
\frac{\log n}{6}+\frac12\log b-\frac13\log a+\frac{\gamma}{6}+\log2
+O(n^{-1/2})
\right].
\tag{14}
$$

### 三个修正项的积分

对 $h^2+k^2$ 的修正，按两个坐标的对称性先取 $2h^2$。仍在正象限使用 $U,z$ 两个变量，则

$$
\int_{\mathbb R^2}\mathcal W_n(h,k)(h^2+k^2)\,dh\,dk
=\frac{8(an)^{-1/3}}{\sqrt{bn}}
\int_0^\infty\!\!\int_0^\infty
U e^{-U^6-z^2-(z/(\Lambda U))^6}\,dz\,dU.
$$

由支配收敛，右边渐近于

$$
J_n^*=\frac{2\sqrt\pi}{\sqrt{bn}}(an)^{-1/3}\frac{\Gamma(1/3)}{3}.
$$

对 $n(h^8+k^8)$，先取 $2nh^8$，上式的积分多一个 $U^6/a$。所以极限常数乘以 $\Gamma(4/3)/(a\Gamma(1/3))=1/(3a)$。对 $n h^2k^2(h^2+k^2)$，同一积分多一个 $z^2/b$，故极限常数乘以 $1/(2b)$。这两次仍可由可积的多项式乘 $e^{-U^6-z^2}$ 支配。三项的总修正为

$$
J_n^*\left(u+\frac{c}{3a}+\frac{d}{2b}\right)+o(n^{-5/6}).
\tag{15}
$$

### 合并常数

由 (14)，(13) 的余项积分是 $O(n^{-1}(\log n)^{C'+1})$，为 $o(n^{-5/6})$。代入 (1)、(14)、(15)，用 $L_n=n/3+O(1)$。直接矩阵计算给出

$$
\det\mathsf H=\frac1{2160},\qquad
\operatorname{tr}(\mathsf H^{-1}\mathsf H_2)=\frac{39}{35},\qquad
u+\frac{c}{3a}+\frac{d}{2b}
=\frac{187}{840}+\frac{5}{162}-\frac5{56}=\frac{133}{810}.
$$

把 $\log n$ 的系数提出后，前因子为

$$
\frac{D_0}{18s\sqrt{\pi b}}=\frac{40\sqrt3}{\pi^2}.
$$

括号内的常数项为 $\gamma+\log(64 b^3/a^2)=\gamma+\log(784\sqrt3/5)$。$n^{-1/3}$ 的系数为 $2a^{-1/3}\Gamma(1/3)(133/810)$。由此得到开头的公式，余项除以括号内的主项后为 $o(n^{-1/3}/\log n)$。
