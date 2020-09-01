## 1.主要内容：

- Redis缓存
- 全局跨域Filter
- 开启mysql binlog以及配置canal
- 整合canal（未完成）

---

## 2.遇到问题：

- 在进行插入操作时候，不会自动更新（尝试整合canal监听Mysql同步redis）

- 在mysql给canal时发生错误(未解决，换了语句解决，但授权的数据库为全局)

  ```mys
  ERROR 1144 (42000): Illegal GRANT/REVOKE command; please consult the manual to see which privileges can be used
  ```

  

---

## 3.知识点：

- 使用全局Filter以解决跨域问题

  ```java
  package com.spring.mybatis.filter;
   
  import org.springframework.core.annotation.Order;
   
  import javax.servlet.*;
  import javax.servlet.annotation.WebFilter;
  import javax.servlet.http.HttpServletResponse;
  import java.io.IOException;
   
  /**
   * 跨域的设置问题
   * @author tonywu
   * @version v1.0.0
   */
   
  //@Component   //在启动类加了@ServletComponentScan无需加这个了
  @Order(3)//设置优先级加载
  //@ServletComponentScan  //加载启动类上了
  @WebFilter(urlPatterns = "/*",filterName = "ACAFilter")
  public class ACAFilter implements Filter {
   
      /**
       * 初始化
       * @param filterConfig FilterConfig
       * @throws ServletException
       */
      @Override
      public void init(FilterConfig filterConfig) throws ServletException {
      }
   
      /**
       * 过滤
       * @param servletRequest
       * @param servletResponse
       * @param filterChain
       * @throws IOException
       * @throws ServletException
       */
      @Override
      public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
          HttpServletResponse response = (HttpServletResponse)servletResponse;
          response.setHeader("Access-Control-Allow-Origin", "*");
          response.setHeader("Access-Control-Allow-Methods", "POST, GET, OPTIONS, DELETE");
          //response.setHeader("Access-Control-Max-Age", "3600");
          response.setHeader("Access-Control-Allow-Headers", ":x-requested-with,content-type");
          //((HttpServletResponse)servletResponse).setHeader("Access-Control-Allow-Origin", "*");
          filterChain.doFilter(servletRequest,servletResponse);
          System.out.println("to access control allow origin");
      }
   
      /**
       * 销毁
       */
      @Override
      public void destroy() {
      }
  }
  ```

- 开启mysql的binlog  https://blog.csdn.net/tianyaleixiaowu/article/details/79652903

- 配置canal  https://blog.csdn.net/tianyaleixiaowu/article/details/79653829