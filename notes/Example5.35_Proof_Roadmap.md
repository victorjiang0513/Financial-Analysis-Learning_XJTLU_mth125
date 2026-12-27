# Example 5.35｜从第一次上手到分部求和

来源：Exercise_Topic2_2.pdf，PDF pp.14–15（印刷 pp.203–204）。已讲解；2026-10-12 整理思路供线下交流，掌握状态仍待回看。

## 题目与要学的方法

已知 $\sum_{n=1}^{\infty}a_n$ 收敛，且 $\sum_{n=1}^{\infty}|b_{n+1}-b_n|<\infty$。证明 $\sum_{n=1}^{\infty}a_nb_n$ 收敛。

这题练的是：当 $\sum a_n$ 未必绝对收敛时，不能逐项取 $|a_n|$ 来比较；要先把 $a_n$ 累成可控的**尾块部分和**，再将权重 $b_n$ 的变化量转移出来。这就是有限分部求和。

## 第一次上手的倒推

1. 目标是级数收敛，因此看任意有限尾块
   $$
   T_{n,p}=\sum_{k=n+1}^{n+p}a_kb_k.
   $$
   柯西判别要求：给定 $\varepsilon>0$，同一个 $N$ 能使所有 $n\ge N$、$p\ge1$ 的 $|T_{n,p}|<\varepsilon$。
2. 已知 $\sum a_n$ 收敛，能控制的是**每段不带 $b_k$ 的尾和**，且控制不依赖尾块长度；不能因此断言 $\sum|a_n|$ 收敛。
3. 已知 $\sum|b_{k+1}-b_k|$ 收敛，故 $V:=\sum_{k=1}^{\infty}|b_{k+1}-b_k|<\infty$，并由
   $$
   b_m=b_1+\sum_{k=1}^{m-1}(b_{k+1}-b_k)
   $$
   得到统一界 $|b_m|\le M:=|b_1|+V$。事实上 $b_m$ 还收敛，因为上式右边的级数绝对收敛；下面的尾块证明只需有界性和有限变化量。
4. 中间缺口是 $a_k$ 与 $b_k$ 乘在一起。把每个 $a_k$ 写成相邻两个**局部部分和**的差，再在有限尾块内消去。

## 与一般分部求和逐字母对照（2026-10-13 补讲）

先暂时忘掉 $n$。对普通的有限和 $\sum_{j=1}^{p}x_jy_j$，设 $X_0=0$、$X_j=\sum_{r=1}^{j}x_r$，则
$$
\sum_{j=1}^{p}x_jy_j
=X_py_p-\sum_{j=1}^{p-1}X_j(y_{j+1}-y_j).
$$
尾块 $\sum_{k=n+1}^{n+p}a_kb_k$ 只是把这 $p$ 个项重新编号为 $j=1,\ldots,p$：固定尾块起点 $n$，逐个代入
$$
x_j=a_{n+j},\qquad y_j=b_{n+j},\qquad
X_j=\sum_{r=1}^{j}a_{n+r}=A_j.
$$
于是标准公式直接变成下面的尾和公式。$n$ 负责定位整段，$j$ 负责在这段里移动；它们不是两个同时在求和的指标。

若全局部分和记作 $S_m=\sum_{k=1}^{m}a_k$，则 $A_j=S_{n+j}-S_n$。这个减去 $S_n$ 的动作叫“从尾块起点重新归零”。全局 $S_{n+j}$ 一般不小，但局部差 $A_j$ 在 $n$ 足够靠后时统一很小。

## 字母怎样设置

| 符号 | 含义 |
|---|---|
| $n$ | 尾块起点；稍后要求 $n\ge N(\varepsilon)$ |
| $p$ | 尾块长度，可以随 $n$ 改变 |
| $j=1,\ldots,p$ | 尾块内部的位置 |
| $A_0=0,\quad A_j=\sum_{r=1}^{j}a_{n+r}$ | 从尾块起点重新累计的局部部分和 |

于是 $a_{n+j}=A_j-A_{j-1}$。用局部 $A_j$ 而不是从第 1 项开始的部分和，是因为柯西条件能保证所有 $|A_j|$ 在 $n$ 足够靠后时**统一很小**；全局部分和一般只趋于某个不为零的极限。

## 有限分部求和：关键一步

先只写 $p=3$，就能看见公式如何产生：
$$
\begin{aligned}
T_{n,3}
&=A_1b_{n+1}+(A_2-A_1)b_{n+2}+(A_3-A_2)b_{n+3}\\
&=A_3b_{n+3}
  +A_1(b_{n+1}-b_{n+2})
  +A_2(b_{n+2}-b_{n+3}).
\end{aligned}
$$
中间的 $A_1,A_2$ 各自配上相邻两个 $b$ 的差；只有最后的 $A_3b_{n+3}$ 没有下一项与它配对。一般的 $p$ 项完全同理：

$$
\begin{aligned}
T_{n,p}
&=\sum_{j=1}^{p}(A_j-A_{j-1})b_{n+j}\\
&=A_pb_{n+p}
  -\sum_{j=1}^{p-1}A_j(b_{n+j+1}-b_{n+j}).
\end{aligned}
$$

### 逐块解释（2026-10-13 补讲）

先看两项：
$$
a_{n+1}b_{n+1}+a_{n+2}b_{n+2}
=(a_{n+1}+a_{n+2})b_{n+2}
-a_{n+1}(b_{n+2}-b_{n+1}).
$$
右边第一项是假设两份 $a$ 都按**最后的权重** $b_{n+2}$ 计算；这样第一份 $a_{n+1}$ 的系数与原式相差 $b_{n+2}-b_{n+1}$，第二项按代数符号把这个差修正回来。

一般式中，$A_j=\sum_{r=1}^{j}a_{n+r}$ 是尾块前 $j$ 份 $a$ 的**累计净量**，不是单独的 $a_{n+j}$；$b_{n+j+1}-b_{n+j}$ 是权重从第 $j$ 位置走到第 $j+1$ 位置的**一步变化**。它们的乘积 $A_j(b_{n+j+1}-b_{n+j})$ 表示这一步变化作用在此前累计的 $j$ 份上所造成的修正。端项 $A_pb_{n+p}$ 则是“整段累计净量按最后权重计算”的基准值。若每一步 $b$ 都不变，全部修正项为零，公式便只剩 $A_pb_{n+p}$。

右边只剩两类量：小的 $A_j$，以及有界的 $b_{n+p}$ 和总量有限的 $|b_{k+1}-b_k|$。如果柯西条件给出 $|A_j|<\delta$，则
$$
|T_{n,p}|
\le\delta\left(|b_{n+p}|+
\sum_{j=1}^{p-1}|b_{n+j+1}-b_{n+j}|\right)
\le\delta(M+V).
$$
因此从目标 $\varepsilon$ 倒推，取 $\delta=\varepsilon/(1+M+V)$ 即可。

## Formal Proof (English)

Let
$$
V=\sum_{k=1}^{\infty}|b_{k+1}-b_k|<\infty,
\qquad M=|b_1|+V.
$$
For every $m\ge1$, telescoping gives $|b_m|\le M$.

Fix $\varepsilon>0$, and set $\delta=\varepsilon/(1+M+V)$. Since $\sum_{k=1}^{\infty}a_k$ converges, the Cauchy criterion provides an integer $N$ such that
$$
\left|\sum_{k=n+1}^{n+q}a_k\right|<\delta
\quad\text{for all }n\ge N\text{ and all integers }q\ge1.
$$
Fix $n\ge N$ and an integer $p\ge1$. Define $A_0=0$ and
$$
A_j=\sum_{r=1}^{j}a_{n+r}\qquad(1\le j\le p).
$$
Then $|A_j|<\delta$ for every $1\le j\le p$, and $a_{n+j}=A_j-A_{j-1}$. Finite summation by parts yields
$$
\sum_{j=1}^{p}a_{n+j}b_{n+j}
=A_pb_{n+p}
-\sum_{j=1}^{p-1}A_j(b_{n+j+1}-b_{n+j}).
$$
Consequently,
$$
\left|\sum_{j=1}^{p}a_{n+j}b_{n+j}\right|
\le \delta\left(M+\sum_{j=1}^{p-1}|b_{n+j+1}-b_{n+j}|\right)
\le\delta(M+V)<\varepsilon.
$$
The same $N$ works for every tail length $p$. Hence $\sum_{n=1}^{\infty}a_nb_n$ converges by the Cauchy criterion.

## 复盘与另一种写法

- 真正被“压小”的是 $\sum a_n$ 的**任意远端尾块和**；$\sum|b_{n+1}-b_n|$ 提供一个有限的变化量预算。这里用全局有限的 $V$ 已足够，无需再让变化量的尾和小于 $\varepsilon$；但单个步长 $b_{n+1}-b_n\to0$ 不够。
- 若只想写最短证明，可设全局 $S_k=\sum_{j=1}^{k}a_j$，得到
  $$
  \sum_{k=1}^{N}a_kb_k=S_Nb_N-\sum_{k=1}^{N-1}S_k(b_{k+1}-b_k).
  $$
  此时 $S_N$ 和 $b_N$ 均收敛；第二个级数绝对收敛，因为 $(S_k)$ 有界且 $\sum|b_{k+1}-b_k|<\infty$。这与上面的尾块证明是同一个分部求和恒等式的两种用法。
