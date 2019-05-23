# 查看通知列表

## 

### Request schema

```
POST /show/notify/list
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "list": [
            {
                "id": 2,
                "content": "内容2",
                "create_time_stamp": 1558624100,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-23 23:08",
                "update_time": "1970-01-01 08:00"
            },
            {
                "id": 1,
                "content": "内容1update",
                "create_time_stamp": 1558624097,
                "update_time_stamp": 1558624136,
                "status": 1,
                "create_time": "2019-05-23 23:08",
                "update_time": "2019-05-23 23:08"
            }
        ]
    }
}
```
