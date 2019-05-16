# 新增视频

## 

### Request schema

```
POST /vedio/upload
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `url `           | 视频链接           | `string`  | '视频链接'              | `Yes` ||
| `title `           | 标题        | `string`  | '标题'              | `No` |
| `content `           | 内容描述       | `string`  | '内容描述'              | `No` |
| `img `           | 视频封面图       | `string`  | '视频封面图'              | `No` |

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
