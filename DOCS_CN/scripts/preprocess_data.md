# `preprocess_data.py` 文件详解

该脚本是一个简单但重要的数据预处理工具，其唯一的功能是将一个包含 SMILES 字符串的文本文件转换为一个包含 SAFE 字符串的文本文件。这是在训练 GenMol 模型之前，准备自定义数据集所必需的步骤。

---

## 脚本逻辑详解

脚本的执行流程非常直接，主要分为以下几个步骤：

1.  **解析命令行参数**:
    - 脚本使用 `argparse` 模块来接收两个命令行的位置参数：
      - **`input_path`**: 输入文件的路径。这个文件应该是一个纯文本文件，每行包含一个分子的 SMILES 字符串。
      - **`data_path`**: 输出文件的路径。脚本将把转换后的 SAFE 字符串写入这个文件。

2.  **读取输入的 SMILES 文件**:
    - `with open(args.input_path) as f: ...`: 打开 `input_path` 指定的文件。
    - `smiles_list = f.readlines()`: 读取文件中的所有行，并将它们存储在一个名为 `smiles_list` 的列表中。列表中的每个元素都是一个以换行符 `\n` 结尾的 SMILES 字符串。

3.  **SMILES 到 SAFE 的转换**:
    - `safe_list = []`: 初始化一个空列表，用于存储转换后的 SAFE 字符串。
    - 循环遍历 `smiles_list` 中的每一个 `smiles` 字符串：
      - `sf.SAFEConverter(ignore_stereo=True)`: 创建一个 `SAFEConverter` 的实例。`ignore_stereo=True` 参数意味着在转换过程中将忽略分子的立体化学信息（如手性中心），这在某些应用中可以简化问题。
      - `.encoder(smiles, allow_empty=True)`: 调用 `encoder` 方法将当前的 `smiles` 字符串转换为 SAFE 格式。`allow_empty=True` 允许在输入无效时生成一个空的 SAFE 字符串，而不是抛出错误。
      - `safe_list.append(safe_str + '\n')`: 将转换得到的 `safe_str` 字符串加上一个换行符，然后添加到 `safe_list` 中。

4.  **写入输出的 SAFE 文件**:
    - `with open(args.data_path, 'w') as f: ...`: 以写入模式 (`'w'`) 打开 `data_path` 指定的文件。如果文件已存在，其内容将被覆盖。
    - `f.writelines(safe_list)`: 将 `safe_list` 中的所有 SAFE 字符串（已包含换行符）一次性写入到输出文件中。

---

## 如何使用

正如 `README.md` 中所指出的，你可以通过以下命令来运行这个脚本：

```bash
python scripts/preprocess_data.py ${input_path} ${data_path}
```

- 将 `${input_path}` 替换为你的 SMILES 数据文件路径。
- 将 `${data_path}` 替换为你希望保存 SAFE 数据的文件路径。

执行完毕后，`${data_path}` 文件就可以在 `configs/base.yaml` 中被引用，作为 `UserDataset` 的输入来训练模型了。
