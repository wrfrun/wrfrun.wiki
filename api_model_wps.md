## 导出函数

### `get_metgrid_levels`

读取`metgrid.exe`输出的结果中的相关参数，用于更新namelist配置。

```python
def get_metgrid_levels(nc_file: str) -> dict[str, int]
```

- `nc_file`：`metgrid.exe`输出的文件。
- `return`：Python字典，其中包含三个键：`["num_metgrid_levels", "num_land_cat", "num_metgrid_soil_levels"]`。

### `get_wif_dir`

获取`ungrib.exe`的输出目录路径。

```python
def get_wif_dir() -> str
```

- `return`：返回`ungrib.exe`的输出目录路径。

### `get_wif_prefix`

获取当前namelist配置中`ungrib.exe`的输出前缀，该前缀是不带有路径的前缀。

```python
def get_wif_prefix() -> str
```

- `return`：当前namelist配置中`ungrib.exe`的输出前缀。

### `set_wif_prefix`

设置`ungrib.exe`的输出前缀。

```python
def set_wif_prefix(prefix: str)
```

- `prefix`：新的输出文件前缀。

### `get_fg_names`

获取当前namelist配置中`metgrid.exe`的输入文件的前缀，该前缀是不带有路径的前缀。

```python
def get_fg_names() -> list[str]
```

- `return`：Python列表，其中包含多个前缀值。

### `set_fg_names`

设置`metgrid.exe`的输入文件的前缀。

```python
def set_fg_names(fg_names: list[str])
```

- `fg_names`：Python列表，可以设置任意的前缀。

### `clear_wps_logs`

在退出wrfrun上下文环境时清理未被处理的日志。日志的查找规则为后缀为`.log`的文件。

```python
def clear_wps_logs()
```

