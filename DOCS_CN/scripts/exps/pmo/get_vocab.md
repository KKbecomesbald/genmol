# `get_vocab.py` 文件详解

该脚本是 PMO (Prescription Molecular Optimization) 基准测试流程中的一个关键预处理步骤。它的核心功能是为一系列特定的药物发现目标（Oracles）构建“片段词汇表”（Fragment Vocabularies）。这些词汇表包含了对实现相应目标最有贡献的化学片段，为后续的分子生成过程提供引导。

---

## 脚本逻辑详解

1.  **定义目标属性 (`props`)**:
    - 脚本首先定义了一个名为 `props` 的列表，其中包含了所有 PMO 基准测试中使用的 Oracle 的名称。
    - 这些名称代表了多样的药物发现任务，例如 `albuterol_similarity`（与阿布特罗的相似性）、`gsk3b`（对 GSK3B 靶点的活性）、`qed`（类药性）等。

2.  **加载基础数据集**:
    - `df = pd.read_csv('data/zinc250k.csv')`: 脚本从 `data/` 目录下加载 `zinc250k.csv` 文件。这个文件包含了一个包含 25 万个分子的基础化学库，作为构建词汇表的知识来源。

3.  **计算并缓存分子属性**:
    - 脚本遍历 `props` 列表中的每一个 Oracle 名称。
    - `if prop not in df:`: 它会检查 DataFrame `df` 中是否已经存在以该 `prop` 命名的列。
    - 如果不存在，说明该属性值尚未计算：
      - `print(f'Calculating {prop}...')`: 打印提示信息。
      - `df[prop] = Oracle(prop)(df['smiles'].tolist())`: 使用 `tdc` 库的 `Oracle` 功能，为 `zinc250k` 数据集中的所有分子计算当前 `prop` 的分数，并将结果存储为 DataFrame 的一个新列。
      - `df.to_csv('data/zinc250k.csv', index=False)`: **重要**：每次计算完一个新的属性后，脚本都会将更新后的 DataFrame **保存回** `zinc250k.csv` 文件。这是一个缓存机制，确保下次运行时，已经计算过的属性不需要重新计算，从而节省大量时间。

4.  **构建词汇表**:
    - `avg_num_frags = 0`: 初始化平均片段数的计数器。
    - `frag2cnt = defaultdict(int)`: 创建一个字典，用于记录每个化学片段在整个数据集中出现的次数。
    - `frag2score = {prop: defaultdict(float) for prop in props}`: 创建一个嵌套字典。外层键是 `prop` 名称，内层字典用于记录每个片段在对应 `prop` 上的**累积**分数。
    - **遍历分子并进行片段化**:
      - 脚本遍历 `zinc250k` DataFrame 中的每一行（即每个分子）。
      - `frags = cut(df['smiles'].iloc[i])`: 调用 `utils_chem.py` 中的 `cut` 函数将当前分子切割成一组片段。
      - 对于分子中的每一个 `frag`：
        - `frag2cnt[frag] += 1`: 增加该片段的出现次数计数。
        - 遍历所有 `props`，将当前分子的对应 `prop` 分数累加到 `frag2score[prop][frag]` 中。

5.  **计算平均分数并保存词汇表文件**:
    - `foldername = 'scripts/exps/pmo/vocab'`: 定义保存词汇表文件的目录。
    - `if not os.path.exists(foldername): os.mkdir(foldername)`: 如果目录不存在，则创建它。
    - **计算平均分**:
      - 遍历 `props` 列表。
      - 对于每个 `prop`，再遍历其 `frag2score` 字典中的每一个片段 `k`。
      - `frag2score[prop][k] /= frag2cnt[k]`: 将累积的分数除以片段出现的总次数，得到该片段在该 `prop` 上的**平均分数**。这个平均分代表了这个片段对于实现该目标的“贡献度”或“良好程度”的期望值。
    - **生成并保存词汇表**:
      - `df_vocab = pd.DataFrame(...)`: 为当前的 `prop` 创建一个新的 DataFrame，包含片段 (`'frag'`) 和它们的平均分 (`'score'`)。
      - `df_vocab = df_vocab.sort_values(by='score', ascending=False).iloc[:10000]`: 按分数降序排序，并只保留**前 10000 个**得分最高的片段。这就是最终的词汇表。
      - `df_vocab['size'] = ...`: 计算每个片段的原子数量，并添加为 `'size'` 列。
      - `df_vocab.to_csv(f'{foldername}/{prop}.csv', index=False)`: 将处理好的词汇表 DataFrame 保存为一个以 `prop` 名称命名的 `.csv` 文件。

这个过程会对 `props` 列表中的每一个目标重复执行，最终在 `scripts/exps/pmo/vocab/` 目录下生成一系列的 `.csv` 文件，每个文件都对应一个优化目标的专属高分片段词汇表。
