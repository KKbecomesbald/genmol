# `frag.py` 文件详解

该脚本用于执行和评估一系列基于片段的分子生成任务。与“从头生成”不同，这些任务都从一个或多个给定的化学片段开始，并要求模型根据特定指令（如链接、补全或修饰）来生成完整的分子。该脚本系统地评估了模型在这些更具挑战性的约束生成任务上的表现。

---

## `get_distance(smiles, df)` 函数

**功能**: 计算一个给定的 SMILES 分子与一个 DataFrame 中所有分子之间的平均化学距离。

- **参数**:
  - `smiles`: 一个单独的 SMILES 字符串，作为参照物。
  - `df`: 一个 pandas DataFrame，其中必须包含一列名为 `'smiles'` 的分子。

- **返回值**:
  - 一个浮点数，表示参照分子与 DataFrame 中所有分子之间的平均 Tanimoto 距离。

- **详细过程**:
  1.  **预计算指纹**: 为了提高效率，函数会检查 DataFrame 中是否已经计算过 `'MOL'` (RDKit Mol 对象) 和 `'FPS'` (Morgan 指纹)。如果没有，它会先进行计算。指纹是分子结构的二进制向量表示。
  2.  **计算参照物指纹**: 计算输入的 `smiles` 的 Morgan 指纹。
  3.  **计算 Tanimoto 距离**: 使用 RDKit 的 `DataStructs.BulkTanimotoSimilarity` 函数一次性计算参照物指纹与 DataFrame 中所有指纹的相似度。
      - `returnDistance=True`: 设置为 `True`，函数将返回距离 (1 - 相似度)，而不是相似度。
  4.  **返回平均值**: 返回所有计算出的距离的平均值。这个值越小，说明生成分子在结构上与原始分子越相似。

---

## 主执行逻辑 (`if __name__ == '__main__':`)

脚本的核心部分迭代执行多种基于片段的生成任务，并对每个任务的结果进行评估。

1.  **初始化**:
    - `num_samples = 100`: 为每个输入片段生成 100 个样本分子。
    - 初始化与 `denovo.py` 中相同的评估器 (`diversity`) 和 Oracles (`qed`, `sa`)。
    - 加载 `Sampler` 模型。
    - `data = pd.read_csv('data/fragments.csv')`: 加载一个 CSV 文件，该文件包含了用于评估的数据。文件中有 `'smiles'` 列（原始目标分子）和对应不同任务的片段列（如 `'linker_design'`, `'motif_extension'` 等）。

2.  **定义任务**:
    - `tasks` 列表定义了要执行的所有任务类型。脚本通过注释解释了每个任务的含义：
      - **`linker_design` / `scaffold_morphing`**: 给定两个由 `.` 分隔的片段，生成一个能将它们连接起来的 linker。
      - **`motif_extension`**: 给定一个带有连接点 `(*)` 的小片段（motif），在其上生长补全一个完整的分子。
      - **`scaffold_decoration`**: 与 `motif_extension` 类似，但通常从一个更大的骨架（scaffold）开始。
      - **`superstructure_generation`**: 给定一个子结构，生成一个包含该子结构的更大分子（超结构）。
      - **`linker_design_onestep`**: `linker_design` 的一个变体，使用不同的 `sampler` 方法。

3.  **循环执行和评估任务**:
    - 脚本遍历 `tasks` 列表中的每一个 `task`。
    - **选择采样函数 (`sampling_fn`)**: 根据当前 `task` 的名称，将 `sampling_fn` 设置为 `sampler` 中对应的生成方法（如 `fragment_linking`, `fragment_completion` 等），并为该任务类型预设了特定的随机性参数（如 `randomness`, `gamma`）。
    - **初始化评估列表**: 为每个评估指标（`validity`, `uniqueness`, 等）创建空列表，用于收集本次任务中所有片段生成结果的评估分数。
    - **遍历评估数据**: 脚本会遍历 `data/fragments.csv` 中的每一行。对于每一行，它会：
      a.  获取原始分子 (`original`) 和当前任务对应的片段 (`fragment`)。
      b.  调用 `sampling_fn(fragment)` 来生成 `num_samples` 个分子。
      c.  对生成的 `samples` 进行与 `denovo.py` 中类似的评估：
          - 计算**有效性 (Validity)**, **独特性 (Uniqueness)**, **多样性 (Diversity)**, 和**质量 (Quality)**。
          - **新增评估指标 - 距离 (Distance)**: 调用 `get_distance(original, df)` 计算生成的分子集合与原始目标分子的平均结构距离。
      d.  将计算出的每个指标追加到对应的评估列表中。
    - **打印任务总结**:
      - 在处理完一个任务的所有片段后，脚本会计算每个评估指标在所有片段上的**平均值**。
      - 打印出该任务的平均 `Validity`, `Uniqueness`, `Diversity`, `Distance`, 和 `Quality`。

这个脚本提供了一个全面的基准测试（benchmark），用于评估模型在多种实际药物发现场景中的受控生成能力。
