## 1.主要内容：

- 简单优化前端
- 全局loading
- 增加侧边栏优化
- 增加标签页功能

---

## 2.遇到问题：

- 就是不会

---

## 3.知识点：

- 从main.js实现全局loading配置

  ```js
  import {Loading} from 'element-ui'
  
  //全局loading配置
  let loading;
  //内存中正在请求的数量
  let loadingNum=0;
  function startLoading() {
    if(loadingNum==0){
      loading = Loading.service({
        lock: true,
        text: '加载中...',
        background:'rgba(255,255,255,0.5)',
        time: 1500
      })
    }
    //请求数量加1
    loadingNum++;
  }
  function endLoading() {
    //请求数量减1
    loadingNum--
    if(loadingNum<=0){
      loading.close()
    }
  }
  
  //请求数据拦截器
  axios.interceptors.request.use(request => {
    startLoading();
    return request
  }, err => {
    return Promise.reject(err);
  });
  
  //接收响应拦截器
  axios.interceptors.response.use(response => {
    endLoading();
    return response
  }, err => {
    endLoading();
    if (err && err.response) {
      switch (err.response.status) {
        case 400: err.message = '请求错误(400)'; break;
        case 401: this.$router.push('/login'); break;
        case 403: err.message = '拒绝访问(403)'; break;
        case 404: err.message = '请求出错(404)'; break;
        case 408: err.message = '请求超时(408)'; break;
        case 500: err.message = '服务器错误(500)'; break;
        case 501: err.message = '服务未实现(501)'; break;
        case 502: err.message = '网络错误(502)'; break;
        case 503: err.message = '服务不可用(503)'; break;
        case 504: err.message = '网络超时(504)'; break;
        case 505: err.message = 'HTTP版本不受支持(505)'; break;
        default: err.message = `连接出错(${err.response.status})!`;
      }
    } else {
      err.message = '连接服务器失败!'
    }
    message.error(err.message);
    return Promise.reject(err);
  });
  
  ```

  - 侧边栏优化

    https://www.cnblogs.com/sbzy/p/9661180.html

  - 标签页

    https://blog.csdn.net/sakurazhaoyang/article/details/100121047