---
layout: post
title: ECC
date: 2026-11-29 21:00:00 +0800
categories: crypto
---

# ECC 加密算法

## 椭圆曲线离散对数问题（ECDLP）

取素数 $p$，在有限域 $\mathbb{F}_p$ 上取椭圆曲线：  


$$E:\ y^{2}=x^{3}+ax+b\pmod p$$
为保证 $E $ 非奇异，还必须满足：
$$4a^{3}+27b^{2}\not\equiv0\pmod p$$
<div style="border:1px solid #676767;border-left:5px solid #585858;background:#1e1e1e;color:#e6e6e6;padding:12px 16px;border-radius:6px;margin:16px 0;">

**注（非奇异条件的来源）**：构造 $F(x,y)=y^{2}-x^{3}-ax-b$。曲线出现奇点，当且仅当存在点同时满足

$$F=0,\qquad \frac{\partial F}{\partial x}=-3x^{2}-a=0,\qquad \frac{\partial F}{\partial y}=2y=0$$

由后两式得 $y=0$、$x^{2}=-a/3$，代回 $F=0$ 解得 $x=-3b/(2a)$，于是 $\dfrac{9b^{2}}{4a^{2}}=-\dfrac{a}{3}$，即

$$4a^{3}+27b^{2}=0$$

反之亦然。因 $p>3$（$2,3$ 可逆），故非奇异条件为 $4a^{3}+27b^{2}\not\equiv0\pmod p$。

</div>



设 $P\in E$，$k$ 为整数，点 $Q$ 满足: $$Q=kP$$

则称 $Q$ 为公钥，$k$ 为私钥，$P$ 为基点。
$$ \  $$

**ECDLP**：已知 $P,Q$，求整数 $k$ 使 $Q=kP$。
$$ \  $$

注：上文中的 $kP=\underbrace{P+P+\cdots+P}_{k\ \text{次}}$  
是曲线点集内部的加法，不是 $P(x,y)$ 的点坐标直接乘以$k$。

$$ \  $$
## 加法运算的定义

### 1. 基本定义

对 $A(x_1,y_1),\ B(x_2,y_2)\in E$，记 $\overline{R}$ 为点 $R$ 关于 $x$ 轴的对称点。

- **情形 1（$A\neq\pm B$）**：作过 $A,B$ 的割线，它与 $E$ 交于第三点 $R$，定义：
 $$A+B=\overline{R}$$
- **情形 2（$A=B$）**：取割线的极限，即作点 $A$ 处的切线，它与 $E$ 交于第三点 $R$，定义：
 $$A+B=2A=\overline{R}$$
- **情形 3（$A=-B$，我们规定 $x_1=x_2$ 且 $y_1=-y_2$）**：割线垂直，与 $E$ 只有两个交点  
 我们规定其第三点为无穷远点 $\mathcal{O}$，定义：
 $$A+B=A+(-A)=\mathcal{O}$$


由于曲线方程只含 $y$ 的二次项，因此

$$(x,y)\in E\iff y^{2}=x^{3}+ax+b\iff(x,-y)\in E$$

曲线关于 $x$ 轴对称。若 $R$ 在曲线上，则其对称点 $\overline{R}$ 必在曲线上。

## 群的性质及其证明

记 $E(\mathbb{F}_p)=E\cup\{\mathcal O\}$。下面依次验证封闭性、单位元、逆元、交换律与结合律，从而证明 $E(\mathbb{F}_p)$ 关于加法 $+$ 构成一个阿贝尔群。

### 1. 封闭性
---

- **情形1 $(A\neq\pm B)$**

    由 $A\neq\pm B$ 可得 $x_1\neq x_2$，故 $x_2-x_1\in\mathbb{F}_p\setminus\{0\}$，从而在 $\mathbb{F}_p$ 中可逆。

    设过 $A,B$ 的直线为 $y=\lambda x+c$
    
    其中 $\lambda=\dfrac{y_2-y_1}{x_2-x_1}=(y_2-y_1)(x_2-x_1)^{-1}\in\mathbb{F}_p$。  
      代入 $E$ 的方程：

   $$(\lambda x+c)^{2}=x^{3}+ax+b$$
  化简得：
  $$ x^{3}-\lambda^{2}x^{2}+\left(a-2\lambda c\right)x+\left(b-c^{2}\right)=0$$

  这是关于 $x$ 的三次方程。由于 $A,B$ 同在直线与 $E$ 上，$x_1,x_2$ 恰为该方程的两个根；由韦达定理：

   $$x_1+x_2+x_3=\lambda^{2}\quad\Longrightarrow\quad x_3=\lambda^{2}-x_1-x_2$$

  因为 $\lambda,x_1,x_2\in\mathbb{F}_p$，故 $x_3\in\mathbb{F}_p$；  
  再代回直线方程得 $y_3=\lambda(x_3-x_1)+y_1\in\mathbb{F}_p$。  
  于是第三交点 $R(x_3,y_3)$ 存在且坐标属于 $\mathbb{F}_p$，其对称点

   $$A+B=\left(x_3,\,-y_3\right)=\left(\lambda^{2}-x_1-x_2,\ \ \lambda\left(x_1-x_3\right)-y_1\right)$$

  也在 $E$ 上，即 $A+B\in E(\mathbb{F}_p)$。

- **情形 2 $(A=B)$**  

   用隐函数求导：$2y\,dy=(3x^{2}+a)\,dx$，故

  $$\lambda=\frac{dy}{dx}=\frac{3x_1^{2}+a}{2y_1} \quad(y_1\neq0)$$

  此时 $2y_1\in\mathbb{F}_p\setminus\{0\}$ 亦可逆，故 $\lambda\in\mathbb{F}_p$。将 $\lambda$ 代入情形1中公式计算，即可验证 $A+B\in E(\mathbb{F}_p)$  
 （若 $y_1=0$，则 $A=-A$，$A$ 处切线竖直，归入下一种情形讨论，即 $2A=\mathcal{O}$。）

- **情形 3 $(A=-B)$**

  根据加法定义，运算结果为 $\mathcal O\in E(\mathbb{F}_p)$。

- **情形 4（含 $\mathcal O$）**

  由规定 $A+\mathcal O=\mathcal O+A=A$ 与 $\mathcal O+\mathcal O=\mathcal O$（规定见 2. 单位元），运算结果仍为 $A$ 或 $\mathcal O$，均属于 $E(\mathbb{F}_p)$，故封闭。

综上，对任意 $A,B\in E(\mathbb{F}_p)$，有 $A+B\in E(\mathbb{F}_p)$，封闭性得证。

### 2. 单位元
---

由加法定义的情形 3，$\mathcal O$ 是竖直方向（垂直于横轴）的"第三点"。据此我们规定 $\mathcal O$ 满足：

$$A+\mathcal O=\mathcal O+A=A,\qquad \forall A\in E(\mathbb{F}_p)$$

这正是单位元的定义，故 $\mathcal O$ 是 $E(\mathbb{F}_p)$ 的单位元。

### 3. 逆元
---

对 $A(x_1,y_1)$，取 $A'=(x_1,-y_1)$。由前面的对称性 $A'\in E(\mathbb{F}_p)$，且过 $A$ 与 $A'$ 的直线为 $x=x_1$，是竖直直线，其第三点为 $\mathcal O$，故由加法定义

$$A+A'=\mathcal O$$

按前面的记号 $-A=(x_1,-y_1)$，上式即

$$A+(-A)=\mathcal O$$

故 $-A$ 即为 $A$ 的加法逆元。

再由交换律（证明见 4.），$(-A)+A=\mathcal O$ 同样成立，故每个元素都有逆元。

### 4. 交换律
---

过 $A,B$ 的割线由这两点唯一确定，与先后次序无关；第三交点 $R$ 不变，故

$$A+B=\overline{R}=B+A$$

$A=B$ 时割线唯一（即该点处的切线），含 $\mathcal O$ 的情形由规定直接可得，故交换律对所有情形成立。

### 5. 结合律
---
<img src="ecc_assoc.png" width="400">

需证 $(P+Q)+R=P+(Q+R)$。记 $a=P$、$b=Q$、$c=R$，则两端分别对应一条“取第三点”的链：

(i) 直线 $ab$ 交 $E$ 于 $-(a+b)$；再过 $a+b$ 与 $c$ 作直线，其第三点为 $-\bigl((a+b)+c\bigr)$。

(ii) 直线 $bc$ 交 $E$ 于 $-(b+c)$；再过 $b+c$ 与 $a$ 作直线，其第三点为 $-\bigl(a+(b+c)\bigr)$。

考虑两条各由三条直线组成的三次曲线：

$$K_1:\ bc,\quad a(b+c),\quad o(a+b);\qquad K_2:\ ab,\quad c(a+b),\quad o(b+c)$$

其中 $o(a+b)$ 表示过 $a+b$ 与无穷远点 $o$ 的竖直线。二者与 $E$ 各有九个交点（三条直线各贡献三个），其中以下八点公共：

$$o,\quad a,\quad b,\quad c,\quad a+b,\quad -(a+b),\quad b+c,\quad -(b+c)$$

由 Cayley–Bacharach 定理（两条三次曲线交于九点，计重数，则过其中八点的三次曲线必过第九点），两者余下的第九点必重合：

$$-\bigl((a+b)+c\bigr)=-\bigl(a+(b+c)\bigr)$$

两端取逆即得结合律。

该定理的证明属于射影几何，此处从略，可参见 J. S. Milne, *Elliptic Curves*, 第 III 章，或
<https://en.wikipedia.org/wiki/Cayley%E2%80%93Bacharach_theorem#Applications>。

以上论证假定 $a,b,c$ 两两不同且均非 $\mathcal O$。若出现重合、互为相反或含 $\mathcal O$，两条三次曲线可能有公共直线，Cayley–Bacharach 定理的前提不再满足。此时可直接按加法定义逐情形验证，例如：

- $c=\mathcal O$：$(a+b)+\mathcal O=a+b$，$a+(b+\mathcal O)=a+b$，两边相等；
- $b=\mathcal O$：$(a+\mathcal O)+c=a+c$，$a+(\mathcal O+c)=a+c$，同样相等；
- $a=-b$：$(a+b)+c=\mathcal O+c=c$，而 $a+(b+c)=a+\bigl((-a)+c\bigr)$ 代入坐标公式亦得 $c$；
- $a=b$：“割线 $ab$”即 $a$ 处的切线，与该曲线切于 $a$（重数 2），第三交点仍存在，两条三次曲线的构造不变，有关交点按重数计；
故结合律在所有情形下成立。

综上，$E(\mathbb{F}_p)$ 关于加法 $+$ 构成阿贝尔群。

### 6.阶的定义
---
基点的阶 $n=\operatorname{ord}(P)$ 定义为使 $nP=\mathcal O$ 成立的最小正整数，私钥 $k$ 的取值范围为 $[1,n-1]$。

## El-Gamal 加密与解密

**密钥生成**：取基点 $P$（阶为 $n$），私钥 $k\in[1,n-1]$，计算得出公钥

$$Q=kP$$

**Koblitz 编码**：取较小的整数 $\kappa$，令 $x=m\kappa+j$（$j=0,1,\dots,\kappa-1$），逐个检验 $x^{3}+ax+b$ 是否为模 $p$ 的二次剩余，一旦成立即取该 $x$ 与相应的 $y$ 构成 $M=(x,y)$ 。

**加密**：取随机数 $r\in[1,n-1]$，对编码所得的点 $M\in E$ 计算密文点对

$$C=\left(rP,\ \ M+rQ\right)$$

随机数 $r$ 必须每次重新选取，不可复用。

**解密**：接收方将密文点对的**第一个点**乘以私钥 $k$，由群的**结合律与交换律**，

$$k(rP)=(kr)P=r(kP)=rQ$$

即用自己的私钥作用于发送方传来的随机点，从而恢复出同一个 $rQ$；再用第二个点减去 $rQ$：

$$M=(M+rQ)-rQ=(M+rQ)+(-rQ)$$

即得明文点 $M$，最后由编码的逆过程 $m=\lfloor x_M/\kappa \rfloor$ 还原明文 $m$。

<script>
window.MathJax = {
  tex: {
    inlineMath: [['$','$'], ['\\(','\\)']],
    displayMath: [['$$','$$'], ['\\[','\\]']]
  },
  options: { skipHtmlTags: ['script','noscript','style','textarea','pre','code'] }
};
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
