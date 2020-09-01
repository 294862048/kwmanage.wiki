## 1.主要内容：

- 添加注册页面
- 注册/登录添加一个

---

## 2.遇到问题：

- 启动错误

```
s.c.a.AnnotationConfigApplicationContext : Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'inputItemReader' defined in file [C:\Users\XYZ\git\main\batch\CBatchProcessing\target\classes\com\main\batchprocessing\batch\reader\InputItemReader.class]: Unsatisfied dependency expressed through **constructor parameter 0; nested exception is org.springframework.beans.factory.NoSuchBeanDefinitionException: No qualifying bean of type 'java.lang.String' available: expected at least 1 bean which qualifies as autowire candidate. Dependency annotations**: {}


Error starting ApplicationContext. To display the conditions report re-run your application with 'debug' enabled.
2018-10-16 23:23:37.411 ERROR 2384 --- [           main] o.s.b.d.LoggingFailureAnalysisReporter   : 

***************************
APPLICATION FAILED TO START
***************************

Description:

**Parameter 0 of constructor in com.main.batchprocessing.batch.reader.InputItemReader required a bean of type 'java.lang.String' that could not be found.**


Action:

Consider defining a bean of type 'java.lang.String' in your configuration.
```

- 解决方法：在实体类中加无参数构造（因为加了有参数的构造方法引起的，没有了无参默认构造）



- 接收URL中的json串，动态了放置在elementUI中的table中，接收成功，数据不到表格中

  - 因为json的关键字为中文所以有点不熟悉，后经过同学指点，将prop换为json串的关键字后成功解决

  ```html
  <div id="appvar" class="grid-content bg-purple">
          <el-table :data="appVerData" height="386" width="730">
            <el-table-column prop="程序ID" label="程序ID" width="350">
            </el-table-column>
            <el-table-column prop="程序名称" label="程序名称" width="180">
            </el-table-column>
            <el-table-column prop="版本号" label="版本号" width="100">
            </el-table-column>
            <el-table-column prop="更新时间" label="更新时间">
            </el-table-column>
          </el-table>
        </div>
  ```

  