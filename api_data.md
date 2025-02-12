该模块为wrfrun数据下载和检查模块，用于下载并检查进行数值模拟所需要的所有数据。

## 导出类

### `class ERA5CONFIG`

`ERA5CONFIG`是一个抽象类，该类记录了下载ERA5数据所需要的所有信息。以下是其中的一些变量的命名规则和规范。

- `DATASET_ERA5_*_LEVEL`：标识数据属于地面变量还是高空变量的字符串
  - `DATASET_ERA5_SINGLE_LEVEL`：地面变量
  - `DATASET_ERA5_PRESSURE_LEVEL`：高空变量
- `TYPE_*`：标识数据的类型
  - `TYPE_REANALYSIS`：再分析数据
- `FORMAT_*`：标识下载的数据的格式
  - `FORMAT_NETCDF`：NetCDF4格式
  - `FORMAT_GRIB`：GRIB2格式
- `DOWNLOAD_*`：标识下载的数据的压缩格式
  - `DOWNLOAD_ZIP`：将数据压缩为zip压缩包下载，下载完成需要解压缩。
  - `DOWNLOAD_UNZIP`：下载数据时不压缩数据。

- `PRESSURE_LEVEL`：可用的高空变量的气压层
- `VARIABLE_*`：变量的对应名称
- `NAME_MAP`：映射字典。存储了变量的对应名称(键)和在数据中的名称(值)。
- `TYPE_MAP`：映射字典。记录哪些变量属于地面变量还是高空变量。

## 导出函数

### `find_era5_data`

下载ERA5的数据用于数值模式模拟。该函数只提供下载功能，通常模式模拟需要众多变量，统一的数据下载函数接口请查看[download_data](#download_data)。

```python
def find_era5_data(date: list[str] | list[datetime],
                   area: tuple[int, int, int, int],
                   variables: tuple[str, ...] | str,
                   save_path: str,
                   product_type: str = ERA5CONFIG. TYPE_REANALYSIS,
                   data_format: str = ERA5CONFIG. FORMAT_NETCDF,
                   dataset: str = ERA5CONFIG. DATASET_ERA5_SINGLE_LEVEL,
                   download_format: str = ERA5CONFIG. DOWNLOAD_UNZIP,
                   pressure_level: int | list[int] | str | list[str] | None = None,
                   overwrite: bool = False) -> str
```

- `date`：包含所有需要下载数据的时次的日期字符串的列表。日期字符串的格式应类似为：`2020-03-25 00:00`。
- `area`：下载数据的范围，包含四个整数的元组，`(lon_min, lon_max, lat_min, lat_max)`。
- `variables`：需要下载的变量的名称。
- `save_path`：数据的保存路径和名称。
- `product_type`：数据的类型，默认为再分析数据，通常无需更改。
- `data_format`：数据格式，默认为NetCDF4格式。
- `dataset`：下载地面变量还是高空变量。
- `download_format`：是否将数据压缩为zip格式再下载。
- `pressure_level`：如果下载高空变量，下载哪些气压层上的变量。
- `overwrite`：数据存在时是否强制重新下载。
- `return`：下载好的数据的路径。

`ERA5CONFIG`类中已经预设好了很多变量，在使用`find_era5_data`时可以直接使用其中的值而无需手动填写。以下为函数的使用示例。

```python
from wrfrun.data import find_era5_data, ERA5CONFIG

# data save path
save_path = "data"

# download date
date = ["2021-03-25 00:00", "2021-03-25 01:00", "2021-03-25 02:00", "2021-03-25 03:00"]

# area
area = (110, 120, 30, 40)

# we download single level data in netcdf format, including 2m temperature, 2m dewpoint temperature and 10m wind
data_path = find_era5_data(date, area, save_path=save_path, variables=(
    ERA5CONFIG.VARIABLE_2M_DEWPOINT_TEMP,
    ERA5CONFIG.VARIABLE_2M_TEMPERATURE,
    ERA5CONFIG.VARIABLE_10M_U_WIND,
    ERA5CONFIG.VARIABLE_10M_V_WIND
), data_format=ERA5CONFIG.FORMAT_NETCDF, dataset=ERA5CONFIG.DATASET_ERA5_SINGLE_LEVEL)
```

### `prepare_wps_input_data`

运行WPS之前的数据准备函数。调用该函数可以直接将所有需要使用的数据下载好。

```python
def prepare_wps_input_data(area: tuple[int, int, int, int])
```

- `area`：下载数据的范围，包含四个整数的元组，`(lon_min, lon_max, lat_min, lat_max)`。

### `download_data`

统一的数据下载函数接口，提供了ERA5以及NearGOOS数据的下载功能。

```python
def download_data(start_date: str,
                  end_date: str,
                  hour_step: int,
                  area: tuple[int, int, int, int],
                  save_path: str,
                  data_format: str = "nc",
                  data_type: str = "pressure",
                  overwrite: bool = False) -> str
```

- `start_date`：下载数据的起始日期和时间，如`2021-03-25 00:00`
- `end_date`：下载数据的终止日期和时间，如`2021-03-28 00:00`
- `hour_step`：下载数据的时间步长，单位是小时
- `area`：下载数据的范围，包含四个整数的元组，`(lon_min, lon_max, lat_min, lat_max)`。
- `save_path`：存储数据的文件夹的路径。
- `data_format`：ERA5的数据下载格式，`nc`或者`grib`
- `data_type`：需要下载的数据的类型，`pressure`，`surface`或者`goos`。
- `overwrite`：数据存在时是否强制重新下载。
- `return`：下载的数据的路径。