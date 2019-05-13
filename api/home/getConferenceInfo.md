# 根据id查询会议信息
## 

### Request schema

```
POST /home/get-conference-info
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `type`             | 会议类型       | `string` |'registration'| Yes  |

### Error code

| 值       | 含义                         |
| ---      | ---                         |


### Sample response

```json
{
    "code": 0,
    "data": {
        "info": {
            "id": 1,
            "type": "registration",
            "content": "errr",
            "title": "test",
            "status": 1,
            "create_time_stamp": 1553481801332,
            "update_time_stamp": 1553482117025,
            "create_time": "2019-03-25 10:43",
            "update_time": "2019-03-25 10:48"
        }
    }
}
```
