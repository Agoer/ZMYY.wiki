## CP对接示例文档

流程示意图：
![](https://github.com/Agoer/ZMYY/blob/master/81561689972_.pic_hd.jpg)

> 合作方式：广告主提供排重、点击接口。最美调用广告主􏰀供的接口，实现推广中需 要的排重、点击回调功能。

### 一. 排重接口
#### 1.1 接口描述
##### idfa 查询接口，渠道在推广一个用户前可以先通过接口查询 idfa 是否已经安 装过应用。如果已经安装过，渠道会选择不执行推广该用户。
#### 1.2 接口地址示例
````
http://xxx.com/idfa-query/
````
#### 1.3 接口请求方式
````
GET/POST
````
#### 1.4 接口请求入参
参数 | 必选 | 类型 | 备注 |  
-|-|-|-
appid | YES | String | 推广应用在 iTunes 中的 appid |
idfa | YES | String | 设备 IDFA ，示例："{idfa},{idfa}", 批量 idfa 以逗号隔开|
source | YES | String | 广告商标识，default:zmyy |

#### 1.5 接口返回数据
##### result：为0时表示 idfa 未安装应用，可以执行，为1时表示 idfa 已存在，不可执行
成功返回：
````
{
    "{idfa}":0,
    "{idfa}":1
}
````

### 二. 点击接口
#### 1.1 接口描述
##### 用户点击广告后，下载应用之前渠道调用，用于通知广告主用户已经产生点击 行为。
广告主需要记录下点击相关数据。如果同一个 idfa 调用了多次点击接口，广 告主需要更新保存最新数据，尤其是回调 callback 地址。 在应用激活后，广告主要保存激活数据，并及时回调渠道传递的 callback 地 址。
#### 1.2 接口地址
````
http://xxx.com/idfa-click/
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
source | YES | String | 广告商标识，default:zmyy |
callback | YES | String | 激活后的回调地址(有的广告商不􏰀供回调功能，这时候 callback 参数为空，也就不需要回调)。 |

#### 1.5 接口返回数据
##### result：接口调用是否成功，1成功 0失败。
成功返回：
````
{
    "msg":"",
    "result":1
}
````