## 简介

本类主要包含序列化与反序列化对象的操作

## 方法

### byte[] serialize(T object)

把一个对象序列化成字节数组，注意该对象需要实现了 `java.io.Serializable` 接口 ，例如：
```java
public class User implements Serializable {
    private Integer age;
    private String name;
    // getter、setter
}
```

```java
User tom = new User(28, "狗蛋");
byte[] bytes = SerializeUtil.serialize(tom);
```

### T deserialize(byte[] bytes)

将字节数组反序列化为对象