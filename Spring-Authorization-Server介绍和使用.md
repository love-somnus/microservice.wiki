#### 一、背景

> 11月8日Spring官方已经强烈建议使用`Spring Authorization Server`替换已经过时的[Spring Security OAuth2.0](https://spring.io/projects/spring-security-oauth)，距离[Spring Security OAuth2.0](https://spring.io/projects/spring-security-oauth) 结束生命周期还有小半年的时间，是时候做出改变了。目前`Spring Authorization Server`已经进入生产就绪阶段，是时候学习它了。

#### 二、前置知识

1、了解 oauth2 协议、流程。可以参考[阮一峰](https://www.ruanyifeng.com/blog/2019/04/oauth-grant-types.html)的这篇文章
2、JWT、JWS、JWK的概念

- JWT：指的是 JSON Web Token，由 `header.payload.signture` 组成。不存在签名的JWT是不安全的，存在签名的JWT是不可窜改的。

- JWS：指的是签过名的JWT，即拥有签名的JWT。

- JWK：JWK全称JSON Web Key，是一个将加密的密钥用JSON对象描述的规范，和JWT一样是JOSE规范的重要组成部分。规范的详细定义可参考JWK文档。

> **JWK**的意义在于生成**JWT**和提供**JWK**端点给OAuth2.0资源服务器解码校验**JWT**。

3、公私钥

**JWK**会涉及到加密算法，这里使用`RSASHA256`算法来作为加密算法，并通过Keytool工具来生成`.jks`公私钥证书文件。当然你也可以通过openssl来生成**pkcs12**格式的证书。

```cm
keytool -genkey -alias jwt -keyalg RSA -keystore jwt.jks
```

4、JWKSource

由于Spring Security的JOSE实现依赖的是`nimbus-jose-jwt`，所以这里只需要我们实现`JWKSource <C extends SecurityContext>`并注入Spring IoC即可。

```java
package com.somnus.microservice.commons.base.utils;

import com.nimbusds.jose.jwk.JWKSet;
import com.nimbusds.jose.jwk.RSAKey;

import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Clock;
import io.jsonwebtoken.impl.DefaultClock;
import org.springframework.core.io.ClassPathResource;
import org.springframework.security.rsa.crypto.KeyStoreKeyFactory;

import java.security.KeyPair;
import java.security.interfaces.RSAPrivateKey;
import java.security.interfaces.RSAPublicKey;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.temporal.ChronoUnit;
import java.time.temporal.TemporalUnit;
import java.util.Date;
import java.util.Map;

public abstract class JwksUtil {

    private static final Clock CLOCK = DefaultClock.INSTANCE;
    private static final RSAPrivateKey privateKey;
    private static final RSAPublicKey publicKey ;

    static {
        try {
            //从classpath下获取RSA秘钥对
            KeyStoreKeyFactory keyStoreKeyFactory = new KeyStoreKeyFactory(new ClassPathResource("jwt.jks"), "passw0rd".toCharArray());
            KeyPair keyPair = keyStoreKeyFactory.getKeyPair("jwt", "passw0rd".toCharArray());
            //获取RSA公钥
            publicKey = (RSAPublicKey) keyPair.getPublic();
            //获取RSA私钥
            privateKey = (RSAPrivateKey) keyPair.getPrivate();
        } catch (Exception ex) {
            throw new IllegalStateException(ex);
        }
    }

    public static RSAKey generateRsa() {
        return new RSAKey.Builder(publicKey).privateKey(privateKey).build();
    }

    public static String generateToken(Map<String, Object> claims, String subject, long expiration, TemporalUnit unit) {
        /* 生成签名密钥 */
        final Date createdDate = CLOCK.now();
        final LocalDateTime expirationDate = LocalDateTime.ofInstant(createdDate.toInstant(), ZoneId.systemDefault()).plus(expiration, unit);
        return Jwts.builder()
                .setClaims(claims)
                .setSubject(subject)
                .setIssuedAt(createdDate)
                .setExpiration(Date.from(expirationDate.atZone(ZoneId.systemDefault()).toInstant()))
                .signWith(privateKey)
                .compact();
    }

    /**
     * 解密Jwt内容
     *
     * @param jwt jwt
     * @return Claims
     */
    public static Claims parseJwtRsa256(String jwt) {
        return Jwts.parserBuilder()
                .setSigningKey(publicKey)
                .build()
                .parseClaimsJws(jwt)
                .getBody();
    }

}
```

#### 三、目前`Spring Security`的体系

在目前的`Spring Security 5.x`中将`OAuth2.0 Client`和`OAuth2.0 Resource Server`进行了模块化。`Spring Security`是一定要引入的。

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

如果你要增加`OAuth2.0 Client`支持，可以引入：

```xml
 <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

如果需要`OAuth2.0 Resource Server`支持，可以引入：

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

现在如果你要增加OAuth2.0 Authorization Server支持的话，额外引入下面的依赖就可以了：

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-oauth2-authorization-server</artifactId>
    <!--  截至现在版本  -->
    <version>0.2.0</version>
</dependency>
```

#### 四、授权服务元信息配置

客户端信息RegisteredClient包含了Token的配置项TokenSettings和客户端配置项ClientSettings。授权服务器本身也提供了一个配置工具来配置其元信息，大多数我们都使用默认配置即可，唯一需要配置的其实只有授权服务器的地址issuer，在DEMO中虽然我使用localhost:9000了issuer没有什么问题，但是在生产中这个地方应该配置为域名。

- AuthorizationServerConfiguration.java

```java
package com.somnus.microservice.oauth2.config;

import com.nimbusds.jose.jwk.JWKSet;
import com.nimbusds.jose.jwk.RSAKey;
import com.nimbusds.jose.jwk.source.JWKSource;
import com.nimbusds.jose.proc.SecurityContext;
import com.somnus.microservice.commons.base.utils.JwksUtil;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.OAuth2AuthorizationServerConfiguration;
import org.springframework.security.config.annotation.web.configurers.oauth2.server.authorization.OAuth2AuthorizationServerConfigurer;
import org.springframework.security.oauth2.core.AuthorizationGrantType;
import org.springframework.security.oauth2.core.ClientAuthenticationMethod;
import org.springframework.security.oauth2.core.oidc.OidcScopes;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.oauth2.server.authorization.JdbcOAuth2AuthorizationConsentService;
import org.springframework.security.oauth2.server.authorization.JdbcOAuth2AuthorizationService;
import org.springframework.security.oauth2.server.authorization.OAuth2AuthorizationConsentService;
import org.springframework.security.oauth2.server.authorization.OAuth2AuthorizationService;
import org.springframework.security.oauth2.server.authorization.client.JdbcRegisteredClientRepository;
import org.springframework.security.oauth2.server.authorization.client.RegisteredClient;
import org.springframework.security.oauth2.server.authorization.client.RegisteredClientRepository;
import org.springframework.security.oauth2.server.authorization.config.ClientSettings;
import org.springframework.security.oauth2.server.authorization.config.ProviderSettings;
import org.springframework.security.oauth2.server.authorization.config.TokenSettings;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.util.matcher.RequestMatcher;

import java.time.Duration;
import java.util.Arrays;
import java.util.Collections;
import java.util.UUID;

@Configuration(proxyBeanMethods = false)
public class AuthorizationServerConfiguration {

    @Bean
    @Order(Ordered.HIGHEST_PRECEDENCE)
    public SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http) throws Exception {
        OAuth2AuthorizationServerConfigurer<HttpSecurity> authorizationServerConfigurer = new OAuth2AuthorizationServerConfigurer<>();

        // TODO 你可以根据需求对authorizationServerConfigurer进行一些个性化配置
        RequestMatcher authorizationServerEndpointsMatcher = authorizationServerConfigurer.getEndpointsMatcher();

        // 拦截 授权服务器相关的请求端点
        http.requestMatcher(authorizationServerEndpointsMatcher)
                .authorizeRequests().anyRequest().authenticated().and()
                // 忽略掉相关端点的csrf
                .csrf(csrf -> csrf.ignoringRequestMatchers(authorizationServerEndpointsMatcher))
                // 开启form登录
                .formLogin()
                .and()
                // 应用 授权服务器的配置
                .apply(authorizationServerConfigurer);

        return http.formLogin(Customizer.withDefaults()).build();
    }

    @Bean
    public RegisteredClientRepository registeredClientRepository(JdbcTemplate jdbcTemplate) {
        RegisteredClient registeredClient = RegisteredClient.withId(UUID.randomUUID().toString())
                /* 客户端ID和密码 */
                .clientId("micro-client")
                .clientSecret("micro-secret")
                /* 授权方法 */
                .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
                /* 授权类型 */
                .authorizationGrantTypes(authorizationGrantTypes ->
                        authorizationGrantTypes.addAll(Arrays.asList(
                                // 授权码
                                AuthorizationGrantType.AUTHORIZATION_CODE,
                                // 刷新token
                                AuthorizationGrantType.REFRESH_TOKEN,
                                // 客户端模式
                                AuthorizationGrantType.CLIENT_CREDENTIALS,
                                // 密码模式
                                AuthorizationGrantType.PASSWORD
                                )
                        )
                )
                // 重定向url
                .redirectUris(redirectUris ->
                        redirectUris.addAll(Collections.singletonList("https://www.baidu.com"))
                )
                // 客户端申请的作用域，也可以理解这个客户端申请访问用户的哪些信息
                .scopes(scopes -> scopes.addAll(Arrays.asList(OidcScopes.OPENID, "message.read", "message.write")))
                .tokenSettings(TokenSettings.builder()
                        // accessToken 的有效期
                        .accessTokenTimeToLive(Duration.ofHours(12L))
                        // refreshToken 的有效期
                        .refreshTokenTimeToLive(Duration.ofHours(12L))
                        // 是否可重用刷新令牌
                        .reuseRefreshTokens(true)
                        .build()
                )
                // 是否需要用户确认一下客户端需要获取用户的哪些权限
                // 比如：客户端需要获取用户的 用户信息、用户照片 
                .clientSettings(ClientSettings.builder()
                        .requireAuthorizationConsent(true)
                        .build()
                )
                .build();

        /* 每次都会初始化 生产的话 只初始化 JdbcRegisteredClientRepository */
        JdbcRegisteredClientRepository registeredClientRepository = new JdbcRegisteredClientRepository(jdbcTemplate);

        registeredClientRepository.save(registeredClient);

        return registeredClientRepository;
        /*return new InMemoryRegisteredClientRepository(registeredClient);*/
    }

    @Bean
    public OAuth2AuthorizationService authorizationService(JdbcTemplate jdbcTemplate, RegisteredClientRepository registeredClientRepository) {
        return new JdbcOAuth2AuthorizationService(jdbcTemplate, registeredClientRepository);
    }

    @Bean
    public OAuth2AuthorizationConsentService authorizationConsentService(JdbcTemplate jdbcTemplate, RegisteredClientRepository registeredClientRepository) {
        return new JdbcOAuth2AuthorizationConsentService(jdbcTemplate, registeredClientRepository);
    }

    @Bean
    public JWKSource<SecurityContext> jwkSource() {
        RSAKey rsaKey = JwksUtil.generateRsa();
        JWKSet jwkSet = new JWKSet(rsaKey);
        return (jwkSelector, securityContext) -> jwkSelector.select(jwkSet);
    }

    @Bean
    public JwtDecoder jwtDecoder(JWKSource<SecurityContext> jwkSource) {
        return OAuth2AuthorizationServerConfiguration.jwtDecoder(jwkSource);
    }

    /**
     * 配置 OAuth2.0 provider元信息
     * @param port
     * @return
     */
    @Bean
    public ProviderSettings providerSettings(@Value("${server.port}") Integer port) {
        return ProviderSettings.builder()
                // 配置获取token的端点路径(当前是默认的，可以更改)
                .tokenEndpoint("/oauth2/token")
                // 配置获取code的端点路径(当前是默认的，可以更改)
                .authorizationEndpoint("/oauth2/authorize")
                // 配置查看code的端点路径(当前是默认的，可以更改)
                .tokenIntrospectionEndpoint("/oauth2/introspect")
                // 配置查看jwk的端点路径(当前是默认的，可以更改)
                .jwkSetEndpoint("/oauth2/jwks")
                .issuer("http://localhost:" + port)
                .build();
    }

}
```

#### 五、授权服务安全配置

上面是授权服务器本身的配置，授权服务器本身的安全配置是另外一条过滤器链承担的，我们也要对它进行一些配置，都是常规的Spring Security配置。

- DefaultSecurityConfiguration.java

```java
package com.somnus.microservice.oauth2.config;

import org.springframework.context.annotation.Bean;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityCustomizer;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.factory.PasswordEncoderFactories;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@EnableWebSecurity
public class DefaultSecurityConfiguration {

    @Bean
    public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
        return http.authorizeRequests(authorizeRequests -> authorizeRequests.anyRequest().authenticated())
                .formLogin(Customizer.withDefaults())
                .build();
    }

    @Bean
    public UserDetailsService userDetailsService() {
        UserDetails userDetails = User.builder()
                .username("admin")
                .password("password")
                .passwordEncoder(PasswordEncoderFactories.createDelegatingPasswordEncoder()::encode)
                .roles("USER")
                .build();
        return new InMemoryUserDetailsManager(userDetails);
    }

    @Bean
    public WebSecurityCustomizer webSecurityCustomizer() {
        return web -> web.ignoring().antMatchers("/actuator/health","/h2-console/**");
    }

}
```

#### 六、OAuth2.0客户端信息持久化

Spring Authorization Server提供了三个DDL脚本，授权服务器要求客户端必须是已经注册的，避免非法的客户端发起授权申请。就像你平常去一些开放平台申请一个`ClientID`和`Secret`。下面是定义脚本:

![https://segmentfault.com/img/bVcTu42](https://segmentfault.com/img/bVcTu42)

#### 七、测试
- [官方例子](https://github.com/spring-projects/spring-authorization-server/tree/0.2.0/samples/boot/oauth2-integration)
##### 7.1  [授权码流程（Authorization Code）]()

1. 获取授权码

> client_id=micro-client  应用id
>
> response_type=code   返回类型，这里请填写：code
>
> scope=openid message.read message.write    具体请求的权限 获取多个权限以空格分开
>
> redirect_uri=[https://www.baidu.com ](https://www.baidu.com)  用户确认授权后，重定向的url地址

```url
GET 
http://192.168.97.101:8002/oauth2/authorize?client_id=micro-client&response_type=code&redirect_uri=https://www.baidu.com&scope=openid message.read message.write
```

![QQ-20211117200722.png](https://i.postimg.cc/9XbNnCt1/QQ-20211117200722.png)

[![QQ-20211117201236.png](https://i.postimg.cc/HkXwFt1H/QQ-20211117201236.png)](https://postimg.cc/v48xVfmS)

[![QQ-20211117201403.png](https://i.postimg.cc/Hk92VtZz/QQ-20211117201403.png)](https://postimg.cc/v4D9K5dx)

Code授权码具有以下特点：

1. 每次授权产生的Code码都不一样
2. Code码用完即废，不能二次使用
3. 一个Code的有效期默认为五分钟，超时自动作废
4. 每次授权产生新Code码，会导致旧Code码立即作废，即使旧Code码尚未使用

2. 根据授权码获取token

**方式一**， 在 HTTP 请求头部信息中增加 Authorization 请求，Key 为 Authorization 值为 `Basic base64({client_id}:{client_secret})`。如：

> POST  http://192.168.97.101:8002/oauth2/token HTTP/1.1
> Content-Type: application/x-www-form-urlencoded
> Authorization: Basic bWljcm8tY2xpZW50Om1pY3JvLXNlY3JldA==
>
> grant_type=authorization_code
>
> &code=SplxlOBeZQQYbYS6WxSbIA
>
> &redirect_uri=https://www.baidu.com

**方式二**，将 `client_id` 和 `client_secret` 直接做为请求参数的一部份，一并提交， 需要的参数 共需要提交5个HTTP参数

> POST http://192.168.97.101:8002/oauth2/token HTTP/1.1
> Content-Type: application/x-www-form-urlencoded
>
> grant_type=authorization_code
>
> &code=SplxlOBeZQQYbYS6WxSbIA
>
> &redirect_uri=https://www.baidu.com
>
> &client_id=micro-client
>
> &client_secret=micro-secret

![jpg](https://i.postimg.cc/XYwtghx0/QQ-20211117210953.png)



##### 7.2  [凭证式（Client Credentials）]()

上述模式获取的都是用户的 `Access-Token`，代表用户对第三方应用的授权， 在OAuth2.0中还有一种针对 Client级别的授权， 即：`Client-Token`，代表应用自身的资源授权

>POST http://192.168.97.101:8002/oauth2/token HTTP/1.1
>Content-Type: application/x-www-form-urlencoded
>
>grant_type=client_credentials
>
>&client_id=micro-client
>
>&client_secret=micro-secret

[![QQ-20211117202726.png](https://i.postimg.cc/XqsMVrHL/QQ-20211118142701.png)]()

#### 八、授权服务端点

- 令牌自省端点
> OAuth2TokenIntrospectionEndpointFilter
```url
curl -i -X POST \
 'http://192.168.97.101:8002/oauth2/introspect?token=令牌'
```

[![QQ-20211117203256.png](https://i.postimg.cc/cHh7J1FJ/QQ-20211117203256.png)](https://postimg.cc/cgKt9Wyq)

- 令牌废除端点
> OAuth2TokenRevocationEndpointFilter
```url
curl -i -X POST \
 'http://192.168.97.101:8002/oauth2/revoke?token=令牌'
```

- 获取令牌端点(这里介绍刷新令牌方式)

```url
curl -i -X POST \
   -H "Authorization:Basic Y3Nkbjpjc2RuMTIz" \
 'http://192.168.97.101:8002?grant_type=refresh_token&refresh_token=Wpu3ruj8FhI-T1pFmnRKfadOrhsHiH1JLkVg2CCFFYd7bYPN-jICwNtPgZIXi3jcWqR6FOOBYWo56W44B5vm374nvM8FcMzTZaywu-pz3EcHvFdFmLJrqAixtTQZvMzx'
```

- 查看jwk信息
> NimbusJwkSetEndpointFilter
```url
curl -i -X GET \
 'http://192.168.97.101:8002/oauth2/jwks'
```

[![QQ-20211117204002.png](https://i.postimg.cc/fLRCm0td/QQ-20211117204002.png)](https://postimg.cc/B8R2GbCZ)

- 请求元数据
> OAuth2AuthorizationServerMetadataEndpointFilter
```url
curl -i -X GET \
 'http://192.168.97.101:8002/.well-known/openid-configuration'
```
[![QQ-20211203110648.png](https://i.postimg.cc/X7DGRSCV/QQ-20211203110648.png)](https://postimg.cc/9rZQ9kbS)