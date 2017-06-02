**1.运行环境**
- IIS7.0以上，分配网址信息后，需要更改应用程序池此网站的.NET Framework为4.0，托管管道模式为集成
- Microsoft .NET Framework 4.0，安装包地址：https://www.microsoft.com/zh-cn/download/details.aspx?id=17718
- MVC4.0以上， 安装包地址：http://www.jb51.net/softs/103800.html
- 数据库为sqlserver2008以上

**2.数据库连接字符串配置**
- 在程序根目录找到ArticleMap.config，SEOMap.config，SqlMap.config这三个文件
- 使用记事本打开这三个文件，将里面的server改为数据库的ip地址，user id改为数据库登录名，password改为数据库登录密码

**3.部分配置文件说明**
- Content\Styles目录下为网站的css样式控制文件，请在专业人士指导下修改
- Images目录下为网站使用到的背景图片和图标，其中banner1.jpg为页头背景图，bg.jpg为全局背景图，footer.jpg为页尾背景图，更换这三张图可以快速的变换网站样式
- Views\Shared目录下的footer.cshtml为网站页尾文本信息，修改里面的内容可以使得全网的页尾信息产生变化
