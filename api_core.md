`wrfrun`的`wrfrun.core`核心模块提供了访问各种设置的接口以及追踪WRF模式运行状况的功能。

目前核心模块主要包含以下子模块

- [wrfrun.core.config](api_config)：`wrfrun`配置文件解析模块。
- [wrfrun.core.constant](api_constant)：`wrfrun`运行时常量模块。
- [wrfrun.core.namelist](api_namelist)：`wrfrun` namelist参数文件支持模块。
- [wrfrun.core.server](api_server)：`wrfrun` WRF模式追踪模块。