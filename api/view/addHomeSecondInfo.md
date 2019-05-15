# 添加二级页面信息
## 

### Request schema

```
POST /home/add-home-second-info
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |
| `type`             |  二级页面信息类型   | `string`    | committees:委员会,schedule:日程表,view:景色  | ·Yes·   |
| `content`             |   信息内容     | `string`    | 'tyui'  | No   |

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
