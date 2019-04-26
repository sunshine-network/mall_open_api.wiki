#查询商品品类API

**简要描述：** 

- /prod/api

**请求URL：** 
- `https://{host}:{port}/{application}/prod/api/`
  
**请求方式：**
- GET/POST

**参数：** 

|参数名|必选|类型|说明|备注|
|:---- |:---|:-----|:----- |-----   |
|catClass|是  |Integer| 品类级别  | 1：一级  2：二级 3:三级|

 **返回示例**

``` 

{
  "error_msg": "",
  "data": {
	    "subscribe": "1",
	    "redirectUrl":"http://XXXXXXXXXXX",
	    "mobile": "13051822222",
		traffic: {
			product: "wfportal",
			limit: 52428800,
			time: "",
			token: "06b668bbd087eac63c04f7f988ddeb13"
		}
  },
  "error_code": 0
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|redirectUrl|String|重定向url(若没有则没有该字段)|
|subscribe |String |(0未关注不开网 ; 1-已关注开网 ; 2 -已关注超时不开网; 3-未关注开网;4-跳转页面:5-非wifi已关注用户) |
|mobile|String|手机号|


 **备注** 

- 更多返回错误代码请看首页的错误代码描述


