# 发布作业

## 

### Request schema

```
POST /homework/release
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `course_id `           | 课程名           | `int`  | 3              | `Yes` ||
| `title `           | 题目        | `string`  | 'qwe'              | `No` |
| `introduction `           | 介绍        | `string`  | 'qwe'              | `No` |
| `end_time `           | 截止时间      | `string`  | '2019.5.6'              | `No` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
