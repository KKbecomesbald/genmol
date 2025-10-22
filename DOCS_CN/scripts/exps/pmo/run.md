# `run.py` 文件详解

该脚本是执行 PMO (Prescription Molecular Optimization) 基准测试的核心启动器。它负责解析命令行参数，设置优化任务，并调用底层的 `GenMol_Optimizer` 来执行实际的、针对特定目标的分子生成和优化过程。

---

## `main()` 函数

整个脚本的逻辑都封装在 `main` 函数中。

1.  **解析命令行参数**:
    - 脚本使用 `argparse` 定义了一系列可以从命令行指定的参数，以控制优化任务的行为。
    - **`-o` / `--oracle`**: 这是最重要的参数。它允许用户从一个预定义的列表中选择一个 Oracle 函数作为本次优化的目标。例如，`python scripts/exps/pmo/run.py -o gsk3b` 将启动一个旨在生成对 `gsk3b` 靶点具有高活性分子的优化任务。
    - **`-c` / `--config`**: 指定优化器使用的超参数配置文件，默认为 `hparams.yaml`。
    - **`--max_oracle_calls`**: 设置 Oracle 函数可以被调用的最大次数。这相当于整个优化过程的“预算”，因为在实际药物发现中，评估一个分子的性质（即调用 Oracle）通常是成本最高昂的步骤。默认值为 10000 次。
    - **`--output_dir`**: 指定保存生成结果的目录。如果未指定，将默认保存在 `scripts/exps/pmo/main/genmol/results`。
    - **`--seed`**: 设置随机种子，以确保实验的可复现性。
    - 其他参数如 `--n_jobs` 和 `--freq_log` 控制并行处理和日志记录的频率。

2.  **设置路径和输出目录**:
    - 脚本会动态地确定 `main/genmol` 子目录的路径，并将其添加到 Python 的系统路径 (`sys.path`) 中。这是为了确保可以成功导入位于该目录下的 `GenMol_Optimizer`。
    - 如果输出目录不存在，脚本会自动创建它。

3.  **加载配置和初始化组件**:
    - **加载超参数**:
      - `config = yaml.safe_load(open(args.config))`: 使用 `pyyaml` 库加载指定的 `.yaml` 配置文件，其中包含了 `GenMol_Optimizer` 所需的详细超参数。
    - **初始化 Oracle**:
      - `oracle = Oracle(name=args.oracle)`: 根据命令行中 `-o` 参数指定的名称，从 `tdc` 库中实例化对应的 Oracle 函数。这个 `oracle` 对象将作为评估生成分子好坏的“裁判”。
    - **初始化优化器**:
      - `optimizer = Optimizer(args=args)`: 创建 `GenMol_Optimizer` 的实例。注意，这里传入的 `args` 是从命令行解析得到的参数，这使得优化器可以访问到如 `max_oracle_calls`、`output_dir` 等全局设置。

4.  **启动优化过程**:
    - `optimizer.optimize(oracle=oracle, config=config, seed=args.seed)`: 调用优化器的核心方法 `optimize` 来启动整个分子生成和优化循环。
      - `oracle`: 传入 Oracle 函数，用于评估分子。
      - `config`: 传入从 `.yaml` 文件加载的超参数。
      - `seed`: 传入随机种子。

5.  **计时和结束**:
    - 脚本在开始和结束时都会记录时间，并在任务完成后打印出整个过程所花费的小时数。

---

## 脚本的工作流程

总结来说，这个 `run.py` 脚本扮演了一个“指挥中心”的角色：

1.  **用户**通过命令行指定一个**优化目标**（例如 `-o qed`）。
2.  **`run.py`** 接收这个指令，并准备好相应的 **Oracle 函数**和**优化器实例**。
3.  它将 Oracle 函数和详细的运行配置一起交给 `GenMol_Optimizer`。
4.  **`GenMol_Optimizer`**（在 `main/genmol/run.py` 中定义）随后会执行一个迭代循环：
    - 使用 GenMol 模型生成一批分子。
    - 使用 Oracle 评估这些分子。
    - 根据评估结果，选择“精英”分子或片段。
    - 将这些精英片段反馈给 GenMol 模型，引导下一轮的生成。
    - 重复此过程，直到达到 `max_oracle_calls` 的预算上限。
5.  优化过程中的所有生成分子及其分数都会被记录并保存到指定的输出目录中。
