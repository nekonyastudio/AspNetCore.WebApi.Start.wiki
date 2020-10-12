这儿整合的大部分功能，可以在几乎不动代码的情况下，通过配置文件来启用或关闭：

``` json
{
  "ConnectionStrings": {
    "Default_Sqlite": "",
    "Default_Mysql": "",
    "Default_SqlServer": ""
  },
  "Database": {
    "Enable": true,
    "ProviderType": "Memory"
  },
  "Cors": {
    "Enable": true,
    "AllowAny": true,
    "AllowOrigins": [
      "https://localhost"
    ]
  },
  "Oidc": {
    "Enable": true,
    "Authority": "https://demo.identityserver.io",
    "ApiName": "api",
    "RequireHttps": false
  },
  "Swagger": {
    "Enable": true,
    "v1": {
      "Title": "Api Title",
      "VersionName": "v1",
      "Desc": "ヾ(•ω•`)o"
    },
    "Oidc": {
      "Scopes": [
        "api"
      ],
      "ScopesDesc": [
        "Api的描述"
      ],
      "AuthorizationCode": true,
      "PKCE": true,
      "ClientId": "interactive.public",
      "AppDisplayName": "Swagger App"
    }
  },
  "AutoMapper": {
    "Enable": true
  }
}
```

<br>

<br>


------

## OpenID Connect

没啥可说的。

<br>

## Swagger

### Oidc

Swagger可以配合Oidc，直接在Swagger UI上登录账户并携带token来测试API. 其中配置主要位于"Swagger:Oidc".

如果"Oidc:Enable"配置为false时，Swagger下所有关于Oidc相关的配置也均不生效。

#### Grant Type

其中，`AuthorizationCode`配置决定了Swagger UI作为客户端向授权服务器（Identity Server）发起登录请求时的`Grant Type`. 

如果`AuthorizationCode`为`true`，则使用授权码流程（`Authorization Code Flow`）模式进行登录，否则将使用`Implicit Flow`进行登录.

在`AuthorizationCode`为`true`时，`PKCE`配置项决定了是否启用PKCE。

<br>

## Database

### Provider Type

提供了四种`ProviderType`，分别是`Memory`, `Mysql` , `Sqlite` , `SqlServer`， 填别的会抛异常. 

不同数据库对应的数据库链接字符串位于`ConnectionStrings`配置项。