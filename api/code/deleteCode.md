# 删除激活码

## 

### Request schema

```
POST /code/delete
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `id `           | 激活码id           | `int`  | 4              | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |
| `300305` | 激活码已被使用，无法删除          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
