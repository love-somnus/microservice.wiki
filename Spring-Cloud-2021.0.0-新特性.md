美国时间12月2日，Spring Cloud 正式发布了第一个支持 Spring Boot 2.6 的版本，版本号为：`2021.0.0`，codename 为 `Jubilee`。

在了解具体更新内容之前，先提个最**重要的点：2021.0.0版本对应的Spring Boot是从2.6.1**开始的，所以如果在升级的时候不要用2.6.0版本。

## 更新内容

**Spring Cloud Commons**

支持为每个负载均衡进行配置，该特性也同样适用于Gateway、Contract和Openfeign

**Spring Cloud Config**

增加与AWS Secrets Manager、AWS Parameter Store和GCP Secret Manager的集成

**Spring Cloud Gateway**

- 支持基于Redis的动态路由
- 支持HTTP 2
- 支持gRPC

**Spring Cloud Kubernetes**

优化配置服务和发现控制器

**Spring Cloud OpenFeign**

支持`@Cachable`

**Spring Cloud Sleuth**

支持更多跟踪集成，现已包括：Tomcat, Spring Vault, R2DBC, JDBC, Spring Cloud Deployer, Spring Cloud Skipper, Reactor Kafka, Spring TX, Spring Batch, RSocket, Spring Cloud Task, Spring Cloud Config, Kotlin Coroutines等.

## 组件版本

2021.0.0版本下各组件的版本升级如下：

[![20211203172923.jpg](https://i.postimg.cc/pr54TwPM/20211203172923.jpg)](https://postimg.cc/V01DZHSK)