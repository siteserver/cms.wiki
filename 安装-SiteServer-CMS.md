在开始安装SiteServer CMS系统之前，请阅读完这篇文章：[SiteServer CMS 安装前准备工作](https://github.com/siteserver/cms/wiki/SiteServer-CMS-%E5%AE%89%E8%A3%85%E5%89%8D%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)，在这篇文章中详细介绍了安装SiteServer CMS系统之前需要准备哪些工作，包括安装IIS、.Net Framework和Sql Server数据库。如果按照这篇文章的要求把相关的准备工作都做完了，接下来安装SiteServer CMS系统就是比较轻松的一个工作了。

所以，继续往下阅读本文之前，假设您已经完成了以下工作：
+ 已经安装好了IIS6.0或以上版本；
+ 已经安装好了.net framework 4.5.2或以上版本；
+ 已经安装好了MySql或Sql Server任何版本；

安装SiteServer CMS系统基本上分四步：
+ 下载SiteServer CMS系统安装包；
+ 新建空数据库；
+ 新建IIS站点；
+ 运行SiteServer CMS安装程序；

下面就按照这四步展开来详细讲解。

#### 1、下载SiteServer CMS系统安装包

可以通过官方产品网站去下载，具体下载地址为：[http://cms.siteserver.cn/download.html](http://cms.siteserver.cn/download.html)。

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/29738892.jpg)

另外也可以到官方GitHub源码仓库中下载，具体地址为：[https://github.com/siteserver/cms](https://github.com/siteserver/cms)。

下载下来是一个siteserver_install.zip压缩包，解压到 E:\siteserver_install 之后效果如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/78898482.jpg)

注意：后面IIS配置站点时，需要把网站物理路径指向这里的： E:\siteserver_install 

#### 2、新建空数据库

启动SQL Server Management Studio 管理器，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/58344786.jpg)

点击上图红框图标，打开数据库连接界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/26411965.jpg)

填写连接数据库用的账号和密码，如果数据库是安装在本机，则服务器名称填写一个 “.” 或 “127.0.0.1” 即可。填写完成之后点击 “连接” 按钮进到以下界面表示数据库连接成功：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/5934142.jpg)

在上图选中 “数据库” ，然后鼠标右键选择 “新建数据库” 进到新建数据库界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/14569405.jpg)

在上图中只需要填写数据库名称即可，点确定即可完成数据库新建的工作。

#### 3、新建IIS站点

进入：控制面板--->系统和安全--->管理工具，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/86320291.jpg)

双击上图红框 “Internet 信息服务(IIS)管理器” ，启动IIS管理器，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/1101309.jpg)

在上图选中 “网站” ，然后鼠标右键选择 “添加网站” 进到添加网站界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/10018286.jpg)

在这里：<br />
**网站名称**随便填写一个（abc）；<br />
**应用程序池**默认和站点同名；<br />
**物理路径**需要填写成刚才在第一步解压安装包所在物理路径，即：E:\siteserver_install；<br />
**端口**填写一个不小于80且未被占用的端口即可； 

点击确定网站创建成功，然后需要设置一下应用程序池，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/66391550.jpg)

鼠标双击 “abc”，弹出应用程序池设置界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-20/85827673.jpg)

**.Net Framework版本**一定要选择4.0.xxx（安装.Net Framework时一定要安装4.5.2或以上版本，但安装完在这显示为4.0.xxx）；
**托管管道模式**一定要选择集成模式；

到这，新建IIS站点就完成了。

#### 4、运行SiteServer CMS安装程序



