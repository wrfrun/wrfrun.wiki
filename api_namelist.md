## 导出变量

### `WRFRUNNamelist`

`WRFRUNNamelist`变量在整个`wrfrun`运行周期内保存WPS，WRF和WRFDA的对应namelist设置，以及用户或者其他模块自定义的namelist设置。通过该导出变量，`wrfrun`的其他模块能够读取到WRF模式的namelist设置，以及注册并更新自定义的namelist设置。

#### 方法

##### `read_namelist`

读取namelist配置并保存到`WRFRUNNamelist`中。`namelist_type`变量用于区分读取的namelist用于WRF的哪个模块，或者用于`wrfrun`中的哪个模块。

```python
def read_namelist(self,
                  file_path: str,
                  namelist_type: str)
```

- `file_path`：namelist文件路径。
- `namelist_type`：区分namelist配置的用途。若为`["wps", "wrf", "wrfda"]`中的一个，则表示用于对应的WRF模块。否则，则被认为是自定义的namelist配置。自定义的namelist配置需要先进行注册才能读取成功，更多信息请查看方法[register_custom_namelist_type](#register_custom_namelist_type)和[unregister_custom_namelist_type](#unregister_custom_namelist_type)。

##### `write_namelist`

将与`namelist_type`对应的namelist配置保存到指定的文件中。

```python
def write_namelist(self,
                   save_path: str,
                   namelist_type: str,
                   overwrite: bool = True)
```

- `save_path`：namelist配置文件的保存路径。
- `namelist_type`：`["wps", "wrf", "wrfda"]`中的一个或者是其他已注册的自定义namelist配置。关于自定义namelist的注册请查看方法[register_custom_namelist_type](#register_custom_namelist_type)和[unregister_custom_namelist_type](#unregister_custom_namelist_type)。
- `overwrite`：如果`save_path`指定的文件已存在，是否覆盖。

##### `update_namelist`

更新`namelist_type`对应的namelist配置。

```python
def update_namelist(self,
                    new_values: str | dict,
                    namelist_type: str)
```

- `new_values`：新的namelist配置。可以是一个namelist文件的路径，也可以是包含相关配置的字典。文件或者字典中的值可以只包含需要更新的值。
- `namelist_type`：`["wps", "wrf", "wrfda"]`中的一个或者是其他已注册的自定义namelist配置。关于自定义namelist的注册请查看方法[register_custom_namelist_type](#register_custom_namelist_type)和[unregister_custom_namelist_type](#unregister_custom_namelist_type)。

##### `get_namelist`

获取`namelist_type`对应的namelist配置。

```python
def get_namelist(self, namelist_type: str) -> dict
```

- `namelist_type`：`["wps", "wrf", "wrfda"]`中的一个或者是其他已注册的自定义namelist配置。关于自定义namelist的注册请查看方法[register_custom_namelist_type](#register_custom_namelist_type)和[unregister_custom_namelist_type](#unregister_custom_namelist_type)。
- `return`：包含namelist配置的字典。

##### `delete_namelist`

删除`namelist_type`对应的namelist配置。

```python
def delete_namelist(self, namelist_type: str)
```

- `namelist_type`：`["wps", "wrf", "wrfda"]`中的一个或者是其他已注册的自定义namelist配置。关于自定义namelist的注册请查看方法[register_custom_namelist_type](#register_custom_namelist_type)和[unregister_custom_namelist_type](#unregister_custom_namelist_type)。

## 导出方法

### `register_custom_namelist_type`

注册自定义的namelist配置类型。

```python
def register_custom_namelist_type(namelist_type: str) -> bool
```

- `namelist_type`：用于标识特定namelist配置的唯一标识符，不能是`["wps", "wrf", "wrfda"]`中的一个，因为它们是预留的标识符，用于标识WRF模式对应部分的namelist。自定义的`namelist_type`只有被注册后，才能被用于存储相应的namelist配置。
- `return`：如果类型注册成功，则返回`True`。如果标识符已经被注册了，则返回`False`。

### `unregister_custom_namelist_type`

注销自定义的namelist配置类型，对应的namelist的配置将同时被删除。

```python
def unregister_custom_namelist_type(namelist_type: str)
```

- `namelist_type`：用于标识特定namelist配置的唯一标识符，不能是`["wps", "wrf", "wrfda"]`中的一个，因为它们是预留的标识符，用于标识WRF模式对应部分的namelist。自定义的`namelist_type`只有被注册后，才能被用于存储相应的namelist配置。

### `read_namelist`

同[WRFRUNNamelist.read_namelist](#read_namelist)。

### `write_namelist`

同[WRFRUNNamelist.write_namelist](#write_namelist)。

### `update_namelist`

同[WRFRUNNamelist.update_namelist](#update_namelist)。

### `get_start_end_date_and_interval_hours`

获得模式的设置中，WRF的启动时间，停止时间以及时间步长(单位：小时)。

```python
def get_start_end_date_and_interval_hours() -> tuple[str, str, int]
```

- `return`：Python元组，`[启动日期，停止日期，时间步长]`。日期格式为`%Y-%m-%d %H:%M:%S`。
