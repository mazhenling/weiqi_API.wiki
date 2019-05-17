# 查看视频列表

## 

### Request schema

```
POST /vedio/list
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |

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
                "id": 5,
                "account_id": 20,
                "url": {
                    "url": "",
                    "filename": ""
                },
                "title": "这是视频名称2",
                "content": "视频内容2",
                "img": {
                    "url": "",
                    "filename": ""
                },
                "create_time_stamp": 1557922463,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-15 20:14",
                "update_time": "1970-01-01 08:00"
            },
            {
                "id": 4,
                "account_id": 20,
                "url": {
                    "url": "",
                    "filename": ""
                },
                "title": "这是视频名称2",
                "content": "视频内容2test",
                "img": {
                    "url": "",
                    "filename": ""
                },
                "create_time_stamp": 1557922434,
                "update_time_stamp": 1557923108,
                "status": 1,
                "create_time": "2019-05-15 20:13",
                "update_time": "2019-05-15 20:25"
            }
        ]
    }
}
```
