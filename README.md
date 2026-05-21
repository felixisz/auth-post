# github path: 

扩展已有的 Posts, 加入以下元素
- [ ] 新增用户模型类, Register、login logout，编辑用户信息的界面完成, 
    - 其中Resiger 需要新继承 form 子类，并创建新的视图函数
    - login logout 从 内置的 contribs.auth 中直接继承, 会自动生成页面
    - 生成自定义界面的用户类

- [ ] CRUD, 扩展模型类, 使得对于Post 对于登录的用户, 存在一个登录用户的CURD的界面, 而不仅仅在\auth\ 界面存在CURD
    -  CRUD 需要新增几个View, 同样也需要在 urls.py 中注册
    -  限制用户级别访问自身, `{% user.is_authirized %}` 继承内置方法

- [ ] 基础页面使用 base.html 把 navbar 固定下来，使用 `{% url <url funcotion name>%}` 的语法引用路由函数的链接
- [ ] 使用Bootstrap 模板, CSS 文件引用, 主要调整 navbar
