## 简介

本类主要包含与 `IP` 有关的操作，主要包含反向解析ip地理位置的方法

## 依赖

由于需要使用 `http` 协议请求第三方 API，所以需要依赖于 `hutool` 的库进行请求及响应解析处理

```xml
<!-- hutool-http -->
<dependency>
    <groupId>cn.hutool</groupId>
    <artifactId>hutool-http</artifactId>
    <version>${hutool.version}</version>
</dependency>
<!-- hutool-json -->
<dependency>
    <groupId>cn.hutool</groupId>
    <artifactId>hutool-json</artifactId>
    <version>${hutool.version}</version>
</dependency>
```

## 方法

### IpInfo getIpInfo(String ip)
反向解析ip地理位置并返回详细信息，使用如下：
```
IpInfo info = IpUtil.getIpInfo("111.198.33.54");
System.out.println(info);
```
输出：
```
IpInfo{
    country='中国', 
    countryId='CN', 
    region='北京', 
    regionId='110000', 
    city='北京', 
    cityId='110100', 
    county='', 
    countyId='null', 
    isp='联通', 
    ip='111.198.33.54'
}
```

> 注意：<br>
> （1）目前底层使用淘宝的接口查询，不会返回区县的相关信息<br>
> （2）不要过度依赖本方法，基于的第三方API存在随时不可用的风险，遇到问题请及时反馈，以便更换新的API