## 导出函数

### `exec_geogrid`

调用`geogrid.exe`的底层接口。

```python
def exec_geogrid(core_num: int | None = None)
```

- `core_num`：使用的CPU核心数。若不为`None`，则使用`mpirun`运行`geogrid.exe`。

### `exec_ungrib`

调用`ungrib.exe`的底层接口。

```python
def exec_ungrib(grib_dir_path: str)
```

- `grib_dir_path`：存放GRIB输入数据的目录路径。

### `exec_metgrid`

调用`metgrid.exe`的底层接口。

```python
def exec_metgrid(core_num: int | None = None)
```

- `core_num`：使用的CPU核心数。若不为`None`，则使用`mpirun`运行`metgrid.exe`。

### `exec_ndown`

调用`ndown.exe`的底层接口。

```python
def exec_ndown(core_num: int | None = None)
```

- `core_num`：使用的CPU核心数。若不为`None`，则使用`mpirun`运行`ndown.exe`。

### `exec_real`

调用`real.exe`的底层接口。

```python
def exec_real(core_num: int | None = None)
```

- `core_num`：使用的CPU核心数。若不为`None`，则使用`mpirun`运行`real.exe`。

### `exec_wrf`

调用`wrf.exe`的底层接口。

```python
def exec_wrf(core_num: int | None = None)
```

- `core_num`：使用的CPU核心数。若不为`None`，则使用`mpirun`运行`wrf.exe`。

### `exec_da_wrfvar`

调用`da_wrfvar.exe`的底层接口。

```python
def exec_da_wrfvar(core_num: int | None = None)
```

- `core_num`：使用的CPU核心数。若不为`None`，则使用`mpirun`运行`da_wrfvar.exe`。

### `exec_da_update_bc`

调用`da_update_bc.exe`的底层接口。

```python
def exec_da_update_bc()
```

