## 导出函数

### `reconcile_namelist_metgrid`

根据`metgrid.exe`的输出来更新namelist中的部分参数。

```python
def reconcile_namelist_metgrid(metgrid_path: str)
```

- `metgrid_path`：`metgrid.exe`的输出文件。

### `clear_wrf_logs`

在退出wrfrun上下文环境时清理未被处理的日志。日志的查找规则为前缀为`rsl.`的文件。

```python
def clear_wrf_logs()
```

