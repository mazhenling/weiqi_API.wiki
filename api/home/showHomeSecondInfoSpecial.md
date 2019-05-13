# 查询二级页面含题目的信息
## 

### Request schema

```
POST /home/show-home-second-info-special
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `page`             | `页数`      | `integer`    | 1    | no   |
| `size`            | `条数`      | `integer`    | 20    | no   |
| `orderby`             | `排序`      | `array`    | ['id' => SORT_DESC]  | no , 默认提交时间逆序  |
| `condition`            | `条件`      | `array`    | ['type'=>['release']]  | no , 默认全部  |

### Error code

| 值       | 含义                         |
| ---      | ---                         |


### Sample response

```json													 news：新闻, matters：重要事项,release:发布征集
{
    "code": 0,
    "data": {
        "list": {
            "news": [
                {
                    "id": 2,
                    "type": "news",
                    "title": "23",
                    "content": "ghjks",
                    "status": 1,
                    "create_time_stamp": 1552465292489,
                    "update_time_stamp": 1552465392471,
                    "create_time": "2019-03-13 16:21",
                    "update_time": "2019-03-13 16:23"
                },
                {
                    "id": 1,
                    "type": "news",
                    "title": "pious",
                    "content": "ghjks",
                    "status": 1,
                    "create_time_stamp": 1552465292489,
                    "update_time_stamp": 1552465392471,
                    "create_time": "2019-03-13 16:21",
                    "update_time": "2019-03-13 16:23"
                }
            ],
            "matters": [],
            "release": []
        }
    }
}
```
