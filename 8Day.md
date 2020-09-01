## 1.主要内容：

学习使用thymeleaf

---

## 2.遇到问题：

- 使用Thymeleaf调试网页

  # Whitelabel Error Page

  This application has no explicit mapping for /error, so you are seeing this as a fallback.

  Thu Jan 02 15:23:16 CST 2020

  There was an unexpected error (type=Internal Server Error, status=500).

  Error resolving template [success thyme!!java code!], template might not exist or might not be accessible by any of the configured Template Resolvers

  

  解决方法：

  ```java
  //首先要用Controller，不能用RestController
  @Controller
  public class Kaowucontroller {
      @RequestMapping("/thyme")
    //这里面的内容要和下面return的内容相同，才能代理成功
      public String thyme(){
          return "thyme";
      }
  }
  ```



- 发现是与jsp相似的代替品，因为不想用这种方式，想用vue.js+html的方式 所以就略过了