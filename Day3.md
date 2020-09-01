## 1.主要内容：

- 将数据库拷贝下来，对数据库进行结构分析。
- 确定了新制作的考务系统的技术，准备沿用之前的数据库结构，考务系统采用较新的JavaWeb框架进行开发。

---

## 2.遇到的问题：

- 1项目刚启动就遇到了问题

```
***************************
APPLICATION FAILED TO START
***************************

Description:

Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.

Reason: Failed to determine a suitable driver class


Action:

Consider the following:
	If you want an embedded database (H2, HSQL or Derby), please put it on the classpath.
	If you have database settings to be loaded from a particular profile you may need to activate it (no profiles are currently active).
```

通过在主程序注解后添加代码解决：

```java
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class, DataSourceTransactionManagerAutoConfiguration.class })
```

---

## 3.知识点：

- 将打包的jar包快速部署运行（命令行：java -jar xxx.jar）之后访问localhost:8080

```xml
<!--这个插件，可以将应用打包成一个可执行的jar包-->
  <plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
  </plugin>
```

- 主程序类，主入口类

```java
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class, DataSourceTransactionManagerAutoConfiguration.class })
```

---

## 天变得又长了，下班时间还没有黑天