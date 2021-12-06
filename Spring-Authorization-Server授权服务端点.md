#### 1、客户端动态注册

- OidcClientRegistrationEndpointFilter

```url
curl -i -X POST \
 'http://192.168.97.101:8002/connect/register?token=令牌'
```

#### 2、令牌自省端点

- OAuth2TokenIntrospectionEndpointFilter

```url
curl -i -X POST \
 'http://192.168.97.101:8002/oauth2/introspect?token=令牌'
```

[![QQ-20211117203256.png](https://i.postimg.cc/cHh7J1FJ/QQ-20211117203256.png)](https://postimg.cc/cgKt9Wyq)

#### 3、令牌废除端点

- OAuth2TokenRevocationEndpointFilter

```url
curl -i -X POST \
 'http://192.168.97.101:8002/oauth2/revoke?token=令牌'
```

#### 4、获取访问令牌(这里介绍刷新令牌方式)

```url
curl -i -X POST \
   -H "Authorization:Basic Y3Nkbjpjc2RuMTIz" \
 'http://192.168.97.101:8002/oauth2/token?grant_type=refresh_token&refresh_token=Wpu3ruj8FhI-T1pFmnRKfadOrhsHiH1JLkVg2CCFFYd7bYPN-jICwNtPgZIXi3jcWqR6FOOBYWo56W44B5vm374nvM8FcMzTZaywu-pz3EcHvFdFmLJrqAixtTQZvMzx'
```

- OAuth2TokenEndpointFilter#doFilterInternal
    - OAuth2AuthorizationCodeAuthenticationConverter#convert 通过请求内容创建 OAuth2AuthorizationCodeAuthenticationToken
    - OAuth2AuthorizationCodeAuthenticationProvider#authenticate
        - JdbcOAuth2AuthorizationService#findByToken 通过 token 查询 OAuth2Authorization
        - NimbusJwsEncoder#encode 构建访问令牌
        - OAuth2AuthorizationCodeAuthenticationProvider#generateRefreshToken 构建刷新令牌
        - 构建 ID TOKEN
        - JdbcOAuth2AuthorizationService#save 保存 OAuth2Authorization
        - 返回 OAuth2AccessTokenAuthenticationToken 对象
    - OAuth2TokenEndpointFilter#sendAccessTokenResponse 响应

与用户直接相关:

- JdbcOAuth2AuthorizationService

[![QQ-20211203112436.png](https://i.postimg.cc/JzTZxH1z/QQ-20211203112436.png)](https://postimg.cc/QFTFxt92)

#### 5、查看jwk信息

- NimbusJwkSetEndpointFilter

```url
curl -i -X GET \
 'http://192.168.97.101:8002/oauth2/jwks'
```

[![QQ-20211117204002.png](https://i.postimg.cc/fLRCm0td/QQ-20211117204002.png)](https://postimg.cc/B8R2GbCZ)

#### 6、请求元数据

- OAuth2AuthorizationServerMetadataEndpointFilter

```url
curl -i -X GET \
 'http://192.168.97.101:8000/oauth2/.well-known/openid-configuration'
```
[![QQ-20211203110648.png](https://i.postimg.cc/X7DGRSCV/QQ-20211203110648.png)](https://postimg.cc/9rZQ9kbS)

#### 7、获取授权码

```url
curl -i -X GET \
 'http://192.168.97.101:8002/oauth2/authorize?client_id=client&response_type=code&redirect_uri=https://www.baidu.com&scope=openid message.read message.write'
```

获取授权码流程如下：

- OAuth2AuthorizationEndpointFilter#doFilterInternal
    - OAuth2AuthorizationCodeRequestAuthenticationConverter#convert 从请求中提取参数
    - OAuth2AuthorizationCodeRequestAuthenticationProvider#authenticate认证，生成 code
        - OAuth2AuthorizationCodeRequestAuthenticationProvider#authenticateAuthorizationRequest
            - JdbcRegisteredClientRepository#findByClientId 查询客户端
            - OAuth2AuthenticationValidator#validate 验证重定向 URL
            - JdbcOAuth2AuthorizationConsentService#findById
            - OAuth2AuthorizationCodeRequestAuthenticationProvider#generateAuthorizationCode 生成授权码
            - JdbcOAuth2AuthorizationService#save 保存 OAuth2Authorization 对象
            - 构建 OAuth2AuthorizationCodeRequestAuthenticationToken 对象
    - OAuth2AuthorizationEndpointFilter#sendAuthorizationResponse 生成带授权码的重定向 URL

与用户直接相关:

- JdbcRegisteredClientRepository
- JdbcOAuth2AuthorizationConsentService
- JdbcOAuth2AuthorizationService