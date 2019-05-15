# 添加二级页面含题目的信息
## 

### Request schema

```
POST /home/add-home-second-info-special
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |
| `type`             |  二级页面信息类型   | `string`    | news：新闻, matters：重要事项,release:发布征集  | ·Yes·   |
| `title`             |   信息题目     | `string`    | 'piou'  | No   |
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
