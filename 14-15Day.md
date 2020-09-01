## 1.主要内容：

- 完成前端Vue.js项目项目搭建
- 实现前后端的串联

---

## 2.遇到问题：

- 跨域问题：

  - Access-Control-Allow-Origin：报错中提示跨域问题

  - 解决办法：

    - 后端：

      - java中controller层代码的action中添加跨域代码 response.setHeader("Access-Control-Allow-Origin","*");
      - 在SpringBoot的yml配置中写好后端的端口为8888

    - 前端：

      - 要配置router确保配置好要用的页面的URL和名称

      - vue.js目录中的main.js

        ```js
        // 设置反向代理，前端请求默认发送到 http://localhost:8888/api
        var axios = require('axios')
        axios.defaults.baseURL = 'http://localhost:8888/api'
        // 全局注册，之后可在其他组件中通过 this.$axios 发送数据
        Vue.prototype.$axios = axios
        ```

      - vue.js目录中的config目录下的index.js

        ```js
        proxyTable: {
              '/api': {
                target: 'localhost:8888',
                changeOrigin: true,
                pathRewrite: {
                  '^/api': ''
                }
              }
            },
           
          //下面的port是前端静态页面的port不是跨域port
          // Various Dev Server settings
            host: 'localhost', // can be overwritten by process.env.HOST
            port: 8080, // can be overwritten by process.env.PORT, if port is in use, a free one will be determined
            autoOpenBrowser: false,
            errorOverlay: true,
            notifyOnErrors: true,
            poll: false, // https://webpack.js.org/configuration/dev-server/#devserver-watchoptions-
        ```

      - Login.vue的主要代码配置

        ```js
        login () {
              console.log(this.loginForm);
          //（post的）URL+（main.js中的端口后号的）URL = 后端controller层的接口的URL
              this.$axios.post('/loginMap', {
                login_username: this.loginForm.username,
                login_password: this.loginForm.password
              }).then(res => {
                if (res.status === 200 && res.data && res.data.code === 200) {
                  this.$router.replace({path: '/index'})
                }
              })
        ```

        

- 调试报错空指针问题：

  - debug实际表现：
    - 页面--Vue（跨域已修复）--controller--service--mapper能通（包括底层的sql语句已经查找到用户）
    - mapper往前端返回时，到controller变为空值，原因未知
    - 将插件Mybatis-Plus移除按照常规写法依旧不能解决
  - 解决方法：
    - 原来的service，service实现，mapper中都是用Users对象形函数，后改为Map<string,string>后解决