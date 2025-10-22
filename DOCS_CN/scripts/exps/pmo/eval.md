# `eval.py` (PMO) 文件详解

该脚本用于评估 `run.py` 脚本执行的分子优化任务所产生的结果。它从结果 `.csv` 文件中读取数据，并计算一系列衡量优化性能的指标，包括 Top-k 平均分和 AUC (Area Under Curve) 分数。

---

## `main/optimizer.py` 中的 `top_auc` 函数 (推断)

虽然 `top_auc` 函数是在 `main/optimizer.py` 中定义的，但它的功能可以通过其在本脚本中的用法来推断。

**推断功能**:
`top_auc` 函数可能用于计算“Top-k Oracle 调用曲线下的面积”(Area Under Curve for Top-k Oracle Calls)。这是一个衡量分子优化效率的指标。

- **`mol_dict`**: 一个字典，键是 SMILES，值是 `[score, discovery_time]`，其中 `discovery_time` 是指在第几次 Oracle 调用时发现该分子的。
- **`k`**: 整数，例如 1, 10, 100，表示我们关心的是排名前 k 的分子。
- **`normalize`**: 是否将 AUC 归一化到 `[0, 1]` 区间。
- **`log_scale`**: 是否在 x 轴（Oracle 调用次数）上使用对数尺度。
- **`max_oracle_calls`**: Oracle 调用的总预算。

**工作原理**:
1.  该函数会根据发现时间 (`discovery_time`) 对所有分子进行排序。
2.  它会追踪随着 Oracle 调用次数的增加，排名前 k 的分子的最高分是如何变化的。
3.  它计算这个“最高分 vs. Oracle调用次数”曲线下的面积。
4.  一个高效的优化算法应该能在很少的 Oracle 调用次数内就快速找到高分分子，从而得到一个较高的 AUC 分数。

---

## 脚本主逻辑 (`if __name__ == '__main__':`)

1.  **解析命令行参数**:
    - `parser.add_argument('file')`: 脚本接收一个位置参数 `file`，即由 `run.py` 生成的结果 `.csv` 文件的路径。

2.  **加载和预处理数据**:
    - `df = pd.read_csv(file, names=['smiles', 'score'])`: 使用 pandas 加载结果文件。由于原始文件没有表头，`names` 参数为其指定了列名。
    - `df = df.drop_duplicates(subset=['smiles'])`: 移除所有重复的分子，只保留第一次出现的记录。
    - `.iloc[:10000]`: **重要**：只截取**前 10000 条**记录进行评估。这对应了 PMO 基准测试的标准设置，即 Oracle 的调用预算为 10000 次。
    - `df = df.sort_values(by='score', ascending=False)`: 按 Oracle 分数对数据进行降序排序。

3.  **计算并打印 Top-k 平均分**:
    - `df.iloc[0]['score']`: 打印分数最高的 Top-1 分子的分数。
    - `df.iloc[:10]['score'].mean()`: 计算并打印分数排名前 10 的分子的平均分。
    - `df.iloc[:100]['score'].mean()`: 计算并打印分数排名前 100 的分子的平均分。
    - 这些指标衡量了优化器找到的“精英分子”的绝对质量。

4.  **计算并打印 AUC 分数**:
    - `mol_dict = {df.iloc[i]['smiles']: [df.iloc[i]['score'], df.index[i]] for i in range(len(df))}`:
      - 创建一个 `mol_dict` 字典。
      - 键是 SMILES 字符串。
      - 值是一个列表 `[score, discovery_time]`。这里的 `df.index[i]` 很巧妙地被用作了 `discovery_time`，因为它代表了该分子是**第几次被记录**的，这在 `drop_duplicates` 之后等价于它被发现时所消耗的 Oracle 调用次数。
    - 调用 `top_auc` 函数三次，分别计算 Top-1, Top-10, 和 Top-100 的 AUC 分数，并打印结果。
    - 这些 AUC 指标衡量了优化过程的**效率**——即找到这些高质量分子的速度有多快。

---

## 如何运行

在 `pmo/run.py` 成功运行并生成结果文件后（例如，`main/genmol/results/albuterol_similarity_0.csv`），你可以通过以下命令来评估该结果：

```bash
python scripts/exps/pmo/eval.py main/genmol/results/albuterol_similarity_0.csv
```

脚本将会输出上述的一系列 Top-k 和 AUC 评估指标。
