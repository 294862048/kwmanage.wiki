## 1.主要内容：

废弃后端session存储登录信息，改为前端localStorage存储登录信息，因为session一段时间会过期

---

## 2.遇到问题：

- 第三方API调用时跨域问题：

  原因：在main.js配置了如下的内容导致

```js
//为了让前端能够带上 cookie
axios.defaults.withCredentials = true
```

​		解决：

```js
this.$axios({
            url:'http://ip-api.com/json/?lang=zh-CN',
            method: 'post',
            withCredentials: false //更换写法临时变成false
        })
```

- 新增考试信息时报错

  原因：数据库部分not null字段未配置默认值

  ```text
   Field xxx doesn't have a default value
  ```

  解决：找到对应的表--->设计表--->默认选择框（设置默认值）

---

## 3.知识点：


