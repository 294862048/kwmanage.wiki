## 1.主要内容：

- 完成项目项目搭建
- 实现后端的登录功能

---

## 2.遇到问题：

空指针问题

因为使用了Mybatis-plus插件所以`private UsersService usersService;`这个会变成空，

如果下面创建对象使用`usersService.login(loginUsername);`就也会成为空

```java
@RestController
public class UsersController {

    @Autowired
    private UsersMapper usersMapper;
    private UsersService usersService;//使用UserService会报错

    @RequestMapping(value = "/login")
    @ResponseBody
    public Map<String, Object> login(@RequestParam Map<String, Object> map,HttpServletRequest request, HttpServletResponse response,
                       HttpSession session){
        Map<String, Object> resultMap = new HashMap<>();
        String loginUsername = map.get("loginUsername").toString();
        String loginPassword = map.get("loginPassword").toString();
        Users users = usersMapper.login(loginUsername);
```

## 3.put、delete、post、get

- put 新增
- delete 删除
- post 修改
- get 查找