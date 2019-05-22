# 获取课程作业要求信息

## 

### Request schema

```
POST /homework/info
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `homework_id`             | 作业id           | `int`       | 3               | `Yes`   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |

### Sample response

```json
{																																	//老师和管理员端
    "code": 0,
    "data": {
        "info": {
            "id": 2,
            "class_id": 6,
            "title": "题目",
            "introduction": "内容",
            "end_time": "截止时间",
            "create_time_stamp": 1557927487,
            "update_time_stamp": 0,
            "status": 1,
            "create_time": "2019-05-15 21:38",
            "update_time": "1970-01-01 08:00"
        }
    }
}
{																																		//学生端
    "code": 0,
    "data": {
        "info": {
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
            "update_time": "1970-01-01 08:00",
            "is_finish": 1,														//已完成为1，未完成为0且无detail字段
            "detail": {								//已提交信息
                "id": 2,	
                "homework_id": 2,
                "class_id": 0,
                "account_id": 21,
                "content_word": "内容",
                "content_img": [
                    {
                        "url": "http://private-file.dftyweiqi.com/weiqi/upload/home/homework/2019/05/16/1558010906/514.docx",
                        "filename": "514.docx"
                    }
                ],
                "feedback": "",
                "has_feedback": 1,
                "create_time_stamp": 1558011067,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-16 20:51",
                "update_time": "1970-01-01 08:00"
            }
        }
    }
}
```
