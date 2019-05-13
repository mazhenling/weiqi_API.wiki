# API Schema

## HOST

接口以 `HTTP` 协议进行通信

- 生产

```
http://47.100.7.139:8081/
```

## 请求方法

默认为 `POST` ，除非特别指定则使用其他请求方法如 `GET`

## 请求数据格式

默认采用 `Json Body` 的传参方式，请求 `Header` 设置为

```
Content-Type: application/json
```

## 请求响应

数据响应格式为

```json
{
    "server_time": 231311321, // 响应时间
    "retry_flag": 1,
    "display_message": "",
    "code": 0,
    "message": "",
    "result": {
    },
}
```

- 正常返回时 `code` 为 `0` ，异常情况在各个接口都有说明

- 返回的数据要遵循 `key-value` 的格式

## 公共请求参数
```json
{
    request_time: 12031,
    token: "", // 放在header中
}
```
