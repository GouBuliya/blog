# 译本说明

本译本依据 [arXiv:2412.06464v3](https://arxiv.org/abs/2412.06464v3) 的原始LaTeX源码制作，正文、附录、图注和脚注完整译为中文。Gated DeltaNet、Delta Rule、attention、gating、kernel、chunkwise等术语保留英文。数学表达、引用、图像与表格数据沿用原稿；原始源码保存在`_original/`。采用XeLaTeX编译，行内与块级公式分别使用`\(...\)`与`\[...\]`；原有带编号公式环境保留。

以下是对原稿的复核记录，不构成对作者结果的更正。译文保留原文公式、数据及科学主张；这些问题应与翻译准确性分开看待。

## 公式与记号

- 第2节无衰减chunkwise状态更新写作\(V_{[t]}K_{[t]}^\top\)。按同节定义，\(V\in\mathbb R^{C\times d_v}\)、\(K\in\mathbb R^{C\times d_k}\)、\(S\in\mathbb R^{d_v\times d_k}\)，维度相容的更新项应为\(V_{[t]}^\top K_{[t]}\)。
- 模型与online learning目标对照表中，Longhorn的回归项前为负号，与表中分母含\(1+\beta_t k_t^\top k_t\)的闭式更新不一致；同一行还混用了\(\epsilon\)与\(\epsilon_t\)。
- 第3节最终Gated DeltaNet chunkwise输出式的局部交互使用普通因果mask \(M\)。按照前文递推，在未另行吸收衰减的记号下，跨位置交互还需要相应的累积衰减比。
- chunk内累积乘积\(\gamma_{[t]}^j\)的定义同时将\(j\)用作自由下标和乘积哑变量，存在记号冲突。
- 附录A归纳证明的第二行展开中出现\(u_i k_i^\top k_i k_{t+1}^\top\)。由上一行矩阵乘法展开，应核对其中第二个\(k_i\)是否应为\(k_{t+1}\)。

## 解释成立的条件

- 将Gated Delta Rule解释为SGD加weight decay时，应区分梯度在旧状态还是衰减后状态处计算；文中更新对应的梯度涉及衰减后的状态，不能直接等同于常见的旧状态梯度加decoupled weight decay。
- “擦除旧value”以及\(\beta\in(0,2)\)对应的稳定性解释需要考虑key归一化条件。对非正交key，更新某个key方向也可能改变其他关联；“不影响其他信息”不宜理解为无条件的严格性质。
- S-NIAH表现、真实数据上的重复错误、记忆清除能力和代码任务上的state tracking之间的联系包含作者的机制解释。任务分数本身未独立隔离这些因果因素；小规模消融中的“最优”也应限于所测试配置。

## 实验描述与图表

- 实验设置称所有模型均为1.3B参数并训练100B个token，常识推理段落却描述400M与1.3B两种规模。附录的400M消融另有15B个token设置；不应自行将这些叙述合并为统一设置。
- 真实检索任务表注中的`SQUADE`与`Trivial QA`疑为`SQuAD`与`TriviaQA`的拼写问题，译文保留原名称。
- LongBench表注将14项任务的指标统称为Accuracy，其中包含摘要和代码任务，应按实际评测协议理解各列指标。
- 长度外推图的NarrativeQA子图设有四个横轴刻度位置，但只有三个标签`4k, 8k, 20k`，可能造成标签与位置不对应；图内代码原样保留。
- `figures/length.tex`未被主文件引用。其图注原文为“We split ,”，缺少划分对象；该文件的译文明确标出了原文缺失，未补造实验设置。
- 作者脚注中的“Equation contribution”疑为“Equal contribution”的笔误，译文按原词处理。
- 原稿Longhorn参考文献条目含嵌套BibTeX字段，编译后将`@article`及字段名打印为正文；另有重复文献条目。译本沿用原始参考文献数据，未删改或重建条目。
