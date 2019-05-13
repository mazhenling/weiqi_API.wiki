# 查询首页信息
## 

### Request schema

```
POST /home/show-home-info
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---           | ---       | ---               | ---   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |


### Sample response

```json
{
    "code": 0,
    "data": {
        "list": {                     picture：大图，welcome：欢迎信息，view：景色，contact：联系我们
            "picture": [
                {
                    "id": 1,
                    "type": "picture",
                    "content": "asdf",
                    "img_urls": [
                        "http://multi-file.tc4ldl.com/456.jpg"
                    ],
                    "status": 1,
                    "create_time_stamp": 1552461885244,
                    "update_time_stamp": 1552462958390,
                    "create_time": "2019-03-13 07:24",
                    "update_time": "2019-03-13 07:42"
                }
            ],
            "welcome": [],
            "view": [],
            "contact": []
        }
    }
}
```
