
#### 一、SiteServer CMS 运行环境要求

关于SiteServer CMS系统运行环境的详细要求，有专门的一篇文档来详细讲解：<br />
http://docs.siteserver.cn/getting-started/environment.html <br />
但是对于那些不太熟悉软硬件的人来说，可能还是不太清楚自己的软硬件配置到底达到没有。所以在这里给一些简单有效的判断方法，让你可以快速判断自己的软硬件到底符不符合要求，能不能安装SiteServer CMS系统。

##### 1、硬件

首先说硬件，别去纠结内存、CPU和硬盘的具体参数，记住这一句话：<br />
**只要能正常开机的电脑，基本上就没有问题。** <br />
也就是说不需要去考虑硬件，因为硬件不会是个问题。

##### 2、软件

再来说软件，在这也只需要记住一句话：<br />
**只要你电脑安装的操作系统是Win7及后续版本（Win2008、Win8、Win2012、Win10、Win2016），表示你的电脑就有条件安装SiteServer CMS，否则无论你硬件配置多高也是不可能安装运行SiteServer CMS。**

![](http://upload-images.jianshu.io/upload_images/5966555-ae81cdf03f5d8864.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如果操作系统符合要求的话，那接下来要怎么样才能使得软件环境能运行SiteServer CMS 系统呢？很简单，三步解决问题：<br />
1、安装IIS（IIS6.0及以后版本）；<br />
2、安装.Net Framework（.Net Framework 4.5.2及以后版本）；<br />
3、安装数据库软件（Sql Server 或 MySql，无版本要求）；<br />

接下来，详细描述如何安装这三个软件。

#### 二、安装IIS（以Win7为例）

IIS是Internet Information Services的缩写，意为互联网信息服务，是由微软公司提供的基于运行Microsoft Windows的互联网基本服务。最初是Windows NT版本的可选包，随后内置在Windows 2000、Windows XP Professional和Windows Server 2003一起发行，但在Windows XP Home版本上并没有IIS。IIS是一种Web（网页）服务组件，其中包括Web服务器、FTP服务器、NNTP服务器和SMTP服务器，分别用于网页浏览、文件传输、新闻服务和邮件发送等方面，它使得在网络（包括互联网和局域网）上发布信息成了一件很容易的事。

1、点击开始→控制面板，然后再点击程序，勿点击卸载程序，否则到不了目标系统界面。

![](http://upload-images.jianshu.io/upload_images/5966555-0c5cb0e5169b6496.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2、然后在程序和功能下面，点击打开和关闭windows功能。

![](http://upload-images.jianshu.io/upload_images/5966555-e7ba36f5c2c0c11a.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3、进入Windows功能窗口，然后看到internet信息服务选项，然后按照图中设置即可。

![](http://upload-images.jianshu.io/upload_images/5966555-e85dfa71eb183f7e.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-253cd9e2bfe08017.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-8cc6962a958d6ac1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

注意：打√的选项下面为全选，方圈的下面按照图中打√的选择即可。

4、然后确定，会进入系统安装设置，此时可能需要等待两三分钟的样子。

![](http://upload-images.jianshu.io/upload_images/5966555-7e3537085748d4e2.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

5、再打开控制面板---系统和安全---管理工具。

![](http://upload-images.jianshu.io/upload_images/5966555-18b8426212f58374.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) <br />

![](http://upload-images.jianshu.io/upload_images/5966555-18b8426212f58374.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) <br />

![](http://upload-images.jianshu.io/upload_images/5966555-00f2852444be8017.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)<br />

如果看到以上图标，表示IIS安装成功了。

6、检验IIS是否能够正常工作

最简单的检测方法就是打开浏览器，输入：<br />
` http://localhost ` <br />
或者 <br />
` http://127.0.0.1 ` <br />
如果能显示以下图片则表示IIS已经正常工作了：

![](http://upload-images.jianshu.io/upload_images/5966555-b517d90aa012effe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### 三、安装.Net Framework（以Win7为例）

Microsoft .NET Framework是用于Windows的新托管代码编程模型。它将强大的功能与新技术结合起来，用于构建具有视觉上引人注目的用户体验的应用程序，实现跨技术边界的无缝通信，并且能支持各种业务流程。

1、下载.Net Framework4.5.2安装包：<br />

微软官方下载地址为：<br />
https://www.microsoft.com/zh-CN/download/details.aspx?id=42642 <br />
点击此地址即可下载Net Framework4.5.2安装包。

![](http://upload-images.jianshu.io/upload_images/5966555-2c6d3e80192398f1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2、双击下载下来的安装包，出现如图所示界面：

![](http://upload-images.jianshu.io/upload_images/5966555-a9d90c57e14c7df5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

然后选择“我已阅读并接受许可条款后，点击“安装”，出现如下界面：

![](http://upload-images.jianshu.io/upload_images/5966555-0457c1350b7b7eae.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

直至出现如下界面，表示完成安装：

![](http://upload-images.jianshu.io/upload_images/5966555-c58b216aed55fbd7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3、重启机器

在上一步单击“完成”后，有些电脑会出现下图提示：

![](http://upload-images.jianshu.io/upload_images/5966555-d1a4fb65964bc95c.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

选择“立即重新启动”。如果没有出现上一步骤中的提示，那么就无需重启。

4、检查是否安装成功

打开【资源管理器】，在地址栏输入：<br />
` C:\Windows\Microsoft.NET\Framework `

![](http://upload-images.jianshu.io/upload_images/5966555-6dcbf0020922901e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

在文件夹下可以看到多个文件夹，最高版本号就是当前Net Framework版本，如下图所示：

![](http://upload-images.jianshu.io/upload_images/5966555-52c124ed0302db58.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

注意：只要是V4.0出现了，表示安装成功了。

5、IIS和.NET Framework安装顺序问题

如果是先安装IIS，再安装.NET Framework，系统可以正常解析.aspx页面。
但是，如果是先安装了.NET Framework，再安装IIS，则会由于相关的IIS组件没有得到.NET的更新，而导致无法正常解析.aspx页面。

解决办法如下：

点击“开始”按钮，看到下面有个文本输入框:

![](http://upload-images.jianshu.io/upload_images/5966555-b365b285167a9a3c.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

在文本输入框中输入：<br />
` CMD ` <br />
再回车，则出现：

![](http://upload-images.jianshu.io/upload_images/5966555-a864b40666648a33.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

在上图命令行窗口中输入：<br />
`    cd C:\Windows\Microsoft.NET\Framework\v4.0.30319 ` <br />
回车，再输入：<br />
`    aspnet_regiis -i ` <br />
显示ASP.NET<4.0.30319>安装完毕。 系统又可以正常解析.aspx页面了。

#### 四、安装Sql Server（以Win7 + Sql Server2008为例）

网络上关于Sql Server安装的教程太多了，所以在这只是纯粹图例，不再文字描述了。

![](http://upload-images.jianshu.io/upload_images/5966555-6720704fb0db6f98.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-93a1ea7ec4bebfa2.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-227accad832c4a53.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-e072ab693783d90e.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-40a5e549f438cb32.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-d72a678e0aae4a97.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-c74c4f6703792b79.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-647c294efe7b05e3.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-57a7940f0886b9d5.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-51f0fbfff492d30c.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-626bb2dbd5713180.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-74dc8d8b6175c2fc.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-512cf5a533a1df73.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-13134ab0d4b155e8.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-643e2198c1488772.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-bf7555caf77d3974.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-ca581ea1eb04b38a.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-5dc8ee1fc4906c17.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/5966555-8d483c6d3d380130.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)