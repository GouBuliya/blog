---
title: '从 Attention Sink 到 Gated Norm'
description: '把逐头门控写回归一化的分母，看看 Softmax 里的 Sink 和 RMSNorm 里的 ε 有什么联系。'
pubDate: 'Dec 19 2026'
---

最近我们一直在调 Linear Attention，期间跟 GPT 推了几个挺有意思的式子。这里分享一下我们是怎么从 Attention Sink 一路推到 Gated Attention 和 Gated Norm 的。

## 从 Sink 到 Gated Attention

[Attention Sink](https://arxiv.org/abs/2309.17453) 指的是某些位置（比如第一个 Token）即便跟当前的 Query 没多大关系，依然能分到很大的注意力权重。这里我们暂不讨论它是怎么涌现的，只考虑人为加一个 Sink 对 Attention 输出的影响。

Softmax 总得把权重分完。如果想给一个头留个「什么都不读」的选项，最简单的做法就是补一对全零的 Key 和 Value。分给这个位置的权重再大，它对输出的直接贡献也始终为零。

这样一来，分子不变，分母多了一项 $e^0=1$，即 Evan Miller 提出的 [Softmax₁](https://www.evanmiller.org/attention-is-off-by-one.html)。

记原来各个位置的打分为 $s_j$，$Z=\sum_j e^{s_j}$，原来的输出为 $o$，用 $\sigma$ 表示 Sigmoid 函数。将 Softmax₁ 的输出稍微改写一下，

$$
\tilde o
=\frac{\sum_j e^{s_j}v_j}{1+Z}
=\frac{Z}{1+Z}\,o
=\sigma(\log Z)\,o.
$$

实际上你会发现，这个式子跟 [Gated Attention](https://arxiv.org/abs/2505.06708) 的逐头门控形式很像。将两者写在一起，

$$
\begin{aligned}
\mathrm{Softmax}_1 &: \quad \sigma(\log Z)\,o,\\
\mathrm{Gated\ Attention} &: \quad \sigma(f)\,o,\qquad f=w_g^\top x_t.
\end{aligned}
$$

前者的门由 Softmax 的分母决定，后者的门由当前 Token 的隐藏状态 $x_t$ 算出来。既然 Softmax₁ 可以写成一个门，那反过来，能不能把 Gated Attention 也写成一个 Sink？

为此，我们把 Sink 的打分从 $0$ 改成 $b$，Value 仍然取零。此时输出为

$$
\tilde o=\frac{Z}{Z+e^b}\,o=\sigma(\log Z-b)\,o.
$$

对照前面的两个式子，就有

$$
\begin{aligned}
\mathrm{Softmax}_1 &: \quad b=0,\\
\mathrm{Gated\ Attention} &: \quad b=\log Z-f.
\end{aligned}
$$

所以，单看一个头的输出，两者都等价于补一个 Value 为零的 Sink。区别在于，Softmax₁ 中同一组打分既决定各个位置的相对权重，也决定这个头的门值。单独提高任意一个 Key 的打分，$Z$ 就会增大，门值 $Z/(1+Z)$ 也会随之增大。

逐头的 Gated Attention 将这两件事解耦了。固定当前 Token 的隐藏状态 $x_t$，改变历史 Key 的打分可以改变读出的内容，但门值 $\sigma(w_g^\top x_t)$ 不变。

顺带一提，[GPT-OSS](https://github.com/openai/gpt-oss/blob/main/gpt_oss/torch/model.py) 的做法恰好介于两者之间。它让每个 Query 头学一个 Sink 打分 $b_h$，同一个头的所有 Token 共用这个打分，相当于把 Softmax₁ 分母里的 $1$ 换成了 $e^{b_h}$。

## 从 Softmax 到 RMSNorm

接下来，我们从点积注意力转到 Linear Attention。

[早期的核函数 Linear Attention](https://arxiv.org/abs/2006.16236) 沿用了 Softmax Attention 在序列维度做归一化的方式。而在 [KDA](https://arxiv.org/abs/2510.26692) 这类模型中，我们直接用当前的 Query $q_t$ 从状态矩阵 $S_t$ 中读出 $o=S_t^\top q_t$，再对每个头的输出做 RMSNorm。

这两种归一化的对象有所不同。那么我们能不能也推出一个 Linear Attention 的 Sink 呢？

Softmax 将各个位置的权重约束在概率单纯形上，即权重非负、$L_1$ 范数为 $1$。回过头来看，Softmax₁ 的做法其实很简单，就是在归一化之前，给 Sink 补上一份单位权重 $e^0=1$。

然后我们再来看 RMSNorm。这里我们略去仿射参数和 $\epsilon$。此时，RMSNorm 将 $d$ 维的非零读出向量约束在半径为 $\sqrt d$ 的球面上。记

$$
r^2=\frac1d\sum_i o_i^2,\qquad \hat o=\frac{o}{r}.
$$

前面我们给 Softmax 加了一个 Sink，让它从原来各个位置的注意力权重中分走一部分。那么在 RMSNorm 里，Sink 能分走什么呢？

我们观察到，虽然 $\hat o$ 的分量可以为负，但它们的平方都非负，加起来又恰好等于 $d$。将每个分量的平方除以 $d$，得到的就是各个通道在平方和中所占的份额。这些份额加起来等于 $1$，也就落在了概率单纯形上。这样一来，我们就可以沿用 Softmax₁ 的方法，推导出 RMSNorm 中的 Attention Sink 了。

记第 $i$ 个通道的份额为 $p_i$，那么

$$
p_i=\frac{\hat o_i^2}{d}
=\frac{o_i^2}{\sum_j o_j^2}
=\operatorname{Softmax}(\log o_1^2,\ldots,\log o_d^2)_i.
$$

这里约定 $\log 0=-\infty$。

现在给这个 Softmax 补一个打分为 $b$ 的 Sink，分母里就多了一项 $e^b$。

$$
\frac{\tilde o_i^2}{d}=\frac{o_i^2}{\sum_j o_j^2+e^b}.
$$

按 $o_i$ 原来的符号开方，得到

$$
\tilde o_i
=\frac{\sqrt d\,o_i}{\sqrt{\sum_j o_j^2+e^b}}
=\frac{o_i}{\sqrt{r^2+e^b/d}}.
$$

如果我们令 $\epsilon=e^b/d$，那么上式恰好就是带 $\epsilon$ 的 RMSNorm。反过来，给定 $\epsilon>0$，对应的虚拟通道打分就是 $b=\log(d\epsilon)$。

特别地，取 $b=0$，分母里的 $e^b$ 就是 Softmax₁ 加的那个 $1$，对应 $\epsilon=1/d$。

把这两个 Sink 放在一起看。Softmax 多了一个 Value 为零的位置，RMSNorm 则相当于多了一个虚拟通道。由于这个通道对平方和的贡献是 $e^b$，它的幅值就是 $e^{b/2}$。两者都参与归一化，最后都只取回原来的分量。

![两个 Sink 各占四分之三。Softmax 原位置的权重和剩四分之一，RMSNorm 原通道的向量长度剩一半。](rmsnorm_simplex.png)

*图 1　两边的 Sink 都占 $s=3/4$。左边分走的是权重，原位置的权重和还剩 $1/4$。右边分走的是平方和，原通道的向量长度还剩原来的一半。*

图中只画了两个原始分量。左图的第三个坐标 $p_s$ 就是 Sink 的权重。右图把补上虚拟通道后的向量 $(o_1,o_2,e^{b/2})$ 归一化到单位球面上，记作 $u$，所以虚拟通道占的份额是 $u_s^2$。两幅图中的橙点都是去掉第三个坐标后的结果。

类似地，我们也可以仿照 GPT-OSS 的做法，让每个头学一个 Sink 打分 $b_h$。将 $b_h$ 代入上式，就有

$$
\epsilon_h=\frac{e^{b_h}}{d},\qquad
\tilde o_i=\frac{o_i}{\sqrt{r^2+\epsilon_h}}.
$$

我们就得到了一个具有逐头可学习下界的 RMSNorm。第 $h$ 个头的分母下界为 $\sqrt{\epsilon_h}$。

## 从 RMSNorm 到 Gated Norm

到这里，Softmax₁ 和 GPT-OSS 里的 Sink 在 RMSNorm 中都有了对应的形式。前面我们从 Softmax₁ 推出了 Gated Attention，那么从 RMSNorm 出发，能不能也推出一个 Gated Norm 呢？

我们还是只看一个头，省略下标 $h$。把 RMSNorm 的输出拆开，

$$
\tilde o
=\frac{o}{\sqrt{r^2+\epsilon}}
=\sqrt{\frac{r^2}{r^2+\epsilon}}\,\hat o.
$$

实际上，这里也已经有一个门了。相比 Softmax₁ 多了个根号，原因是 Sink 在这里分走的是平方和的份额。比如 $\epsilon=10^{-6}$，当读出的 RMS 为 $10^{-3}$ 时，Sink 就占了一半，输出的模长是 $\|\hat o\|_2/\sqrt2$。

即使 $\epsilon$ 固定，Sink 占的份额也会随输入变化。只不过对于同一个头，哪怕两次读出的内容完全不同，只要模长相同，门就开得一样大。把 $\epsilon$ 换成逐头可学习的参数，这一点也没变。

那么，能不能像前面的 Gated Attention 一样，让模型根据读出的内容，单独决定给这个空操作留多少份额？

我们把门值记为 $g$。向量的长度变为原来的 $g$ 倍，平方和就变为原来的 $g^2$ 倍，所以 Sink 分走的份额是 $1-g^2$。将 $g^2$ 写成 Sigmoid 的形式，

$$
g^2=\frac{r^2}{r^2+\epsilon}
=\sigma\left(\log\frac{r^2}{\epsilon}\right).
$$

前面我们把 Softmax₁ 中的 $\log Z$ 换成了模型预测的打分。这里也一样，把 $\log(r^2/\epsilon)$ 换成模型根据归一化后的读出 $\hat o$ 预测的标量 $f(\hat o)$，就有

$$
\tilde o=\sqrt{\sigma(f(\hat o))}\,\hat o.
$$

这就是带平方根的标量 Gated Norm。如果把这个门写回 RMSNorm 的分母，由

$$
\log\frac{r^2}{\epsilon(o)}=f(\hat o)
$$

就可以反解出

$$
\epsilon(o)=r^2e^{-f(\hat o)}.
$$

把这个 $\epsilon(o)$ 代回去，看看 Sink 最后分走了多少，

$$
\frac{\epsilon(o)}{r^2+\epsilon(o)}
=\frac{r^2 e^{-f(\hat o)}}{r^2+r^2 e^{-f(\hat o)}}
=\sigma\bigl(-f(\hat o)\bigr).
$$

这时候就能看出，分子和分母里的公因子 $r^2$ 恰好约掉了。这样一来，同一个头两次读出的向量即便一样长，只要方向不同，模型就可以给这个空操作分配不同的份额。

回过头来看，前面我们把 Gated Attention 的门写回了 Softmax 的分母，得到了一个随输入变化的 Sink。现在把 Gated Norm 的标量门写回 RMSNorm 的分母，得到的正是一个随输入变化的 $\epsilon$。

把两个结果放在一起。对于同一个标量门 $g\in(0,1)$[^1]，Softmax 分母里要加的项和 RMSNorm 根号下要加的项分别为

$$
\begin{aligned}
\mathrm{Softmax} &:\quad e^b=Z\left(\frac1g-1\right),\\
\mathrm{RMSNorm} &:\quad \epsilon=r^2\left(\frac1{g^2}-1\right).
\end{aligned}
$$

这里的 $b$ 是 Softmax 中额外位置的打分。要让输出都缩小到原来的 $g$ 倍，Softmax 得给原来的位置留下 $g$ 的权重，RMSNorm 则得给原来的通道留下 $g^2$ 的平方份额。

## 小结

我们从 Attention Sink 出发，把 Softmax₁、Gated Attention 和 Gated Norm 串了起来。我们还发现，在 Linear Attention 的读出端，RMSNorm 里的 $\epsilon$ 实际上就是一个虚拟的 Sink。

[^1]: 这里的限制在于「标量」二字。比如 [Qwen 的 GatedNorm](https://arxiv.org/abs/2601.22966) 从归一化后的向量计算逐通道的门，[Kimi Linear 式 (10)](https://arxiv.org/abs/2510.26692) 则从当前 Token 的隐藏状态计算逐通道的门。逐通道门可以改变向量的方向，这一点是一个头共享的 $\epsilon$ 做不到的。

---

说明：本文使用 AI 辅助润色；核心公式推导与主要正文由作者独立完成，未使用 AI 生成。
