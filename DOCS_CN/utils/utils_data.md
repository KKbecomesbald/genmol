# `utils_data.py` 文件详解

该文件包含了一系列用于数据加载和预处理的辅助函数和类，是连接原始数据和模型训练的桥梁。

---

## `get_last_checkpoint(save_dir)`

**功能**: 在指定的目录中查找最新的模型检查点（checkpoint）文件。

- **参数**:
  - `save_dir`: 存放检查点文件的目录路径。

- **返回值**:
  - 最新检查点文件的完整路径。如果目录不存在或为空，则返回 `None`。

- **详细过程**:
  1.  检查 `save_dir` 目录是否存在。
  2.  列出目录下的所有文件名。
  3.  通过 `sorted` 函数对文件名进行排序。排序的 `key` 是一个 lambda 函数 `lambda x: int(x[:-5])`，它假设文件名是以 epoch 或 step 编号命名并以 `.ckpt` 结尾（例如 `1000.ckpt`），因此它会去除最后5个字符（`.ckpt`）并将剩余部分转换为整数进行排序。
  4.  返回排序后的最后一个文件名（即编号最大的文件）的完整路径。

---

## `get_tokenizer()`

**功能**: 获取并配置用于 SAFE 字符串的 Tokenizer。

- **返回值**:
  - 一个配置好的 `SAFETokenizer` 实例。

- **详细过程**:
  1.  从 Hugging Face Hub (`datamol-io/safe-gpt`) 加载预训练好的 `SAFETokenizer`。
  2.  调用 `tk.add_tokens(['<', '>'])` 向 Tokenizer 的词汇表中添加两个新的特殊 token：`<` 和 `>`。这是为了让 Tokenizer 能够正确处理 `BracketSAFE` 格式中的尖括号，而不会将它们视为未知 token。

---

## `Collator` 类

这个类是一个数据整理器（collator），用于在创建数据批次（batch）时对样本进行动态处理。它通常作为 `torch.utils.data.DataLoader` 的 `collate_fn` 参数。

### `__init__(self, config)`

**功能**: `Collator` 类的构造函数。

- **参数**:
  - `config`: 包含模型和训练配置的对象。

- **详细过程**:
  1.  调用 `get_tokenizer()` 获取 Tokenizer。
  2.  从配置中读取模型的最大序列长度 (`max_position_embeddings`)。
  3.  从配置中检查是否需要使用 `BracketSAFE` (`use_bracket_safe`)。

### `__call__(self, examples)`

**功能**: 当 `DataLoader` 从数据集中取出一组样本（examples）来构建一个批次时，此方法被调用。

- **参数**:
  - `examples`: 一个样本列表，其中每个样本是一个字典，例如 `{'input': 'SAFE_STRING'}`。

- **返回值**:
  - 一个准备好输入模型的批次字典，包含 `input_ids` 和 `attention_mask` 等张量。

- **详细过程**:
  1.  **（可选）转换为 `BracketSAFE`**: 如果 `self.use_bracket_safe` 为 `True`，则遍历所有样本，并使用 `safe2bracketsafe` 函数将它们的 `input` (标准 SAFE 字符串) 转换为 `BracketSAFE` 格式。
  2.  **Tokenization**:
      - 将所有样本的 `input` 字符串收集到一个列表中。
      - 调用 `self.tokenizer` 对整个列表进行批次编码。
      - `padding=True`: 将批次内的所有序列填充到相同的长度。
      - `truncation=True`: 将超出 `max_length` 的序列截断。
      - `return_tensors='pt'`: 返回 PyTorch 张量。
  3.  **清理**: 删除 `token_type_ids`，因为 BERT 类的模型在非句子对任务中通常不需要它。
  4.  返回处理好的 `batch`。

---

## `UserDataset` 类

这个类是一个自定义的数据集，用于加载用户提供的本地数据文件。它继承自 `datasets.Dataset`。

### `__init__(self, data_path)`

- **参数**:
  - `data_path`: 包含 SAFE 字符串的文本文件路径，每行一个字符串。

### `__len__(self)`

- **返回值**: 数据集中的样本总数。

### `__getitem__(self, indices)`

- **功能**: 根据索引获取一个或多个样本。

---

## `get_dataloader(config)`

**功能**: 这是一个工厂函数，根据配置创建并返回一个 `DataLoader`。

- **参数**:
  - `config`: 包含数据和加载器配置的对象。

- **返回值**:
  - 一个配置好的 `torch.utils.data.DataLoader` 实例。

- **详细过程**:
  1.  **判断数据源**:
      - 如果 `config.data` 的值是 `'safe'`，则从 Hugging Face Hub 加载 `datamol-io/safe-gpt` 数据集。这里使用了 `streaming=True`，这意味着数据会以流式方式加载，而不是一次性下载到本地，非常适合处理大规模数据集。
      - 否则，它假定 `config.data` 是一个本地文件路径，并使用 `UserDataset` 来加载它。
  2.  **创建 DataLoader**:
      - 使用 `torch.utils.data.DataLoader` 将数据集包装起来。
      - `batch_size`: 批次大小。
      - `collate_fn`: 使用上面定义的 `Collator` 实例来处理每个批次。
      - `num_workers`: 使用多少个子进程来加载数据。
      - `pin_memory`: 是否将数据加载到 CUDA 的固定内存中，这可以加快数据从 CPU 到 GPU 的传输速度。
      - `shuffle`: 是否在每个 epoch 开始时打乱数据顺序（流式数据集不需要打乱）。
      - `persistent_workers`: 是否在 epoch 结束后保持数据加载进程的存活，以减少启动开销。
