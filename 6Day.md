## 1.主要内容：

学习属性配置，配置文件等

---

## 2.遇到问题：

---

## 3.知识点：

### 1.配置文件能配置的属性

- [配置属性的官方文档](https://docs.spring.io/spring-boot/docs/2.2.2.RELEASE/reference/html/appendix-application-properties.html#common-application-properties)

- **自动配置原理**：
  	

  - SpringBoot启动时候加载主配置类：@SpringBootApplication注解->@EnableAutoConfiguration

  -  @EnableAutoConfiguration 作用:

     -   利用EnableAutoConfigurationImportSelector给容器中倒入一些组件：

     -   可以插件selectImports()方法的内容

     -   `List<String> configurations =getCandidateConfigurations(annotationMetadata, attributes);`获取候选的配置

         ```java
         SpringFactoriesLoader.loadFactoryNames()
         扫描所有jar包类路径下 META-IN/spinrg.factories
         扫描到的文件内容包装成properties对象
         从properties中获取到EnableAutoConfiguration.class类（类名）对应的值，然后把他们添加在容器中
         ```

         

## 2.细节

- @Conditional派生注解（Spring注解版原生的@Conditional作用）

  作用：必须是@Conditional指定的条件成立，才给容器中添加组件，配置类里所有内容才生效

- 可以通过启用debug=true的属性，来让console打印自动配置报告，就可以知道有哪些配置类生效了