# 发布作业

## 

### Request schema

```
POST /homework/release
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `class_id `           | 课节id           | `int`  | 3              | `Yes` |
| `title `           | 题目        | `string`  | '题目'              | `No` |
| `introduction `           | 介绍        | `string`  | '介绍'              | `No` |
| `end_time `           | 截止时间      | `string`  | '2019.5.6'              | `No` |
| `before `           | 是否为课前作业           | `int`  | 1为课前，0为课后作业              | `Yes` |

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
