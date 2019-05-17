# 查看课节信息

## 

### Request schema

```
POST /class/info
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `id `           | 课节id           | `int`  | 4              | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "info": {
            "id": 6,
            "course_id": 4,
            "title": "标题",
            "order": "顺序",
            "intro": "介绍test",
            "create_time_stamp": 1557924719,
            "update_time_stamp": 1557925455,
            "status": 1,
            "create_time": "2019-05-15 20:51",
            "update_time": "2019-05-15 21:04",
            "vedioList": [
                {
                    "id": 3,
                    "class_id": 6,
                    "vedio_id": 5,
                    "status": 1,
                    "vedio": {
                        "id": 5,
                        "account_id": 20,
                        "url": "这是视频链接2",
                        "title": "这是视频名称2",
                        "content": "视频内容2",
                        "create_time_stamp": 1557922463,
                        "update_time_stamp": 0,
                        "status": 1,
                        "create_time": "2019-05-15 20:14",
                        "update_time": "1970-01-01 08:00"
                    }
                },
                {
                    "id": 2,
                    "class_id": 6,
                    "vedio_id": 4,
                    "status": 1,
                    "vedio": {
                        "id": 4,
                        "account_id": 20,
                        "url": "这是视频链接2",
                        "title": "这是视频名称2",
                        "content": "视频内容2test",
                        "create_time_stamp": 1557922434,
                        "update_time_stamp": 1557923108,
                        "status": 1,
                        "create_time": "2019-05-15 20:13",
                        "update_time": "2019-05-15 20:25"
                    }
                }
            ]
        }
    }
}
```
