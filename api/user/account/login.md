# 登录账户

## 

### Request schema

```
POST /user/account/login
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `email` | 用户昵称       | `string`     | '1@1.com'                | `Yes` |
| `password `     | 密码          | `string`  | '1'          | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300100` | 用户不存在          |
| `300101` | 密码不正确                   |

### Sample response

```json
{
    "code": 0,
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiIsImp0aSI6IndlaXFpLWp3dCJ9.eyJpc3MiOiJodHRwOlwvXC9keHh5Y3kuYmp0dS5lZHUuY24iLCJhdWQiOiJodHRwOlwvXC9keHh5Y3kuYmp0dS5lZHUuY25cL2FkbWluIiwianRpIjoid2VpcWktand0IiwiaWF0IjoxNTU3NzQxMzQwLCJleHAiOjE1ODM2NjEzNDAsInBheWxvYWQiOnsiZW1haWwiOiIxQDEuY29tIiwidHlwZSI6MH19.r9DorGJMz0kWkNQ55Jew47CVFBm7RSBM4xfhPJXvrWw",
        "info": {
            "id": 19,
            "union_id": "",
            "email": "1@1.com",
            "type": 0,
            "status": 1,
            "create_time_stamp": 1557741127,
            "update_time_stamp": 0,
            "create_time": "2019-05-13 17:52",
            "update_time": "1970-01-01 08:00",
            "teacher": {
                "id": 3,
                "account_id": 19,
                "nickname": "",
                "phone": "",
                "create_time_stamp": 1557741127,
                "update_time_stamp": 0,
                "status": 1,
                "create_time": "2019-05-13 17:52",
                "update_time": "1970-01-01 08:00"
            }
        }
    }
}
```
