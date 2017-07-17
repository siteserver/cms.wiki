如果你看到下图所示界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/96401142.jpg)

表示现在你应该已经完成了SiteServer CMS系统的安装，那接下来该怎么办呢?答案就是创建你的第一个SiteServer CMS网站了。

**本文就讲讲如何使用站点模板快速创建一个SiteServer CMS网站。**

#### 一、如何正确获取站点模板？

正确获取站点模板的三步法：下载、解压、存放 

##### 1、下载 

首先从模板中心挑选自己心仪的站点模板。官方提供了两个模板中心：
+ 响应式模板中心：[http://templates.siteserver.cn/](http://templates.siteserver.cn/)
+ PC传统模板中心：[http://moban.siteserver.cn/](http://moban.siteserver.cn/)

从模板中心把站点模板下载下来后，应该是一个以T_开头的.zip压缩包文件，比如从响应式模板中心挑了一套模板：
[http://templates.siteserver.cn/t-girish/index.html](http://templates.siteserver.cn/t-girish/index.html) <br />
下载下来之后就是：T_Girish.zip 。

##### 2、解压 

把压缩包T_Girish.zip 解压出来的所有文件（包括文件夹）放在T_Girish文件夹中。正确的解压结果应该是进到T_Girish文件夹里面内容是如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/45178971.jpg)

注意：解压出来的文件夹名称必须是以T_开头，否则SiteServer CMS系统不能识别此文件夹内容是一个站点模板文件夹。<br />
另外，千万不能是T_Girish文件夹里又有一层文件夹T_Girish，然后进到第二层文件夹才能看到类似上图效果，否则后面使用此站点模板创建网站时会出错。

##### 3、存放 

只有把解压好的站点模板文件夹T_Girish放到正确的位置，SiteServer CMS系统才能正确的使用此站点模板创建网站，否则系统找不到。把解压好的站点模板文件夹T_Girish（必须是以 "T_" 开头的文件夹）放在 /SiteFiles/SiteTemplates/ 下面。如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/65868983.jpg)

此时此刻，站点模板文件的准备工作就算完成了，接下来就可以在后台使用SiteServer CMS系统的站点模板创建新网站功能了。

#### 二、使用站点模板创建新网站

如果是刚安装完SiteServer CMS，还没有登录后台的话，表示还没有创建任何站点。此时可以先进行第一步操作，即下载站点模板并解压出来，然后放到正确位置。

开始使用站点模板创建新网站了。

如果你还停留在此界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/96401142.jpg)

那请直接点击 “进入后台” 链接进入登录界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/91501549.jpg)

如果你已经关闭了刚才安装界面，也没关系，可以重新打开浏览器，输入以下地址：<br />
`http://localhost:955/siteserver/login.aspx` <br />
也能进入到登录界面，其中`localhost:955` 是SiteServer CMS系统部署所在站点的根目录。

在登录界面输入安装时填写的管理员帐号和密码，登录之后会跳到以下界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/81701999.jpg)

在此界面能看到刚刚下载下来的站点模板，需要注意的是是否使用站点模板一定要选上，否则创建的就是一个空站点了。点击 “下一步” ：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/19999421.jpg)

什么都不用修改，再次点击 “下一步”，新网站创建成功。

如果在登录界面输入安装时填写的管理员帐号和密码，登录之后跳到了以下界面：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/17214522.jpg)

表示已经创建过网站了，此时可以有两个选择，一是使用站点模板替换已建好的网站（覆盖原有站点），这个操作请参考本文后面的第三部分；另一个选择就是把下载好的站点模板放到正确位置后再创建一个新站点，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/70509947.jpg)

点击创建新站点之后，剩下的操作就和前面一样了。新网站创建完成之后，可以通过以下路径访问网站前台：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/53576072.jpg)

点进 “进入站点” 之后看到的效果应该是这样的：

![](http://osiu19fm4.bkt.clouddn.com/17-7-17/2871390.jpg)

#### 三、使用站点模板替换已建好的网站（覆盖原有站点）
