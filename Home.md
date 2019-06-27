## 最美对接文档

> 合作方式：最美应用提供广告排重接口与点击接口，广告商直接与最美应用对接，最美应用与广告主对接。

### 1. 排重接口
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
ip | NO | String | 设备IP地址 |
device | NO | String | 手机机型 |
os | NO | String | iOS 系统版本 |
kid | NO | String | 优化关键词 |

