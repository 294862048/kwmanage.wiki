## 1.主要内容：

- 实现考试管理正常的展示

---

## 2.遇到问题：

- 数据类型报错

>[Vue warn]: Invalid prop: type check failed for prop "name". Expected String with value 3", got Number with value 3
found i
<ELTabPane> at packages/tabs/src/tab-pane vue
<ELTabs> at packages/tabs/src/tabs. vue
<KaoshiManage> at src/components/kaowu/Kaosh iManage vue
<EUMain> at packages/main/src/main. vue
<ELContainer> at packages/container/src/main. vue..(1 recursive calls)
<AppIndex> at src/components/home/AppIndex vue
App> at src/App. vue
<Root>


  ```html
  <el-tab-pane v-for="item in XueqiDataList" :key="item.xueqi_id" :prop="item.xueqi_id" :label="item.xueqi_mingcheng" :name="item.xueqi_id">
    elementUI中这个name属性为String，而xueqi_id为int类型，采取类型转换解决
    :name="item.xueqi_id.toString()
  ```

- axios不能get传值到后端

  ``` js
  var params = qs.stringify({
            xueqi_id: 11
  })
  console.log(params)//测试输出正常
  var getData = this;
  this.$axios.get('/kaowu/kaoshi/getAllByXueqiId', params)//不能传值到后端
  
  ---后查明原因，qs封装后的参数不能使用axios的get方法（post方法正常）
  
  this.$axios.get('/kaowu/kaoshi/getAllByXueqiId', {
    params:{
      xueqi_id:tab.name
    }
  })
  //改为此写法后正常
  
  ```

  

---

## 3.知识点：

- qs封装参数，不可以使用axios的get方法向后端传值


