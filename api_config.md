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

Get the `wrf` part of the `wrfrun` config.

```python
def get_wrf_config(self) -> dict
```

- `return`：A Python dict contains configurations of `wrf` section.

##### `get_log_path`

Get the dir path to save log.

```python
def get_log_path(self) -> str
```

- `return`：Absolute of the directory to save log files.

##### `get_socket_server_config`

Get IP and port setting of the socket server.

```python
def get_socket_server_config(self) -> tuple[str, int]
```

- `return`：A tuple contains server's IP address and port number, `(IP, port)`.

##### `get_pbs_config`

Get PBS configurations.

```python
def get_pbs_config(self) -> dict
```

- `return`：A Python dict contains configurations for PBS.

##### `get_output_path`

Get the output directory path. All of outputs and logs from WRF will be saved to this directory.

```python
def get_output_path(self) -> str
```

- `return`：Absolute output directory path.

## Exported methods

### `load_config`

Read `wrfrun` config file. This method will call the corresponding methods `load_config` of [WRFRUNConfig](#WRFRUNConfig).

```python
def load_config(config_path: str | None = None)
```

- `config_path`：Path to the `wrfrun` config file. If the file doesn't exist, copies config file template to the specified path and exits. If the value is `None`, copies the configuration file template to the file `./config.yaml`.

### `save_config`

Save `wrfrun` config to a file. This method will call the corresponding methods `load_config` of [WRFRUNConfig](#WRFRUNConfig).

```python
def save_config(save_path: str)
```

- `save_path`：File path.

