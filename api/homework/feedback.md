# 批改作业

## 

### Request schema

```
POST /homework/feedback
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `id `           | 作业id           | `int`  | 3              | `Yes` ||
| `feedback `           | 批复        | `string`  | '批复'              | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
