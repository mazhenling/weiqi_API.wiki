# 提交作业

## 

### Request schema

```
POST /homework/submit
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `class_id `           | 课节id           | `int`  | 3              | `Yes` |
| `homework_id `           | 作业id           | `int`  | 3              | `Yes` |
| `content_word `           | 内容        | `string`  | '内容'              | `No` |
| `content_img `           | 图片        | `array`  | ['http://file.dftyweiqi.com/weiqi/upload/recommend/2019/05/16/1558010685/514.docx']| `No` |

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
