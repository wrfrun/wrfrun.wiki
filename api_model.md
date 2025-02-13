`wrfrun.model`是`wrfrun`的模式兼容层，对模式包装以提供与模式交互的接口。除此以外，`wrfrun.model`还包含了丰富的工具来处理与模式有关的文件，例如对静态地理数据的读取和写入等。

目前`wrfrun.model`包含以下子模块：

- [wrfrun.model.core](api_model_core)：该模块提供对模式可执行文件最原始的调用接口，统一以`exec_`前缀进行命名。
- [wrfrun.model.geodata](api_model_geodata)：该模块提供对模式静态地理数据的读取接口。
- [wrfrun.model.namelist](api_model_namelist)：该模块提供初始化运行模式所需要的namelist数据的接口。
- [wrfrun.model.plot](api_model_plot)：该模块提供用于在模式运行过程中进行绘图的接口。
- [wrfrun.model.run](api_model_run)：该模块是对[wrfrun.model.core](api_model_core)模块的包装，提供调用模式各个功能的高级接口。
- [wrfrun.model.scheme](wrfrun.model.scheme)：该模块提供与模式参数化方案进行交互的接口。
- wrfrun.model.utils: This module contains the following submodules
    - [wrfrun.model.utils.core](api_model_utils_core)：该模块提供用于保证模式正确运行的各种函数。
    - [wrfrun.model.utils.wps](api_model_utils_wps_utils)：该模块提供用于保证WPS正确运行的各种函数。
    - [wrfrun.model.utils.wrf](api_model_utils_wrf_utils)：该模块提供用于保证WRF正确运行的各种函数。
    - [wrfrun.model.utils.ndown](api_model_utils_ndown_utils)：该模块提供用于运行模式ndown功能的接口。