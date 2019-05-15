# 删除二级页面含题目的信息
## 

### Request schema

```
POST /home/delete-home-second-info-special
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |
| `id`             |  二级页面含题目的信息序号   | `int`    | 1  | ·Yes·   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| 300200      | 用户无此操作权限                         |


### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
