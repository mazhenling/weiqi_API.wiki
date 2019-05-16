# 查看视频信息

## 

### Request schema

```
POST /vedio/info
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `id `           | 视频id       | `int`  | 1              | `Yes` ||

### Error code

| 值       | 含义                         |
| ---      | ---                         |
| `300200` | 权限不足          |

### Sample response

```json
{
    "code": 0,
    "data": {
        "info": {
            "id": 4,
            "account_id": 20,
            "url": {								//链接
                        "url": "http://private-file.dftyweiqi.com/weiqi/upload/home/homework/2019/05/16/1558010906/514.docx",
                        "filename": "514.docx"
                 },
            "title": "这是视频名称2",
            "content": "视频内容2test",
            "img": {											//封面图
                        "url": "http://private-file.dftyweiqi.com/weiqi/upload/home/homework/2019/05/16/1558010906/514.docx",
                        "filename": "514.docx"
                 },
            "create_time_stamp": 1557922434,
            "update_time_stamp": 1557923108,
            "status": 1,
            "create_time": "2019-05-15 20:13",
            "update_time": "2019-05-15 20:25"
        }
    }
}
```
