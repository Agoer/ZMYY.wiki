## 最美对接文档

> 合作方式：最美应用提供广告排重接口与点击接口，广告商直接与最美应用对接，最美应用与广告主对接。

### 一. 排重接口
#### 1.1 接口描述
##### idfa查询接口，渠道在推广一个用户前可以先通过接口查询 idfa 是否存在，再决定是否推广这个用户，用于排重。
#### 1.2 接口地址
````
http://promotion.zuimeia.com/promotion/query/
````
#### 1.3 接口请求方式
````
GET/POST
````
#### 1.4 接口请求入参
参数 | 必选 | 类型 | 备注 |  
-|-|-|-
appid | YES | String | 推广应用在 iTunes 中的 appid |
idfa | YES | String | 设备 IDFA |
source | YES | String | 请联系我方获取 |
ip | NO | String | 设备IP地址 |
device | NO | String | 手机机型 |
os | NO | String | iOS 系统版本 |
kid | NO | String | ``优化关键词,可选`` |

#### 1.5 接口返回数据
##### result：接口调用是否成功，1成功 0失败。
##### data：如果成功，会返回业务数据。如果失败，会返回失败原因 reason
成功返回：
````
{
    "result":1,
    "data":{
        "{idfa}":0, //没有做过任务，可以进行投放
        "{idfa}":1, //已经下载过，不能再进行投放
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

### 二. 点击接口
#### 1.1 接口描述
##### 用户领取任务时调动，用于传递给广告主所需要的callback地址
#### 1.2 接口地址
````
http://promotion.zuimeia.com/promotion/click/
````
#### 1.3 接口请求方式
````
GET/POST
````
#### 1.4 接口请求入参
参数 | 必选 | 类型 | 备注 |  
-|-|-|-
appid | YES | String | 推广应用在 iTunes 中的 appid |
idfa | YES | String | 设备 IDFA |
source | YES | String | 请联系我方获取 |
ip | YES | String | 设备IP地址 |
device | YES | String | 手机机型 |
os | YES | String | iOS 系统版本 |
kid | YES | String | 优化关键词,必传 |
callback | YES | String | 回调地址，`不需要`进行 urlencode |

2019.7.23 修改： `kid 修改为 必传字段。会有2天的过渡期，后面会强制必传`。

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