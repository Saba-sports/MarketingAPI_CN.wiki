### 例外回传的格式
```
{
  "statusCode": int,  
  "errorCode": string,  
  "message": string,
  "details": {
        "newOffer": {
           ....
        }
    },
  "traceId": string
}
```
### Http状态代码说明
| HTTP Code | 说明描述 |
| ------ | ------ |
| 200 | 请求成功，依据请求条件回传该信息 |
| 400 | 服务器无法处理该请求，原因可能为语法错误、请求无效等 |
| 401 | 身分验证失败 |
| 403 | 该请求是有效的，但服务器拒绝存取。原因可能为用户没有其权限或可能需要某些特殊账号等 |
| 500 | 非预期的错误发生 |
| 503 | 服务器处于无法接受请求的状态|


### 错误代码说明
| Error Code| 显示讯息 | 说明描述 | 
| ------ | ------ | ------ |
| A001 | Unauthorized | login 或 refreshToken验证失败 |
| A002 | Member not found | 系统验证找不到客户信息 |
| A003 | Prohibited Visit | 客户没有访问权限 |
| E001 | Internal Server Error | 服务器发生非预期错误 |
| E002 | Invalid parameter input | 参数输入无效或不支援 |
| E003 | Invalid OData query attributes | Odata查询属性无效或不支援|
| E004 | ClientIP Is Invalid | 客户ip无效或不支援 |
| E005 | Invalid Accept-Encoding| 无效的編碼压缩格式 |
| E006 | Unauthorized vendor| 未被授权的厂商 |
| E007 | Streaming Temporarily Closed| 厂商暂时关闭体育视频 |
| E008 | Invalid Operation| 无效的操作 |
| UM99 | System is under maintenance | 系统正在维护中 |
