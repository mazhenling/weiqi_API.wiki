# 更改用户信息

## 

### Request schema

```
POST /user/information/update-info
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `prefix `           | 称呼           | `string`  | 'Mr'              | `Yes` ||
| `first_name `           | 名           | `string`  | '振领'              | `Yes` |
| `last_name `           | 姓           | `string`  | '马'              | `Yes` |
| `organisation_or_company`           | 组织或公司名           | `string`  | 'BJTU'| `Yes` |
| `position_or_title_in_organisation `          | 组织职位或头衔           | `string`  | 'student'         | `Yes` |
| `gender `         | 性别           | `int`  | 1：男 2：女         | `Yes` |
| `nationality_id `         | 国籍序号           | `int`  | 44         | `Yes` |
| `address `         | 住址           | `string`  | 'bjtu16'         | `Yes` |
| `city `         | 城市           | `string`  | 'beijing'         | `Yes` |
| `state `         | 州邦           | `string`  | 'beijing'         | `Yes` |
| `Pin_or_ZIP_or_Postal_code `         | 邮政编码           | `string`  | '100045'         | `Yes` |
| `work_phone `         | 工作电话           | `string`  | '8888888'         | `Yes` |
| `mobile `         | 移动电话           | `string`  | '13501304766'         | `Yes` |
| `ieee_membership_number `         | 会员号           | `string`  | '8888888'         | `Yes` |
| `passport_number `         | 护照号           | `string`  | '8888888'         | `Yes` |
| `date_of_birth `         | 出生日期           | `string`  | '1998-06-14'         | `Yes` |
| `place_of_issue_of_passport `         | 护照签发地           | `string`  | 'China'         | `Yes` |
| `date_of_expiry_of_passport `         | 护照过期日期           | `string`  | '2019-09-09'         | `Yes` |
| `date_of_issue_of_passport `         | 护照签发日期           | `string`  | '2019-09-23'         | `Yes` |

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
