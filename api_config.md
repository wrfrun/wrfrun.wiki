## Exported variables

### `WRFRUNConfig`

`WRFRUNConfig` is a global variable that holds configurations read from the `wrfrun` [config file](config_file).

#### Methods

##### `load_config`

Read `wrfrun` config file.

```python
def load_config(self, config_path: str | None = None)
```

- `config_path`：Path to the `wrfrun` config file. If the file doesn't exist, copies config file template to the specified path and exits. If the value is `None`, copies the configuration file template to the file `./config.yaml`.

##### `save_config`

Save `wrfrun` config to a file.

```python
def save_config(self, save_path: str)
```

- `save_path`：File path.

##### `get_wrf_config`

Getting the `wrf` part of the `wrfrun` config.

```python
def get_wrf_config(self) -> dict
```

- `return`：A Python dict contains configurations of `wrf` section.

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

