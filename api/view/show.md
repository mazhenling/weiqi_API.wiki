# 获取所有一级和二级页面信息

## 

### Request schema

```
POST /home/show
```

### Params

| 参数             | 描述       | 类型 |默认值/示例| 必须  |
| ---             | ---       | ---    | ---    | ---   |

### Error code

| 值       | 含义                         |
| ---      | ---                         |


### Sample response

```json
{
    "code": 0,
    "data": {
        "home_info": {
            "picture": [
                {
                    "id": 1,
                    "type": "picture",
                    "content": "asdf",
                    "img_urls": [
                        "456.jpg"
                    ],
                    "status": 1,
                    "create_time_stamp": 1552461885244,
                    "update_time_stamp": 1552462958390,
                    "create_time": "2019-03-13 15:24",
                    "update_time": "2019-03-13 15:42"
                }
            ],
            "welcome": [],
            "view": [],
            "contact": []
        },
        "home_info_special": {
            "co": [
                {
                    "id": 1,
                    "type": "co",
                    "content": "asdf",
                    "img_urls": [
                        "789.jpg"
                    ],
                    "bound_url": "www.google.com",
                    "status": 1,
                    "create_time_stamp": 1552463257690,
                    "update_time_stamp": 1552463535978,
                    "create_time": "2019-03-13 15:47",
                    "update_time": "2019-03-13 15:52"
                }
            ],
            "technique": [],
            "sponsor": []
        },
        "home_second_info": {
            "committees": [
                {
                    "id": 1,
                    "type": "committees",
                    "content": "ghjk",
                    "status": 1,
                    "create_year": 0,
                    "create_time_stamp": 1552463890682,
                    "update_time_stamp": 1552464965520,
                    "create_time": "2019-03-13 15:58",
                    "update_time": "2019-03-13 16:16"
                }
            ],
            "schedule": [],
            "release": [],
            "view": []
        },
        "home_second_info_special": {
            "news": [
                {
                    "id": 1,
                    "type": "news",
                    "title": "pious",
                    "content": "ghjks",
                    "status": 1,
                    "create_year": 0,
                    "create_time_stamp": 1552465292489,
                    "update_time_stamp": 1552465392471,
                    "create_time": "2019-03-13 16:21",
                    "update_time": "2019-03-13 16:23"
                }
            ],
            "matters": []
        },
        "download_list": [
            {
                "id": 3,
                "file_name": "12345678912-34567891234-56789123456-789123456789",
                "url": "123456789123456789123456789123456789123456789.jpg",
                "create_time_stamp": 1553318869639,
                "times_of_download": 0,
                "status": 1,
                "create_time": "2019-03-23 13:27"
            },
            {
                "id": 2,
                "file_name": "12345678912-34",
                "url": "1234567891234.jpg",
                "create_time_stamp": 1553318818124,
                "times_of_download": 0,
                "status": 1,
                "create_time": "2019-03-23 13:26"
            },
            {
                "id": 1,
                "file_name": "123",
                "url": "123.jpg",
                "create_time_stamp": 1553318754045,
                "times_of_download": 0,
                "status": 1,
                "create_time": "2019-03-23 13:25"
            }
        ]
    }
}
```
