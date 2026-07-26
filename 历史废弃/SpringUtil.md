> 注意：本类已删除不再维护，因 hutool 自5.1起加入了该工具类，不再重复造轮子

## 概述

本类主要包含与 `Spring` 有关的操作，如获取上下文对象等等。

## 依赖
由于基于 `Spring`，所以需要相关依赖。
```xml
<!-- spring boot -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
    <version>${spring-boot.version}</version>
</dependency>
```

## 方法

### ApplicationContext getApplicationContext()

获取`Spring`的上下文对象

### T getBean(String name)

根据名称获取Spring管理的Bean

### T getBean(Class<T> requiredType)

根据类型获取Spring管理的Bean

### T getBean(String name, Class<T> requiredType)

根据名称及类型获取Spring管理的Bean