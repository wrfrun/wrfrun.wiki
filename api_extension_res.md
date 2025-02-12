## 扩展资源模块

有时，扩展模块的功能需要配合一些额外的文件，才能对WRF模式的运行做出修改，以达到期望的效果。`wrfrun.extension.res`专门放置来自扩展模块提供的"扩展资源文件"，以供扩展模块使用。

### `goos_sst`扩展

#### `VTABLE_ERA_GOOS_SST`

此资源文件是`ungrib.exe`会使用到的Vtable表，其中仅包含海表面温度(SST)的代码，用于配合函数[wrfrun.extension.goos_sst.merge_era5_goos_sst_grib](api_goos_sst)使用以使用`ungrib.exe`解包函数保存的数据。