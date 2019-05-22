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
{																															//用户为老师时，为以下内容   学生端返回内容在下面
    "code": 0,
    "data": {
        "list": [
            {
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
                "activation_code": "824FE165-9EF5-DBAF-B75E-460F2B6E12AD",
                "activate_time": 0,
                "create_time_stamp": 1557923537,
                "update_time_stamp": 1557923572,
                "status": 1,
                "create_time": "2019-05-15 20:32",
                "update_time": "2019-05-15 20:32",
                "classList": [																	//课节信息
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
                    }
                ]
            }
        ]
    }
}

{
    "code": 0,
    "data": {
        "list": [
            {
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
                "status": 1,
                "create_time": "2019-05-15 20:32",
                "update_time": "2019-05-15 20:32",
								"process_rate": "100%"											//课程学习进度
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
