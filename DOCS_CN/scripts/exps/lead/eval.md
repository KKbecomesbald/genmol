# `eval.py` (Lead Optimization) 文件详解

该脚本用于评估 `run.py` 脚本执行的先导化合物优化任务所产生的结果。它从结果 `.csv` 文件中读取数据，对生成的分子进行筛选和排序，并报告优化任务的成功与否以及找到的最佳分子。

---

## 脚本主逻辑 (`if __name__ == '__main__':`)

1.  **解析命令行参数**:
    - `parser.add_argument('file')`: 接收一个位置参数 `file`，即由 `run.py` 生成的结果 `.csv` 文件的路径。
    - `parser.add_argument('-d', '--sim_thr', type=float, default=0.4)`: 接收一个可选参数 `-d` 或 `--sim_thr`，用于设置相似度阈值。**重要**：这里设置的阈值应该与运行 `run.py` 时使用的相似度阈值保持一致，以确保评估标准的统一。

2.  **加载和预处理数据**:
    - `df = pd.read_csv(args.file, names=['smiles', 'DS', 'QED', 'SA', 'SIM', ''])`:
      - 使用 pandas 加载结果文件。
      - `names=[...]`: 为文件指定列名，包括 `'smiles'` (SMILES), `'DS'` (对接分数), `'QED'` (类药性), `'SA'` (合成可及性), 和 `'SIM'` (相似度)。最后一列为空，所以用 `''` 占位。
    - `num_gen = 1000 # len(df)`: 设置生成的总分子数。虽然代码中硬编码为 1000，但注释表明它意在代表总的生成数量，即 `run.py` 中 `num_iter * num_gen` 的结果。
    - `df = df.drop_duplicates(subset=['smiles'])`: 移除结果中重复的分子。
    - `print(f'Uniqueness:\t{len(df) / num_gen}')`: 计算并打印**独特性 (Uniqueness)**，即去重后的分子数量占总生成数量的比例。

3.  **筛选高质量分子**:
    - 脚本应用了一系列与 `run.py` 中 `update_population` 方法类似的过滤条件，以筛选出符合所有要求的“成功”分子：
      - `df = df[df['SIM'] >= args.sim_thr]`: 筛选出与起始分子相似度不低于阈值的分子。
      - `df = df[df['QED'] >= 0.6]`: 筛选出类药性 (`QED`) 大于等于 0.6 的分子。
      - `df = df[df['SA'] >= 6 / 9]`: 筛选出合成可及性 (`SA`) 奖励值大于等于 `6/9` 的分子（对应原始 SA 分数小于等于 4）。

4.  **报告最终结果**:
    - `if not len(df):`: 检查经过所有筛选后，DataFrame `df` 是否为空。
      - 如果为空，说明在整个优化过程中**没有**生成任何一个满足所有约束条件的分子，于是打印 "Lead optimization failed"。
    - `else:`: 如果 `df` 中存在满足条件的分子：
      - `df = df.sort_values(by='DS', ascending=False)`: **按对接分数 (`DS`) 降序排序**。由于对接分数的奖励值是原始 Vina 分数的负数，所以 `DS` 越高，代表实际结合能力越强。
      - `print(f'Top DS:\t\t{(df["DS"].iloc[0])}')`: 打印筛选后得分最高的分子（即 Top-1 分子）的对接分数奖励值。
      - `print(f'Top mol:\t{(df["smiles"].iloc[0])}')`: 打印这个最佳分子的 SMILES 字符串。

---

## 如何运行

在 `lead/run.py` 成功运行并生成结果文件后（例如，`results/parp1_id0_thr0.4_0.csv`），你可以通过以下命令来评估该结果：

```bash
# 确保使用与 run.py 中相同的 -d 参数
python scripts/exps/lead/eval.py results/parp1_id0_thr0.4_0.csv -d 0.4
```

脚本将会输出生成分子的独特性，以及优化是否成功。如果成功，它会显示找到的最佳分子的对接分数和其化学结构 (SMILES)。
