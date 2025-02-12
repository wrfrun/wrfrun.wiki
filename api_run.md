## 导出类

### `WRFRun`

WRF模式的配置文件繁多杂乱，为每一次个例保存相应的配置文件是非常必要的。为了达到这个目的，`wrfrun`引入了`wrfrun上下文`(wrfrun context)的概念。在进入和退出`wrfrun上下文`时，`wrfrun`会自动执行一列操作，包括但不限于自动加载模板namelist配置、自动配置工作目录、自动下载模式输入数据、自动提交PBS任务、自动保存配置文件副本等。在非`wrfrun上下文`试图执行模式运行操作时，软件将抛出错误停止运行，这是为了防止在未备份配置文件的情况下对模式进行操作导致不可逆损失的情况发生。

`WRFRun`类则是进入`wrfrun上下文`的入口类。

```python
class WRFRun(self,
             config_file: str,
             init_workspace: bool = True,
             start_server: bool = True,
             pbs_mode: bool = True,
             prepare_wps_data: bool = False,
             wps_data_area: tuple[int, int, int, int] | None = None)
```

- `config_file`：wrfrun配置文件的路径。若该文件不存在，wrfrun会导出一份模板文件到指定路径下，然后抛出错误退出。
- `init_workspace`：是否对工作区(重新)初始化。若想在干净的工作区中运行模式，请设置为`True`。
- `start_server`：是否启动socket服务器以供用户查询模式进度。
- `pbs_mode`：是否自动提交到PBS作业系统。
- `prepare_wps_data`：是否从ERA5下载模拟需要的数据。
- `wps_data_area`：下载的数据的范围，`(lon_min, lon_max, lat_min, lat_max)`。

使用方法

```python
from wrfrun.run import WRFRun

# 读取配置文件，初始化工作区，启动socket服务器，提交到PBS系统
with WRFRun("./config.yaml", False, True, True):
    ...

# 在上面的基础上自动下载模拟所用的数据
with WRFRun("./config.yaml", False, True, True, True, (100, 180, 10, 70)):
    ...
```

需要注意的是，ERA5数据下载功能使用到了`cdsapi`库，你需要按照[官网手册](https://cds.climate.copernicus.eu/how-to-api)设置access token。