## 导出方法

### `generate_namelist_file`

将namelist配置保存到指定文件中。

```python
def generate_namelist_file(namelist_type: str,
                           save_path: str | None = None)
```

- `namelist_type`：`["wps", "wrf", "wrfda"]`中的一个或任何已被注册的namelist类型。详情见[register_custom_namelist_type](api_namelist#register_custom_namelist_type)
- `save_path`：文件的保存路径。

### `prepare_wps_namelist`

根据用户的设置和内置的namelist模板生成用于WPS的namelist配置。

```python
def prepare_wps_namelist()
```

### `prepare_wrf_namelist`

根据用户的设置和内置的namelist模板生成用于WRF的namelist配置。

```python
def prepare_wrf_namelist()
```

### `prepare_dfi_namelist`

根据用户的设置和内置的namelist模板生成用于WRF中的DFI功能的namelist配置。

```python
def prepare_dfi_namelist()
```

### `prepare_wrfda_namelist`

根据用户的设置和内置的namelist模板生成用于WRFDA的namelist配置。

```python
def prepare_wrfda_namelist()
```

