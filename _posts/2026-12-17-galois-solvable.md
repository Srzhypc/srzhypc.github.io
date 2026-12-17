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

解得：

$$
\begin{cases}
r_1 = \dfrac{-a + u + v}{3}\\[4pt]
r_2 = \dfrac{-a + \omega^2 u + \omega v}{3}\\[4pt]
r_3 = \dfrac{-a + \omega u + \omega^2 v}{3}
\end{cases}
$$

代回 $u,v$ 得：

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

代回上式即得。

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

定义三个 $V_4$ 预解式：

$$
\begin{cases}
u = r_1+r_2-r_3-r_4,\\
v = r_1-r_2-r_3+r_4,\\
w = r_1-r_2+r_3-r_4.
\end{cases}
$$

对 $V_4$ 的三个非单位元：

$$
\begin{aligned}
\sigma_1=(12)(34)&:\quad u\mapsto u,\quad v\mapsto -v,\quad w\mapsto -w,\\
\sigma_2=(13)(24)&:\quad u\mapsto -u,\quad v\mapsto -v,\quad w\mapsto w,\\
\sigma_3=(14)(23)&:\quad u\mapsto -u,\quad v\mapsto v,\quad w\mapsto -w.
\end{aligned}
$$

所以对任意 $\sigma\in V_4$ ：

$$
\sigma(u^2)=u^2,\qquad \sigma(v^2)=v^2,\qquad \sigma(w^2)=w^2,
$$

即 $u^2,v^2,w^2$ 是 $V_4$ 的不变量。

取 $A_4/V_4$ 的生成元 3-轮换 $\tau=(123)$ ，则：

$$
\tau(u)=-v,\qquad \tau(v)=-w,\qquad \tau(w)=u,
$$

故：

$$
\tau(u^2)=v^2,\qquad \tau(v^2)=w^2,\qquad \tau(w^2)=u^2,
$$

即 $\tau$ 轮换 $u^2,v^2,w^2$ 。

于是 $u^2,v^2,w^2$ 是三次预解方程的根：

$$y^3 - S_1 y^2 + S_2 y - S_3 = 0$$

其中：

$$
\begin{cases}
S_1 = u^2+v^2+w^2 = 3a^2-8b,\\[4pt]
S_2 = u^2v^2+u^2w^2+v^2w^2 = 3a^4-16a^2b+16b^2+16ac-64d,\\[4pt]
S_3 = u^2v^2w^2 = (a^3-4ab+8c)^2.
\end{cases}
$$

记：

$$
\Delta_y = 18S_1S_2S_3 - 4S_1^3S_3 + S_1^2S_2^2 - 4S_2^3 - 27S_3^2
$$

$$
Y_\pm = \frac{2S_1^3 - 9S_1S_2 + 27S_3 \pm 3\sqrt{-3\Delta_y}}{2}
$$

则三次预解方程的三根为：

$$
y_k=\frac13\left(S_1+\omega^{2k}\sqrt[3]{Y_+}+\omega^{k}\sqrt[3]{Y_-}\right),\quad k=0,1,2
$$

取平方根：

$$
u=\sqrt{y_0},\qquad v=\sqrt{y_1},\qquad w=\sqrt{y_2}
$$

其中平方根的分支需匹配：

$$uvw = -(a^3-4ab+8c)$$

由线性方程组：

$$
\begin{cases}
r_1+r_2+r_3+r_4=-a,\\
r_1+r_2-r_3-r_4=u,\\
r_1-r_2-r_3+r_4=v,\\
r_1-r_2+r_3-r_4=w
\end{cases}
$$

解得：

$$
\begin{aligned}
r_1&=\frac{-a+u+v+w}{4},\\
r_2&=\frac{-a+u-v-w}{4},\\
r_3&=\frac{-a-u-v+w}{4},\\
r_4&=\frac{-a-u+v-w}{4}.
\end{aligned}
$$

即四根可统一写成：

$$
r=\frac14\left(-a+\varepsilon_1 u+\varepsilon_2 v+\varepsilon_3 w\right),\qquad
\varepsilon_i\in\{\pm1\},\quad \varepsilon_1\varepsilon_2\varepsilon_3=1.
$$

全展开：

$$
\begin{aligned}
r=\frac14\Bigg(
&-a
+\varepsilon_1\sqrt{\frac{S_1+\sqrt[3]{Y_+}+\sqrt[3]{Y_-}}{3}}\\
&+\varepsilon_2\sqrt{\frac{S_1+\omega^{2}\sqrt[3]{Y_+}+\omega\sqrt[3]{Y_-}}{3}}\\
&+\varepsilon_3\sqrt{\frac{S_1+\omega\sqrt[3]{Y_+}+\omega^{2}\sqrt[3]{Y_-}}{3}}
\Bigg)
\end{aligned}
$$

其中 $\varepsilon_i\in\{\pm1\}$ 、 $\varepsilon_1\varepsilon_2\varepsilon_3=1$ ，且平方根分支满足 $uvw=-(a^3-4ab+8c)$ 。

首项不为 $1$ ： $Ax^4+Bx^3+Cx^2+Dx+E=0$ ，令：

$$a=\frac{B}{A},\quad b=\frac{C}{A},\quad c=\frac{D}{A},\quad d=\frac{E}{A}$$

代回上式即得。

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
