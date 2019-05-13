# 注册账户

## 

### Request schema

```
POST /user/account/register
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `email`       | 用户邮件       | `string` | '16301126@bjtu.edu.cn'            | `Yes` |
| `password `       | 密码           | `string`  | '1'                   | `Yes` |
| `passwordConfirm` | 重复密码       | `string`  | '1'                   | `Yes` |
| `nickname `           | 用户名           | `string`  | 'mzl'              | `No` ||
| `phone `           | 电话           | `string`  | '13xxxxxxxxx'              | `No` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300105` | 用户已存在          |
| `300102` | 两次密码不匹配                   |

### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
