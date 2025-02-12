## 导出方法

### `extension_postprocess`

扩展模块后处理方法。该方法可供扩展模块调用，以保存扩展模块的输出文件。

```python
def extension_postprocess(output_dir: str,
                          extension_id: str,
                          outputs: list[str] | None = None)
```

- `output_dir`：需要保存的输出文件所在目录的路径。
- `extension_id`：用于标识输出文件所属扩展的唯一标识符。输出文件将被该方法保存到`{output_path}/{extension_id}`下，`output_path`的值将从`WRFRUNConfig`中获取。
- `outputs`：文件名列表。其中所指定的如果存在，则被视为需要保存的输出文件；如果不存在，则会打印警告信息；其余不在该列表中的文件则不会被保存。若为`None`，则视为保存`output_dir`下的所有数据。