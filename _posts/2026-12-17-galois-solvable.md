---
layout: post
title: 正规子群链视角下的求根公式
date: 2026-11-29 21:00:00 +0800
categories: crypto
---


## 1. 一次方程

置换群：

$$S_1 = \{e\}$$

只有平凡商，交换，可解。

一般首一一次方程：

$$x + a = 0$$

根 $r_1$ 。韦达：

$$r_1 = -a$$

首项不为 $1$ ： $Ax + B = 0$

$$x = -\frac{B}{A}$$

---

## 2. 二次方程

正规子群链：

$$S_2 \triangleright \{e\}$$

商群：

$$\frac{S_2}{\{e\}} \cong C_2$$

交换群， $S_2$ 可解，存在根式解。

一般首一二次方程：

$$x^2 + a x + b = 0$$

两根 $r_1, r_2$ 。韦达：

$$r_1 + r_2 = -a,\qquad r_1 r_2 = b$$

本原二次单位根 $\zeta = -1$ ，满足 $\zeta^2 = 1,\ \zeta \neq 1$ 。

预解式：

$$u = r_1 - r_2$$

取生成元对换 $\sigma = (1\ 2)$ ：

$$\sigma(u) = r_2 - r_1 = -u = \zeta u$$

$$\sigma(u^2) = u^2$$

因此 $u^2$ 是 $S_2$ 的置换不变量：

$$u^2 = (r_1 + r_2)^2 - 4 r_1 r_2 = a^2 - 4b$$

取根式分支 $u = \pm\sqrt{a^2 - 4b}$ ，联立和条件，得到两根：

$$r_k = \frac{-a + (-1)^k \sqrt{a^2 - 4b}}{2},\quad k = 0,1$$

首项不为 $1$ ： $Ax^2 + Bx + C = 0$

$$x = \frac{-B \pm \sqrt{B^2 - 4AC}}{2A}$$

---

## 3. 三次方程

正规子群链：

$$S_3 \triangleright A_3 \triangleright \{e\}$$

商群：

$$\frac{S_3}{A_3} \cong C_2,\quad \frac{A_3}{\{e\}} \cong C_3$$

都是交换群， $S_3$ 可解，存在根式解。

一般首一三次方程：

$$x^3 + a x^2 + b x + c = 0$$

三根 $r_1, r_2, r_3$ 。韦达：

$$
\begin{cases}
r_1 + r_2 + r_3 = -a\\
r_1 r_2 + r_1 r_3 + r_2 r_3 = b\\
r_1 r_2 r_3 = -c
\end{cases}
$$

本原三次单位根 $\omega = -\frac12 + i\frac{\sqrt{3}}{2}$ ，满足 $\omega^3 = 1,\ \omega \neq 1$ ：

$$\omega^2 + \omega + 1 = 0$$

拉格朗日预解式：

$$
\begin{cases}
u = r_1 + \omega r_2 + \omega^2 r_3\\
v = r_1 + \omega^2 r_2 + \omega r_3
\end{cases}
$$

取 $A_3$ 的生成元 3-轮换 $\sigma = (1\ 2\ 3)$ ：

$$\sigma(u) = \omega u,\quad \sigma(v) = \omega^2 v$$

$$\sigma(u^3) = u^3,\quad \sigma(v^3) = v^3$$

因此 $u^3, v^3$ 是 $A_3$ 的置换不变量。

$A_3 = \{e,\ \sigma,\ \sigma^2\}$ ，另一元素 $\sigma^2 = (1\ 3\ 2)$ 满足

$$\sigma^2(u) = \omega^2 u,\qquad \sigma^2(v) = \omega v$$

从而 $\sigma^2(u^3)=u^3$ 、 $\sigma^2(v^3)=v^3$ 自动成立，故只需验证生成元 $\sigma$ 。

$u^3, v^3$ 是二次方程两根：

$$T^2 - (u^3 + v^3) T + u^3 v^3 = 0$$

其中：

$$
u^3 + v^3 = -2a^3 + 9ab - 27c,\qquad
u^3 v^3 = (a^2 - 3b)^3
$$

判别式：

$$\Delta = 18abc - 4a^3 c + a^2 b^2 - 4b^3 - 27c^2$$

二次求根：

$$T = \frac{-2a^3 + 9ab - 27c \pm 3\sqrt{-3\Delta}}{2}$$

开三次方得 $u,v$ （分支需匹配 $u v$ 的值）。

联立线性方程组：

$$
\begin{cases}
r_1 + r_2 + r_3 = -a\\
r_1 + \omega r_2 + \omega^2 r_3 = u\\
r_1 + \omega^2 r_2 + \omega r_3 = v
\end{cases}
$$

解得

$$
\begin{cases}
r_1 = \dfrac{-a + u + v}{3}\\[4pt]
r_2 = \dfrac{-a + \omega^2 u + \omega v}{3}\\[4pt]
r_3 = \dfrac{-a + \omega u + \omega^2 v}{3}
\end{cases}
$$

代回 $u,v$ 得

$$
r_k
= \frac13\left(
-a
+ \omega^{2k}\sqrt[3]{\frac{-2a^3 + 9ab - 27c + 3\sqrt{-3\Delta}}{2}}
+ \omega^{k}\sqrt[3]{\frac{-2a^3 + 9ab - 27c - 3\sqrt{-3\Delta}}{2}}
\right),\quad k = 0,1,2
$$

首项不为 $1$ ： $Ax^3 + Bx^2 + Cx + D = 0$ ，令

$$a=\frac{B}{A},\quad b=\frac{C}{A},\quad c=\frac{D}{A}$$

代回上式即得

$$
x_k=\frac13\left(
-a+\omega^{2k}\sqrt[3]{\frac{-2a^3+9ab-27c+3\sqrt{-3\Delta}}{2}}
+\omega^{k}\sqrt[3]{\frac{-2a^3+9ab-27c-3\sqrt{-3\Delta}}{2}}
\right)
$$

$$\Delta=18abc-4a^3c+a^2b^2-4b^3-27c^2$$

---

## 4. 四次方程

正规子群链：

$$S_4 \triangleright A_4 \triangleright V_4 \triangleright \{e\}$$

商群：

$$
\frac{S_4}{A_4} \cong C_2,\quad
\frac{A_4}{V_4} \cong C_3,\quad
\frac{V_4}{\{e\}} \cong C_2 \times C_2
$$

全部是交换群， $S_4$ 可解，存在根式解。

一般首一四次方程：

$$x^4 + a x^3 + b x^2 + c x + d = 0$$

四根 $r_1, r_2, r_3, r_4$ 。韦达：

$$
\begin{cases}
r_1 + r_2 + r_3 + r_4 = -a\\
r_1 r_2 + r_1 r_3 + r_1 r_4 + r_2 r_3 + r_2 r_4 + r_3 r_4 = b\\
r_1 r_2 r_3 + r_1 r_2 r_4 + r_1 r_3 r_4 + r_2 r_3 r_4 = -c\\
r_1 r_2 r_3 r_4 = d
\end{cases}
$$

本原四次单位根 $\zeta = i$ ，满足 $i^4 = 1,\ i^2 = -1,\ i^3 = -i$ 。

拉格朗日预解式：

$$
\begin{cases}
\phi_1 = r_1 + i r_2 - r_3 - i r_4\\
\phi_2 = r_1 - i r_2 - r_3 + i r_4\\
\phi_3 = r_1 - r_2 + r_3 - r_4
\end{cases}
$$

克莱因四元群：

$$V_4=\{e,\ (12)(34),\ (13)(24),\ (14)(23)\}$$

取 $V_4$ 的生成元 $\sigma=(12)(34)$ ：

$$
\begin{aligned}
\sigma(\phi_1)&=r_2+i r_1-r_4-i r_3=i\phi_2\\
\sigma(\phi_2)&=r_2-i r_1-r_4+i r_3=-i\phi_1\\
\sigma(\phi_3)&=r_2-r_1+r_4-r_3=-\phi_3
\end{aligned}
$$

$$\sigma(\phi_1^4)=\phi_2^4,\qquad\sigma(\phi_2^4)=\phi_1^4,\qquad\sigma(\phi_3^4)=\phi_3^4$$

对 $(13)(24)$ ：

$$\phi_1\mapsto-\phi_1,\quad\phi_2\mapsto-\phi_2,\quad\phi_3\mapsto\phi_3\quad\Longrightarrow\quad\phi_i^4\mapsto\phi_i^4$$

对 $(14)(23)$ ：

$$\phi_1\mapsto-i\phi_2,\quad\phi_2\mapsto i\phi_1,\quad\phi_3\mapsto-\phi_3\quad\Longrightarrow\quad\phi_1^4\leftrightarrow\phi_2^4,\ \phi_3^4\mapsto\phi_3^4$$

因此 $V_4$ 把三个四次幂置换（ $\phi_1^4\leftrightarrow\phi_2^4$ ， $\phi_3^4$ 不动）， $V_4$ 的不变量是

$$\phi_1^4+\phi_2^4,\qquad \phi_1^4\phi_2^4,\qquad \phi_3^4$$

取 $A_4/V_4$ 的生成元 3-轮换 $\tau$ ，它轮换 $\phi_1^4,\phi_2^4,\phi_3^4$ 。

于是 $\phi_1^4,\phi_2^4,\phi_3^4$ 是三次预解方程的根：

$$y^3 - S_1 y^2 + S_2 y - S_3 = 0$$

其中

$$
\begin{cases}
S_1 = \phi_1^4 + \phi_2^4 + \phi_3^4\\
S_2 = \phi_1^4 \phi_2^4 + \phi_1^4 \phi_3^4 + \phi_2^4 \phi_3^4\\
S_3 = \phi_1^4 \phi_2^4 \phi_3^4
\end{cases}
$$

套用三次求根公式得三根 $y_0,y_1,y_2$ ：

$$
y_k=\frac13\left(
S_1
+\omega^{2k}\sqrt[3]{\frac{2S_1^3-9S_1S_2+27S_3+3\sqrt{-3\Delta_y}}{2}}
+\omega^{k}\sqrt[3]{\frac{2S_1^3-9S_1S_2+27S_3-3\sqrt{-3\Delta_y}}{2}}
\right),\quad k=0,1,2
$$

其中

$$\Delta_y=18S_1S_2S_3-4S_1^3S_3+S_1^2S_2^2-4S_2^3-27S_3^2$$

取四次根

$$\phi_1=\sqrt[4]{y_0},\qquad \phi_2=\sqrt[4]{y_1},\qquad \phi_3=\sqrt[4]{y_2}$$

（分支需与 $\phi_i$ 的定义匹配），再由线性方程组

$$
\begin{cases}
r_1+r_2+r_3+r_4=-a\\
r_1+i r_2-r_3-i r_4=\phi_1\\
r_1-i r_2-r_3+i r_4=\phi_2\\
r_1-r_2+r_3-r_4=\phi_3
\end{cases}
$$

解得

$$
\begin{aligned}
r_1 &= \frac14\big(-a + \phi_1 + \phi_2 + \phi_3\big)\\
r_2 &= \frac14\big(-a -i\phi_1 + i\phi_2 - \phi_3\big)\\
r_3 &= \frac14\big(-a - \phi_1 - \phi_2 + \phi_3\big)\\
r_4 &= \frac14\big(-a +i\phi_1 - i\phi_2 - \phi_3\big)
\end{aligned}
$$

记

$$Y_\pm=\frac{2S_1^3-9S_1S_2+27S_3\pm3\sqrt{-3\Delta_y}}{2},\qquad
\Delta_y=18S_1S_2S_3-4S_1^3S_3+S_1^2S_2^2-4S_2^3-27S_3^2$$

则三次预解方程 $y^3-S_1y^2+S_2y-S_3=0$ 的三根为

$$y_k=\frac13\left(S_1+\omega^{2k}\sqrt[3]{Y_+}+\omega^{k}\sqrt[3]{Y_-}\right),\quad k=0,1,2$$

四根为

$$r_k=\frac14\left(-a+i^{\,1-k}\sqrt[4]{y_0}+i^{\,k-1}\sqrt[4]{y_1}+(-1)^{k-1}\sqrt[4]{y_2}\right),\quad k=1,2,3,4$$

全展开：

$$
\begin{aligned}
r_k=\frac14\bigg(
&-a
+i^{\,1-k}\sqrt[4]{\frac{S_1+\sqrt[3]{Y_+}+\sqrt[3]{Y_-}}{3}}\\
&+i^{\,k-1}\sqrt[4]{\frac{S_1+\omega^{2}\sqrt[3]{Y_+}+\omega\sqrt[3]{Y_-}}{3}}\\
&+(-1)^{k-1}\sqrt[4]{\frac{S_1+\omega\sqrt[3]{Y_+}+\omega^{2}\sqrt[3]{Y_-}}{3}}
\bigg),\qquad k=1,2,3,4
\end{aligned}
$$

首项不为 $1$ ： $Ax^4+Bx^3+Cx^2+Dx+E=0$ ，令

$$a=\frac{B}{A},\quad b=\frac{C}{A},\quad c=\frac{D}{A},\quad d=\frac{E}{A}$$

代回即得（形式不变）：

$$
\begin{aligned}
x_k=\frac14\bigg(
&-a
+i^{\,1-k}\sqrt[4]{\frac{S_1+\sqrt[3]{Y_+}+\sqrt[3]{Y_-}}{3}}\\
&+i^{\,k-1}\sqrt[4]{\frac{S_1+\omega^{2}\sqrt[3]{Y_+}+\omega\sqrt[3]{Y_-}}{3}}\\
&+(-1)^{k-1}\sqrt[4]{\frac{S_1+\omega\sqrt[3]{Y_+}+\omega^{2}\sqrt[3]{Y_-}}{3}}
\bigg),\qquad k=1,2,3,4
\end{aligned}
$$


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
