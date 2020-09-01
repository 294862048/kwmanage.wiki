## 1.主要内容：

- 完成所有页面的表格内修改

---

## 2.遇到问题：

- SQL语句错误

  ```sql
  select k.kaowu_id, k.kaowu_code, k.kaowu_kaoshi,k.kaowu_zhuangtai,k.kaowu_shijian,k.kaowu_renshu,k.kaowu_kaochang,k.kaowu_zhuguanti,k.kaowu_dianzhenbi,k.kaowu_datizhi,k.kaowu_kaochangbushu,k.kaowu_zhishidagang,k.kaowu_timu,k.kaowu_shijuan,k.kaowu_kaoshengxinxi,k.kaowu_canyujiaoshi,k.kaowu_jindu,k.kaowu_changci,k.kaowu_baoming,k.kaowu_beizhu, x1.xueqi_id,x1.xueqi_mingcheng, x2.xuexiao_id, x2.xuexiao_mingcheng,k1.kemu_id,k1.kemu_mingcheng, j.jiaoshi_id, j.jiaoshi_xingming
  from kaowu k , jiaoshi j , xueqi x1 , xuexiao x2 , kemu k1
  where k.kaowu_state = 0 and k.xueqi_id = x1.xueqi_id , k.xuexiao_id = x2.xuexiao_id , k.kemu_id = k1.kemu_id, k.jiaoshi_id = j.jiaoshi_id
  order by xueqi_id desc
  ```

  ```sql
  where k.kaowu_state = 0 and k.xueqi_id = x1.xueqi_id , k.xuexiao_id = x2.xuexiao_id , 
  都要用and，不是逗号
  where k.kaowu_state = 0 and k.xueqi_id = x1.xueqi_id and k.xuexiao_id = x2.xuexiao_id and k.kemu_id = k1.kemu_id and k.jiaoshi_id = j.jiaoshi_id
  ```

- ## org.apache.ibatis.binding.BindingException: Invalid bound statement (not found): com.taianting.springboot.mapper.KaowuMapper.getAllKaowu

  80%是配置里有写错的地方

---

## 3.知识点