# 新增通知

## 

### Request schema

```
POST /show/notify/add
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `content `           | 内容描述       | `string`  | '内容描述'              | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
