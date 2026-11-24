# Redis 与分布式锁

## 引入依赖

```xml
<dependency>
    <groupId>com.jastar-wang</groupId>
    <artifactId>jefw-redis</artifactId>
    <version>2.5.1</version>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

示例沿用应用的 Spring Boot 依赖管理。缓存序列化需要的 Jackson 组件随 `jefw-redis` 引入。

| 只想使用 | 配置 |
| --- | --- |
| 缓存 | 配置 Redis 连接即可。需要显式关闭默认锁时，设置 `jefw.redis.lock.enabled=false`。 |
| 分布式锁 | 设置 `jefw.redis.cache.enabled=false`，并按下文提供 `RedissonClient`。该开关关闭 jefw 提供的 `redisTemplate` 和 `RedisUtil`，Spring Boot 自身的 Redis 自动配置仍按原条件生效。 |

## 配置 Redis

使用 Spring Boot 标准配置：

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      database: 0
```

如果容器中没有名为 `redisTemplate` 的 Bean，jefw 会创建 `RedisTemplate<String, Object>`：

- key 和 hash key 使用字符串序列化；
- value 和 hash value 使用 Jackson JSON 序列化；
- 支持 `LocalDate`、`LocalTime` 和 `LocalDateTime`。

如果项目已经提供名为 `redisTemplate` 的 Bean，jefw 会直接使用它。

## 使用 RedisUtil

`RedisUtil` 提供静态方法，Spring 容器启动完成后即可调用。

### 普通值

```java
RedisUtil.set("user:1001", user);
RedisUtil.set("verify-code:13800000000", "123456", 5, TimeUnit.MINUTES);

User cachedUser = RedisUtil.get("user:1001", User.class);
String code = RedisUtil.get("verify-code:13800000000", String.class);

RedisUtil.del("user:1001");
```

读取数字时请指定类型：

```java
RedisUtil.set("counter", 1);
Long counter = RedisUtil.get("counter", Long.class);
```

不要直接把 `get(key)` 的结果强制转换为 `Long`，不同序列化方式下可能得到其他数字类型。

### 仅在不存在或存在时写入

```java
Boolean created = RedisUtil.setIfAbsent(
        "order:lock:1001",
        "processing",
        30,
        TimeUnit.SECONDS
);

Boolean updated = RedisUtil.setIfPresent("user:1001", user);
```

### 批量操作

```java
Map<String, Object> values = new HashMap<>();
values.put("user:1001", user1);
values.put("user:1002", user2);

RedisUtil.multiSet(values);
List<Object> users = RedisUtil.multiGet(values.keySet());
```

### 原子计数并设置过期时间

```java
Long count = RedisUtil.incrementAndExpire("sms:limit:13800000000", 60);
```

该方法通过 Lua 脚本完成递增和过期时间设置，两个操作是原子的。计数递增到 `1` 时设置过期时间，适合固定窗口计数。

普通自增、自减：

```java
Long value1 = RedisUtil.increment("counter");
Long value2 = RedisUtil.increment("counter", 5);
Long value3 = RedisUtil.decrement("counter");
```

### List

```java
RedisUtil.lRightPush("queue:task", task1);
RedisUtil.lRightPushAll("queue:task", task2, task3);

Task first = RedisUtil.lLeftPop("queue:task", Task.class);
List<Task> remaining = RedisUtil.lRange("queue:task", 0, -1, Task.class);
Long size = RedisUtil.lSize("queue:task");
```

`lRange(key, 0, -1)` 表示读取全部元素。

### Set

```java
RedisUtil.sAdd("user:1001:roles", "ADMIN", "USER");
Boolean admin = RedisUtil.sIsMember("user:1001:roles", "ADMIN");
Set<String> roles = RedisUtil.sMembers("user:1001:roles", String.class);
RedisUtil.sRemove("user:1001:roles", "USER");
```

### ZSet

```java
RedisUtil.zAdd("rank", "user:1001", 98.5);
RedisUtil.zAdd("rank", "user:1002", 90);

Long rank = RedisUtil.zReverseRank("rank", "user:1001");
Double score = RedisUtil.zScore("rank", "user:1001");
Set<String> users = RedisUtil.zRange("rank", 0, -1, String.class);
```

`zRank` 按分值从小到大排名，`zReverseRank` 按分值从大到小排名，排名从 `0` 开始。

### Hash

```java
RedisUtil.hPut("user:1001", "name", "张三");
RedisUtil.hPut("user:1001", "age", 20);

String name = RedisUtil.hGet("user:1001", "name", String.class);
Long age = RedisUtil.hGet("user:1001", "age", Long.class);
Map<Object, Object> user = RedisUtil.hEntries("user:1001");
```

### 过期时间

```java
RedisUtil.expire("user:1001", 30, TimeUnit.MINUTES);
Long seconds = RedisUtil.getExpire("user:1001");
RedisUtil.expireAt("user:1001", date);
```

`getExpire` 沿用 Redis 的返回约定：`-1` 表示没有过期时间，`-2` 表示 key 不存在。

### 使用原生操作对象

封装方法不够用时，可以直接获取 Spring Data Redis 对象：

```java
RedisTemplate<String, Object> template = RedisUtil.template();
ValueOperations<String, Object> valueOps = RedisUtil.v();
ListOperations<String, Object> listOps = RedisUtil.l();
SetOperations<String, Object> setOps = RedisUtil.s();
ZSetOperations<String, Object> zsetOps = RedisUtil.z();
HashOperations<String, Object, Object> hashOps = RedisUtil.h();
```

## 分布式锁

分布式锁基于 Redisson。先添加依赖：

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson</artifactId>
    <version>3.52.0</version>
</dependency>
```

项目已有 `RedissonClient` Bean 时可以直接复用。默认锁开关开启且容器中已有客户端、尚无 `DistributedLock` 时，jefw 会创建锁。下面是单机 Redis 的客户端配置：

```java
import org.redisson.Redisson;
import org.redisson.api.RedissonClient;
import org.redisson.config.Config;
import org.redisson.config.SingleServerConfig;
import org.springframework.boot.autoconfigure.data.redis.RedisProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.util.StringUtils;

@Configuration
public class RedissonConfig {

    @Bean(destroyMethod = "shutdown")
    public RedissonClient redissonClient(RedisProperties properties) {
        Config config = new Config();
        SingleServerConfig server = config.useSingleServer()
                .setAddress("redis://" + properties.getHost() + ":" + properties.getPort())
                .setDatabase(properties.getDatabase());

        if (StringUtils.hasText(properties.getPassword())) {
            server.setPassword(properties.getPassword());
        }
        return Redisson.create(config);
    }
}
```

使用集群、哨兵、SSL 或用户名认证时，请按实际环境创建 `RedissonClient`。

注入并使用 `DistributedLock`：

```java
@Resource
private DistributedLock distributedLock;

public String submit(String orderNo) {
    return distributedLock.lock(
            "order:submit:" + orderNo,
            3,
            () -> doSubmit(orderNo),
            () -> "系统繁忙，请稍后重试"
    );
}
```

上例最多等待 3 秒。没有指定租期时，由 Redisson 看门狗自动续期。业务执行结束后，jefw 会检查当前线程是否仍持有锁，再执行释放。

显式设置租期：

```java
distributedLock.lock(
        "job:daily",
        1,
        30,
        TimeUnit.SECONDS,
        () -> runJob(),
        () -> recordSkipped()
);
```

无返回值版本的失败回调可以传 `null`：

```java
distributedLock.lock("job:daily", this::runJob, null);
```

等待锁的线程被中断时，jefw 抛出 `LockInterruptedException`。

## 使用限制

- `getList`、`getMap` 以及带类型参数的集合方法不是通用 JSON 转换器，传入类型必须与实际存储类型一致。
- 部分带类型的集合查询在没有结果时返回 `null`，调用方不要默认它一定是空集合。
- `keys(pattern)` 和 `delPattern(pattern)` 底层使用 Redis `KEYS`。数据量大时不要在线上请求链路使用。
- 静态 `RedisUtil` 依赖 Spring 完成初始化，不要在容器启动前调用。
