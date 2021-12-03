#### 客户端动态注册

- OidcClientRegistrationEndpointFilter

```url
curl -i -X POST \
 'http://192.168.97.101:8002/connect/register?token=令牌'
```

#### 令牌自省端点

- OAuth2TokenIntrospectionEndpointFilter

```url
curl -i -X POST \
 'http://192.168.97.101:8002/oauth2/introspect?token=令牌'
```

[![QQ-20211117203256.png](https://i.postimg.cc/cHh7J1FJ/QQ-20211117203256.png)](https://postimg.cc/cgKt9Wyq)

#### 令牌废除端点

- OAuth2TokenRevocationEndpointFilter

```url
curl -i -X POST \
 'http://192.168.97.101:8002/oauth2/revoke?token=令牌'
```

#### 获取访问令牌(这里介绍刷新令牌方式)

```url
curl -i -X POST \
   -H "Authorization:Basic Y3Nkbjpjc2RuMTIz" \
 'http://192.168.97.101:8002/oauth2/token?grant_type=refresh_token&refresh_token=Wpu3ruj8FhI-T1pFmnRKfadOrhsHiH1JLkVg2CCFFYd7bYPN-jICwNtPgZIXi3jcWqR6FOOBYWo56W44B5vm374nvM8FcMzTZaywu-pz3EcHvFdFmLJrqAixtTQZvMzx'
```

#### 查看jwk信息

- NimbusJwkSetEndpointFilter

```url
curl -i -X GET \
 'http://192.168.97.101:8002/oauth2/jwks'
```

[![QQ-20211117204002.png](https://i.postimg.cc/fLRCm0td/QQ-20211117204002.png)](https://postimg.cc/B8R2GbCZ)

#### 请求元数据

- OAuth2AuthorizationServerMetadataEndpointFilter

```url
curl -i -X GET \
 'http://192.168.97.101:8002/.well-known/openid-configuration'
```
[![QQ-20211203110648.png](https://i.postimg.cc/X7DGRSCV/QQ-20211203110648.png)](https://postimg.cc/9rZQ9kbS)