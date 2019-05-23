# 审核老师账号

## 

### Request schema

```
POST /user/account/check
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `id`    | `老师账号id`            | `int`       | 1| `Yes`   |
| `pass`    | `是否通过`            | `int`       | 1通过，0不通过| `Yes`   |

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
