# 修改密码

## 

### Request schema

```
POST /user/account/changepw
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `password ` | 密码       | `string`     | 2               | `Yes` |
| `assetPw ` | 重置的密码       | `string`  | 1       | `Yes` |
| `againPw`      | 重复的重置密码     | `string`     | 1            | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300100` | 用户不存在                   |
| `300101` | 原始密码不正确                   |
| `300102` | 两次输入的密码不正确              |

### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
