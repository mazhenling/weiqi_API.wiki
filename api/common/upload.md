# 上传单个普通文件

## 

### Request schema

```
POST /common/upload/file
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `asset` | 文件分类（和后端统一好）       | `string`     | recommend: 推荐图片    | `Yes` |
| `file `     | 上传文件（单个）          | `file`  |           | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "url": "http://multi-file.tc4ldl.com/agri/upload/declare/2018/11/17/74c41dfef953e71a9ecf28533d15cbb4",
    }
}
```
