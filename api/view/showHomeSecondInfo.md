# 查询二级页面信息
## 

### Request schema

```
POST /home/show-home-second-info
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |


### Sample response

```json
{
    "code": 0,
    "data": {
        "picture": [           首页大图列表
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
        "list": {                   committees:委员会,schedule:日程表,view:景色
            "committees": [
                {
                    "id": 1,
                    "type": "committees",
                    "content": "ghjk",
                    "status": 1,
                    "create_year": 0,
                    "create_time_stamp": 1552463890682,
                    "update_time_stamp": 1552464965520,
                    "create_time": "2019-03-13 07:58",
                    "update_time": "2019-03-13 08:16"
                }
            ],
            "schedule": [],
            "view": []
        }
    }
}
```
