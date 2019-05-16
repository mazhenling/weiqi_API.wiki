# 修改视频内容

## 

### Request schema

```
POST /vedio/update
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `id `           |   视频id       | `int`  | 1              | `Yes` ||
| `url `           | 视频链接           | `string`  | 'mzl'              | `Yes` ||
| `title `           | 标题        | `string`  | 'qwe'              | `No` |
| `content `           | 内容描述       | `string`  | 'qwe'              | `No` |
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
