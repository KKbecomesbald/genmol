# `denovo.py` 文件详解

该脚本用于执行“从头生成”（*De Novo* Generation）任务。这意味着它会使用训练好的 GenMol 模型来生成全新的、没有任何初始结构限制的分子。脚本不仅负责生成分子，还负责对生成的结果进行一系列标准的化学信息学评估。

---

## 脚本逻辑详解

脚本的执行流程包裹在 `if __name__ == '__main__':` 代码块中，确保只有在直接运行该脚本时才会执行。

1.  **初始化组件**:
    - `num_samples = 1000`: 设置目标生成的分子数量为 1000 个。
    - `evaluator = Evaluator('diversity')`: 从 `tdc` (Therapeutics Data Commons) 库中初始化一个评估器，专门用于计算一组分子的“多样性”（Diversity）。
    - `oracle_qed = Oracle('qed')`: 初始化一个名为 `qed` (Quantitative Estimate of Drug-likeness, 药物相似性定量评估) 的 Oracle。这个函数可以计算一个分子的 QED 分数，该分数越高，表明分子越具备成为药物的潜力。
    - `oracle_sa = Oracle('sa')`: 初始化一个名为 `sa` (Synthetic Accessibility, 合成可及性) 的 Oracle。这个函数评估一个分子在化学上被合成的难易程度，分数越低越好。
    - `sampler = Sampler('model.ckpt')`: 创建一个 `Sampler` 类的实例，并加载位于当前目录下的 `model.ckpt` 检查点文件。这个 `sampler` 对象是执行所有生成任务的核心。

2.  **执行分子生成**:
    - `t_start = time()`: 记录开始生成前的时间戳。
    - `samples = sampler.de_novo_generation(num_samples, softmax_temp=0.5, randomness=0.5)`: 调用 `sampler` 的 `de_novo_generation` 方法来生成 `num_samples` 个分子。
      - `softmax_temp=0.5` 和 `randomness=0.5`: 这些参数控制生成过程的随机性。较低的温度值会使模型更倾向于生成它“最有信心”的结构。
    - `print(f'Time:\t\t{time() - t_start:.2f} sec')`: 计算并打印生成过程所花费的总时间。

3.  **评估生成结果**:
    - `df = pd.DataFrame(...)`: 将生成的 SMILES 字符串列表 `samples` 转换成一个 pandas DataFrame。同时，立即调用 `oracle_qed` 和 `oracle_sa` 计算每个分子的 QED 和 SA 分数，并将它们作为新的列添加到 DataFrame 中。
    - **有效性 (Validity)**:
      - `print(f'Validity:\t{len(df["smiles"]) / num_samples}')`: 计算有效分子的比例。`sampler` 在生成后会过滤掉所有无法被 RDKit 解析的无效 SMILES。因此，DataFrame 的长度 `len(df["smiles"])` 代表了有效分子的数量。有效性是所有生成尝试中，成功生成有效化学结构的比例。
    - **独特性 (Uniqueness)**:
      - `df = df.drop_duplicates('smiles')`: 移除 DataFrame 中的重复分子。
      - `print(f'Uniqueness:\t{len(df["smiles"]) / len(samples)}')`: 计算独一无二的分子占所有有效分子的比例。这个指标衡量了生成结果的多样性，一个好的生成模型应该能产生许多不同的分子，而不是反复生成相同的几个。
    - **多样性 (Diversity)**:
      - `print(f'Diversity:\t{evaluator(df["smiles"])}')`: 使用之前初始化的 `diversity` 评估器来计算去重后分子集合的内部多样性。这个分数通常基于分子指纹（fingerprints）之间的平均距离来计算。
    - **质量 (Quality)**:
      - `df = df[df['qed'] >= 0.6]`: 筛选出 QED 分数大于等于 0.6 的分子。
      - `df = df[df['sa'] <= 4]`: 在已筛选的结果中，进一步筛选出 SA 分数小于等于 4 的分子。
      - `print(f'Quality:\t{len(df) / num_samples}')`: 计算通过了这两个质量过滤标准的分子占总尝试生成数量的比例。这个指标衡量了模型生成“高质量、类药性”分子的能力。

---

## 如何运行

确保你已经将预训练好的模型检查点 `model.ckpt` 放置在项目的根目录下，然后直接运行：

```bash
python scripts/exps/denovo.py
```

脚本将会输出生成过程的时间以及上述一系列评估指标的结果。
