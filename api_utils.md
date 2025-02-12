## 导出变量

### `logger`

wrfrun日志打印器。详情见[logging](https://docs.python.org/3/library/logging.html)。

## 导出函数

### `check_path`

检查路径是否存在，不存在的话则创建对应的路径。

```python
def check_path(*args: Any,
               force: bool = False)
```

- `*args`：任意多个目录路径。
- `force`：是否强制删除对应目录并重新创建。

### `logger_add_file_handler`

设置日志打印器以输出到对应的日志文件中。

```python
def logger_add_file_handler(log_path: str)
```

- `log_path`：日志文件路径，若文件不存在，则输出日志时会自动创建。

更多详情见[logging](https://docs.python.org/3/library/logging.html)。

### `rectify_domain_size`

在设置WRF模式的模拟区域时，子区域的长度需要满足落在父区域的格点上。此函数用于计算出正确的模拟区域长度。

```python
def rectify_domain_size(point_num: int,
                        nest_ratio: int) -> int
```

- `point_num`：模拟区域的长度。
- `nest_ratio`：嵌套的比率。
- `return`：纠正后的模拟区域长度。

### `check_domain_shape`

检测WRF模式的模拟区域设置是否是正确的。

```python
def check_domain_shape(x_point_num: int,
                       y_point_num: int,
                       nest_ratio: int) -> tuple[bool, bool]
```

- `x_point_num`：模式模拟区域x边格点数。
- `y_point_num`：模式模拟区域y边格点数。
- `nest_ratio`：嵌套比率。
- `return`：Python元组，包含两个布尔值，分别用于表示x和y边的格点数设置是否正确。

### `check_subprocess_status`

检测wrfrun调用的子进程是否正常执行完毕，若子进程错误退出则抛出`RuntimeError`。

```python
def check_subprocess_status(status: CompletedProcess)
```

- `status`：`subprocess.run`的返回值。详情见[subprocess](https://docs.python.org/3/library/subprocess.html#subprocess.run)。

### `call_subprocess`

wrfrun调用外部程序的接口。目前wrfrun还没有对WRF模式做出侵入式的控制，对WRF模式的调用均通过subprocess的方式实现。

```python
def call_subprocess(command: list[str],
                    work_path: str | None = None,
                    print_output: bool = False)
```

- `command`：一个包含所需要执行的指令的列表。详情见[subprocess](https://docs.python.org/3/library/subprocess.html#subprocess.run)。
- `work_path`：工作目录路径。若不为None，则会先切换到`work_path`下再执行相应的指令。
- `print_output`：是否将外部程序的输出打印到日志中。