# `docking.py` 文件详解

该脚本定义了 `DockingVina` 类，它是一个封装了分子对接软件 AutoDock Vina（具体来说，是其快速版本 QVina02）的 Python 接口。这个类的主要功能是接收一个 SMILES 分子列表，并在后台以并行方式执行分子对接模拟，最终返回每个分子的对接分数。这是“先导化合物优化”任务中，评估分子与靶点结合能力的核心工具。

---

## `DockingVina` 类

### `__init__(self, target)`

**功能**: 构造函数，根据指定的目标蛋白靶点来初始化对接任务的设置。

- **参数**:
  - `target`: 目标蛋白的名称字符串，例如 `'parp1'`, `'fa7'` 等。

- **详细过程**:
  1.  **设置对接盒子 (Docking Box)**:
      - 根据输入的 `target` 名称，从一个硬编码的字典中查找并设置对接“盒子”的中心 (`box_center`) 和大小 (`box_size`)。
      - 这个盒子定义了对接模拟发生的空间区域，通常位于蛋白的活性口袋周围。
  2.  **设置文件路径和参数**:
      - `self.vina_program`: Vina 可执行程序的路径。
      - `self.receptor_file`: 预处理好的蛋白受体 `.pdbqt` 文件的路径。
      - `self.exhaustiveness`: Vina 的一个参数，控制搜索的详尽程度。值越高，搜索越准但越慢。这里设为 1，表示进行快速搜索。
      - 其他参数如 `num_sub_proc`, `num_cpu_dock`, `timeout_dock` 等控制了并行执行的进程数、每个对接任务使用的 CPU 核心数以及超时限制。
  3.  **创建临时目录**:
      - 为了处理对接过程中产生的中间文件（如分子的 3D 结构 `.mol` 文件、`.pdbqt` 文件等），脚本会创建一个唯一的临时目录（例如 `docking/tmp/tmp0`）。
      - 这个目录会在对象被销毁时自动清理。

### `gen_3d(self, smi, ligand_mol_file)`

**功能**: 使用 Open Babel (`obabel`) 将一个 SMILES 字符串转换为一个带有 3D 坐标的 `.mol` 文件。

- **参数**:
  - `smi`: 输入的 SMILES 字符串。
  - `ligand_mol_file`: 输出的 `.mol` 文件路径。

- **过程**:
  - 通过 `subprocess` 调用 `obabel` 的命令行工具来执行转换。

### `docking(self, ...)`

**功能**: 执行单次的分子对接计算。

- **过程**:
  1.  使用 `pybel` (Open Babel 的 Python 库) 将 `.mol` 文件转换为 Vina 所需的 `.pdbqt` 格式。
  2.  构建并执行 `qvina02` 的命令行指令，指令中包含了所有必要的参数，如受体/配体文件路径、对接盒子信息、CPU 核心数等。
  3.  `subprocess.check_output` 会捕获 Vina 的标准输出。
  4.  脚本解析这个输出，提取出 Vina 计算得到的不同构象（modes）的对接亲和力（affinity）分数，并以列表形式返回。分数越低，表示结合能力越强。

### 并行处理逻辑 (`creator`, `docking_subprocess`, `predict`)

为了高效地处理一个分子列表，脚本实现了一个生产者-消费者模式的多进程并行计算框架。

- **`predict(self, smiles_list)`**:
  - **功能**: 这是外部调用的主方法，接收一个 SMILES 列表，返回一个对接分数列表。
  - **过程**:
    1.  创建一个 `multiprocessing.Queue` (`q1`) 用于任务分发，和一个 `multiprocessing.Manager.dict` (`return_dict`) 用于从子进程中收集结果。
    2.  启动一个**生产者**进程 (`proc_master`)，它调用 `creator` 方法。
    3.  启动多个（由 `self.num_sub_proc` 定义）**消费者**进程 (`procs`)，它们都执行 `docking_subprocess` 方法。
    4.  等待所有进程完成。
    5.  从 `return_dict` 中按原始索引顺序整理并返回结果。

- **`creator(self, q, data, num_sub_proc)`**:
  - **生产者**。它遍历输入的 `data` (包含索引和 SMILES 的列表)，并将每个任务 `(idx, smi)` 放入队列 `q` 中。
  - 任务分发完毕后，它会向队列中放入指定数量的 'DONE' 信号，以通知所有消费者进程任务已经结束。

- **`docking_subprocess(self, q, return_dict, sub_id=0)`**:
  - **消费者**。每个子进程都运行这个函数。
  - 它在一个无限循环中从队列 `q` 中获取任务 (`q.get()`)。
  - 如果获取到 'DONE'，则循环中断，进程结束。
  - 否则，它会执行完整的单个分子对接流程：`gen_3d` -> `docking`。
  - 它将得到的最佳对接分数（列表中的第一个值）存入共享的 `return_dict` 中，以分子在原始列表中的索引 `idx` 作为键。
  - **错误处理**: 如果 `gen_3d` 或 `docking` 步骤失败（例如，由于分子结构问题或超时），它会为该分子返回一个 `99.9` 的惩罚值。

### `__del__(self)`

- **功能**: 析构函数。当 `DockingVina` 对象被垃圾回收时，这个方法会被调用。
- **过程**:
  - `rmtree(self.temp_dir)`: 安全地删除之前创建的临时目录及其所有内容，避免留下垃圾文件。
