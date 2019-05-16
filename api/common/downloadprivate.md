# 获取私密文件下载链接

## 

### Request schema

```
POST /common/upload/download-private
```

### Params

| 参数             | 描述           | 类型      | 默认值/示例         | 必须  |
| ---             | ---           | ---       | ---               | ---   |
| `url` | 文件未加密url       | `string`     |                 | `Yes` |

### Error code

| 值       | 含义                         |
| ---      | ---                         |

### Sample response

```json
{
    "code": 0,
    "data": {
        "downloadUrl": "http://multi-file.tc4ldl.com/agri/upload/declare/2018/11/17/74c41dfef953e71a9ecf28533d15cbb4",
    }
}
```
