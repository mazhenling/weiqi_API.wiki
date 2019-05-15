# 添加首页信息
## 

### Request schema

```
POST /home/add-home-info
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |
| `type`             |  首页信息类型   | `string`    | picture：大图，welcome：欢迎信息，view：景色，contact：联系我们  | ·Yes·   |
| `content`             |   信息内容     | `string`    | '欢迎'  | No   |
| `img_urls`             |   图片链接     | `array`    | ['http://multi-file.tc4ldl.com/123.jpg']  | No   |
### Error code

| 值       | 含义                         |
| ---      | ---                         |
| 300200      | 用户无此操作权限                         |


### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
