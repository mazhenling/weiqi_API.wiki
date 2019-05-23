# 查看通知信息

## 

### Request schema

```
POST /show/notify/info
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `id `           | 通知id       | `int`  | 1              | `Yes` |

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
            "content": "内容1update",
            "create_time_stamp": 1558624097,
            "update_time_stamp": 1558624136,
            "status": 1,
            "create_time": "2019-05-23 23:08",
            "update_time": "2019-05-23 23:08"
        }
    }
}
```
