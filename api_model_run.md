## 导出方法

### `geogrid`

`geogrid.exe`的高级接口，在执行`geogrid.exe`之前会自动配置好namelist及其他相关文件，并自动保存输出结果到设置的输出路径中。

```python
def geogrid(geogrid_tbl_file: str | None = None)
```

- `geogrid_tbl_file`：`GEOGRID.TBL`文件的路径，可用于使用自定义的`GEOGRID.TBL`。若为`None`，则使用默认的文件。

### `ungrib`

`ungrib.exe`的高级接口，在执行`ungrib.exe`之前会自动配置好namelist及其他相关文件，并自动保存输出结果到设置的输出路径中。

```python
def ungrib(vtable_file: str | None = None)
```

- `vtable_file`：`Vtable`文件的路径，可用于使用自定义的`Vtable`。若为`None`，则默认使用WPS提供的`Vtable.ERA-interim.pl`。

### `metgrid`

`metgrid.exe`的高级接口，在执行`metgrid.exe`之前会自动配置好namelist及其他相关文件，并自动保存输出结果到设置的输出路径中。

```python
def metgrid()
```

### `real`

`real.exe`的高级接口，在执行`real.exe`之前会自动配置好namelist及其他相关文件，并自动保存输出结果到设置的输出路径中。

```python
def real(metgrid_path: str | None = None)
```

- `metgrid_path`：保存`metgrid.exe`的输出结果的目录路径。

### `wrf`

`wrf.exe`的高级接口，在执行`wrf.exe`之前会自动配置好namelist及其他相关文件，并自动保存输出结果到设置的输出路径中。

```python
def wrf(wrf_input_path: str | None = None)
```

- `wrf_input_path`：存放`wrf.exe`输入数据的目录路径。

### `dfi`

执行`wrf.exe`的DFI功能的高级接口，在执行`wrf.exe`之前会自动配置好namelist及其他相关文件，并自动保存输出结果到设置的输出路径中。

```python
def dfi(real_output_path: str | None = None,
        update_real_output: bool = True)
```

- `real_output_path`：保存`real.exe`的输出结果的目录路径。
- `update_real_output`：是否更新`real.output_path`中的文件。如果为`True`，则使用DFI的输出替换`real.exe`输出的`wrfinput_d01`，原始的文件会被重命名为`wrfinput_d01_before_dfi`。

### `ndown`

`ndown.exe`的高级接口，在执行`ndown.exe`之前会自动配置好namelist及其他相关文件，并自动保存输出结果到设置的输出路径中。

```python
def ndown(wrfout_file_path: str,
          wrfinput_file_path: str,
          update_namelist: bool = True)
```

- `wrfout_file_path`：`wrf.exe`的粗网格输出结果的路径。
- `wrfinput_file_path`：`real.exe`的细网格输出结果的路径。
- `update_namelist`：执行完`ndown.exe`后是否更新相应的namelist设置。