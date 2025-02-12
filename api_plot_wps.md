## 导出变量

### `LANDUSE_CMAP`

用于绘制landuse数据的cmap。该cmap包含了21种landuse分类及其对应的颜色。分类见[LANDUSE_LABELS](#LANDUSE_LABELS)。

### `LANDUSE_LABELS`

配合[LANDUSE_CMAP](#LANDUSE_CMAP)使用的labels。21种landuse分类如下

```
[
    'Evergreen Needleleaf Forest',
    'Evergreen Broadleaf Forest',
    'Deciduous Needleleaf Forest',
    'Deciduous Broadleaf Forest',
    'Mixed Forests',
    'Closed Shrublands',
    'Open Shrublands',
    'Woody Savannas',
    'Savannas',
    'Grasslands',
    'Permanent Wetlands',
    'Croplands',
    'Urban and Built-Up',
    'Cropland/Natural Vegetation Mosaic',
    'Snow and Ice',
    'Barren or Sparsely Vegetated',
    'Water',
    'Wooded Tundra',
    'Mixed Tundra',
    'Barren Tundra',
    'Lake',
]
```

### `SOILTYPE_CMAP`

用于绘制土壤分类数据的cmap。该cmap包含了16种土壤分类及其对应的颜色。分类见[SOILTYPE_LABELS](#SOILTYPE_LABELS)。

### `SOILTYPE_LABELS`

配合[SOILTYPE_CMAP](#SOILTYPE_CMAP)使用的labels。16种土壤分类如下

```
[
    "Sand",
    "Loamy Sand",
    "Sandy Loam",
    "Silt Loam",
    "Silt",
    "Loam",
    "Sandy Clay Loam",
    "Silty Clay Loam",
    "Clay Loam",
    "Sandy Clay",
    "Silty Clay",
    "Clay",
    "Organic Material",
    "Water",
    "Bedrock",
    "Other"
]
```

## 导出函数

### `get_cmap_ticks`

获取用于绘制landuse和土壤分类数据的cmap，labels和ticks。

```python
def get_cmap_ticks(name: str)
```

- `name`：`["LU_INDEX", "SOILCTOP", "SOILCBOT"]`中的一个值。
- `return`：Python元组：`(cmap, labels, ticks)`。

### `draw_geogrid`

绘制`geogrid.exe`输出的数据中所包含的landuse或土壤分类数据。

```python
def draw_geogrid(data_path: str,
                 field: str,
                 fig: Figure,
                 nrow: int,
                 ncol: int,
                 index: int) -> tuple[GeoAxes, QuadMesh]
```

- `data_path`：`geogrid.exe`的输出数据路径。
- `field`：
