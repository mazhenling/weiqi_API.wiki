# 添加首页含绑定链接的信息
## 

### Request schema

```
POST /home/add-home-info-special
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |
| `type`             |  首页信息类型   | `string`    | co：合作单位,technique：技术支持,sponsor：赞助商  | ·Yes·   |
| `content`             |   信息内容     | `string`    | '欢迎'  | No   |
| `img_urls`             |   图片链接     | `array`    | ['http://multi-file.tc4ldl.com/123.jpg']  | No   |
| `bound_url`             |   绑定的链接     | `string`    | 'www.baidu.com'  | No   |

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
