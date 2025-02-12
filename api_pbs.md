## 导出函数

### `prepare_pbs_script`

依照用户配置准备用于提交到PBS作业系统的bash脚本。

```python
def prepare_pbs_script(main_file_path: str)
```

- `main_file_path`：Python主文件的绝对路径。

### `get_core_num`

获得PBS的配置核数。

```python
def get_core_num() -> int
```

- `return`：PBS分配的CPU核数。

### `in_pbs`

检测是否位于PBS作业环境内。

```python
def in_pbs() -> bool
```

- `return`：`True`或`False`