# `utils_chem.py` 文件详解

该文件提供了一系列与化学信息学相关的辅助函数，主要用于处理和操作分子（以 SMILES 或 SAFE 字符串表示）。这些函数是分子生成、过滤和片段化等任务的基础。

---

## `safe_to_smiles(safe_str, fix=True)`

**功能**: 将一个 SAFE (Self-referencing embedded strings) 格式的字符串解码为 SMILES 字符串。

- **参数**:
  - `safe_str`: 输入的 SAFE 字符串。
  - `fix`: 一个布尔值，决定是否在解码前进行修复。

- **返回值**:
  - 一个规范化 (canonical) 的 SMILES 字符串，或者在解码失败时返回 `None`。

- **详细过程**:
  1.  **（可选）修复**: 如果 `fix` 为 `True`，函数会首先将 `safe_str` 按 `.` 分割成多个片段。然后，它会检查每个片段是否能被独立解码。只有那些可以被成功解码的有效片段才会被重新组合成一个新的 `safe_str`。这个步骤可以过滤掉在生成过程中产生的无效或损坏的片段。
  2.  **解码**: 调用 `safe` 库的核心函数 `sf.decode` 将（可能已被修复的）`safe_str` 转换回 SMILES 字符串。
      - `canonical=True`: 确保输出的 SMILES 是唯一的、规范化的表示。
      - `ignore_errors=True`: 即使解码过程中遇到化学结构上的问题，也不会抛出异常，而是会返回 `None`。

---

## `filter_by_substructure(sequences, substruct)`

**功能**: 从一组分子序列中，筛选出那些包含特定化学子结构的分子。

- **参数**:
  - `sequences`: 一个包含 SMILES 或 SAFE 字符串的列表。
  - `substruct`: 一个以 SMARTS 或 SMILES 格式表示的化学子结构。

- **返回值**:
  - 一个只包含符合子结构要求的分子的列表。

- **详细过程**:
  1.  **标准化子结构**: 对输入的 `substruct` 字符串进行一系列标准化处理，例如移除连接点标记 `(*)`，并将其转换为 SMARTS 查询对象，以便进行高效的子结构搜索。
  2.  **过滤**: 调用 `safe` 库的 `filter_by_substructure_constraints` 函数，它会遍历 `sequences` 中的每一个分子，并检查它是否包含 `substruct` 定义的子结构。

---

## `mix_sequences(prefix_sequences, suffix_sequences, prefix, suffix, num_samples=1)`

**功能**: 这是一个用于“片段链接”任务的复杂函数。它接收两组分子（`prefix_sequences` 和 `suffix_sequences`），这两组分子分别是在“前缀片段”(`prefix`) 和“后缀片段”(`suffix`) 上生长得到的。函数的目标是从这两组分子中提取出连接部分（linker），并将它们组合起来，从而生成连接 `prefix` 和 `suffix` 的全新分子。

- **参数**:
  - `prefix_sequences`, `suffix_sequences`: 两组包含完整分子的 SMILES 列表。
  - `prefix`, `suffix`: 原始的两个片段，以 SMARTS 格式表示。
  - `num_samples`: 希望生成的最终链接分子的数量。

- **返回值**:
  - 一个包含成功链接后分子的 SMILES 列表。

- **详细过程**:
  1.  **提取连接部分**:
      - 遍历 `prefix_sequences`，对于每个分子，使用 `MolSlicer` 切掉其中的 `prefix` 部分，剩下的就是连接部分（linker）。
      - 对 `suffix_sequences` 执行同样的操作，提取出连接 `suffix` 的 linker。
  2.  **组合和链接**:
      - 将所有提取出的 linker 收集到一个列表中。
      - 遍历这个 linker 列表，使用 `mol_linker_slicer.link_fragments` 尝试用每个 linker 来连接原始的 `prefix` 和 `suffix` 片段。
  3.  **返回结果**: 返回最多 `num_samples` 个成功链接的分子。

---

## `cut(smiles)`

**功能**: 将一个给定的分子 SMILES 字符串切割成一组更小的化学片段。

- **参数**:
  - `smiles`: 输入的分子 SMILES。

- **返回值**:
  - 一个包含片段 SMILES 字符串的集合 (`set`)。

- **详细过程**:
  1.  定义一个内部函数 `cut_nonring`，它专门负责在**非环状单键**上进行切割。它会随机选择一个非环单键，将其打断，并在断开处添加虚拟原子（dummy atoms）作为标记。
  2.  主函数将输入的 `smiles` 转换为 RDKit Mol 对象。
  3.  多次（这里是3次）调用 `cut_nonring` 尝试从不同位置进行切割，并将所有得到的片段（以 SMILES 格式）收集到一个 `set` 中。使用 `set` 可以自动去除重复的片段。

---

## `Slicer` 类

这是一个简单的可调用类（callable class），用于识别分子中所有可以在其上进行切割的化学键。

### `__call__(self, mol)`

**功能**: 当 `Slicer` 对象被像函数一样调用时，此方法执行。

- **参数**:
  - `mol`: 一个 RDKit Mol 对象或 SMILES 字符串。

- **返回值**:
  - 一个生成器 (`generator`)，每次 `yield` 一对原子索引，代表一个可以被切割的化学键。

- **详细过程**:
  - 它使用 SMARTS 查询 `[*]-;!@[*]` 来查找分子中所有的“非环单键”。
  - 遍历所有找到的化学键，并 `yield` 组成该键的两个原子的索引。
