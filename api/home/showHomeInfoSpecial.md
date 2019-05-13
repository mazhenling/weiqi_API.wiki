# 查询首页特殊信息
## 

### Request schema

```
POST /home/show-home-info-special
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
    "data": {                 co：合作单位,technique：技术支持,sponsor：赞助商
        "list": {
            "co": [
                {
                    "id": 1,
                    "type": "co",
                    "content": "asdf",
                    "img_urls": [
                        "http://multi-file.tc4ldl.com/789.jpg"
                    ],
                    "bound_url": "www.google.com",
                    "status": 1,
                    "create_time_stamp": 1552463257690,
                    "update_time_stamp": 1552463535978,
                    "create_time": "2019-03-13 07:47",
                    "update_time": "2019-03-13 07:52"
                }
            ],
            "technique": [],
            "sponsor": []
        }
    }
}
```
