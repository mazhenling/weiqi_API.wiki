# 课程已提交作业列表

## 

### Request schema

```
POST /homework/student-homework-list
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `class_id`             | 课程id           | `int`       | 3               | `Yes`   |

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
                "account_id": 21,
                "content_word": "内容",
                "content_img": [
                    {
                        "url": "http://private-file.dftyweiqi.com/weiqi/upload/home/homework/2019/05/16/1558010906/514.docx",
                        "filename": "514.docx"
                    }
                ],
                "feedback": "",
                "create_time_stamp": 1558011067,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-16 20:51",
                "update_time": "1970-01-01 08:00",
                "student": {
                    "id": 1,
                    "account_id": 21,
                    "nickname": "mzl",
                    "gender": 1,
                    "level": 0,
                    "birth_time": "1998.8.5",
                    "create_time_stamp": 1557851420,
                    "update_time_stamp": 0,
                    "status": 1,
                    "create_time": "2019-05-15 00:30",
                    "update_time": "1970-01-01 08:00"
                }
            },
            {
                "id": 1,
                "class_id": 6,
                "account_id": 21,
                "content_word": "内容",
                "content_img": {
                    "url": "",
                    "filename": ""
                },
                "feedback": "作业批复",
                "create_time_stamp": 1557928249,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-15 21:50",
                "update_time": "1970-01-01 08:00",
                "student": {
                    "id": 1,
                    "account_id": 21,
                    "nickname": "mzl",
                    "gender": 1,
                    "level": 0,
                    "birth_time": "1998.8.5",
                    "create_time_stamp": 1557851420,
                    "update_time_stamp": 0,
                    "status": 1,
                    "create_time": "2019-05-15 00:30",
                    "update_time": "1970-01-01 08:00"
                }
            }
        ]
    }
}
```
