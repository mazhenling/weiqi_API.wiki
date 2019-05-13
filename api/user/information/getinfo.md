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

### Sample response

```json
{
    "code": 0,
    "data": {
        "user_info": {
            "id": 1,
            "account_id": 7,
            "prefix": "Mr",
            "first_name": "振领",
            "last_name": "马",
            "organisation_or_company": "BJTU",
            "position_or_title_in_organisation": "STUDENT",
            "gender": 1,
            "nationality_id": 44,
            "address": "bjtu16",
            "city": "beijing",
            "state": "beijing",
            "Pin_or_ZIP_or_Postal_code": "100045",
            "work_phone": "8888888",
            "mobile": "13501304766",
            "ieee_membership_number": "8888888",
            "passport_number": "8888888",
            "date_of_birth": "1998-06-14",
            "place_of_issue_of_passport": "China",
            "date_of_issue_of_passport": "2019-09-23",
            "date_of_expiry_of_passport": "2019-09-09",
            "create_time_stamp": 1552470710627,
            "update_time_stamp": 1552485408823,
            "status": 1,
            "create_time": "2019-03-13 17:51",
            "update_time": "2019-03-13 21:56",
            "nationalityInfo": {
                "id": 44,
                "name_en": "China",
                "name_ch": "中国",
                "short_name": "CN",
                "code": "86",
                "create_time_stamp": 0,
                "status": 1
            },
            "email": "16301126@bjtu.edu.cn"
        }
    }
}
```
