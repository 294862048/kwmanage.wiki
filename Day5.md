## 1.主要内容：

- 对常见的Spring注解和Springboot进行初步了解
- 配置文件相关测试

---

## 2.遇到的问题：

- 在`application.properties`中给实体类赋值，并且在实体类中用

  ```java
  @Component
  //获取yml配置文件中的相关配置进行绑定，绑定后编写配置会有提示
  @ConfigurationProperties(prefix = "jiaoshi")
  ```

  绑定之后，输出中文会乱码

  解决办法：要在设置中找到`File Encodings`将`Transparent native-to-ascii conversion`选中进行转码

---

## 3.知识点：

### 1.@Value获取值和@ConfigurationProperties获取值比较：

- |                                                              | @ConfigurationProperties |    @Value    |
  | ------------------------------------------------------------ | :----------------------: | :----------: |
  | 功能                                                         | 批量注入配置文件中的属性 | 一个一个指定 |
  | 松散绑定（松散语法）person.firstName=person.first-name(大写)=person.first_name |           支持           |    不支持    |
  | SpEL                                                         |          不支持          |     支持     |
  | JSR303数据校验                                               |           支持           |    不支持    |
  | 复杂类型封装                                                 |           支持           |    不支持    |

配置文件yml和properties都可以获取值，只是稍有区别：

只是在某个业务逻辑中需要获取一下配置文件中的某个值，使用`@Value`

如果是专门编写了javaBean来和配置文件进行映射时候，直接使用`@ConfigurationProperties`

- 配置文件注入值数据校验

### 2.@PropertySource&@ImportResource

- `@PropertySource(value={"classpath:person.properties"})`:加载指定的配置文件（.properties文件）（@ConfigurationProperties默认从全局配置文件获取值）

- `@ImportResource`：导入Spring的配置文件，让配置文件里面的内容生效

  Springboot里面没有Spring的配置文件，我们自己编写的配置文件也不能自动识别；

  想让Spring的配置文件生效，加载进来就要用`@ImportResource`

  @ImportResource(locations = {"classpath:beans.xml"})导入Spring的配置文件让其生效

### 3.Springboot推荐的给容器中添加组件的方式：全注解

- 配置类==Spring配置文件

  使用@Bean给容器中添加组件

### 4.配置文件占位符

- 随机数：random.value \ {random.int} \ ${random.long}

  ​			  random.int(10) \ {random.int(1024,55542)}

- 占位符获取之前配置的值，如果没有可以用：指定默认值

### 5.Profile

- 多Profile文件：在主配置文件编写的时候，文件名可以是 application-{profile}.properties/yml

  默认使用application.properties

- yml支持多文档块方式

  ```yaml
  spring:
    profiles:
     active: dev
     #写什么激活什么代码块
  ---
  server:
    port: 8080
  spring:
    profiles: prod
  ---
  server:
    port: 8888
  spring:
    profiles: dev
    #指定属性属于哪个环境
  ```

  

- 激活指定profile

  1.在配置文件中指定application-dev.properties：spring.profiles.active=dev

  2.命令行：

  ​		--spring.profiles.active=dev

  ​		可以直接在测试的时候，对将打成jar包的工程配置传入命令行参数，会根据不同的参数进行不同的改变

  3.虚拟机参数：

  ​		Run/Debug Configurations中的`VM options`中加入`-Dspring.profiles.active=dev`

### 6.配置文件加载位置

- spring boot启动会扫描以下位置的application.properties或者application.yml文件作为Springboot的默认配置文件

  - file:./config/
  - file:./
  - classpath:/config/
  - classpath:/

  以上按照优先级*从高到低*的顺序，所有位置的文件都会被加载，高的会覆盖低的

  也可以使用spring.config.location来改变默认配置

### 7.外部配置的加载顺序

- SpringBoot支持多种外部配置方式