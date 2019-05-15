# 根据id查询二级页面含题目的信息
## 

### Request schema

```
POST /home/get-home-second-info-special
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `id`             | 信息序号       | `int` |1| Yes  |

### Error code

| 值       | 含义                         |
| ---      | ---                         |


### Sample response

```json
{
    "code": 0,
    "data": {
        "info": {
            "id": 1,
            "type": "news",
            "title": "pious",
            "content": "ghjks",
            "status": 1,
            "create_year": 0,
            "create_time_stamp": 1552465292489,
            "update_time_stamp": 1552465392471,
            "create_time": "2019-03-13 16:21",
            "update_time": "2019-03-13 16:23"
        }
    }
}
```
