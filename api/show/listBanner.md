# 查看推荐列表

## 

### Request schema

```
POST /show/banner/list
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
                "id": 2,
                "content": "内容2",
                "img": {
                    "url": "http://file.dftyweiqi.com/weiqi/upload/recommend/2019/05/23/1558623370/本人身份证2.jpg",
                    "filename": "本人身份证2.jpg"
                },
                "url": "www.baidu.com",
                "create_time_stamp": 1558623562,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-23 22:59",
                "update_time": "1970-01-01 08:00"
            },
            {
                "id": 1,
                "content": "内容update",
                "img": {
                    "url": "http://file.dftyweiqi.com/weiqi/upload/recommend/2019/05/23/1558623370/本人身份证2.jpg",
                    "filename": "本人身份证2.jpg"
                },
                "url": "www.baidu.com",
                "create_time_stamp": 1558623529,
                "update_time_stamp": 1558623786,
                "status": 1,
                "create_time": "2019-05-23 22:58",
                "update_time": "2019-05-23 23:03"
            }
        ]
    }
}
```
