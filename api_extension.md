`wrfrun`的`wrfrun.extension`扩展模块用于实现各种扩展功能的编写，帮助对WRF模式做出更多的功能修改。

目前扩展模块主要包含以下子模块

- [wrfrun.extension.goos_sst](api_goos_sst)：该扩展模块能够使用[GOOS](https://www.data.jma.go.jp/gmd/goos/data/pub/JMA-product/)或者海温数据生成GRIB文件，用作WRF的输入数据；或直接对WPS中间文件的海温进行修改，替换为[GOOS](https://www.data.jma.go.jp/gmd/goos/data/pub/JMA-product/)的海温数据。
- [wrfrun.extension.res](api_extension_res)：该模块包含其他扩展模块所需要的非Python资源文件。
- [wrfrun.extension.utils](api_extension_utils)：该模块包含其他所有扩展模块可能使用到的工具函数。

