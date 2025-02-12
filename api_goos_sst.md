## 导出方法

### `merge_era5_goos_sst_grib`

将ERA5的表面温度(SKT)和GOOS海温数据融合，并保存为新的GRIB文件。

```python
def merge_era5_goos_sst_grib(surface_grib_path: str,
                             save_path: str,
                             resolution: str = "low")
```

- `surface_grib_path`：包含表面温度(SKT)的GRIB数据文件。
- `save_path`：GRIB文件的保存路径。
- `resolution`：GOOS海温数据的分辨率。有低分辨率和高分辨率两种参数：`["low", "high"]`。

### `fine_neargoos_sst`

将GOOS海温插值成固定分辨率的数据。本方法的Fortran扩展部分参考了高老师的WRF工具包中的插值程序。

```python
def fine_neargoos_sst(goos_file_path: str,
                      output_file_path: str,
                      resolution: str = "04km",
                      smooth_num: int = 0,
                      landmask_file_path: str | None = None)
```

- `goos_file_path`：GOOS海温数据路径。
- `output_file_path`：输出文件的保存路径。
- `resolutoin`：插值的目标精度，可选的值有：`["01km", "02km", "04km", "0Fkm", "25km"]`。
- `smooth_num`：对海温数据进行平滑的次数。0表示不进行平滑。
- `landmask_file_path`：一个包含海陆掩码的特殊格式数据的路径。目前`wrfrun`不提供任何方法来生成该格式的数据，这个值应当被设置为`None`以使用`wrfrun`内置的海陆掩码数据。

### `ingest_goos_sst`

将从[fine_neargoos_sst](#fine_neargoos_sst)中得到的海温数据融合进WPS中间文件中。该方法会对WPS中间文件中所包含的表面温度进行修改，将海温部分替换为来自GOOS的海温数据。本方法的Fortran扩展部分参考了高老师的WRF工具包中的插值程序。

```python
def ingest_goos_sst(input_wrf_file: str,
                    input_goos_file: str,
                    output_folder: str,
                    resolution: str = "04km",
                    add_sst: int = 0,
                    era_lat_dat: str | None = None)
```

- `input_wrf_file`：输入的WPS中间文件。
- `input_goos_file`：由函数[fine_neargoos_sst](#fine_neargoos_sst)生成的GOOS海温数据文件。
- `output_folder`：输出结果的保存目录路径。
- `resolution`：输入的海温数据文件的分辨率。
- `add_sst`：是否在原GOOS海温的基础上增加温度偏移。0表示不增加任何偏移。
- `era_lat_dat`：保存有ERA5纬度设置的二进制文件。目前`wrfrun`不提供任何方法来生成该格式的数据，这个值应当被设置为`None`以使用`wrfrun`内置的数据。

### `merge_era5_goos_sst_wif`

该函数综合了[fine_neargoos_sst](#fine_neargoos_sst)和[ingest_goos_sst](#ingest_goos_sst)的功能。能够将GOOS海温数据融合进`ungrib.exe`程序输出的中间文件中，并保存为新的WPS中间文件。

```python
def merge_era5_goos_sst_wif(prefix: str,
                            input_wif_dir: str | None = None,
                            resolution: str = "04km",
                            add_sst: int = 0,
                            smooth_num: int = 0,
                            landmask_file_path: str | None = None,
                            era_lat_dat: str | None = None)
```

- `prefix`：WPS中间文件的前缀。
- `input_wif_dir`：输入的中间文件所在的目录。若为`None`，则使用从`WRFRUNConfig`中获取到的`ungrib.exe`输出路径。
- `resolution`：插值的目标精度，可选的值有：`["01km", "02km", "04km", "0Fkm", "25km"]`。
- `add_sst`：是否在原GOOS海温的基础上增加温度偏移。0表示不增加任何偏移。
- `smooth_num`：对海温数据进行平滑的次数。0表示不进行平滑。
- `landmask_file_path`：一个包含海陆掩码的特殊格式数据的路径。目前`wrfrun`不提供任何方法来生成该格式的数据，这个值应当被设置为`None`以使用`wrfrun`内置的海陆掩码数据。
- `era_lat_dat`：保存有ERA5纬度设置的二进制文件。目前`wrfrun`不提供任何方法来生成该格式的数据，这个值应当被设置为`None`以使用`wrfrun`内置的数据。

### `create_sst_grib`

将给定的海温数据写入到GRIB格式的文件中。

```python
def create_sst_grib(data: DataArray,
                    save_path: str)
```

- `data`：`xarray.DataArray`格式的海温数据。
- `save_path`：GRIB文件的保存路径。