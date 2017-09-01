# # 安装configx-web
**下载configx-web  **  
```https://github.com/zouzhirong/configx/releases```

**启动configx-web **  
```jar -jar configx-web.jar```

**访问`http://主机:3964`，进入配置管理系统控制台。**  
例如在本机启动的configx-web，则访问 ```http://localhost:3964```，出现登录界面。

![登录界面](https://github.com/zouzhirong/configx/blob/master/docs/images/login.png)

**使用管理员账号（用户名：admin，默认密码：admin123）登录，进入到应用页面。**

![无应用界面](https://github.com/zouzhirong/configx/blob/master/docs/images/app_empty.png)

**现在没有任何应用，点击创建应用。**

![创建应用](https://github.com/zouzhirong/configx/blob/master/docs/images/app_add.png)

>名称：应用的名称，唯一标识一个应用，可以包括中文。<br>
>描述：应用的描述信息。<br>
>管理员邮箱：设置对这个应用有管理员权限的用户的邮箱列表，可以使用(,)逗号、(;)分号、( )空格、(\t)Tab、(\n)换行来分隔，默认会把当前创建应用的用户邮箱添加到管理员列表中。<br>
>开发者邮箱：设置对这个应用有开发者权限的用户的邮箱列表，可以使用(,)逗号、(;)分号、( )空格、(\t)Tab、(\n)换行来分隔，默认会把当前创建应用的用户邮箱添加到开发者列表中。<br>

应用创建后，在应用列表中可以看到刚才新创建的应用。

![应用列表](https://github.com/zouzhirong/configx/blob/master/docs/images/app.png)

**创建了应用后，需要为应用创建环境。**

在应用列表页面，点击应用列表右侧的“环境”按钮，进入到应用环境管理页面。

![无环境界面](https://github.com/zouzhirong/configx/blob/master/docs/images/env_empty.png)

现在应用下没有任何环境，点击创建环境。

![创建环境](https://github.com/zouzhirong/configx/blob/master/docs/images/env_add.png)

>名称：环境的名称，唯一标识应用的一个环境，只能包含英文。<br>
>别名：环境的别名，为这个环境设置别名，客户端在指定环境时，既可以使用环境名称，也可以使用环境别名。<br>
>描述：环境的描述信息。<br
>顺序：设置环境的显示顺序，与功能无关，在管理系统中，在涉及到环境选择列表时，都会根据这个顺序来排序显示，值越小越靠前，值越大越靠后。<br>

创建完环境后，就可以添加配置了。点击顶部导航条的“配置管理”，进入到配置管理页面。

![无配置界面](https://github.com/zouzhirong/configx/blob/master/docs/images/config_empty.png)

创建文件类型的配置

![创建配置文件](https://github.com/zouzhirong/configx/blob/master/docs/images/config_file_add.png)

创建文本类型的配置

![创建文本配置](https://github.com/zouzhirong/configx/blob/master/docs/images/config_text_add.png)

创建数值配置

![创建数值配置](https://github.com/zouzhirong/configx/blob/master/docs/images/config_number_add.png)

创建日期配置

![创建日期配置](https://github.com/zouzhirong/configx/blob/master/docs/images/config_date_add.png)

创建时间配置

![创建时间配置](https://github.com/zouzhirong/configx/blob/master/docs/images/config_time_add.png)

创建日期时间配置

![创建日期时间配置](https://github.com/zouzhirong/configx/blob/master/docs/images/config_datetime_add.png)

最终的配置列表页面如下：

![配置列表](https://github.com/zouzhirong/configx/blob/master/docs/images/config.png)
