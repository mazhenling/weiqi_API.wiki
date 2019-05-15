# 修改课节信息

## 

### Request schema

```
POST /class/update
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `id `           | 课节id           | `int`  | 4              | `Yes` ||
| `title `           | 标题           | `string`  | '标题'              | `No` ||
| `order `           | 顺序        | `string`  | '顺序'              | `No` |
| `intro `           | 介绍        | `string`  | '介绍'              | `No` |
| `vedio_ids `           | 视频id数组      | `array`  | [4,5]              | `No` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |
| `300304` | 视频非本人上传，权限不足          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "status": true
    }
}
```
