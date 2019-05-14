# 已审核老师账号列表

## 

### Request schema

```
POST /user/account/teacher-list-checked
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |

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
                "id": 20,
                "union_id": "",
                "password": "1",
                "email": "16301126@bjtu.edu.cn",
                "type": 2,
                "status": 1,
                "create_time_stamp": 1557800053,
                "update_time_stamp": 0,
                "create_time": "2019-05-14 10:14",
                "update_time": "1970-01-01 08:00",
                "teacher": {
                    "id": 4,
                    "account_id": 20,
                    "nickname": "",
                    "phone": "",
                    "create_time_stamp": 1557800053,
                    "update_time_stamp": 0,
                    "status": 1,
                    "create_time": "2019-05-14 10:14",
                    "update_time": "1970-01-01 08:00"
                }
            },
            {
                "id": 19,
                "union_id": "",
                "password": "2",
                "email": "1@1.com",
                "type": 2,
                "status": 1,
                "create_time_stamp": 1557741127,
                "update_time_stamp": 1557761093069,
                "create_time": "2019-05-13 17:52",
                "update_time": "51333-06-26 14:44",
                "teacher": {
                    "id": 3,
                    "account_id": 19,
                    "nickname": "",
                    "phone": "",
                    "create_time_stamp": 1557741127,
                    "update_time_stamp": 0,
                    "status": 1,
                    "create_time": "2019-05-13 17:52",
                    "update_time": "1970-01-01 08:00"
                }
            }
        ]
    }
}
```
