# 专家账号列表

## 

### Request schema

```
POST /user/account/expert-list
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `condition`       | 查询条件       | `array` | ['classification'=>['暂无分类','Antennas']]            | `No` 默认全部 |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |

### Sample response

```json
{
    "code": 0,
    "data": [
        {
            "id": 2,
            "email": "1@2.com",
            "name": "a",
            "classification": "Antennas",
            "status": 1,
            "account": {
                "id": 13,
                "email": "1@2.com",
                "password": "1",
                "type": 2,
                "status": 1,
                "create_time_stamp": 1554178244,
                "update_time_stamp": 0,
                "create_time": "1970-01-19 07:42",
                "update_time": "1970-01-01 08:00"
            }
        },
        {
            "id": 1,
            "email": "1@1.com",
            "name": "m",
            "classification": "Electromagnetic Field and Microwave Technologies",
            "status": 1,
            "account": {
                "id": 12,
                "email": "1@1.com",
                "password": "1",
                "type": 2,
                "status": 1,
                "create_time_stamp": 1554178244,
                "update_time_stamp": 0,
                "create_time": "1970-01-19 07:42",
                "update_time": "1970-01-01 08:00"
            }
        }
    ]
}
```
