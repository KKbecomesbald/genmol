# `train.py` 文件详解

该脚本是用于训练 `GenMol` 模型的主要入口点。它使用 `hydra` 来管理复杂的配置，并利用 `PyTorch Lightning` 来组织和执行训练流程。

---

## 全局设置

在脚本的开头，进行了一些全局的配置和注册：

- **`os.environ['TOKENIZERS_PARALLELISM'] = 'false'`**: 禁用了 Hugging Face Tokenizers 库的并行处理。在某些环境中，这可以避免因 `fork` 产生的问题。
- **`omegaconf.OmegaConf.register_new_resolver(...)`**:
  - `cwd`: 注册了一个名为 `cwd` 的解析器，可以在配置文件中用 `${cwd:}` 来获取当前工作目录的路径。
  - `device_count`: 注册 `device_count`，用于在配置中获取可用的 CUDA 设备（GPU）数量。
  - `eval`: 注册 `eval`，允许在配置中执行简单的 Python 表达式。
  - `div_up`: 注册 `div_up`，用于执行向上取整的整数除法，常用于计算与批次相关的配置。

---

## `@hydra.main(...)`

这是一个装饰器，它将 `train` 函数转换成一个 `hydra` 应用程序。

- **`version_base=None`**: Hydra 的版本兼容性设置。
- **`config_path="../configs"`**: 指定了存放配置文件的目录路径。
- **`config_name="base"`**: 指定了默认使用的配置文件名 (`base.yaml`)。

这意味着当你运行 `python scripts/train.py` 时，`hydra` 会自动加载 `configs/base.yaml` 文件，并将其内容作为一个 `config` 对象传递给 `train` 函数。你还可以在命令行中轻松地覆盖这些配置，例如 `python scripts/train.py training.batch_size=32`。

---

## `train(config)` 函数

这是脚本的核心，它 orchestrates 整个训练过程。

- **参数**:
  - `config`: 一个由 `hydra` 创建的 `OmegaConf` 对象，包含了从 `yaml` 配置文件中加载的所有参数。

- **详细过程**:

  1.  **设置日志记录器 (Logger)**:
      - 检查配置中是否指定了 `wandb.name` (Weights & Biases 的实验名称)。
      - 如果指定了，就创建一个 `WandbLogger` 实例，用于将训练过程中的损失、学习率等指标记录到 Weights & Biases 平台。实验的配置也会被一并上传。

  2.  **调整词汇表大小**:
      - 检查配置中是否设置了 `use_bracket_safe`。
      - 如果为 `True`，则将模型的词汇表大小 (`config.model.vocab_size`) 加 2。这是因为 `BracketSAFE` 引入了 `<` 和 `>` 两个新的特殊 token，需要相应地调整模型输出层的大小。

  3.  **初始化模型**:
      - `model = GenMol(config)`: 创建 `GenMol` 类的实例，将完整的配置对象传递给它。

  4.  **查找最新的检查点**:
      - `ckpt_path = get_last_checkpoint(config.callback.dirpath)`: 调用辅助函数在配置指定的检查点保存目录中查找最新的 `.ckpt` 文件。如果找到了，训练将从该检查点恢复；否则，将从头开始训练。

  5.  **创建数据加载器**:
      - `train_dataloader = get_dataloader(config)`: 调用辅助函数创建用于训练的数据加载器。

  6.  **实例化 `Trainer`**:
      - `trainer = hydra.utils.instantiate(config.trainer, ...)`: `hydra` 的一个强大功能，它可以根据 `config.trainer` 部分的配置自动地实例化 `lightning.Trainer` 对象。
      - **`default_root_dir=os.getcwd()`**: 设置训练的根目录为当前工作目录。
      - **`callbacks`**: 同样使用 `hydra` 实例化配置中定义的回调函数，例如用于保存检查点的 `ModelCheckpoint`。
      - **`strategy`**: 配置分布式训练策略。这里硬编码使用了 `DDPStrategy` (Distributed Data Parallel)，并设置 `find_unused_parameters=False` 以提高性能。
      - **`logger`**: 将之前创建的 `wandb_logger` (如果存在) 传递给 `Trainer`。
      - **`enable_progress_bar`**: 启用或禁用训练进度条。

  7.  **开始训练**:
      - `trainer.fit(model, train_dataloader, ckpt_path=ckpt_path)`: 调用 `Trainer` 的 `fit` 方法，启动训练过程。
      - `model` 和 `train_dataloader` 是必需的。
      - `ckpt_path` 参数告诉 `Trainer` 从哪个检查点恢复训练。

---

## `if __name__ == '__main__':`

这是 Python 脚本的标准入口点。当你直接运行此文件时，`train()` 函数（已被 `hydra` 装饰）将被调用，从而启动整个应用程序。
