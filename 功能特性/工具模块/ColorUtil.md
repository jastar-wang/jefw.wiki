## 简介

本类主要包含与颜色有关的操作，比如随机生成十六进制颜色代码等等

## 方法

### String randomHex()

随机生成一个十六进制的颜色代码，例如：
```java
String color = ColorUtil.randomHex();
// 输出 #9A21E7
System.out.println(color);
```

### String convertToHex(Color color)

将 `java.awt.Color` 对象转换为十六进制的颜色代码，例如：
```java
String hex = ColorUtil.convertToHex(Color.PINK);
```