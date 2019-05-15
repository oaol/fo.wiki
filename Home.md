# Welcome to the fo wiki!


## cache

1. 缓存穿透
2. 缓存雪崩
3. 缓存击穿

### spring cache

jetCache
expire 参数
timeUnit=TimeUnit.

## Micro Services

### components

>  micro services 基础设施

1. eureka 服务注册与发现
2. ribbon 服务负载均衡
3. hystrix 熔断、限流、隔离
4. zuul 网关
5. cat 服务监控
6. xx 服务追踪

### 高可用

### 高性能

## SSO

### Amazon S3

### hbase

## druid

### 数据库密码加密

1. add dependencies
2. spring.datasource.druid.filter.config.enabled = true
3. spring.datasource.druid.connection-properties = config.decrypt=true;config.decrypt.key=${publicKey}
4. spring.datasource.password
5. java -cp druid-1.1.16.jar com.alibaba.druid.filter.config.ConfigTools you_password

### 打印慢查询 sql

### 数据库集群或者双机

## 敏感信息加密组件

https://mvnrepository.com/artifact/com.github.ulisesbocchio/jasypt-spring-boot-starter

## websocket

## log

## 自定义注解

## spring data jpa 自定义方法事务测试

## 第三方登陆

## 规则引擎

> 微内核架构模式

> drools  
> esper  
> [drools spring boot integration](https://www.cnblogs.com/galaxyyao/p/7119930.html)

### 反欺诈

### 促销

## 架构设计

### 4 + 1 视图

## webflux demo

## gradle

## angular

### ngx-admin

### ionic

## docker

## 全文检索

### solr 

### elasticsearch

## 动态加载 java 类

java compiler api

## reference

* [druid](https://github.com/alibaba/druid/wiki/%E4%BD%BF%E7%94%A8ConfigFilter), by alibaba