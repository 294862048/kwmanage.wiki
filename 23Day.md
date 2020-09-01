## 1.主要内容：

- 查明部署失败原因

- 成功部署

---

## 2.遇到问题：

- 部署屡次失败，原因在于前端vue中的Router mode使用了history模式
  - 将用来解决跨域问题的baseURL改为

```js
axios.defaults.baseURL = 'http://服务器IP:后台端口/api'
```

- ElementUI部署上去之后小组件图标消失（路径不正确导致的）

  - 修改build->util.js

  - ```js
    if (options.extract) {
          return ExtractTextPlugin.extract({
            use: loaders,
            fallback: 'vue-style-loader',
            publicPath: '../../'   //添加这行！！
          })
    ```

---

## 3.知识点

- 建议不要将Vue中router的路径名和页面中js方法的接口路径相同