## 导出类型

### `WRFRunServer`

socket服务器实现，用于设置服务器相关设置并启动运行服务器。

```python
class WRFRunServer(start_date: datetime,
             	   wrf_simulate_seconds: int,
             	   *args: Any,
             	   **kwargs: Any)
```

- `start_date`：WRF模式模拟的启动时间。
- `wrf_simulate_seconds`：WRF模式需要积分的时间。单位：秒。
- `*args, **kwargs`：其他参数。详情见[socketserver.ThreadingMixIn](https://docs.python.org/zh-cn/3/library/socketserver.html#socketserver.ThreadingMixIn)和[socketserver.TCPServer](https://docs.python.org/zh-cn/3/library/socketserver.html#socketserver.TCPServer)。

#### 方法

##### `server_bind`

重写的基类方法，用于设置监听的地址。

##### `get_start_time`

获取该socket服务器的启动时间。一般情况下，该时间可视为开始进行模式的时间。

##### `get_wrf_start_date`

获取WRF模式模拟的启动时间。

##### `get_wrf_simulate_settings`

获取WRF模式模拟的启动时间和WRF模式需要积分的时间(单位：秒)。

### `WRFRunServerHandler`

socket服务器实现，用于接收请求，并回报WRF模拟进度。

```python
class WRFRunServerHandler(request: socket | tuple[bytes, socket],
             			  client_address: Any,
             			  server: WRFRunServer,
             			  *args: Any,
             			  **kwargs: Any)
```

- `request`：详情见[socketserver. BaseRequestHandler](https://docs.python.org/zh-cn/3/library/socketserver.html#socketserver.BaseRequestHandler)。
- `client_address`：详情见[socketserver. BaseRequestHandler](https://docs.python.org/zh-cn/3/library/socketserver.html#socketserver.BaseRequestHandler)。
- `*args, **kwargs`：详情见[socketserver. BaseRequestHandler](https://docs.python.org/zh-cn/3/library/socketserver.html#socketserver.BaseRequestHandler)。
- `server`：`WRFRunServer`实例。

#### 方法

##### `calculate_time_usage`

计算到目前为止模式所用的时间。

##### `calculate_progress`

计算WRF模式的模拟进度。该进度基于WRF模拟的开始时间，以及WRF的日志文件中记录的当前模拟的时间来计算百分比进度。该方法返回一个字符串，格式为：`{status}: {progress}%`。

##### `handle`

重写的基类方法，用于处理接收到的请求。

## 导出方法

### `stop_server`

向socket服务器发送停止消息来关闭服务器。

```python
def stop_server(socket_ip: str,
                socket_port: int)
```

- `socket_ip`：socket服务器的IP地址。
- `socket_port`：socket服务器的端口。