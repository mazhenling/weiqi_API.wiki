# 修改首页特殊信息
## 

### Request schema

```
POST /home/update-home-info-special
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |
| `id`             |  首页信息序号   | `int`    | 1  | ·Yes·   |
| `content`             |   信息内容     | `string`    | '欢迎ni'  | No   |
| `img_urls`             |   图片链接     | `array`    | ['http://multi-file.tc4ldl.com/456.jpg']  | No   |
| `bound_url`             |   绑定的链接     | `string`    | 'www.google.com'  | No   |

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
