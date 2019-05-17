# 查看激活码列表

## 

### Request schema

```
POST /code/list
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `course_id `           | 课称id           | `int`  | 4              | `Yes` |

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
                "id": 1,
                "course_id": 4,
                "account_id": 1,
                "activation_code": "46C1C759-463D-B746-88C6-BAA17839BADE",
                "create_time_stamp": 1558061346,
                "update_time_stamp": 0,
                "is_used": 0,
                "status": 1,
                "create_time": "2019-05-17 10:49",
                "update_time": "1970-01-01 08:00"
            }
        ]
    }
}
```
