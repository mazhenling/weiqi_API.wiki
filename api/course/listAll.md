# 所有课程列表

## 

### Request schema

```
POST /course/list-all
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |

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
                "account_id": 20,
                "name": "mzl",
                "catalog": "mzl",
                "introduction": "mzl",
                "start_time": "mzl",
                "end_time": "mzl",
                "can_experience": 1,
                "experience_url": "https://www.baidu.com/",
                "activate_time": 0,
                "create_time_stamp": 1557802688,
                "create_time": "2019-05-14 10:58",
                "teacher": {
                    "id": 4,
                    "account_id": 20,
                    "nickname": "mzl",
                    "phone": "18515003350",
                    "create_time_stamp": 1557800053,
                    "update_time_stamp": 1557801529,
                    "status": 1,
                    "create_time": "2019-05-14 10:14",
                    "update_time": "2019-05-14 10:38"
                }
            }
        ]
    }
}
```
