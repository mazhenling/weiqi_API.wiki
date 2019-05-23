# 修改推荐内容

## 

### Request schema

```
POST /show/banner/update
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `id `           |   推荐id       | `int`  | 1              | `Yes` |
| `img `           | 封面图       | `string`  | '封面图'              | `Yes` |
| `url `           | 跳转链接           | `string`  | '跳转链接'              | `No` |
| `content `           | 内容描述       | `string`  | '内容描述'              | `No` |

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
