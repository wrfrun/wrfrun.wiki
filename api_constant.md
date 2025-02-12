## 导出变量

### `WRFRUNConstants`

`WRFRUNConstants`变量在整个`wrfrun`运行周期内保存特殊的常量，通常这些常量与WRF模式的运行有关。通过该导出变量，`wrfrun`的其他模块能够读取到这些常量。

#### 属性

##### `WRFRUN_TEMP_PATH`

`WRFRUN_TEMP_PATH`是用于存储各种临时文件的路径。需要注意的是，该路径下存储的文件能够被所有其他程序读取到，并且在机器重启以后该路径下的文件会丢失。*所以不应当在该路径下存储任何重要的文件。*

##### `USER_WRF_HOME_PATH`

`USER_WRF_HOME_PATH`是用于存储重要文件的路径，该路径下的文件会持久化存在(除非被用户或者其他程序删除)。*需要注意的是，该路径不应当被用来存储`wrfrun`的模拟输出结果，只能用于存储重要的配置文件、工作区和扩展程序文件。*

该路径下的文件结构树如下，括号中代表对应的常量名称。

```
USER_WRF_HOME_PATH
|
|-------workspace (WORK_PATH)
			|-----WPS (WPS_WORK_PATH)
			|-----WRF (WRF_WORK_PATH)
			|-----WRFDA (WRFDA_WORK_PATH)
```

##### `WORK_PATH`

`WORK_PATH`是`wrfrun`的工作区地址，实际为`$USER_WRF_HOME_PATH/workspace`，在`wrfrun`初始化工作区时，会软链接所有必要文件到对应的目录下，所有的模式模拟操作都会在该路径下执行。*重新初始化工作区时，该路径下的所有文件都将被删除，重要配置文件和结果请勿保存在此路径下*。

##### `WPS_WORK_PATH`

`WPS_WORK_PATH`实际为`$WORK_PATH/WPS`，WPS的所有操作会在该路径下执行。

##### `WRF_WORK_PATH`

`WRF_WORK_PATH`实际为`$WORK_PATH/WRF`，WRF的所有操作会在该路径下执行。

##### `WRFDA_WORK_PATH`

`WRFDA_WORK_PATH`实际为`$WORK_PATH/WRFDA`，WRFDA的所有操作会在该路径下执行。

##### `WRF_STATUS`

`WRF_STATUS`变量用于标识`wrfrun`执行数值模拟时运行到的阶段，该变量存储各个阶段对应的字符串名称 (包括`geogrid`，`ungrib`，`metgrid`，`real`，`wrf`等)，通常情况下你不需要对该变量进行任何操作，因为你的任何更改都会在进入下一阶段后被自动覆盖。

想要在`wrfrun`内部设置该变量的值，你应当使用函数[set_wrf_status](#set_wrf_status)。

想要获取该变量的值，你应当使用函数[get_wrf_status](#get_wrf_status)。

##### `WRFRUN_CONTEXT_STATUS`

该变量用于标识当前是否在`wrfrun`的上下文环境中。你不需要对该变量进行任何操作，在使用`WRFRun`时会自动设置该变量(详情见[WRFRun](api_run))，该变量用于决定是否进行下一步模拟操作。

#### 方法

##### `get_temp_path`

返回[WRFRUN_TEMP_PATH](#WRFRUN_TEMP_PATH)的值。

```python
def get_temp_path(self) -> str
```

##### `get_workspace_path`

返回[WORK_PATH](#WORK_PATH)的值。

##### `get_work_path`

返回WPS，WRF或者WRFDA的工作区目录路径。

```python
def get_work_path(self, name: str) -> str
```

- `name`：字符串，有效值：`["wps", "wrf", "wrfda"]`。
- `return`：对应的[WPS_WORK_PATH](#WPS_WORK_PATH)，[WRF_WORK_PATH](#WRF_WORK_PATH)或者[WRFDA_WORK_PATH](#WRFDA_WORK_PATH)的值。

##### `set_wrf_status`

设置[WRF_STATUS](#WRF_STATUS)的值。这个函数不应该被用户直接调用。

```python
def set_wrf_status(self, status: str) -> None
```

- `status`：一个标识当前运行阶段的字符串。

##### `get_wrf_status`

获取[WRF_STATUS](#WRF_STATUS)的值。

```python
def get_wrf_status(self) -> str
```

- `return`：一个标识当前运行阶段的字符串。

##### `check_wrfrun_context`

检查当前是否在wrfrun的上下文中，并返回变量`WRFRUN_CONTEXT_STATUS`的值。

```py
def check_wrfrun_context(self, error: bool = False) -> bool
```

- `error`：如果为`True`，则会直接抛出一个`RuntimeError`以结束程序的运行。如果为`False`，则会打印一个警告。

##### `set_wrfrun_context`

设置变量`WRFRUN_CONTEXT_STATUS`的值。

```python
def set_wrfrun_context(self, status: bool) -> None
```

- `status`：`True`或者`False`。

