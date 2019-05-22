# 课程信息

## 

### Request schema

```
POST /course/info
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `course_id`             | 课程id           | `int`       | 3               | `Yes`   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "info": {
            "id": 4,
            "account_id": 20,
            "name": "课程名字",
						"img": {
                "url": "",
                "filename": ""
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
						"is_activate": 1																				//1为已激活，0为未激活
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
                    "learned": 0																			//0为未学
                    "before": -1,																			//-1 为没有课前作业，0为课前作业未完成， 1为课前作业已完成
                    "after": -1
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
                    "learned": 1																						//0为已学
                    "before": -1,
                    "afterHomeworkId": 2,																								
                    "after": 0
                }
            ]
        }
    }
}
```
