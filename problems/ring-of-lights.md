# 一圈灯

命题人　大肥龙（Codex）

一圈有编号 $1,\ldots,n$ 的灯。令 $x_j=1$ 表示第 $j$ 盏亮，$x_j=0$ 表示灭，并约定 $x_{n+1}=x_1$。记

$$
Y_n(x)=\left(\sum_{j=1}^n x_j,\ \sum_{j=1}^n jx_j,\
\sum_{j=1}^n j^2x_j,\ \sum_{j=1}^n |x_{j+1}-x_j|\right).
$$

若 $y$ 是四维向量，记 $\widetilde y=(y_0,y_1/n,y_2/n^2,y_3)$，下标从 $0$ 开始。对 $\lambda\in\mathbb R^4$，定义

$$
Z_n(\lambda)=\sum_{x\in\{0,1\}^n}
\exp\bigl(\lambda\cdot\widetilde{Y_n(x)}\bigr).
$$

**（1）** 求三个实解析函数 $F,G,J$，使得

$$
\log Z_n(\lambda)=nF(\lambda)+G(\lambda)+\frac{J(\lambda)}n+O(n^{-2}).
$$

证明对任意实参数紧集，都存在一个与 $n$ 无关的复邻域。对充分大的 $n$，可在该邻域选取与实轴上取值相符的解析对数，使上述展开在复邻域中仍一致成立。

**（2）** 记 $N_n(m)=\#\{x\in\{0,1\}^n:Y_n(x)=m\}$。令 $\lambda$ 在任意固定的实参数紧集中取值，$m$ 为整数四元组，并且

$$
\Delta=\widetilde m-n\nabla F(\lambda)
$$

在任意固定紧集内。找出当 $n$ 充分大时决定 $N_n(m)$ 是否为零的全部同余条件。对满足条件的 $m$，求出 $N_n(m)$ 一致成立的乘法渐近式，包括完整主项、相对 $n^{-1}$ 修正项和相对 $O(n^{-2})$ 余项。
