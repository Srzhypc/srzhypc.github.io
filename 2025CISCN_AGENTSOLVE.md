---
layout: post
title: 2025 CISCN 初赛 Crypto Writeup：ECDSA / EzFlag / RSA_NestingDoll
date: 2026-12-23
categories: crypto
---

## 前言

这篇文章记录 2025 CISCN 初赛 Crypto 方向的三道题：**ECDSA**、**EzFlag**、**RSA_NestingDoll**。三道题分别考察了 ECDSA 随机数复用/可预测、逆向中的整数溢出，以及 RSA 中光滑素数带来的分解问题。

文末附上三道题的最终 Flag。

---

## 一、ECDSA

### 1.1 题目信息

- **类型**：Crypto / 椭圆曲线签名
- **曲线**：NIST P-521（secp521r1）
- **附件**：`task.py`、`public.pem`、`signatures.txt`
- **题目要求**：`flag{私钥的MD5值}`

### 1.2 附件分析

`task.py` 的核心逻辑如下：

```python
digest_int = int.from_bytes(sha512(b"Welcome to this challenge!").digest(), "big")
curve_order = NIST521p.order
priv_int = digest_int % curve_order
priv_bytes = long_to_bytes(priv_int, 66)
sk = SigningKey.from_string(priv_bytes, curve=NIST521p)

def nonce(i):
    seed = sha512(b"bias" + bytes([i])).digest()
    k = int.from_bytes(seed, "big")
    return k

msgs = [b"message-" + bytes([i]) for i in range(60)]
for i, msg in enumerate(msgs):
    k = nonce(i)
    sig = sk.sign(msg, k=k)
```

可以看到两个关键问题：

1. 私钥直接由固定字符串的 SHA-512 摘要取模生成；
2. 每个签名使用的随机数 `k` 不是真随机数，而是由公开可计算的 `sha512(b"bias" + bytes([i]))` 生成。

因此，即使不利用第一点，只要有任意一组签名，也能利用已知的 `k` 恢复私钥。

### 1.3 漏洞原理

ECDSA 签名满足：

$$
r = (kG)_x \bmod n
$$

$$
s = k^{-1}(z + rd) \bmod n
$$

其中：

- $d$ 为私钥；
- $k$ 为签名随机数；
- $z$ 为消息摘要转换成的整数；
- $n$ 为曲线阶；
- $G$ 为基点。

由于本题中 $k$ 已知，由签名等式可得：

$$
d = (sk - z)r^{-1} \bmod n
$$

#### 关于摘要函数

`python-ecdsa` 的 `SigningKey.sign()` 在未指定 `hashfunc` 时，默认使用 **SHA-1**，而不是 SHA-512。因此：

```python
z = int.from_bytes(sha1(msg).digest(), "big")
```

验证时需要注意：若错误地用 SHA-512 计算 $z$，得到的 $s$ 与签名文件不一致；改用 SHA-1 后，60 组签名恢复出的私钥完全相同。

P-521 的阶 $n$ 为 521 位，SHA-1 摘要为 160 位，因此摘要不会被截断。

### 1.4 私钥恢复

读取 `public.pem` 解析出公钥点 $Q$，读取 `signatures.txt` 中的签名。`python-ecdsa` 默认将签名序列化为 `r || s`，每个分量固定占 66 字节，因此一条签名共 132 字节。

对第 $i$ 条签名：

- 计算 $z = \text{int}(\text{SHA1}(msg))$；
- 计算 $k = \text{int}(\text{SHA512}(b\text{"bias"} + bytes([i])))$；
- 计算 $d = (s \cdot k - z) \cdot r^{-1} \bmod n$。

检查全部 60 组签名恢复出的 $d$ 是否一致，并用 $dG = Q$ 验证。

核心代码：

```python
from hashlib import sha1, sha512

ORDER = 0x01FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFA51868783BF2F966B7FCC0148F709A5D03BB5C9B8899C47AEBB6FB71E91386409

for i, (msg_hex, sig_hex) in enumerate(signatures):
    msg = bytes.fromhex(msg_hex)
    sig = bytes.fromhex(sig_hex)

    r = int.from_bytes(sig[:66], "big")
    s = int.from_bytes(sig[66:], "big")

    # python-ecdsa 的 sign() 默认使用 SHA-1
    z = int.from_bytes(sha1(msg).digest(), "big")

    # 题目中可预测的 nonce
    k = int.from_bytes(sha512(b"bias" + bytes([i])).digest(), "big")

    d = (s * k - z) * pow(r, -1, ORDER) % ORDER
```

恢复出的私钥为：

```text
e109b2b0a3d9acdd5f642935b2d1539d79583685a92959e929d8a9c1aa8965ee33bd3dfc9e2d37c147d0d1ab17016ba28a2840bb030d2dc9354b1da1209b3cf1
```

NIST P-521 的 66 字节表示：

```text
0000e109b2b0a3d9acdd5f642935b2d1539d79583685a92959e929d8a9c1aa8965ee33bd3dfc9e2d37c147d0d1ab17016ba28a2840bb030d2dc9354b1da1209b3cf1
```

十进制：

```text
11786190273906782566706300546504742629011900435269701041731697414027484824601255112180676531145294320443777235338538357924760601782873554458995940394745073
```

私钥也满足题目生成逻辑：

$$
d = \text{int}(\text{SHA512}(\text{"Welcome to this challenge!"})) \bmod n
$$

### 1.5 计算 Flag

题目要求提交私钥的 MD5 值，按私钥整数的十进制字符串计算：

```python
from hashlib import md5

flag = "flag{" + md5(str(d).encode()).hexdigest() + "}"
print(flag)
```

得到：

```text
flag{581bdf717b780c3cd8282e5a4d50f3a0}
```

### 1.6 验证

- 60 条签名恢复出的私钥完全一致：`60/60`；
- 用恢复出的私钥计算 $dG$，结果与 `public.pem` 中的公钥点相同；
- 用 OpenSSL 从私钥导出公钥，导出的公钥 DER 与原始 `public.pem` 的 DER 完全一致；
- 私钥满足题目生成逻辑。

---

## 二、EzFlag

### 2.1 题目信息

- **类型**：逆向
- **附件**：`EzFlag`（ELF 64-bit，not stripped）

### 2.2 字符串与密码

使用 `strings` 可以看到关键字符串：

```text
Enter password:
V3ryStr0ngp@ssw0rd
Wrong password!
flag{
-
}
012ab9c3478d56ef
```

程序输入的密码就是：

```text
V3ryStr0ngp@ssw0rd
```

### 2.3 核心函数 f

函数 `f(unsigned long long n)` 的伪代码为：

```cpp
char f(unsigned long long n) {
    unsigned long long prev = 0;
    unsigned long long cur  = 1;
    for (unsigned long long i = 0; i < n; i++) {
        unsigned long long tmp = cur;
        cur = (cur + prev) & 0xf;
        prev = tmp;
    }
    return K[prev];
}
```

其中：

```text
K = "012ab9c3478d56ef"
```

循环结束后 `prev` 是 Fibonacci 数列第 $n$ 项模 16，即：

$$
f(n) = K[\text{Fib}(n) \bmod 16]
$$

由于 Fibonacci 数列模 16 的周期为 24，所以只需要计算：

$$
\text{Fib}(n \bmod 24) \bmod 16
$$

### 2.4 输出逻辑与 64 位溢出

`main` 的输出逻辑等价于：

```cpp
uint64_t n = 1;
for (int i = 0; i < 32; i++) {
    cout << f(n);
    if (i == 7 || i == 12 || i == 17 || i == 22)
        cout << '-';
    n = (n << 3) + (i + 64);   // unsigned long long，按 2^64 回绕
}
cout << '}' << endl;
```

因为 $n$ 增长极快，直接按定义计算会在大约第 11 个字符后卡死，所以需要利用 Fibonacci 模 16 的周期 24。

这里有一个关键细节：`n` 是 64 位无符号整数，更新时必须先按 $2^{64}$ 回绕，再对 24 取模。不能直接用无限精度整数计算 $n \bmod 24$，因为：

$$
2^{64} \bmod 24 = 16 \neq 0
$$

回绕会改变 $n \bmod 24$ 的结果。从第 21 个字符开始，两种计算结果会出现差异。

### 2.5 解题脚本

```python
K = "012ab9c3478d56ef"

fib = [0, 1]
for i in range(2, 24):
    fib.append((fib[-1] + fib[-2]) % 16)

n = 1
s = ""
for i in range(32):
    s += K[fib[n % 24]]
    if i in (7, 12, 17, 22):
        s += "-"
    n = (8 * n + (i + 64)) % (1 << 64)   # 模拟 uint64_t 回绕

print("flag{" + s + "}")
```

输出：

```text
flag{10632674-1d219-09f29-14769-f60219a24}
```

### 2.6 Flag

```text
flag{10632674-1d219-09f29-14769-f60219a24}
```

---

## 三、RSA_NestingDoll

### 3.1 题目信息

- **类型**：RSA / 数论
- **附件**：`src.py`、`output.txt`

### 3.2 题目逻辑

内层 RSA 使用四个 512 位素数：

```python
p1 = getPrime(512)
q1 = getPrime(512)
r1 = getPrime(512)
s1 = getPrime(512)
n1 = p1 * q1 * r1 * s1
```

外层模数由 `get_smooth_prime` 生成：

```python
p = get_smooth_prime(1024, 20, p1)
q = get_smooth_prime(1024, 20, q1)
r = get_smooth_prime(1024, 20, r1)
s = get_smooth_prime(1024, 20, s1)
n = p * q * r * s
```

`get_smooth_prime(bits, smoothness, max_prime)` 生成的素数满足：

$$
p - 1 = 2 \cdot p_1 \cdot (\text{若干不超过 } 2^{20} \text{ 的素因子})
$$

因此：

$$
p_1 \mid (p-1), \quad q_1 \mid (q-1), \quad r_1 \mid (r-1), \quad s_1 \mid (s-1)
$$

并且 $p-1, q-1, r-1, s-1$ 除去对应的 512 位素因子和因子 2 后，剩余部分都是 $2^{20}$-光滑的。

### 3.3 攻击思路

记：

$$
B = 2^{20}
$$

令：

$$
L = \prod_{\ell \le B,\ \ell \text{ 为素数}} \ell
$$

即所有不超过 $B$ 的素数乘积（primorial）。

令：

$$
T = n_1 \cdot \frac{L}{2}
$$

对于每个外层素因子 $p$，有：

$$
p - 1 = 2 \cdot p_1 \cdot \text{smooth}
$$

其中 `smooth` 是若干个不超过 $2^{20}$ 的奇素数乘积。

因为 $n_1$ 包含 $p_1$，$L/2$ 包含所有不超过 $2^{20}$ 的奇素数，所以：

$$
\frac{p-1}{2} \mid T
$$

于是对任意与 $n$ 互素的底数 $a$：

$$
x = a^T \bmod n
$$

满足：

$$
x^2 \equiv 1 \pmod n
$$

这是因为模每个外层素因子 $p$ 时，$x \equiv \pm 1$。因此 $x$ 是模 $n$ 的非平凡平方根 1，通过：

$$
\gcd(x - 1, n)
$$

即可分解 $n$。

得到四个 1024 位外层素因子后，再计算：

$$
\gcd(p - 1, n_1)
$$

即可分别恢复 $p_1, q_1, r_1, s_1$，从而彻底分解内层模数 $n_1$。

### 3.4 解题代码

```python
import re, math, gmpy2

txt = open("output.txt").read()
n1 = int(re.search(r"inner RSA modulus = (\d+)", txt).group(1))
n  = int(re.search(r"outer RSA modulus = (\d+)", txt).group(1))
c  = int(re.search(r"Ciphertext = (\d+)", txt).group(1))

B = 1 << 20
T = n1 * (gmpy2.primorial(B) // 2)

# 分解外层模数
a = 2
while True:
    x = gmpy2.powmod(a, T, n)
    g = int(gmpy2.gcd(x - 1, n))
    if 1 < g < n:
        break
    a += 1

def factor_outer(m, out):
    if gmpy2.is_prime(m):
        out.append(m)
        return
    for base in range(2, 100):
        x = gmpy2.powmod(base, T, m)
        d = int(gmpy2.gcd(x - 1, m))
        if 1 < d < m:
            factor_outer(d, out)
            factor_outer(m // d, out)
            return

outer = []
factor_outer(g, outer)
factor_outer(n // g, outer)

# 从外层素因子恢复内层四个 512 位素数
inner = [int(gmpy2.gcd(p - 1, n1)) for p in outer]

phi = math.prod(p - 1 for p in inner)
e = 65537
d = int(gmpy2.invert(e, phi))
m = int(gmpy2.powmod(c, d, n1))

plain = m.to_bytes(256, "big")
print(plain[:plain.find(b"}") + 1].decode())
```

运行结果：

```text
outer factors: 4 [1024, 1024, 1024, 1024]
inner bits: [512, 512, 512, 512]
product inner == n1: True
flag: flag{fak3_r5a_0f_euler_ph1_of_RSA_040a2d35}
```

因为明文 flag 后面填充了随机字节，解密后截取到 `}` 即可。

### 3.5 Flag

```text
flag{fak3_r5a_0f_euler_ph1_of_RSA_040a2d35}
```

---

## 最终 Flag 汇总

| 题目 | Flag |
| --- | --- |
| ECDSA | `flag{581bdf717b780c3cd8282e5a4d50f3a0}` |
| EzFlag | `flag{10632674-1d219-09f29-14769-f60219a24}` |
| RSA_NestingDoll | `flag{fak3_r5a_0f_euler_ph1_of_RSA_040a2d35}` |

---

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
