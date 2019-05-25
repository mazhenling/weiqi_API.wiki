# 课节已发布作业列表

## 

### Request schema

```
POST /homework/class-homework-list
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `class_id`             | 课节id           | `int`       | 3               | `Yes`   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "list": [
            {
                "id": 2,
                "class_id": 6,
                "title": "题目",
                "introduction": "内容",
                "end_time": "截止时间",
                "before": 0,
                "create_time_stamp": 1557927487,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-15 21:38",
                "update_time": "1970-01-01 08:00"
            }
        ]
    }
}
```
