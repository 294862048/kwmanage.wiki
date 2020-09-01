## 1.主要内容：

- 学习如何建立springboot项目，成功调试helloworld，利用SpringInitializer快速创建项目，自动配置pom.xml文件

---

## 2.遇到的问题：

- 在controller下的方法上写`@RequestMapping("/hello")`注解时：

  在访问调试的时候要在localhost:8080后面拼接上hello地址：localhost:8080/hello

---

## 3.知识点：

### 1.Springboot helloworld探究，为什么配置这么简单：

>POM文件：

#### 	1.父项目

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.2.2.RELEASE</version>
</parent>

starter-parent的父项目是：

<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-dependencies</artifactId>
    <version>2.2.2.RELEASE</version>
    <relativePath>../../spring-boot-dependencies</relativePath>
</parent>
```

**dependencies来管理Spring Boot应用里面的所有依赖版本，以后导入依赖默认是不需要写版本的，但是没有管理的自然要声明版本号**

#### 	2.导入的依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

spirng-boot-starter:spring-boot场景启动器，导入web模块正常运行所依赖的组件
```

#### 	3.sping-starters：提供各种各样的starter，以适应各种各样的功能场景，只需要引入starter，场景相	关的依赖都会导入进来

### 2.Spring Initializer快速创建Spring Boot项目

 - 主程序已经写好，只需要写业务逻辑就可以了

 - resources文件夹中

   - static：所有的静态资源：js、css、images

   - templates：模版页面：（Spring Boot默认jar包使用嵌入式Tomcat，默认不支持JSP页面），

     ​					可以使用模版引擎（freemarke、thymeleaf）

   - application.properties：SpringBoot应用的配置文件，可以修改一些默认设置

### 3. .yml文件

	#### 1.配置文件（文件名字固定）

- application.properties

- application.yml或application.yaml

  **作用是：修改SpringBoot的默认配置**

#### 2.YAML语言：

- yaml比xml和json更优秀：以数据为中心

#### 3.YAML语法：

- 基本语法：

  k: v  :表示一对键值对（空格必须有）

  以空格的缩进来控制层级关系：只要是左对齐的一列数据都是同一层级关系的

  ```yaml
  server:
      port: 8081
      path: /hello
  ```

  属性和值也区分大小写

- 值的写法

  字面量：普通的值（数字、字符串、boolean）：

  ​		k: v：字面直接来写（字符串不用加上单引号或者双引号）

  ​		""双引号：不会转义字符串里的特殊字符，特殊字符会作为本身想表示的意思

  ​						name:"zhangsan \n list"：输出：zhangsan 换行 list

  ​		''单引号：会转义特殊字符，特殊字符最终只是一个普通的字符串数据

  

  对象、Map（属性和值）（键值对）：

  ​		k: v：在下一行来写对象的属性和值的关系，⚠️注意缩进

  ​				对象还是k: v的方式

  ```yaml
  friends:
  	lastName: zhangsan
  	age: 20
  ```

  ​		行内写法：

  ```yaml
  friends: {lastName: zhangsan,age: 18}
  ```

  

  数组（List、Set）：

  用 - 值 表示数组中的一个元素

  ```yaml
  pets:
   - cat
   - dog
   - pig
  ```

  行内写法：

  ```yaml
  pets: [cat,dog,pig]
  ```

  ---

  ## 今天日食