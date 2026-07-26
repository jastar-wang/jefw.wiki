## 简介

本类主要包含与 `Web` 有关的操作，如获取 `request` 对象等等。

## 依赖

由于基于 `Spring` 且需要使用容器对象，所以需要依赖 `Spring` 和 `Servlet` 的相关依赖

```xml
<!-- servlet -->
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>${servlet-api.version}</version>
</dependency>
<!-- spring boot web -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>${spring-boot.version}</version>
</dependency>
```

## 方法

### HttpServletRequest getRequest()

获取当前线程绑定的 `HttpServletRequest` 对象，随时随地轻松获取，不只局限于 `Controller` 层面，下同

### HttpServletResponse getResponse()

获取当前线程绑定的 `HttpServletResponse` 对象

### HttpSession getSession()

获取当前线程绑定的 `HttpSession` 对象

### boolean isAjax()

判断当前线程的请求是否是 `Ajax` 异步请求