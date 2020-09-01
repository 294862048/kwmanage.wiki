## 1.主要内容：

学习日志相关配置

---

## 2.遇到问题：

---

## 3.知识点：

### 1.Spring Boot与日志：

- 框架来记录一些运行时的信息

- 高大上功能：异步模式、自动归档

- 统一的接口层，日志的门面（日志的一个抽象层），给项目中导入具体的日志实现

- JUL、JCL、Jboss-logging、logback、log4j、log4j2、slf4j

  | 日志门面（日志的一个抽象层）                                 | 日志实现                                                 |
  | ------------------------------------------------------------ | -------------------------------------------------------- |
  | ~~JCL（Jakarta Commons Logging）~~<br />SLF4j（Simple Logging Facade for Java）<br />~~jBoss-logging~~ | Log4j JUL（java.util.logging）<br />Log4j2 <br />Logback |

  左边选一个门面、右边选一个实现；

  门面：SLF4j

  实现：Logback

- Springboot：底层是Spring框架，默认是用JCL;

  ​       SpringBoot选用SLF4J和logback

  ​	  给系统里面导入slf4j的jar和logback的实现jar

  ```java
  import org.slf4j.Logger;
  import org.slf4j.LoggerFactory;
  
  public class HelloWorld{
    public static void main(String[] args) {
      Logger logger = LoggerFactory.getLogger(HelloWorld.class);
      logger.info("Hello World");
    }
  }
  ```

- 统一日志记录，即使是别的框架也和我要用的slf4j统一进行输出

  - 将其他日志框架排除
  - 用中间包替换原有框架
  - 导入slf4j其他的实现

- SpringBoot低层也是用slf4j+logback的方式进行日志记录

- SpringBoot也把其他的日志都替换成了slf4j

- SpringBoot能自动配置所有的日志，而且底层使用slf4j+logback方式记录日志，引入其他框架的时候

### 2.使用方法：

- 使用方法：

```java
//记录器
Logger logger = LoggerFactory.getLogger(getClass());
//trace日志（追踪轨迹，作用可以相当于syso）
//日志的级别：
//由低到高 trace<debug<info<warn<error
//可以调整需要输出的日志级别
logger.trace("这是trace日志...");
logger.debug("这是debug日志");
//默认使用info级别，输出info级别及以后的级别
logger.info("info日志");
logger.warn("warn日志");
logger.error("error日志");
```

- Springboot中修改日志的默认配置：

```properties
logging.level.com.xxx=trace
#在当前磁盘的根路径下创建spring文件夹和里面的log文件夹，使用spring.log作为默认文件
logging.path=/spring/log
#不指定路径当前项目下生成xxx，指定路径在指定路径生成
logging.file=D://xxx 
#在控制台输出的日志格式
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50} - %msg%n
#指定文件中日志输出的格式
logging.pattern.file=
```

- 默认配置文件