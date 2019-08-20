### 三.激活上报接口
#### 1.1 接口描述
##### 无
#### 1.2 接口地址
````
http://promotion.zuimeia.com/promotion/report-notify/
````
#### 1.3 接口请求方式
````
GET
````
#### 1.4 接口请求入参
参数 | 必选 | 类型 | 备注 |  
-|-|-|-
appid | YES | String | 推广应用在 iTunes 中的 appid |
idfa | YES | String | 设备 IDFA |
ip | YES | String | 设备IP地址 |
device | YES | String | 手机机型 |
os | YES | String | iOS 系统版本 |
kid | YES | String | 优化关键词 |
mac | NO | String | mac 地址 |

#### 1.5 接口返回数据
##### result：接口调用是否成功，1成功 0失败。
##### data：如果成功，会返回业务数据。如果失败，会返回失败原因 reason
成功返回：
````
{
    "result":1,
    "data":{
        "result":1,
        "success":true,
        "message":"ok"
    }
}
````
失败返回
````
{
    "result":0,
    "data":{
        "reason":"错误原因",
        "success":0,
        "message":""
    }
}
````