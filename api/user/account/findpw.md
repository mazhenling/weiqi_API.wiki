# 找回密码

## 

### Request schema

```
POST /user/account/findpw
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `email` | 邮箱       | `string`     | '16301126@bjtu.edu.cn'                | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300100` | 用户不存在          |
| `300103` | 邮箱不存在                   |

### Sample response

```json
{
    "code": 0,
    "data": true
}
```
