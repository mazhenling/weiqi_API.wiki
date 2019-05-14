# 查看视频列表

## 

### Request schema

```
POST /vedio/list
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `course_id `           | 课程id       | `int`  | 1              | `Yes` ||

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
                "id": 3,
                "course_id": 3,
                "url": "dsfds",
                "title": "fdsf",
                "content": "dsfdsf",
                "create_time_stamp": 1557822072,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-14 16:21",
                "update_time": "1970-01-01 08:00"
            },
            {
                "id": 2,
                "course_id": 3,
                "url": "dsfds",
                "title": "fdsf",
                "content": "dsfdsf",
                "create_time_stamp": 1557822014,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-14 16:20",
                "update_time": "1970-01-01 08:00"
            },
            {
                "id": 1,
                "course_id": 3,
                "url": "dsfds",
                "title": "fdsf",
                "content": "dsfdsf",
                "create_time_stamp": 0,
                "update_time_stamp": 1557822577,
                "status": 1,
                "create_time": "1970-01-01 08:00",
                "update_time": "2019-05-14 16:29"
            }
        ]
    }
}
```
