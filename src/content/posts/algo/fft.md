---
title: 快速傅里叶变换
published: 2026-12-15
updated: 2026-12-15
description: '求多项式各项系数之和只需代入 1．那只求奇数次项呢？只求一次项呢？'
image: ''
tags: [Math, Algorithm, Polynomial, FFT]
category: 'Algorithm'
draft: false
---

给定两个多项式
$$
A(x) = 1 + 2x + 3x^2,\quad B(x) = 2 + x
$$
求 $A(x)B(x)$ 的各项系数之和．

你当然不会老老实实地把两个多项式乘开再把系数加起来，直接取 $x = 1$，答案为 $6 \times 3 = 18$．

那只求奇数次项的系数之和呢？

记 $C(x) = A(x)B(x) = c_0 + c_1x + c_2x^2 + c_3x^3$，我们在取 $x = 1$ 的基础上，再取一个 $x = -1$，于是
$$
\begin{aligned}
C(1)  &= c_0 + c_1 + c_2 + c_3 = 6 \times 3 = 18 \\
C(-1) &= c_0 - c_1 + c_2 - c_3 = 2 \times 1 = 2
\end{aligned}
$$
两式相减再除以 $2$，得到 $c_1 + c_3 = 8$．顺带把差换成和，还能求出 $c_0 + c_2 = 10$．

那只求一次项系数呢？

> $c_1 = 1 \times 1 + 2 \times 2 = 5$，小学数学．

## 多项式的点值表示

我们暂且忘掉小学数学．既然手头上已经有了 $c_1 + c_3$，再想办法弄到一个 $c_1 - c_3$ 不就行了？

回顾刚才的做法，对于任意的 $x \ne 0$，都有
$$
\frac{C(x) - C(-x)}{2x} = c_1 + c_3x^2
$$
令 $x^2 = -1$ 即可．

为了做个多项式乘法，还得把虚数请出来．

取 $x = \mathrm i$，得到
$$
\begin{aligned}
C(\mathrm i) &= (-2 + 2\mathrm i)(2 + \mathrm i) = -6 + 2\mathrm i \\
C(-\mathrm i) &= (-2 - 2\mathrm i)(2 - \mathrm i) = -6 - 2\mathrm i
\end{aligned}
$$
于是 $c_1 - c_3 = 2$，结合 $c_1 + c_3 = 8$，解得 $c_1 = 5$，$c_3 = 3$．

别忘了我们还可以将两式相加，得到 $c_0 - c_2 = -6$，结合 $c_0 + c_2 = 10$，解得 $c_0 = 2$，$c_2 = 8$．

至此我们把 $C(x)$ 的所有系数都求出来了．
$$
C(x) = 2 + 5x + 8x^2 + 3x^3
$$

> 仔细想想，在求解 $c_0, c_1, c_2, c_3$ 的时候，我们还用得着知道 $A(x)$ 和 $B(x)$ 长啥样吗？

一个次数小于 $n$ 的多项式 $F$，我们可以用它的 $n$ 个系数 $(a_0, a_1, \cdots, a_{n-1})$ 唯一确定，也可以用它在 $n$ 个**互异**的点 $x_0, x_1, \cdots, x_{n-1}$ 上的取值唯一确定．前者称为多项式的**系数表示**，后者在约定好取值点后称为多项式的**点值表示**．

> 否则存在两个不同的多项式 $F, G$ 在上述 $n$ 个点处取值均相同，于是非零多项式 $F-G$ 的次数小于 $n$，却有至少 $n$ 个不同的根，矛盾．

一般地，设 $A, B$ 的系数分别为 $(a_0,\cdots,a_{p-1})$ 和 $(b_0,\cdots,b_{q-1})$，欲求 $C = AB$ 的 $p+q-1$ 个系数．在系数表示下，
$$
c_k = \sum_{\substack{u+v=k\\0\le u<p,\ 0\le v<q}} a_u b_v
$$
这就是序列 $a$ 与 $b$ 的**卷积**．朴素地枚举 $u, v$，时间复杂度为 $O(pq)$．

而在点值表示下，取 $n \ge p+q-1$，只需
$$
C(x_k) = A(x_k)B(x_k), \quad k = 0, 1, \cdots, n-1
$$
时间复杂度为 $O(n)$．

好像多项式乘法已经做完了．

但给你的 $A, B$ 是系数表示，要求你输出的 $C$ 也是系数表示．光是将一个含 $n$ 个系数的多项式代入 $n$ 个点逐个求值，就已经花费了 $O(n^2)$ 的时间，甚至还没开始做乘法．

## 取哪些点？

### 奇偶分治

刚才求奇数次项系数之和的时候，取了 $x$ 和 $-x$，偶数次项算出来的结果完全一样，奇数次项也仅仅差了个负号．我们干脆把这两部分分开算．

设 $F(x) = \sum_{j=0}^{n-1} a_j x^j$，暂且假设 $n$ 是 $2$ 的幂，$n \ge 2$，则
$$
\begin{aligned}
F(x) &= \underbrace{a_0 + a_2x^2 + \cdots + a_{n-2}x^{n-2}}_{E(x^2)} \\
     &\quad + x\underbrace{(a_1 + a_3x^2 + \cdots + a_{n-1}x^{n-2})}_{O(x^2)} \\
     &= E(x^2) + xO(x^2)
\end{aligned}
$$
此时 $E, O$ 各含有 $\dfrac n2$ 个系数．

但我们仍需将 $x_0^2, x_1^2, \cdots, x_{n-1}^2$ 共 $n$ 个数分别代入 $E, O$ 中求值．多项式的规模减半了，求值点的个数却没有减半．

谁规定这 $n$ 个数互异的？

我们规定的是 $x_k$ 互异，没规定 $x_k^2$ 也互异．只要取点的时候成对地取 $x, -x$，那么
$$
\begin{aligned}
F(x)  &= E(x^2) + xO(x^2) \\
F(-x) &= E(x^2) - xO(x^2)
\end{aligned}
$$
求一次 $E(x^2), O(x^2)$ 就能同时得到两个答案．

> 比如欲求 $8$ 个点的点值，我们取 $\pm 1, \pm 2, \pm 3, \pm 4$，于是只需求 $E, O$ 分别在 $1, 4, 9, 16$ 处的点值．
>
> 接下来呢？
>
> $1, 4, 9, 16$ 中连一对互为相反数的数都找不到．

### 单位根

那我们倒过来取．

当多项式只剩一个常数项时，代什么进去都一样，不妨代 $1$．往上一层，我们需要两个数，互为相反数，且平方后均为 $1$，于是取 $1, -1$．再往上一层，分别给 $1, -1$ 开平方，各得一对相反数，便有了 $1, -1, \mathrm i, -\mathrm i$．

这不就是开头被我们拿来做多项式乘法的四个数吗？

$$
\begin{array}{ccl}
n = 1 & x = 1     & \{1\} \\
n = 2 & x^2 = 1   & \{1, -1\} \\
n = 4 & x^4 = 1   & \{1, -\mathrm i, -1, \mathrm i\} \\
n = 8 & x^8 = 1   & \left\{\pm 1, \pm \mathrm i, \pm \dfrac{1+\mathrm i}{\sqrt 2}, \pm \dfrac{1-\mathrm i}{\sqrt 2}\right\}
\end{array}
$$

在复平面上，方程 $x^n = 1$ 的 $n$ 个根恰好将单位圆等分成了 $n$ 份，我们称它们为 $n$ 次**单位根**．从 $1$ 出发，每次顺时针转过 $\dfrac{2\pi}{n}$，相当于每次乘上
$$
\omega_n = e^{-2\pi\mathrm i/n} = \cos\frac{2\pi}{n} - \mathrm i\sin\frac{2\pi}{n}
$$
于是这 $n$ 个点依次为 $\omega_n^0, \omega_n^1, \cdots, \omega_n^{n-1}$．

上述煞费苦心安排的两件事，反映在单位根上就是
$$
\begin{aligned}
\omega_n^{k+n/2} &= -\omega_n^k \\
(\omega_n^k)^2 &= \omega_{n/2}^k
\end{aligned}
$$

第一式保证了这次能够分治，第二式保证了**分治完还能接着分治**．

## DFT 和 FFT

将序列 $a = (a_0, a_1, \cdots, a_{n-1})$ 作为多项式 $F$ 的系数，依次求出
$$
y_k = F(\omega_n^k) = \sum_{j=0}^{n-1} a_j\omega_n^{jk}, \quad 0 \le k < n
$$
从 $a$ 到 $y$ 的映射称为**离散傅里叶变换** (Discrete Fourier Transform, DFT)．

记偶数下标的系数组成的序列为 $a_e$，奇数下标的系数组成的序列为 $a_o$，设
$$
u = \operatorname{DFT}_{n/2}(a_e),\quad v = \operatorname{DFT}_{n/2}(a_o)
$$
则 $u_k = E(\omega_{n/2}^k)$，$v_k = O(\omega_{n/2}^k)$．代入先前的式子，得到
$$
\begin{aligned}
y_k       &= u_k + \omega_n^k v_k \\
y_{k+n/2} &= u_k - \omega_n^k v_k
\end{aligned}
\qquad 0 \le k < \frac n2
$$
这个一加一减的过程称为**蝶形运算**．

> 用开头的 $A(x) = 1 + 2x + 3x^2$ 试试．补足 $4$ 个系数后
> $$
> (1, 2, 3, 0) \longrightarrow
> \begin{cases}
> (1, 3) \xrightarrow{\operatorname{DFT}_2} (4, -2) \\
> (2, 0) \xrightarrow{\operatorname{DFT}_2} (2, 2)
> \end{cases}
> $$
> 注意 $\omega_4^1 = -\mathrm i$，于是
> $$
> \begin{aligned}
> y_0 &= 4 + 2 = 6 \\
> y_2 &= 4 - 2 = 2 \\
> y_1 &= -2 + (-\mathrm i) \cdot 2 = -2 - 2\mathrm i \\
> y_3 &= -2 - (-\mathrm i) \cdot 2 = -2 + 2\mathrm i
> \end{aligned}
> $$
> 正好是 $A(1), A(-\mathrm i), A(-1), A(\mathrm i)$．

当 $n = 1$ 时，$\operatorname{DFT}_1(a_0) = (a_0)$．于是我们可以递归求解 DFT，时间复杂度满足
$$
T(n) = 2T(n/2) + O(n) = O(n\log n)
$$
这便是一种**快速傅里叶变换** (Fast Fourier Transform, FFT)．

> DFT 对于任意正整数 $n$ 都有定义．$n$ 是 $2$ 的幂这一限制，是我们自己为了能一路二分到 $1$ 加上去的．

## 逆变换

$A, B$ 做完 DFT 后对应位置相乘，得到
$$
\begin{aligned}
& (6,\ -2-2\mathrm i,\ 2,\ -2+2\mathrm i) \\
{}\times{} & (3,\ 2-\mathrm i,\ 1,\ 2+\mathrm i) \\
{}={} & (18,\ -6-2\mathrm i,\ 2,\ -6+2\mathrm i)
\end{aligned}
$$
现在给你最后这个序列，怎么把一次项系数 $5$ 取出来？

先把这四个数加起来试试．
$$
18 + (-6-2\mathrm i) + 2 + (-6+2\mathrm i) = 8
$$
恰好是常数项的 $4$ 倍．

这是因为代入 $1, -\mathrm i, -1, \mathrm i$ 后，常数项自始至终都是 $c_0$，而其他各项在求和的时候都被消掉了．比如二次项依次为 $c_2, -c_2, c_2, -c_2$．

那我们让一次项当常数项不就行了？

把每个 $C(x)$ 除以相应的 $x$，
$$
\frac{C(x)}{x} = c_0 x^{-1} + c_1 + c_2x + c_3x^2
$$
此时 $x^{-1}$ 依次为 $1, \mathrm i, -1, -\mathrm i$，求和后照样被消掉．于是
$$
c_1 = \frac{18 + \mathrm i(-6-2\mathrm i) - 2 - \mathrm i(-6+2\mathrm i)}{4} = 5
$$

现在的问题是，任意指定一项让它充当常数项，能否保证其他项都被消掉？

对于任意 $d \in \mathbb Z$，考虑
$$
\sum_{k=0}^{n-1} (\omega_n^k)^d
= 1 + \omega_n^d + (\omega_n^d)^2 + \cdots + (\omega_n^d)^{n-1}
$$
当 $n \mid d$ 时，公比为 $1$，和为 $n$．当 $n \nmid d$ 时，公比不为 $1$，和为
$$
\frac{1-(\omega_n^d)^n}{1-\omega_n^d} = \frac{1-1}{1-\omega_n^d} = 0
$$

欲求 $F$ 的 $r$ 次项系数 $a_r$，将 $F(x)$ 除以 $x^r$，在所有 $n$ 次单位根处求值并求和，得到
$$
\begin{aligned}
\sum_{k=0}^{n-1} y_k\omega_n^{-kr}
&= \sum_{k=0}^{n-1} \sum_{j=0}^{n-1} a_j \omega_n^{k(j-r)} \\
&= \sum_{j=0}^{n-1} a_j \sum_{k=0}^{n-1} \omega_n^{k(j-r)} \\
&= n a_r
\end{aligned}
$$
最后一个等号用到了 $0 \le j,r < n$，此时 $n \mid (j-r)$ 当且仅当 $j = r$．

于是我们有**离散傅里叶逆变换** (IDFT)
$$
a_r = \frac 1n \sum_{k=0}^{n-1} y_k (\omega_n^{-1})^{kr}
$$

把它和 DFT 的式子放在一起看，连代码都省得再写一份了．让单位根沿着单位圆逆时针转，做完 FFT 后将每个数除以 $n$ 即可．

### 补零

再看看上面证明的最后一个等号．假如 $j$ 能取到 $n$ 呢？

这次我们求 $A(x)^2$，偷个懒，沿用之前已经算好的 $A$ 的 $4$ 个点值，各自平方，再做一遍逆变换．仅看常数项
$$
\frac{6^2 + (-2-2\mathrm i)^2 + 2^2 + (-2+2\mathrm i)^2}{4} = 10
$$
常数项明明是 $1 \times 1 = 1$，哪来的 $9$？

$A(x)^2$ 的最高次项为 $9x^4$，但我们取的这四个点无一例外地满足 $x^4 = 1$，于是 $9x^4$ 堂而皇之地混进了常数项．

> 一般地，在 $n$ 次单位根上，$x^{r+n}, x^{r+2n}, \cdots$ 和 $x^r$ 完全无法区分．从多项式同余的角度看，我们求得了 $A(x)B(x)$ 除以 $x^n-1$ 的余式．

因此，即使两个输入多项式各自都只需 $3$ 个位置存储，乘积也要占用 $5$ 个位置．为了方便二分，我们将两个输入都补零至长度 $8$，重新做变换．

### 和频率有什么关系？

把逆变换的式子稍微改写一下
$$
a_r = \sum_{k=0}^{n-1} \frac{y_k}{n} e^{2\pi\mathrm i kr/n}
$$
固定 $k$，让 $r$ 依次取 $0, 1, \cdots, n-1$，相当于在复平面上从 $1$ 出发，每一步逆时针转 $\dfrac{2\pi k}{n}$，走完 $n$ 步恰好转了 $k$ 圈．

比如取 $F(x) = 1-x^2$，补足 $4$ 个系数，得到
$$
(1, 0, -1, 0) \xrightarrow{\operatorname{DFT}_4} (0, 2, 0, 2)
$$
按照逆变换的说法
$$
(1, 0, -1, 0)
= \frac 12 (1, \mathrm i, -1, -\mathrm i)
+ \frac 12 (1, -\mathrm i, -1, \mathrm i)
$$
右边第一个括号里的数每次逆时针转 $90^\circ$，第二个括号里的数每次逆时针转 $270^\circ$，也就是顺时针转 $90^\circ$．两个转向相反的单位向量取平均，虚部被消掉，实部恰好是余弦．

假如每隔 $\dfrac 14$ 秒采样一次，两个向量一个每秒逆时针转 $1$ 圈，一个每秒顺时针转 $1$ 圈，合成后得到的正是频率为 $1\,\mathrm{Hz}$ 的余弦信号在这四个时刻的采样值．

同样是 $(0,2,0,2)$，从多项式的角度看，我们得知了 $F(-\mathrm i) = F(\mathrm i) = 2$．从信号的角度看，我们得知了两个转向相反的分量的系数均为 $\dfrac 24 = \dfrac 12$．

## 递推实现

### 位逆序置换

考虑 $n = 8$ 的情况．如果使用递归，我们会按如下方式拆分系数的下标
$$
\begin{aligned}
& (0,1,2,3,4,5,6,7) \\
\to{} & (0,2,4,6), (1,3,5,7) \\
\to{} & (0,4), (2,6), (1,5), (3,7) \\
\to{} & (0), (4), (2), (6), (1), (5), (3), (7)
\end{aligned}
$$
如果事先把系数按照最后一行的顺序排好，就能自底向上，先每 $2$ 个一组做蝶形运算，再每 $4$ 个一组，最后每 $8$ 个一组．

下标 $3$ 怎么跑到下标 $6$ 的位置上去了？

$3 = (011)_2$，第一次拆分它是奇数，分到右边．在 $(1,3,5,7)$ 中它的下标为 $1$，又分到右边．在 $(3,7)$ 中它的下标为 $0$，分到左边．

用 $0$ 表示左，$1$ 表示右，它走的路径为 $110$，即 $(110)_2 = 6$．

每次判断奇偶性，判断的都是当前下标的最低位，分完组后组内下标恰好为原下标右移一位．所以原下标从低位到高位，依次决定了新下标从高位到低位的每一位．把所有下标都写成 $\log_2 n$ 位二进制数，倒过来读就行了．

> 按照 $0,1,2,\cdots,7$ 的顺序枚举原下标，每次加 $1$ 时，从低位往高位进位．那么我们同时维护翻转后的下标，只需从高位往低位进位即可．比如从 $3$ 到 $4$
> $$
> \begin{aligned}
> 011 &\longrightarrow 100 \\
> 110 &\longrightarrow 001
> \end{aligned}
> $$
> 翻转两次又回到原下标，因此只在原下标小于新下标时交换一次．

### 参考实现

输入两个非空整数序列的长度 $p,q$，然后分别按次数从低到高输入系数，输出乘积的 $p+q-1$ 个系数．

下面的 `h` 是每个子问题合并前的长度，同一层的每一组都用到相同的 $\omega_{2h}^k$，因此每层只需预处理一份．

```cpp
#include <algorithm>
#include <bit>
#include <cmath>
#include <complex>
#include <cstddef>
#include <iostream>
#include <numbers>
#include <vector>

using std::size_t;
using Complex = std::complex<double>;
using i64 = long long;

// n 是 2 的幂
void fft(std::vector<Complex>& a, bool inverse = false) {
  const size_t n = a.size();

  for (size_t i = 1, j = 0; i < n; ++i) {
    size_t bit = n >> 1;
    while (j & bit) {
      j ^= bit;
      bit >>= 1;
    }
    j |= bit;
    if (i < j) std::swap(a[i], a[j]);
  }

  std::vector<Complex> w(n / 2);
  for (size_t h = 1; h < n; h *= 2) {
    const double angle = (inverse ? 1.0 : -1.0) * std::numbers::pi / h;
    for (size_t k = 0; k < h; ++k)
      w[k] = std::polar(1.0, angle * k);

    for (size_t l = 0; l < n; l += 2 * h) {
      for (size_t k = 0; k < h; ++k) {
        Complex u = a[l + k], t = w[k] * a[l + h + k];
        a[l + k]     = u + t;
        a[l + h + k] = u - t;
      }
    }
  }

  if (inverse)
    for (auto& x : a) x /= static_cast<double>(n);
}

std::vector<i64> multiply(const std::vector<i64>& a,
                          const std::vector<i64>& b) {
  const size_t m = a.size() + b.size() - 1;
  const size_t n = std::bit_ceil(m);
  std::vector<Complex> A(n), B(n);
  for (size_t i = 0; i < a.size(); ++i) A[i] = a[i];
  for (size_t i = 0; i < b.size(); ++i) B[i] = b[i];

  fft(A);
  fft(B);
  for (size_t k = 0; k < n; ++k) A[k] *= B[k];
  fft(A, true);

  std::vector<i64> c(m);
  for (size_t i = 0; i < m; ++i) c[i] = std::llround(A[i].real());
  return c;
}

int main() {
  size_t p, q;
  if (!(std::cin >> p >> q) || !p || !q) return 0;
  std::vector<i64> a(p), b(q);
  for (auto& x : a) std::cin >> x;
  for (auto& x : b) std::cin >> x;

  auto c = multiply(a, b);
  for (size_t i = 0; i < c.size(); ++i)
    std::cout << c[i] << (i + 1 == c.size() ? '\n' : ' ');
  return 0;
}
```

> 编译时使用 C++20．`std::bit_ceil(m)` 返回不小于 `m` 的最小的 $2$ 的幂．

把开头的两个多项式输进去

```text
3 2
1 2 3
2 1
```

得到

```text
2 5 8 3
```

再让 $A$ 自己乘自己

```text
3 3
1 2 3
1 2 3
```

得到

```text
1 4 10 12 9
```

这次 $9$ 老老实实地待在了四次项上．

> 系数都是整数，为什么还要用 `std::llround`？因为我们用 `double` 做复数运算，算出来的一次项系数可能只有 $4.999999999999999$，直接转成整数就变成了 $4$．只有在结果能用 `long long` 表示且实部的绝对误差小于 $\dfrac 12$ 时，才能保证取整正确．

设 $n$ 为补零后的长度，时间复杂度为 $O(n\log n)$，空间复杂度为 $O(n)$．
