# 上传单个私密文件

## 

### Request schema

```
POST /common/upload/private-file
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `asset` | 文件分类（和后端统一好）       | `string`     | vedio: 视频类; homework: 作业中图片   | `Yes` |
| `file `     | 上传文件（单个）          | `file`  |           | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "url": "http://private-file.dftyweiqi.com/weiqi/upload/home/homework/2019/05/16/1558010906/514.docx",
    }
}
```
