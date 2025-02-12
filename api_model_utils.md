## 导出函数

### `register_custom_files`

注册用于模式运行的自定义文件，在模式运行到对应的部分时，这些文件会被[model_preprocess](#model_preprocess)复制到对应的工作路径下用于模式的运行。

```python
def register_custom_files(file_path: str | list[str],
                          exec_name: str)
```

- `file_path`：文件路径或文件路径列表。
- `exec_name`：对应的模式部分的名称，有效的字符串包括：`["geogrid", "ungrib", "metgrid", "real", "wrf", "dfi"]`。

### `model_preprocess`

调用模式的接口前的预处理工作函数。该函数能够复制[register_custom_files](#register_custom_files)注册的自定义文件到对应的工作路径下。

```python
def model_preprocess(exec_name: str,
                     work_path: str)
```

- `exec_name`：对应的模式部分的名称，有效的字符串包括：`["geogrid", "ungrib", "metgrid", "real", "wrf", "dfi"]`。
- `work_path`：工作路径。

### `model_postprocess`

调用模式的接口后的后处理工作函数。该函数能将指定(类型)的文件作为输出结果保存到保存路径下。

```python
def model_postprocess(output_dir: str,
                      save_path: str,
                      startswith: None | str | list[str] = None,
                      endswith: None | str | list[str] = None,
                      outputs: None | str | list[str] = None,
                      copy_only: bool = True)
```

- `output_dir`：用于寻找输出文件的模式输出路径。
- `save_path`：用于保存文件的保存路径。
- `startswith`：用于匹配特定前缀文件的前缀字符串。若为`None`，则不使用前缀进行匹配。
- `endswith`：用于匹配特定后缀文件的后缀字符串。若为`None`，则不使用后缀进行匹配。
- `outputs`：文件名或文件名列表。`outputs`指定的文件将被认为是需要保存的输出文件。
- `copy_only`：是否仅复制文件。若为`False`，改用`move`来移动文件。

需要注意的是，`startswith`，`endswith`和`outputs`这三个参数是互补的。例如，若`startswith`和`endswith`均不为`None`，则所有满足前缀或者后缀条件的文件均会被保存。`model_postprocess`会对文件去重，因此不必担心会重复保存同一个文件。

