# 新增激活码

## 

### Request schema

```
POST /code/add
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `course_id `           | 课程id           | `int`  | 4              | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "code": "6EB9982D-B078-73BE-C403-2F8978ED350F"
    }
}
```
