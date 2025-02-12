## 导出方法

### `parse_geographical_data_index`

解析静态地理数据的索引文件。索引文件的写法类似于namelist文件，因此采用的解析方法是将索引文件内容复制到临时文件中，手动添加`&index`头和`/`尾，然后按照namelist格式解析。

```python
def parse_geographical_data_index(index_path: str) -> OrderedDict
```

- `index_path`：索引文件的路径
- `return`：`typing.OrderedDict`变量。

### `parse_geographical_data_file`

解析静态地理数据的数据文件。

更高级的接口请看[read_geographical_static_data](#read_geographical_static_data)。

```python
def parse_geographical_data_file(file_path: str,
                                 wordsize: int,
                                 endian: str,
                                 tile_shape: tuple[int, ...],
                                 area: tuple[int, ...] | None = None,
                                 miss_value: int | float | None = None) -> ndarray
```

- `file_path`：数据文件的路径
- `wordsize`：索引文件中相应的值。
- `endian`：索引文件中相应的值。
- `tile_shape`：`(tile_z, tile_y, tile_x)`或者`(tile_y, tile_x)`。
- `area`：想到读取的数据的范围，`(x_start, x_stop, y_start, y_stop)`或者`(x_start, x_stop, y_start, y_stop, z_start, z_stop)`。若为`None`，则读取全部的数据。
- `miss_value`：索引文件中相应的值。若不为`None`，则数据中所有等于`miss_value`的值都会被设置为`np.nan`。
- `return`：`numpy.array`数组。

### `read_geographical_static_data`

解析静态地理数据。该接口解析给定目录中所包含的索引文件，读取静态地理数据，生成对应的经纬度坐标。返回的数据类型为`xarray.DataArray`，包含了对应的经纬度和`level`。

```python
def read_geographical_static_data(geog_data_folder_path: str,
                                  name: str,
                                  area: tuple[float, float, float, float] | None = None) -> DataArray
```

- `geog_data_folder_path`：存放静态地理数据的目录路径。
- `name`：数据的名称，会被用作最后生成结果时数据的名称。
- `area`：想要读取的数据的经纬度范围。若为`None`，则读取全部数据。
- `return`：`xarray.DataArray`变量。