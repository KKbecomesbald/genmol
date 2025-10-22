# `run.py` (GenMol Optimizer) 文件详解

该脚本定义了 `GenMol_Optimizer` 和 `GenMolOpt` 类，它们共同实现了一个基于遗传算法思想的、用于目标导向分子优化的核心引擎。这个引擎由上层的 `scripts/exps/pmo/run.py` 脚本调用。

---

## `GenMol_Optimizer` 类

这个类继承自 `BaseOptimizer`，作为一个适配器（Adapter），将上层 `run.py` 脚本的调用格式与 `GenMolOpt` 类的实际优化逻辑连接起来。

### `__init__(self, args=None)`
- **功能**: 构造函数。
- **过程**:
  - 调用父类的构造函数。
  - 设置 `self.model_name = 'GenMol'`。
  - 从 `args` 中获取并保存 Oracle 的名称 (`self.oracle_name`)。

### `_optimize(self, oracle, config)`
- **功能**: 这是 `BaseOptimizer` 要求实现的抽象方法，是优化过程的入口。
- **参数**:
  - `oracle`: 从 `tdc` 库实例化的 Oracle 函数。
  - `config`: 从 `hparams.yaml` 文件加载的超参数字典。
- **过程**:
  1.  `self.oracle.assign_evaluator(oracle)`: 将传入的 `oracle` 对象赋给优化器内部的评估器。
  2.  将 `config` 字典转换为 `EasyDict` 对象，使其可以通过属性（如 `config.seed`）而非键（`config['seed']`）来访问，以方便使用。
  3.  将命令行传入的 `seed` 和 `oracle_name` 添加到 `config` 对象中。
  4.  创建 `GenMolOpt` 的实例，并将 `config` 和 `oracle` 对象传递给它。
  5.  调用 `GenMolOpt` 实例的 `run()` 方法，启动核心优化循环。

---

## `GenMolOpt` 类

这个类是实际执行分子优化的工作马。它实现了一种演化策略，维护一个高质量片段的“种群”（population），并通过组合、变异（由 GenMol 模型执行）和选择来不断生成新的、更好的分子。

### `__init__(self, args, oracle)`
- **功能**: `GenMolOpt` 的构造函数，负责初始化优化过程所需的一切。
- **过程**:
  1.  **调整超参数**: 根据 Oracle 的名称，动态调整所生成分子的最小和最大尺寸限制 (`min_mol_size`, `max_mol_size`)。这是一种启发式规则，旨在为不同的优化任务设定合理的分子大小范围。
  2.  **保存核心组件**: 保存 `args` (配置) 和 `oracle` (评估函数)。
  3.  **加载 GenMol 模型**: `self.sampler = Sampler(args.model_path)`，加载预训练好的 GenMol 模型，用于后续的分子修饰（变异）步骤。
  4.  **初始化种群**: 调用 `self.set_initial_population()`。
  5.  **设置输出文件**: 定义结果文件的保存路径，例如 `main/genmol/results/gsk3b_1.csv`。

### `set_initial_population(self)`
- **功能**: 创建初始的片段种群。
- **过程**:
  1.  从 `scripts/exps/pmo/vocab/` 目录加载与当前 `oracle_name` 对应的片段词汇表 `.csv` 文件。这个文件是由 `get_vocab.py` 预先生成的。
  2.  选择文件中分数最高的 `args.population_size` 个片段。
  3.  将这些片段及其分数存储在 `self.population` 列表中，作为遗传算法的初始种群。

### `attach(self, frag1, frag2)`
- **功能**: 使用化学反应规则将两个片段连接在一起。
- **过程**:
  - 定义一个 SMARTS 反应，表示将两个带有连接点 `(*)` 的片段连接成一个分子。
  - 使用 RDKit 的 `RunReactants` 来执行这个反应，并随机返回一个可能的产物。

### `update_population(self, smiles, prop)`
- **功能**: 这是遗传算法中的“选择”步骤。根据新生成分子的评估分数来更新种群。
- **过程**:
  1.  检查新分子的分数 `prop` 是否高于当前种群中最差的分数 (`self.population[-1][0]`)。
  2.  如果更高，则：
     a.  使用 `cut()` 函数将这个高分 `smiles` 分子切割成新的片段。
     b.  将这些新发现的、且不在现有种群中的片段，连同它们来源分子的高分 `prop`，一起加入到种群中。
     c.  对种群按分数重新排序，并截断，保持种群大小不变 (`args.population_size`)。
  - 通过这种方式，高质量的片段得以在种群中保留和繁殖。

### `generate(self)`
- **功能**: 这是遗传算法中的“交叉”和“变异”步骤，用于生成一个新的候选分子。
- **过程**:
  1.  **交叉 (Crossover)**:
      - `random.sample(...)`: 从当前种群中随机选择两个片段 `frag1` 和 `frag2`。
      - `self.attach(frag1, frag2)`: 将它们连接成一个新的 SMILES 字符串。
  2.  **变异 (Mutation)**:
      - `if self.iter > self.args.warmup:`: 在“热身”阶段之后，对交叉生成的分子进行变异。
      - `smiles = self.sampler.mask_modification(smiles, ...)`: **核心步骤**。调用 GenMol 模型的 `mask_modification` 方法。这个方法会随机地 mask 并重新生成分子中的一部分，从而引入新颖的化学结构。这相当于一个由深度学习模型引导的、智能的变异操作。
  3.  **大小过滤**: 确保最终生成的分子符合预设的大小限制。
  4.  返回一个有效的候选分子 `smiles`。

### `record(self, smiles, prop)`
- **功能**: 将每个生成的分子及其 Oracle 分数实时记录到输出的 `.csv` 文件中。

### `run(self)`
- **功能**: 执行主优化循环。
- **过程**:
  1.  循环执行（最多 30000 次）：
     a.  调用 `self.generate()` 生成一个新分子。
     b.  调用 `self.oracle(smiles)` 评估新分子，获得分数 `prop`。
     c.  调用 `self.update_population(smiles, prop)` 更新种群。
     d.  调用 `self.record(smiles, prop)` 记录结果。
  2.  `if self.oracle.finish:`: `tdc` 的某些 Oracle（如“rediscovery”任务）在找到目标分子后会将 `finish` 标志设为 `True`。如果任务完成，则提前结束循环。
  3.  循环结束后，打印总耗时。
