# `sampler.py` 文件详解

该文件定义了用于从训练好的 `GenMol` 模型中生成分子的 `Sampler` 类。它封装了所有与分子生成相关的任务，包括从头生成、片段链接、片段补全和分子修饰等。

---

## `load_model_from_path(path)`

**功能**: 这是一个辅助函数，用于从给定的检查点路径加载 `GenMol` 模型。

- **参数**:
  - `path`: 模型的 `.ckpt` 检查点文件路径。

- **返回值**:
  - 一个加载了权重并处于评估模式的 `GenMol` 模型实例。

- **详细过程**:
  1.  调用 `GenMol.load_from_checkpoint(path)` 从检查点文件加载模型。
  2.  将模型的骨干网络设置为评估模式 (`model.backbone.eval()`)，这会关闭 dropout 等只在训练时使用的层。
  3.  如果模型使用了 EMA (Exponential Moving Average)，则将 EMA 的影子参数加载到模型的实际参数中。这通常能带来更好的生成效果，因为 EMA 参数更平滑、稳定。

---

## `Sampler` 类

这个类是所有分子生成功能的核心。它在初始化时加载一个训练好的模型，并提供多种方法来执行不同的生成任务。

### `__init__(self, path)`

**功能**: `Sampler` 类的构造函数。

- **参数**:
  - `path`: 训练好的 `GenMol` 模型的检查点路径。

- **详细过程**:
  1.  调用 `load_model_from_path` 加载模型。
  2.  初始化 `Slicer` 对象，用于分子片段化。
  3.  获取一些常用特殊标记的索引，如 `.` (点)、`pad` (填充) 等。
  4.  获取模型中的 `mdlm` (Masked Discrete Denoising Model) 组件，并将其移动到正确的设备（如 GPU）上，以便进行快速计算。

### `@torch.no_grad()`
### `generate(self, x, softmax_temp=1.2, randomness=2, fix=True, gamma=0, w=2)`

**功能**: 这是核心的生成函数，它实现了从一个给定的输入序列 `x` (通常包含 `mask` 标记) 通过多步去噪（denoising）过程生成分子的逻辑。

- **参数**:
  - `x`: 输入的 token ID 张量，形状为 `(batch_size, sequence_length)`。
  - `softmax_temp` (温度系数): 控制采样过程的随机性。较高的温度会产生更多样化但可能不稳定的分子；较低的温度则更倾向于生成模型最确信的分子。
  - `randomness`: 另一个控制随机性的参数。
  - `fix` (布尔值): 是否在将 SAFE 字符串转换为 SMILES 时尝试修复化学结构错误。
  - `gamma`: (分子上下文引导参数) 在引导采样中，需要被 mask 的上下文 token 的比例 (e.g., 0.1 表示 mask 10% 的上下文 token)。
  - `w`: (分子上下文引导参数) 分子上下文引导的权重。

- **返回值**:
  - 一个包含生成分子 SMILES 字符串的列表。

- **详细过程**:
  1.  **确定去噪步数**: 调用 `self.mdlm.get_num_steps_confidence(x)` 根据输入序列中 `mask` 标记的比例动态确定去噪的步数。
  2.  **迭代去噪**: 循环 `num_steps` 次，每一步都执行以下操作：
      a. **获取 Logits**: 将当前的序列 `x` 输入模型，得到预测的 `logits`。
      b. **(可选) 分子上下文引导 (Molecular Context Guidance)**:
          - 如果 `gamma` 和 `w` 不为零，则执行引导采样。
          - 创建一个 `x` 的副本 `x_poor`，并随机地 mask 掉其中 `gamma` 比例的已知片段 (上下文) token。
          - 将 `x_poor` 输入模型得到 `logits_poor`。
          - 最终的 `logits` 通过 `w * logits + (1 - w) * logits_poor` 进行加权组合。这个过程会引导模型生成与给定上下文更相关的结构。
      c. **步进采样**: 调用 `self.mdlm.step_confidence()`，根据 `logits`、当前步数 `i` 和随机性参数，对序列 `x` 中的 `mask` 标记进行采样和替换，完成一步去噪。
  3.  **解码和后处理**:
      a. **解码**: 去噪完成后，使用 `tokenizer` 将 token ID 序列解码为 SAFE 字符串。
      b. **转换为 SMILES**: 调用 `safe_to_smiles` 将 SAFE 字符串转换为化学家更熟悉的 SMILES 字符串。如果模型训练时使用了 `bracket_safe`，会先进行转换。
      c. **清理**: 对生成的 SMILES 进行清理，例如，如果生成了多个由 `.` 分隔的分子，只保留其中最长的那个。

### `_insert_mask(self, x, num_samples, min_add_len=18)`

**功能**: 一个内部辅助函数，用于在给定的序列 `x` 中插入大量的 `mask` 标记，为生成过程准备输入。

- **参数**:
  - `x`: 包含一个样本的输入序列。
  - `num_samples`: 需要生成的样本数量。
  - `min_add_len`: 至少要添加的 `mask` 标记的数量。

- **返回值**:
  - 一个形状为 `(num_samples, padded_length)` 的张量，其中包含了多个准备好用于生成的、带有 `mask` 的序列。

- **详细过程**:
  1.  从预先计算好的序列长度分布 (`len.pk`) 中随机选择一个目标长度。
  2.  对于每个要生成的样本，计算需要添加的 `mask` 数量。
  3.  在输入序列 `x` 的 `eos` 标记前插入计算出的 `mask` 数量。
  4.  将所有生成的序列用 `pad` 标记填充到相同的长度，并将它们堆叠成一个批次张量。

### `@torch.no_grad()`
### `de_novo_generation(self, num_samples=1, softmax_temp=0.8, randomness=0.5)`

**功能**: 执行“从头生成”，即在没有任何初始片段的情况下生成全新的分子。

- **参数**:
  - `num_samples`: 要生成的分子数量。
  - `softmax_temp`, `randomness`: 控制生成过程随机性的参数。

- **返回值**:
  - 生成分子的 SMILES 字符串列表。

- **详细过程**:
  1.  创建一个只包含 `bos` 和 `eos` 标记的初始序列。
  2.  调用 `_insert_mask` 在这个初始序列中插入大量的 `mask` 标记，创建 `num_samples` 个输入样本。
  3.  将准备好的输入传递给核心的 `generate` 函数来完成生成。

### `fragment_linking_onestep(self, fragment, ...)`
### `fragment_linking(self, fragment, ...)`

**功能**: 执行“片段链接”。给定一个包含两个由 `.` 连接的片段的 SMILES 字符串 (例如 `"c1ccccc1.CCN"`), 生成一个将这两个片段连接起来的完整分子。
- `fragment_linking_onestep` 处理两个片段在一起的情况。
- `fragment_linking` 处理两个片段分开的情况，分别对它们进行补全，然后尝试将结果混合。

- **详细过程**:
  1.  将输入的片段 SMILES 编码为 SAFE 字符串。
  2.  创建一个包含编码后片段和 `.` 的初始序列。
  3.  调用 `_insert_mask` 在序列中插入 `mask` 标记作为链接桥梁。
  4.  调用 `generate` 函数生成完整的分子。
  5.  调用 `filter_by_substructure` 过滤掉那些没有成功包含原始片段的生成结果。

### `fragment_completion(self, fragment, ...)`

**功能**: 执行“片段补全”。给定一个带有连接点 `(*)` 的片段 (例如 `"c1ccccc1C(*)=O"`), 在连接点处补全分子。如果输入的片段没有 `*`，则将其视为一个核心骨架，在其周围生长新的结构。

- **详细过程**:
  1.  (可选) 如果片段中没有 `*`，则自动识别出可能的连接点。
  2.  将片段编码为 SAFE 字符串。
  3.  调用 `_insert_mask` 在序列末尾添加 `mask` 标记。
  4.  调用 `generate` 函数来补全结构。
  5.  (可选) 使用 `filter_by_substructure` 确保生成结果包含原始片段。

### `mask_modification(self, smiles, ...)`
### `addmask(self, smiles, ...)`
### `remask(self, smiles, ...)`

**功能**: 执行分子的“修饰”或“优化”。给定一个已有的分子，通过添加或替换其中的片段来生成新的、结构相似的分子。

- **`mask_modification`**: 主入口函数，根据输入分子的长度决定是调用 `addmask` (如果太短) 还是 `remask`。
- **`addmask`**: 通过调用 `fragment_completion` 在分子末尾添加 `mask` 来扩展分子。
- **`remask`**:
    1.  将输入分子编码为 SAFE 序列。
    2.  随机选择序列中的一个片段 (由 `.` 分隔)。
    3.  将该片段替换为一组随机数量的 `mask` 标记。
    4.  调用 `generate` 函数在被 mask 的位置重新生成新的片段，从而实现对原始分子的定点修饰。
