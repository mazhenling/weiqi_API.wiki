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
        "url": "http://file.dftyweiqi.com/weiqi/upload/recommend/2019/05/16/1558010685/514.docx"
    }
}
```
