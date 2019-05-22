# 新增课程

## 

### Request schema

```
POST /course/submit
```

### Params

| 参数              | 描述           | 类型      | 默认值/示例         | 必须  |
| ---               | ---            | ---       | ---                 | ---   |
| `name `           | 课程名           | `string`  | 'mzl'              | `Yes` |
| `catalog `           | 目录        | `string`  | 'qwe'              | `Yes` |
| `introduction `           | 介绍        | `string`  | 'qwe'              | `Yes` |
| `short_introduction `           | 简介        | `string`  | 'qwe'              | `No` |
| `start_time `           | 开始时间      | `string`  | '2019.5.6'              | `Yes` |
| `end_time `           | 结束时间     | `string`  | '2019.5.13'              | `Yes` |
| `img `           | 封面图url     | `string`  | 'https://www.baidu.com/'              | `Yes` |
| `can_experience `           | 是否可体验      | `int`  | '1'  1为可体验，0为不可体验  | `Yes` |
| `experience_url `           | 体验视频链接     | `string`  | 'https://www.baidu.com/'              | `No` |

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
