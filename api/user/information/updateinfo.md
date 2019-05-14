# 更改用户信息

## 

### Request schema

```
POST /user/information/update-info
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `nickname `           | 用户名           | `string`  | 'mzl'              | `No` ||
| `phone `           | 电话        | `string`  | '18515003350'              | `No` |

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
