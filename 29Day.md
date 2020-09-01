## 1.主要内容：

- 配置shiro以及admin管理数据库

---

## 2.遇到问题：

- 前端main.js中添加后登录页的appvar不能用了

  ```js
  //为了让前端能够带上 cookie
  axios.defaults.withCredentials = true
  ```

  

- 在进行插入操作时候，不会自动更新（尝试整合canal监听Mysql同步redis）

- 在mysql给canal时发生错误(未解决，换了语句解决，但授权的数据库为全局)

  ```mys
  ERROR 1144 (42000): Illegal GRANT/REVOKE command; please consult the manual to see which privileges can be used
  ```

- java.net.ConnectException: Connection refused  io.netty.channel

  redis服务没开启

---

## 3.知识点：