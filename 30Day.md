## 1.主要内容：

- 新增考试，让学校和老师产生关联

---

## 2.遇到问题：

- 选择完考试不能得到对应的老师 报错415

- 配置Druid后台监控，启动报错

  ```text
  The bean 'statFilter', defined in class path resource [com/alibaba/druid/spring/boot/autoconfigure/stat/DruidFilterConfiguration.class], could not be registered. A bean with that name has already been defined in class path resource [com/taianting/springboot/config/DruidConfig.class] and overriding is disabled.
  ```

  解决办法：

  ```yml
  main:
      allow-bean-definition-overriding: true #当遇到同样名字的时候，是否允许覆盖注册
  ```

- 启动报错

  ```text
  Failed to bind properties under 'spring.datasource.druid' to javax.sql.DataSource:
  
      Property: spring.datasource.druid.filters
      Value: stat, wall, log4j
      Origin: class path resource [application-dev.yml]:47:16
      Reason: org.apache.log4j.Logger
  ```

  解决办法：

  https://blog.csdn.net/weixin_42633131/article/details/84782516

  删除yml配置中的datasource: 下的druid属性，并把他的属性与上级对齐

---

## 3.知识点：