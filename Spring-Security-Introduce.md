###  1. org.springframework.boot

#### 1.1  spring-boot-starter-security

> 不解释

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

[![QQ-20211123101126.png](https://i.postimg.cc/J0NMVcMt/QQ-20211123101126.png)](https://postimg.cc/YLCJQF4w)

#### 1.2  spring-boot-starter-oauth2-client

> 单点登录

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            clientId: 8076890ec146064e59ac
            clientSecret: e4953bfa970ebacd624b68273a57a7640a061b7b
            scope:
            - email
            - profile
        provider:
          github:
            authorization-uri: https://your-subdomain.oktapreview.com/oauth2/v1/authorize
            token-uri: https://your-subdomain.oktapreview.com/oauth2/v1/token
            user-info-uri: https://your-subdomain.oktapreview.com/oauth2/v1/userinfo
            user-name-attribute: sub
            jwk-set-uri: https://your-subdomain.oktapreview.com/oauth2/v1/keys
```



```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

[![QQ-20211123095429.png](https://i.postimg.cc/NfCjkDJk/QQ-20211123095429.png)](https://postimg.cc/rKWT81LD)

主要包含

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-oauth2-client</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-oauth2-jose</artifactId>
</dependency>
```

---

#### 1.3  spring-boot-starter-oauth2-resource-server

> 资源服务认证，如果需要结合JWT，一定需要引入该依赖，最明显的特征是，如下配置，肯定要该依赖
>
> spring:
>
>   security:
>
> ​    oauth2:
>
> ​      resourceserver:
>
> ​        jwt: #配置RSA的公钥访问地址
>
> ​          jwk-set-uri: http://localhost:8002/oauth2/jwks 

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

[![QQ-20211123100519.png](https://i.postimg.cc/fR3mcJKk/QQ-20211123100519.png)](https://postimg.cc/DSTSFfRK)

---------

### 2. org.springframework.cloud

#### 2.1  ~~spring-cloud-starter-oauth2~~

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-oauth2</artifactId>
  <version>2.2.5.RELEASE</version>
</dependency>
```

> 最新版本停留在2.2.5.RELEASE，该依赖已经被SpringCloud放弃，新版本将不再该依赖列入spring-cloud-dependencies进行管理。

[![QQ-20211123103329.png](https://i.postimg.cc/4xzFgfKL/QQ-20211123103329.png)](https://postimg.cc/rDw9GLNx)

### 3.  org.springframework.security

#### 3.1  [spring-security-oauth2-authorization-server](https://github.com/spring-projects/spring-authorization-server)

> Spring 弃用授权服务器之后，社区、博客上的反馈、Gitter 中的讨论和 GitHub 中的评论反响热烈，一致强烈要求 Spring 提供对授权服务器的支持，Spring 估计也是顶不住压力了，或者真的意识到 Spring 生态确实是需要授权服务器这玩意。。
>
> 于是在 2020/04/15 这天，Spring 团队又宣布新起《***Spring Authorization Server***》项目，以继续提供对 Spring 授权服务器的支持。
>
> 于是便有了该依赖。
>
> 这是由 Spring Security 团队领导的社区驱动项目，专注于为 Spring 社区提供授权服务器支持，该项目也开始替换了 Spring Security OAuth 提供的对于 Authorization Server 的支持。
>
> **目前最新版本0.2.0**

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-oauth2-authorization-server</artifactId>
    <version>0.2.0</version>
</dependency>
```

[![QQ-20211123104055.png](https://i.postimg.cc/B61mmJGB/QQ-20211123104055.png)](https://postimg.cc/YGMN9K0v)



