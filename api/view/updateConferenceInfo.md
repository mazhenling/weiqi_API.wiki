# 根据type修改会议信息
## 

### Request schema

```
POST /home/update-conference-info
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |
| `type`             |   会议类型     | `string`    | registration,schedule,committees,venue  | No   |
| `title`             |   信息题目     | `string`    | 'pious'  | No   |
| `content`             |   信息内容     | `string`    | 'ghjks'  | No   |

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
