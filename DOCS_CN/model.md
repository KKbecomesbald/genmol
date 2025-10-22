# `model.py` 文件详解

该文件定义了 GenMol 模型的Lightning主模块，负责模型的构建、训练和优化过程。

## `GenMol` 类

这是项目中的核心模型类，继承自 `lightning.LightningModule`。它封装了整个模型的生命周期，包括模型的初始化、检查点的加载与保存、优化器的配置以及训练步骤的定义。

### `__init__(self, config)`

**功能**: `GenMol` 类的构造函数，用于初始化模型的所有组件。

- **参数**:
  - `config`: 一个包含所有模型和训练配置的 `OmegaConf` 对象。

- **详细过程**:
  1.  **保存超参数**: 调用 `save_hyperparameters()` 保存传入的 `config`，以便之后可以轻松地重新加载模型。
  2.  **设置 Tokenizer**:
      - 调用 `get_tokenizer()` 获取预训练的 SAFE 语言模型的 Tokenizer。
      - 保存 `mask`, `bos` (句子开头), `eos` (句子结尾) 标记的索引，这些是模型训练和数据处理中常用的特殊标记。
  3.  **设置 Backbone (骨干网络)**:
      - 使用 Hugging Face `transformers` 库中的 `BertForMaskedLM` 作为模型的基础架构。
      - `BertConfig.from_dict(dict(self.config.model))` 从配置文件中读取模型的具体参数（如层数、隐藏层大小等）来构建 BERT 模型。
  4.  **设置 MDLM (Masked Discrete Denoising Model)**:
      - 这是实现离散扩散过程的核心组件。
      - **时间分布 (`time_distribution`)**:
        - 如果配置中启用了 `antithetic_sampling`（对偶采样），则使用 `AntitheticUniformTimeDistribution`。这是一种可以减少梯度的方差、加速收敛的采样技巧。
        - 否则，使用标准的 `UniformTimeDistribution`，即在 `[0, 1]` 区间内均匀采样时间 `t`。
      - **先验分布 (`prior`)**: 使用 `DiscreteMaskedPrior`，它定义了在扩散过程的最后一步（`t=1`）时，所有非特殊标记都被 `mask` 标记替代的先验分布。
      - **噪声调度 (`noise_schedule`)**: 使用 `LogLinearExpNoiseTransform` 来控制从 `t=0` 到 `t=1` 的噪声（即 `mask` 标记）的添加速率。
      - 最后，将以上组件组合成 `MDLM` 对象。
  5.  **设置 EMA (Exponential Moving Average)**:
      - 如果配置中 `config.training.ema` 的值大于0，则为模型的骨干网络参数创建一个 `ExponentialMovingAverage` 的影子副本。EMA 可以平滑训练过程中的参数更新，通常能提高模型的最终性能和稳定性。
      - 如果值为0，则不使用 EMA。

### `on_load_checkpoint(self, checkpoint)`

**功能**: 当使用 `Lightning` 框架从一个检查点（checkpoint）恢复训练时，此回调函数被自动调用。

- **参数**:
  - `checkpoint`: 包含模型状态的字典。

- **详细过程**:
  1.  如果使用了 EMA，从检查点中加载 EMA 的状态字典 (`checkpoint['ema']`)。
  2.  调用 `fast_forward_info` 函数，从检查点中恢复训练的 `epoch` 和 `batch` 计数，确保训练可以从中断的地方无缝继续。

### `on_save_checkpoint(self, checkpoint)`

**功能**: 当 `Lightning` 框架保存一个检查点时，此回调函数被自动调用。

- **参数**:
  - `checkpoint`: 将要被保存的状态字典。

- **详细过程**:
  1.  如果使用了 EMA，将 EMA 的状态字典保存到检查点中。
  2.  调用 `clean_checkpoint` 函数，清理检查点中不必要的优化器状态，以减小检查点文件的大小。
  3.  保存数据加载器采样器（sampler）的状态，确保在恢复训练时，数据加载的随机顺序也能被恢复，从而保证训练的可复现性。

### `configure_optimizers(self)`

**功能**: 配置模型的优化器和学习率调度器（learning rate scheduler）。

- **返回值**:
  - 一个包含优化器的列表，和一个包含学习率调度器配置的列表。

- **详细过程**:
  1.  **优化器**:
      - 使用 `torch.optim.AdamW` 优化器，这是一种常用于 Transformer 模型的优化器，它在 Adam 的基础上改进了权重衰减（weight decay）的实现。
      - 优化器的学习率、betas、eps 和权重衰减等超参数都从 `config.optim` 中读取。
  2.  **学习率调度器**:
      - 使用 `hydra.utils.instantiate` 动态地从配置中创建学习率调度器。
      - 这里使用的是 `get_constant_schedule_with_warmup`，它会在训练开始时有一个预热（warmup）阶段（学习率从0线性增长到设定值），之后学习率保持不变。
      - 调度器被配置为在每一步（`'interval': 'step'`）都更新学习率。

### `on_train_start(self)`

**功能**: 在训练开始时被调用的回调函数。

- **详细过程**:
  1.  将骨干网络设置为训练模式 (`self.backbone.train()`)。
  2.  如果使用了 EMA，将 EMA 的影子参数移动到正确的设备（如 GPU）上。

### `optimizer_step(self, *args, **kwargs)`

**功能**: 自定义优化器的更新步骤。

- **详细过程**:
  1.  调用父类的 `optimizer_step` 来执行标准的梯度更新。
  2.  如果使用了 EMA，在梯度更新之后，调用 `self.ema.update()` 来更新 EMA 的影子参数。

### `forward(self, x, attention_mask=None)`

**功能**: 定义模型的前向传播逻辑。

- **参数**:
  - `x`: 输入的 token ID 序列。
  - `attention_mask`: 注意力掩码，用于告诉模型哪些 token 是 padding，不需要关注。

- **返回值**:
  - 模型输出的 `logits`，即在词汇表上每个位置的预测分数。

- **详细过程**:
  - 使用 `torch.amp.autocast` 以 float32 精度执行模型的前向传播，以保证数值稳定性，即使在混合精度训练下也是如此。
  - 调用 `self.backbone(x, attention_mask)['logits']` 获取 BERT 模型的输出。

### `training_step(self, batch, batch_idx)`

**功能**: 定义单个训练步骤的逻辑，这是模型训练的核心。

- **参数**:
  - `batch`: 从数据加载器中获取的一个批次的数据，包含 `input_ids` 和 `attention_mask`。
  - `batch_idx`: 当前批次的索引。

- **返回值**:
  - 计算出的损失（loss）张量。

- **详细过程**:
  1.  **准备数据**: 从 `batch` 中解包出 `input_ids` 和 `attention_mask`。
  2.  **采样时间 `t`**: 调用 `self.mdlm.sample_time()` 为批次中的每个样本采样一个时间步 `t`。
  3.  **前向扩散过程**: 调用 `self.mdlm.forward_process(input_ids, t)`。这个过程根据时间 `t`，在原始的 `input_ids` 中引入一定比例的 `mask` 标记，得到加噪后的序列 `xt`。
  4.  **模型前向传播**: 将加噪后的序列 `xt` 和 `attention_mask` 传入模型，得到 `logits`。
  5.  **计算损失**:
      - 调用 `self.mdlm.loss()` 计算损失。这个损失函数的目标是让模型学会从 `xt` 恢复出原始的 `input_ids`。
      - `mask=attention_mask` 确保 padding token 不会被计入损失。
      - 如果 `config.training.global_mean_loss` 为 `True`，则计算全局平均损失，否则计算批次内的平均损失。
  6.  **记录日志**: 使用 `self.log()` 记录训练损失 (`train_loss`)，以便在 TensorBoard 或其他日志工具中查看。
  7.  **返回损失**: 返回计算出的 `loss`，Lightning 框架会自动处理反向传播和梯度更新。
