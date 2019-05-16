# 获取用户信息

## 

### Request schema

```
POST /user/information/get-info
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300104`      | `无效的账户`                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "user_info": {
            "id": 4,
            "account_id": 20,
            "nickname": "",
            "phone": "",
            "create_time_stamp": 1557800053,
            "update_time_stamp": 0,
            "status": 1,
            "create_time": "2019-05-14 10:14",
            "update_time": "1970-01-01 08:00"
        }
    }
}
```
