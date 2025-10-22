# GenMol: 一款基于离散扩散的药物发现通用模型 | 中文文档

本项目是论文 [GenMol: A Drug Discovery Generalist with Discrete Diffusion](https://arxiv.org/abs/2501.06158) (ICML 2025) 的官方代码库的中文文档。

## 项目概述

GenMol 是一款用于统一且多功能分子生成的模型。它通过构建一个能够生成 SAFE 分子序列的掩码离散扩散（masked discrete diffusion）模型来实现这一目标。本项目代码库包含了复现论文中所有实验所需的数据、脚本和核心模型代码。

本文档旨在为中文使用者提供一份详尽的代码解析，帮助理解项目的内部工作原理。

## 文件结构与代码详解

以下是本项目主要代码文件的文档链接。文档的组织结构与项目源代码的目录结构保持一致。

### 核心模型 (`src/genmol`)

这部分代码定义了 GenMol 模型的核心架构和功能。

-   **模型核心**: [`src/genmol/model.py`](./model.md)
    -   定义了 `GenMol` Lightning 模块，负责模型的构建、训练和优化过程。
-   **分子采样器**: [`src/genmol/sampler.py`](./sampler.md)
    -   定义了 `Sampler` 类，封装了所有分子生成任务，如从头生成、片段链接和分子修饰。

---

### 工具函数 (`src/genmol/utils`)

这部分代码提供了一系列在模型训练和数据处理中使用的辅助函数。

-   **EMA (指数移动平均)**: [`src/genmol/utils/ema.py`](./utils/ema.md)
    -   实现了 `ExponentialMovingAverage`，一种用于平滑训练过程、提升模型性能的常用技巧。
-   **MoCo 工具**: [`src/genmol/utils/utils_moco.py`](./utils/utils_moco.md)
    -   实现了 `AntitheticUniformTimeDistribution`，一种用于改进扩散模型时间步 `t` 采样的方差缩减技术。
-   **BracketSAFE 转换器**: [`src/genmol/utils/bracket_safe_converter.py`](./utils/bracket_safe_converter.md)
    -   定义了 `BracketSAFEConverter`，用于处理一种扩展的 SAFE 分子表示法，并提供与标准 SAFE 格式的互转功能。
-   **数据处理工具**: [`src/genmol/utils/utils_data.py`](./utils/utils_data.md)
    -   包含数据加载 (`get_dataloader`)、数据整理 (`Collator`) 和 Tokenizer 获取 (`get_tokenizer`) 等关键功能。
-   **化学工具**: [`src/genmol/utils/utils_chem.py`](./utils/utils_chem.md)
    -   提供一系列化学信息学相关的辅助函数，如分子过滤、片段化和 SAFE 到 SMILES 的转换。
-   **存档工具**: [`src/genmol/utils/utils_save.py`](./utils/utils_save.md)
    -   提供了用于修正 PyTorch Lightning 检查点（checkpoint）的辅助函数，以确保在使用梯度累积时训练能被精确恢复。

---

### 脚本 (`scripts`)

这部分是用于执行训练、数据预处理和各项实验的可执行脚本。

#### 主要脚本

-   **模型训练**: [`scripts/train.py`](./scripts/train.md)
    -   项目的主训练脚本，使用 Hydra 进行配置管理，调用 Lightning `Trainer` 执行训练流程。
-   **数据预处理**: [`scripts/preprocess_data.py`](./scripts/preprocess_data.md)
    -   用于将用户自定义的 SMILES 数据集转换为模型所需的 SAFE 格式。

#### 实验脚本 (`scripts/exps`)

-   **从头生成**: [`scripts/exps/denovo.py`](./scripts/exps/denovo.md)
    -   执行无约束的分子生成任务，并对其结果进行全面的评估（有效性、独特性、多样性、质量）。
-   **基于片段的生成**: [`scripts/exps/frag.py`](./scripts/exps/frag.md)
    -   执行一系列基于片段的约束生成任务，如片段链接、基序扩展和骨架修饰，并进行评估。

-   **PMO 基准测试**: `scripts/exps/pmo`
    -   **词汇表构建**: [`get_vocab.py`](./scripts/exps/pmo/get_vocab.md)
    -   **任务启动器**: [`run.py`](./scripts/exps/pmo/run.md)
    -   **核心优化器**: [`main/genmol/run.py`](./scripts/exps/pmo/main/genmol/run.md)
    -   **结果评估**: [`eval.py`](./scripts/exps/pmo/eval.md)

-   **先导化合物优化**: `scripts/exps/lead`
    -   **任务启动与核心逻辑**: [`run.py`](./scripts/exps/lead/run.md)
    -   **结果评估**: [`eval.py`](./scripts/exps/lead/eval.md)
