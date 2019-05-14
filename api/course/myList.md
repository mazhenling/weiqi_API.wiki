# 学生/老师的课程列表

## 

### Request schema

```
POST /course/my-list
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
                "id": 3,
                "account_id": 20,
                "name": "mzl",
                "catalog": "mzl",
                "introduction": "mzl",
                "start_time": "mzl",
                "end_time": "mzl",
                "can_experience": 1,
                "experience_url": "https://www.baidu.com/",
                "activation_code": "918A17C2-F2A4-F059-EA7A-EF7EF345501D",
                "activate_time": 0,
                "create_time_stamp": 1557802688,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-14 10:58",
                "update_time": "1970-01-01 08:00"
            }
        ]
    }
}
```
