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
                "id": 3,
                "course_id": 4,
                "account_id": 1,
                "activation_code": "6EB9982D-B078-73BE-C403-2F8978ED350F",
                "create_time_stamp": 1558150787,
                "update_time_stamp": 0,
                "is_used": 0,
                "status": 1,
                "create_time": "2019-05-18 11:39",
                "update_time": "1970-01-01 08:00",
                "teacherInfo": {
                    "id": 5,
                    "account_id": 1,
                    "nickname": "admin",
                    "phone": "13xxxxxxxxx",
                    "create_time_stamp": 1557741127,
                    "update_time_stamp": 0,
                    "status": 1,
                    "create_time": "2019-05-13 17:52",
                    "update_time": "1970-01-01 08:00"
                }
            },
            {
                "id": 2,
                "course_id": 4,
                "account_id": 1,
                "activation_code": "116F8BF6-8C1E-EF10-CFA4-AD73B1E8C7E7",
                "create_time_stamp": 1558150785,
                "update_time_stamp": 0,
                "is_used": 0,
                "status": 1,
                "create_time": "2019-05-18 11:39",
                "update_time": "1970-01-01 08:00",
                "teacherInfo": {
                    "id": 5,
                    "account_id": 1,
                    "nickname": "admin",
                    "phone": "13xxxxxxxxx",
                    "create_time_stamp": 1557741127,
                    "update_time_stamp": 0,
                    "status": 1,
                    "create_time": "2019-05-13 17:52",
                    "update_time": "1970-01-01 08:00"
                }
            },
            {
                "id": 1,
                "course_id": 4,
                "account_id": 1,
                "activation_code": "46C1C759-463D-B746-88C6-BAA17839BADE",
                "create_time_stamp": 1558061346,
                "update_time_stamp": 0,
                "is_used": 1,
                "status": 1,
                "create_time": "2019-05-17 10:49",
                "update_time": "1970-01-01 08:00",
                "teacherInfo": {
                    "id": 5,
                    "account_id": 1,
                    "nickname": "admin",
                    "phone": "13xxxxxxxxx",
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
