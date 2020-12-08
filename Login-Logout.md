## 登录注销相关接口文档 ##

### 生成图片验证码 ###

此接口用于生成图片验证码。

#### 请求URL: ####

`/generateAuthImage`

#### 请求方式： ####

- GET
- POST

#### 请求头： ####

无特殊要求。

#### 请求参数: ####

无

#### 返回示例: ####

图片流的形式，示例在此省略。



### 发送手机短信验证码 ###

此接口用于向指定的手机号发送登录用的短信验证码。

#### 请求URL: ####

`/sendLoginPhoneVerifyCode`

#### 请求方式： ####

- GET
- POST

#### 请求头： ####

无特殊要求。

#### 请求参数: ####

| 参数名 | 是否必须 | 类型   | 说明     |
| :----- | :------- | :----- | -------- |
| phone  | 是       | String | 手机号码 |

#### 返回示例: ####

**正确时返回:**

```json
{
    "code": 200
}
```

**错误时返回**

```json
{
    "msg": "发送手机验证码失败！",
    "code": 500
}
```

#### 返回参数说明: ####



### 登录接口 ###

此接口用于登录。

#### 请求URL:

`/check`

#### 请求方式：

- POST

#### 请求头：

无特殊要求。


#### 请求参数:

| 参数名      | 是否必须 | 类型   | 说明                                                         |
| :---------- | :------- | :----- | ------------------------------------------------------------ |
| type        | 是       | String | **登录类型**。**1：用户名+密码；2：手机号码+验证码**         |
| username    |          | String | **用户名**。如果`type`类型为1，则此参数为必填                |
| password    |          | String | **用户密码**。如果`type`类型为1，则此参数为必填              |
| verify_code |          | String | **图形验证码**。如果登录模块启用了图形验证码功能（即：`enableLoginVerifyCode`方法），则该参数为必填 |
| phone       |          | String | **手机号码**。如果`type`类型为2，则此参数为必填              |
| code        |          | String | **短信验证码**。如果type类型为2，则此参数为必填              |

#### 返回示例:

**正确时返回:**

```json
{
    "code": "0000",
    "msg": "处理成功",
    "tid": "Aq29QrffKFZw",
    "time": "2020-11-17 13:49:59",
    "data": {
        "access_token": "1.532256e08f83339fcaa15c924d68c8a28a5ef79f.600.1605592799",
        "refresh_token": "2.ba3a3468e26ecdba4148e1264bcb6c84e691b500.31536000.1637128199",
        "expires_in": 600,
        "user_info": {
            "username": "admin",
            "name": "超级管理员",
            "phone": "12345678909",
            "email": "",
            "userType": 1,
            "institutionId": null,
            "status": 0,
            "isDel": false,
            "loginIp": "127.0.0.1",
            "loginTime": "2020-11-17 13:49:59",
            "creator": null,
            "createTime": "2017-08-10 00:00:01"
        }
    }
}
```

**错误时返回示例一:**


```json
{
    "code": "1003",
    "msg": "参数类型错误",
    "tid": "A92IBcMxSybA",
    "time": "2020-12-08 16:10:21",
    "data": {
        "msg": "请求参数「username」或者「password」不能为空！"
    }
}
```

**错误时返回示例二:**

```json
{
    "code": "2002",
    "msg": "账号名或密码错误",
    "tid": "A42IBccnjsDQ",
    "time": "2020-12-08 16:10:38",
    "data": null
}
```

#### 返回参数说明:

| 参数名        | 类型   | 说明                     |
| :------------ | :----- | ------------------------ |
| access_token  | String | `Access Token`           |
| refresh_token | String | `Refresh Token`          |
| expires_in    | int    | `Access Token`的过期时间 |
| user_info     | Object | 当前登录用户的基本信息   |



### 刷新`Access Token`接口 ###

此接口用于刷新`Access Token`。

#### 请求URL:

`/refreshToken`

#### 请求方式：

- POST

#### 请求头：

无特殊要求。


#### 请求参数:

| 参数名        | 是否必须 | 类型   | 说明                                                         |
| :------------ | :------- | :----- | ------------------------------------------------------------ |
| refresh_token | 是       | String | 登录后返回的`refresh_token`                                  |

#### 返回示例:

**正确时返回:**

```json
{
    "code": "0000",
    "msg": "处理成功",
    "tid": "AI2ICOmHUnfk",
    "time": "2020-12-08 16:54:04",
    "data": {
        "access_token": "1.4c5a0ce50453754113a78beda5179ef5a1bd4925.600.1607418244",
        "expires_in": 600,
        "refresh_token": "2.135539a70712a21c55ce5e67653329a38caa3196.31536000.1638952666"
    }
}
```

**错误时返回示例一:**


```json
{
    "code": "1003",
    "msg": "参数类型错误",
    "tid": "Aq2ICPIN5h8S",
    "time": "2020-12-08 16:54:31",
    "data": {
        "msg": "请求参数「refresh_token」不能为空！"
    }
}
```

**错误时返回示例二:**

```json
{
    "code": "1006",
    "msg": "Refresh Token不可用",
    "tid": "AE2ICOxVmpk0",
    "time": "2020-12-08 16:54:13",
    "data": null
}
```

#### 返回参数说明:

| 参数名        | 类型   | 说明                     |
| :------------ | :----- | ------------------------ |
| access_token  | String | `Access Token`           |
| refresh_token | String | `Refresh Token`          |
| expires_in    | int    | `Access Token`的过期时间 |



### 注销登录接口 ###

此接口用于用户注销登录状态。

#### 请求URL: ####

`/logout`

#### 请求方式： ####

- POST

#### 请求头： ####

| 参数名       | 是否必须 | 类型   | 说明                                                         |
| :----------- | :------- | :----- | ------------------------------------------------------------ |
| access_token | 是       | String | 登录后返回的`access_token`（**请求头或者请求参数中携带都可以，其他携带方式可以参考：[https://easylimit.zifangsky.cn/#/get_started](https://easylimit.zifangsky.cn/#/get_started)**） |

#### 请求参数: ####

| 参数名       | 是否必须 | 类型   | 说明                                                         |
| :----------- | :------- | :----- | ------------------------------------------------------------ |
| access_token | 是       | String | 登录后返回的`access_token`（**请求头或者请求参数中携带都可以，其他携带方式可以参考：[https://easylimit.zifangsky.cn/#/get_started](https://easylimit.zifangsky.cn/#/get_started)**） |

#### 返回示例： ####

**正确时返回：**

```json
{
    "code": "0000",
    "msg": "处理成功",
    "tid": "A42IC7DxiVXM",
    "time": "2020-12-08 16:38:12",
    "data": null
}
```

**错误时返回：**

```json
{
    "name": "invalid_token",
    "msg": "请求的Access Token或Refresh Token不可用！",
    "code": 401
}
```

#### 返回参数说明: ####
