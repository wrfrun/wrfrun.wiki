## 导出变量

### `WRFRUNConfig`

`WRFRUNConfig`变量在整个`wrfrun`运行周期内保存从`wrfrun`配置文件中读取的用户配置。通过该导出变量，`wrfrun`的其他模块能够读取到用户配置。

关于`wrfrun`用户配置的详细说明，请查看[配置文件说明](config_file)。

#### 方法

##### `load_config`

读取`wrfrun`的用户配置。

```python
def load_config(self, config_path: str | None = None)
```

- `config_path`：YAML格式配置文件的路径。如果该路径不存在，则会复制一份模板配置文件到指定路径下。如果值为`None`，则会复制模板配置文件到当前路径下的`./config.yaml`中。

##### `save_config`

将用户配置保存到文件中。

```python
def save_config(self, save_path: str)
```

- `save_path`：保存的YAML文件的路径。

##### `get_wrf_config`

获取用户配置中有关WRF模式的配置。

```python
def get_wrf_config(self) -> dict
```

- `return`：包含WRF模式相关配置的字典。

##### `get_log_path`

获取日志文件保存的目录位置。

```python
def get_log_path(self) -> str
```

- `return`：日志文件保存的目录位置。

##### `get_socket_server_config`

获取socket服务器的启动设置。

```python
def get_socket_server_config(self) -> tuple[str, int]
```

- `return`：Python元组，包含socket服务器的IP和端口。

##### `get_pbs_config`

获取PBS作业系统的相关设置。

```python
def get_pbs_config(self) -> dict
```

- `return`：包含PBS相关配置的字典。

##### `get_output_path`

获取输出文件的保存路径。在整个`wrfrun`以及WRF模式的运行过程中，所有的输出文件(包括中间文件以及最后的模拟结果)都会被保存到该目录下。

```python
def get_output_path(self) -> str
```

- `return`：保存所有输出文件的目录的路径。

## 导出函数

### `load_config`

读取`wrfrun`的用户配置，保存在`WRFRUNConfig`中。

```python
def load_config(config_path: str | None = None)
```

- `config_path`：YAML格式配置文件的路径。如果该路径不存在，则会复制一份模板配置文件到指定路径下。如果值为`None`，则会复制模板配置文件到当前路径下的`./config.yaml`中。

### `save_config`

将`wrfrun`的用户配置保存到文件中。

```python
def save_config(save_path: str)
```

- `save_path`：保存的YAML文件的路径。

