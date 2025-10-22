# `run.py` (Lead Optimization) 文件详解

该脚本实现了一个用于“先导化合物优化”（Lead Optimization）的完整工作流程。先导化合物优化是药物发现中的一个关键阶段，其目标是**从一个已知的活性分子（“先导化合物”）出发，通过对其化学结构的微小修饰，生成一系列新的、性质更优（例如，活性更高、毒性更低）的分子**。

此脚本使用了一种类似于 `pmo` 任务中的遗传算法策略，但其奖励函数（reward function）更为复杂，并且优化目标是多参数的。

---

## `GenMolOpt` 类

这个类封装了整个先导化合物优化的逻辑。

### `__init__(self, args)`

**功能**: 构造函数，负责初始化整个优化任务。

- **参数**:
  - `args`: 从 `argparse` 解析得到的命令行参数。

- **详细过程**:
  1.  **加载起始分子**:
      - 从 `docking/actives.csv` 文件中，根据命令行指定的 `--oracle_name`（靶点名称）和 `--start_mol_idx`（分子索引），加载一个起始分子。
      - `self.start_smiles`: 保存起始分子的 SMILES。
      - `self.start_fp`: 计算并保存起始分子的 Morgan 指纹，用于后续的相似度计算。
      - `self.start_prop`: 保存起始分子的对接分数（Docking Score, DS），这是一个衡量分子与靶点结合紧密程度的指标，**分数越低表示结合越好**。
  2.  **初始化对接预测器**:
      - `self.predictor = DockingVina(self.args.oracle_name)`: 创建一个 `DockingVina` 实例。这个对象负责调用 AutoDock Vina 软件，对给定的分子进行分子对接模拟，并预测其对接分数。这是**主要的优化目标**。
  3.  **初始化种群**:
      - `self.population = [(self.start_prop, frag) for frag in cut(self.start_smiles)]`: 将起始分子切割成片段，并用起始分子的对接分数作为这些初始片段的分数，构成遗传算法的初始种群。
  4.  **加载 GenMol 模型**:
      - `self.sampler = Sampler(self.args.model_path)`: 加载预训练的 GenMol 模型，用于后续的分子变异操作。
  5.  **设置输出文件**:
      - 定义并创建用于保存优化过程中所有生成分子的结果文件路径。

### 奖励函数 (`reward_*` 方法)

脚本定义了一个多目标的奖励函数，一个好的分子需要同时在多个维度上表现出色。

- **`reward_vina(self, smiles_list)`**:
  - 计算**对接分数**奖励。调用 Vina 预测器，返回对接分数的**负值** (`- np.array(...)`)，因为 Vina 分数越低越好，而奖励函数通常是越高越好。
- **`reward_qed(self, mols)`**:
  - 计算**类药性** (`QED`) 奖励。
- **`reward_sa(self, mols)`**:
  - 计算**合成可及性** (`SA`) 奖励。原始 SA 分数越低越好，脚本将其转换为一个 0-1 范围内的奖励值 `(10 - sa) / 9`。
- **`reward_sim(self, mols)`**:
  - 计算与**起始分子的相似度**奖励。这确保了优化过程不会偏离原始的化学空间太远。
- **`reward(self, smiles_list)`**:
  - 主奖励函数，它调用以上所有子函数，返回一个包含所有奖励值的元组 `(rv, rq, rs, rsim)`。

### 核心遗传算法逻辑

- **`attach(self, frag1, frag2)`**:
  - 与 `pmo` 任务中的同名函数功能完全相同，用于将两个片段进行化学连接（**交叉**）。
- **`update_population(self, smiles_list, prop_list)`**:
  - **选择**步骤。遍历一批新生成的分子及其多维度的属性：
  - `if rv > self.start_prop and rq >= 0.6 and rs >= 6/9 and rsim >= self.args.sim_thr:`:
    - **这是一个关键的过滤条件**。只有当一个新分子的**对接分数优于起始分子**，**并且**其 QED、SA 和相似度都满足预设的阈值时，它才被认为是“精英分子”。
  - 对于通过筛选的精英分子，将其切割成片段，并用其优异的对接分数 `rv` 更新种群。
- **`generate(self)`**:
  - **交叉和变异**步骤。
  - 从种群中随机选择两个片段进行交叉 (`attach`)。
  - **`smiles = self.sampler.mask_modification(...)`**: 对交叉得到的分子调用 GenMol 模型进行**变异**操作，引入新化学基团。
  - 返回一个新的候选分子。
- **`record(self, smiles_list, prop_list)`**:
  - 将每批生成分子的 SMILES 及其所有属性（对接分数, QED, SA, 相似度）都记录到输出的 `.csv` 文件中。

### `run(self)`

- **功能**: 主优化循环。
- **过程**:
  1.  循环 `self.args.num_iter` 次（例如 10 次）。
  2.  在每次迭代中：
     a.  调用 `self.generate()` 生成一批（`self.args.num_gen` 个，例如 100 个）新的候选分子。
     b.  调用 `self.reward()` 对这批分子进行**多目标评估**。
     c.  调用 `self.update_population()` 根据评估结果更新片段种群。
     d.  调用 `self.record()` 保存结果。
     e.  打印当前种群中最好的对接分数，以监控优化进度。
  3.  循环结束后，打印总耗时。

---

## 脚本入口 (`if __name__ == '__main__':`)

- 定义了该脚本的命令行接口，允许用户指定：
  - `-o` / `--oracle_name`: 目标蛋白靶点。
  - `-i` / `--start_mol_idx`: 使用该靶点的哪个已知活性分子作为起点。
  - `-d` / `--sim_thr`: 对起始分子的最低结构相似度要求。
  - 其他参数控制迭代次数、每轮生成数量等。
- `GenMolOpt(args).run()`: 创建 `GenMolOpt` 实例并启动优化。
