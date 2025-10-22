# `optimizer.py` 文件详解

该文件为分子优化任务提供了一个基础框架，主要定义了两个基类：`Oracle` 和 `BaseOptimizer`。这些类共同管理着优化过程中的分子评估、结果缓冲、日志记录和任务流程控制。

---

## `top_auc(...)` 函数

该函数在 `eval.py` 的文档中已有详细推断。它用于计算“Top-k Oracle 调用曲线下的面积”，是衡量分子优化**效率**的关键指标。

---

## `Oracle` 类

这个类是对 `tdc` 库中原始 Oracle 函数的一个封装和扩展。它不仅仅是一个评估函数，还增加了一个**分子缓冲区 (`mol_buffer`)**，用于缓存所有被评估过的分子及其分数和发现时间，并负责日志记录。

### `__init__(self, ...)`
- 初始化 Oracle，设置最大调用次数 (`max_oracle_calls`) 和日志记录频率 (`freq_log`)。
- `self.mol_buffer`: 核心属性，一个字典，用于存储评估过的分子。结构为 `{'smiles': [score, discovery_time]}`。

### `assign_evaluator(self, evaluator)`
- 将一个从 `tdc` 库实例化的、真正的评估函数（例如 `tdc.Oracle(name='gsk3b')`）赋给 `self.evaluator`。

### `log_intermediate(self, ...)`
- 在优化过程中定期被调用，用于打印中间结果。
- 它会计算当前缓冲区中分子的 Top-1, Top-10, Top-100 平均分，以及对应的 AUC 分数，并将这些信息打印到控制台，方便用户监控优化进度。

### `score_smi(self, smi)`
- **核心评估方法**。评估单个 SMILES 分子。
- **流程**:
  1.  检查是否已超出预算 (`max_oracle_calls`)。
  2.  对 SMILES 进行标准化处理。
  3.  **缓存检查**: 检查该 SMILES 是否已存在于 `mol_buffer` 中。如果存在，直接返回缓存的分数。
  4.  **调用评估器**: 如果是新分子，则调用 `self.evaluator(smi)` 来获取分数。
  5.  **存入缓冲**: 将新分子的 `[score, discovery_time]` 存入 `mol_buffer`。`discovery_time` 就是当前缓冲区的长度加一。
  6.  返回分数。

### `__call__(self, smiles_lst)`
- 使 `Oracle` 对象可以像函数一样被调用，支持评估单个 SMILES 或一个 SMILES 列表。
- 在评估过程中，它会根据 `freq_log` 的设置，周期性地调用 `log_intermediate` 来打印日志和保存中间结果。

### `finish` 属性
- 一个 `@property`，当 `len(self.mol_buffer)` 达到 `max_oracle_calls` 时返回 `True`，标志着优化过程结束。

---

## `BaseOptimizer` 类

这是一个**抽象基类**，为所有具体的分子优化器（如 `GenMol_Optimizer`）定义了一个统一的接口和公共的功能。

### `__init__(self, args=None)`
- 保存 `args` (命令行参数)。
- `self.oracle = Oracle(args=self.args)`: 每个优化器实例都包含一个 `Oracle` 类的实例，用于管理评估过程。
- 初始化一些通用的评估工具，如 `SA` (合成可及性) 分数计算器、`Diversity` (多样性) 评估器，以及一个 `MolFilter` 用于过滤掉具有不良化学子结构（如 PAINS）的分子。

### `_optimize(self, oracle, config)`
- **这是一个抽象方法 (`raise NotImplementedError`)**。任何继承 `BaseOptimizer` 的子类都**必须**重写这个方法。
- 这个方法应该包含具体的、模型特有的优化循环逻辑。

### `optimize(self, oracle, config, seed=0, ...)`
- **这是外部调用的主方法**。它是一个模板方法，定义了所有优化任务的标准流程。
- **流程**:
  1.  **设置随机种子**: 确保实验的可复现性。
  2.  `self._optimize(oracle, config)`: **调用**子类中实现的具体优化逻辑。
  3.  `self.save_result(...)`: 在优化结束后，保存最终的结果。
  4.  `self.reset()`: 重置内部的 `Oracle` 实例，为下一次可能的运行做准备。

### 其他公共方法
- `sanitize`: 清理分子列表，移除无效或重复的分子。
- `log_intermediate`, `save_result`, `sort_buffer`: 这些方法本质上是其内部 `self.oracle` 对象相应方法的快捷方式，提供了更方便的调用接口。
- `mol_buffer` 和 `finish` 属性: 同样是 `self.oracle` 对应属性的快捷方式。

通过这个基类，可以方便地实现和集成新的分子优化算法，只需继承 `BaseOptimizer` 并实现 `_optimize` 方法即可，而无需重复编写日志、结果保存、任务控制等通用代码。
