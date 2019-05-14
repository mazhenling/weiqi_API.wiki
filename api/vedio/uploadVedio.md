# 新增视频

## 

### Request schema

```
POST /vedio/upload
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `course_id `           | 课程id       | `int`  | 1              | `Yes` ||
| `url `           | 视频链接           | `string`  | 'mzl'              | `Yes` ||
| `title `           | 标题        | `string`  | 'qwe'              | `No` |
| `content `           | 内容描述       | `string`  | 'qwe'              | `Np` |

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
