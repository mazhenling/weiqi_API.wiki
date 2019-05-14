# 激活课程

## 

### Request schema

```
POST /course/activate
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `activation_code `           | 激活码           | `string`  | '918A17C2-F2A4-F059-EA7A-EF7EF345501D'              | `Yes` ||
| `course_id `           | 课程id        | `int`  | '3'              | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300300` | 课程不存在          |
| `300303` | 激活码无效或者与课程不匹配          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
