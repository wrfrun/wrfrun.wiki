## 导出文件

### `get_long_wave_scheme`

长波辐射参数化方案选择。将对应的名称映射为namelist中的整数值。

```python
def get_long_wave_scheme(key: str = "rrtm")
```

- `key`：方案名称。

目前支持的方案和对应的值如下：

```python
{
    "off": 0,
    "rrtm": 1,
    "cam": 3,
    "rrtmg": 4,
    "new-goddard": 5,
    "flg": 7,
    "rrtmg-k": 14,
    "held-suarez": 31,
    "gfdl": 99
}
```

### `get_short_wave_scheme`

短波辐射参数化方案选择。将对应的名称映射为namelist中的整数值。

```python
def get_short_wave_scheme(key: str = "rrtm")
```

- `key`：方案名称。

目前支持的方案和对应的值如下：

```python
{
    "off": 0,
    "dudhia": 1,
    "goddard": 2,
    "cam": 3,
    "rrtmg": 4,
    "new-goddard": 5,
    "flg": 7,
    "rrtmg-k": 14,
    "gfdl": 99
}
```

### `get_cumulus_scheme`

积云参数化方案选择。将对应的名称映射为namelist中的整数值。

```python
def get_cumulus_scheme(key: str = "kf")
```

- `key`：方案名称。

目前支持的方案和对应的值如下：

```python
{
    "off": 0,
    "kf": 1,
    "bmj": 2,
    "gf": 3,
    "old-sas": 4,
    "grell-3": 5,
    "tiedtke": 6,
    "zmf": 7,
    "kf-cup": 10,
    "mkf": 11,
    "kiaps-sas": 14,
    "nt": 16,
    "gd": 93,
    "nsas": 96,
    "old-kf": 99
}
```

### `get_pbl_scheme`

边界层参数化方案选择。将对应的名称映射为namelist中的整数值。

```python
def get_pbl_scheme(key: str = "ysu")
```

- `key`：方案名称。

目前支持的方案和对应的值如下：

```python
{
    "off": 0,
    "ysu": 1,
    "myj": 2,
    "qe": 4,
    "mynn2": 5,
    "acm2": 7,
    "boulac": 8,
    "uw": 9,
    "temf": 10,
    "shin-hong": 11,
    "gbm": 12,
    "eeps": 16,
    "keps": 17,
    "mrf": 99
}
```

### `get_surface_layer_scheme`

地表物理参数化方案选择。将对应的名称映射为namelist中的整数值。

```python
def get_surface_layer_scheme(key: str = "mo")
```

- `key`：方案名称。

目前支持的方案和对应的值如下：

```python
{
    "off": 0,
    "mm5": 1,
    "mo": 2,
    "qnse": 4,
    "mynn": 5,
    "px": 7,
    "temf": 10,
    "old-mm5": 91
}
```

### `get_land_surface_scheme`

陆面参数化方案选择。将对应的名称映射为namelist中的整数值。

```python
def get_land_surface_scheme(key: str = "noah")
```

- `key`：方案名称。

目前支持的方案和对应的值如下：

```python
{
    "off": 0,
    "slab": 1,
    "noah": 2,
    "ruc": 3,
    "noah-mp": 4,
    "clm4": 5,
    "px": 7,
    "ssib": 8
}
```