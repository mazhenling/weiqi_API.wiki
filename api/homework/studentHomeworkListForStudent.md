# 学生已提交作业列表

## 

### Request schema

```
POST /homework/my-list
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `class_id`             | 课程id           | `int`       | 3               | `Yes`   |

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
                "create_time_stamp": 1557928249,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-15 21:50",
                "update_time": "1970-01-01 08:00"
            }
        ]
    }
}
```
