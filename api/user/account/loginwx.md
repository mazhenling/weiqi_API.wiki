# 小程序登录

## 

### Request schema

```
POST /user/account/login-wx
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `code` | 小程序用户码       | `string`     | '081atlrv0sYy5j1FU5uv0AM5rv0atlr8'                | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "infos": {
            "id": 21,
            "openid": "o5vf15ZxdpGHWpG1bNj2ebk-yuMY",
            "email": "",
            "type": 0,
            "status": 1,
            "create_time_stamp": 1557851420,
            "update_time_stamp": 0,
            "create_time": "2019-05-15 00:30",
            "update_time": "1970-01-01 08:00"
        },
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiIsImp0aSI6IndlaXFpLWp3dCJ9.eyJpc3MiOiJodHRwOlwvXC9keHh5Y3kuYmp0dS5lZHUuY24iLCJhdWQiOiJodHRwOlwvXC9keHh5Y3kuYmp0dS5lZHUuY25cL2FkbWluIiwianRpIjoid2VpcWktand0IiwiaWF0IjoxNTU3OTA3MTkzLCJleHAiOjE1ODM4MjcxOTMsInBheWxvYWQiOnsiaWQiOjIxLCJ0eXBlIjowfX0.Ulk_rHYjARd193Hkpwbb2yocgOkmdeEQBQ1NfEju3wA",
        "is_new": 0
    }
}
```
