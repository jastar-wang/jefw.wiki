> 注意：本类已删除不再维护，因 hutool 自5.7.0起加入了该工具类，不再重复造轮子

## 概述
`Jwt`工具类，用来生成和解析`token`，底层使用 `Les Hazlewood` 的 `jjwt` 类库实现。`Jwt`的官方参考数据结构为如下：
```text
- header
- payload（claims）
    - iss (issuer)：签发人
    - exp (expiration time)：过期时间
    - sub (subject)：主题
    - aud (audience)：受众
    - nbf (Not Before)：生效时间
    - iat (Issued At)：签发时间
    - jti (JWT ID)：编号
- signature
```

## 题外话
在我看来，工具类可以设计成两类：
- 静态调用工具类
```java
public void test(){
    TestUtil.xxx();
}
```
- `bean`注入的工具类
```java
public class Demo{
    @Autowired
    private TestUtil testUtil;

    public void test(){
        testUtil.xxx();
    }
}
```
在这里，如果 `jwt`工具类设计成
- 静态形式，调用较方便，无需声明变量注入，在配置文件中配置好信息之后便可一劳永逸；但缺点也较为明显：场景单一，如果系统中针对不同的业务场景有不同的参数配置需求，这就无法适用了

- bean形式，解决了上面场景单一的问题，针对不同的配置需求可以提供不同的`bean`,但调用起来稍不方便，还需声明成员变量

面对这种情况，我陷入了沉思……最终，我还是选择了静态形式的设计。because，系统中出现不同配置需求的情况应该不多吧（个人臆想），退一步，即使有这种情况，该类里面的所有方法都有一个额外配置参数的重载，同样能满足需求。嗯，搞吧。
> 小声bb：至于到底哪种合适，还需要经过用户大量的使用和反馈才能得知，反正我是没经历过这种情况，先这样吧，实在不行后面的版本重构，哈哈哈哈嗝。

## 依赖
```xml
<!-- spring boot -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
    <version>${spring-boot.version}</version>
</dependency>
<!-- jjwt -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt</artifactId>
    <version>${jjwt.version}</version>
</dependency>
```

## 配置
在使用前需要在`properties`属性文件中配置以下信息（自定义配置会覆盖默认的配置）：
```
# token密钥，为了安全起见建议必须覆盖配置
jwt.secret=wt5CVQJ37HeQyVVe
# token失效时间，默认1天，可选覆盖配置
jwt.expiration=86400
# token算法方式，默认hs512，可选覆盖配置
jwt.algorithm=HS512
```

## 使用

快速使用，默认会把数据存放在“subject”字段中：
```java
// 生成token字符串
String token = JwtUtil.buildToken("张全蛋");

// 解析token中的内容
String subject = JwtUtil.parseSubject(token);
Assert.assertEquals("张全蛋", subject);
```
同时可以获取 `JwtBuilder` 构造器，以便进行其他自定义配置：
```java
// 获取构造器
JwtBuilder builder = JwtUtil.builder();
builder.setXXX();

// 生成token字符串
String token = builder.compact();
```
也可以获取 `JwtParser` 解析器：
```java
JwtParser parser = JwtUtil.parser();
```
直接解析 `token ` 中的 `Claims` 数据：
```java
Claims claims = JwtUtil.parseClaims(token);
claims.getXXX();
```
> 注意：本类还有一些其他比如校验token是否过期了的方法，其他详细说明请参考本类的javadoc文档