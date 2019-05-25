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
                "id": 4,
                "account_id": 20,
                "name": "课程名字",
                "img": {
                    "url": "http://private-file.dftyweiqi.com/weiqi/upload/recommend/2019/05/19/1558260617/本人身份证2.jpg",
                    "filename": "本人身份证2.jpg"
                },
                "catalog": "课程目录",
                "introduction": "课程介绍test",
                "short_introduction": "简介",
                "start_time": "开始时间",
                "end_time": "结束时间",
                "can_experience": 1,
                "experience_url": "体验视频链接",
                "activate_time": 2,
                "create_time_stamp": 1557923537,
                "update_time_stamp": 1557923572,
                "create_time": "2019-05-15 20:32",
                "update_time": "2019-05-15 20:32",
                "teacher": {
                    "id": 4,
                    "account_id": 20,
                    "nickname": "这是用户名",
                    "phone": "18515003350",
                    "create_time_stamp": 1557800053,
                    "update_time_stamp": 1557801529,
                    "status": 1,
                    "create_time": "2019-05-14 10:14",
                    "update_time": "2019-05-14 10:38"
                },
                "classList": [
                    {
                        "id": 6,
                        "course_id": 4,
                        "title": "标题",
                        "order": "顺序",
                        "intro": "介绍test",
                        "create_time_stamp": 1557924719,
                        "update_time_stamp": 1557925455,
                        "status": 1,
                        "create_time": "2019-05-15 20:51",
                        "update_time": "2019-05-15 21:04"
                    },
                    {
                        "id": 5,
                        "course_id": 4,
                        "title": "标题",
                        "order": "顺序",
                        "intro": "介绍",
                        "create_time_stamp": 1557924666,
                        "update_time_stamp": 0,
                        "status": 1,
                        "create_time": "2019-05-15 20:51",
                        "update_time": "1970-01-01 08:00"
                    }
                ]
            }
        ]
    }
}
```
