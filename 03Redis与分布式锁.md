# Redis 与分布式锁

引入 `com.jastar-wang:jefw-redis:2.6.0` 后，可以分别使用缓存、锁和键过期通知。

| 想做什么 | 应用需要提供 | 开关与默认值 |
| --- | --- | --- |
| 读写缓存 | Spring Data Redis 和 `RedisConnectionFactory` | `jefw.redis.cache.enabled=true` |
| 获取分布式锁 | Redisson SDK 和 `RedissonClient` Bean | `jefw.redis.lock.enabled=true`。有客户端时才创建默认锁 |
| 接收键过期通知 | Spring Data Redis、`RedisConnectionFactory` 和服务端过期通知 | `jefw.redis.expiration.enabled=false`，按需开启 |

## 读写缓存

Spring Boot 项目可添加以下依赖。Jackson 序列化组件随 `jefw-redis` 引入。

```xml
<dependency>
    <groupId>com.jastar-wang</groupId>
    <artifactId>jefw-redis</artifactId>
    <version>2.6.0</version>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

使用 Spring Boot 的 Redis 连接配置，例如连接本机的数据库 0。

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      database: 0
```

应用启动后即可调用 `com.jastarwang.jefw.redis.RedisUtil` 的静态方法。默认 `redisTemplate` 将普通键和 Hash 字段名存为字符串，值存为 JSON，支持 `LocalDate`、`LocalTime`、`LocalDateTime`。要使用自己的序列化方式，可以提供名为 `redisTemplate` 的 `RedisTemplate<String, Object>` Bean。

```java
import com.jastarwang.jefw.redis.RedisUtil;
import java.util.concurrent.TimeUnit;

RedisUtil.set("order:1001:state", "已支付", 30, TimeUnit.MINUTES);
String state = RedisUtil.get("order:1001:state", String.class);

// 只在键不存在时写入，有效期 10 秒
Boolean created = RedisUtil.setIfAbsent("order:1001:notice", "pending", 10, TimeUnit.SECONDS);

// 原子递增，计数到 1 时设置过期时间，后续累加沿用同一个 60 秒窗口
Long count = RedisUtil.incrementAndExpire("sms:count:user1001", 60);
```

| 操作 | 常用方法 |
| --- | --- |
| 批量写入、读取或删除 | `multiSet`、`multiGet`、`del` |
| 从队尾写入，从队头取出 | `lRightPush`、`lLeftPop`。`lRange(key, 0, -1)` 读取整个列表 |
| 成员和排行榜 | `sAdd`、`sIsMember`、`zAdd`、`zReverseRank`。倒序排名从 0 开始 |
| Hash 字段 | `hPut`、`hGet`、`hEntries` |
| 过期时间 | `expire`、`expireAt`、`getExpire`。`getExpire(key)` 返回剩余秒数，`-1` 表示无期限，`-2` 表示键不存在 |

读取数值可用 `get(key, Long.class)`。`getList` 和 `getMap` 要求存储数据的元素类型与调用方一致。`lRange`、`sMembers` 等带元素类型的重载在结果为空时可能返回 `null`。需要其他命令时，可通过 `RedisUtil.template()` 获取原生模板。`keys(pattern)` 和 `delPattern(pattern)` 会调用 Redis 的 `KEYS`，在大库中会阻塞其他命令。

## 同一订单只允许一个执行者

默认锁需要 `org.redisson:redisson`（本版使用 `3.52.0`）。已有 `RedissonClient` Bean 时直接复用；已有 `DistributedLock` Bean 时沿用应用的实现。如果只需要锁，可设置 `jefw.redis.cache.enabled=false`。只使用独立的 Redisson 客户端时，无需为锁额外引入 Spring Data Redis。

没有客户端时，下面的 Bean 方法可放进应用的 `@Configuration` 类，连接本机单节点 Redis。使用认证、TLS、哨兵或集群时，使用对应部署的 Redisson 连接配置。

```java
import org.redisson.Redisson;
import org.redisson.api.RedissonClient;
import org.redisson.config.Config;
import org.springframework.context.annotation.Bean;

@Bean(destroyMethod = "shutdown")
RedissonClient redissonClient() {
    Config config = new Config();
    config.useSingleServer().setAddress("redis://localhost:6379");
    return Redisson.create(config);
}
```

把 `com.jastarwang.jefw.lock.DistributedLock` 注入业务服务。下例按订单号加锁，最多等待 3 秒。获取成功才执行 `doSubmit`，超时则返回失败回调的结果。

```java
public String submit(String orderNo) {
    return distributedLock.lock(
            "order:submit:" + orderNo, 3,
            () -> doSubmit(orderNo),
            () -> "订单正在处理，请稍后重试");
}
```

省略等待时间会立即尝试获取锁。省略租期时由 Redisson 看门狗续期。如果传入固定租期，业务尚未完成时锁也可能到期。业务结束或抛出异常时，组件会释放当前线程仍持有的锁。等待期间被中断会抛出 `LockInterruptedException`。有返回值的调用应提供失败回调，无返回值的调用可传 `null` 来跳过竞争失败的任务。

## 监听键过期

在应用中设置 `jefw.redis.expiration.enabled=true`，同时请 Redis 管理员在服务端的 `notify-keyspace-events` 中启用 `E` 和 `x`（例如 `Ex`）。jefw 使用配置好的连接订阅 `__keyevent@*__:expired`，包括该 Redis 实例上各数据库的过期频道。应用无需 `CONFIG` 权限。

在 Spring Bean 中添加监听方法即可接收事件。例如，只处理数据库 0 中以 `order:` 开头的键。

```java
import com.jastarwang.jefw.redis.event.RedisKeyExpiredEvent;
import org.springframework.context.event.EventListener;

@EventListener
public void onExpired(RedisKeyExpiredEvent event) {
    if ("__keyevent@0__:expired".equals(event.channel()) && event.key().startsWith("order:")) {
        handleExpiredOrder(event.key());
    }
}
```

`event.key()` 和 `event.channel()` 都是 UTF-8 文本。通知只包含键名和频道。订阅中断期间的事件不会重放。
