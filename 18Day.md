## 1.主要内容：

- 添加各个管理页面
- 完成所有页面的增

---

## 2.遇到问题：

- 前端返回值为Request Payload后端接收不到，导致数据为null

  - 解决方法：将Request Payload转化为Form Data

    ```js
    import qs from 'qs';
     
    var params = qs.stringify({
                    key1: value1,
                    key2: value2,
                    key3: value3,
                 })
     
    axios.post(url, params)
    ```

    

---

## 3.知识点