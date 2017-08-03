
#### 1、产品最是否免费开源？运用于商业用途是否需要另行付费？

产品完全开源免费，用于商业用途不需要支付任何的产品费用。

#### 2、如何获取产品最新安装包和升级包？

可以通过官方产品网站去下载，具体下载地址为：http://cms.siteserver.cn/download.html 。<br />
另外也可以到官方GitHub源码仓库中下载，具体地址为：https://github.com/siteserver/cms 。

#### 3、官方提供哪些服务与支持？

+ **免费术咨询服务：** QQ群技术咨询（群号：186949124）、论坛技术咨询（论坛地址：http://bbs.siteserver.cn）；
+ **VIP技术咨询服务：** 专业工程师一对一技术支持、7*24全天候电话响应、产品代安装和升级、产品使用培训和咨询、二次开发指导等；
+ **VIP技术保障服务：** 在VIP技术咨询服务基础上，增加产品Bug实时修复、产品性能实时优化、产品漏洞实时修复、数据实时备份与恢复；
+ **VIP定制开发服务：** 在SiteServer CMS产品基础上进行各种项目定制开发，包括网站建设、系统开发、流程再构等服务 

更详细的介绍请参考：http://vip.siteserver.cn/

#### 4、SiteServer CMS系统适合用来做什么？

+ 如果你是一个纯粹不懂技术的人，可以利用SiteServer CMS 站点模板可以在10分钟内快速搭建起一个属于你自己的站点，更激动人心的是SiteServer CMS 有各种各样的站点模板，意味着你可以创建各式各样的站点，包括企业站、门户站、政府站、学校站等等。
+ 如果你是一个略懂Html知识的人，可以设计出符合自己需求的页面并制作成Html静态页面，然后再利用SiteServer CMS 模板标签语言(STL)做成能在后台发布和管理内容的一个网站。重点是你可以随心所欲设计自己的网站，只要你略懂Html知识，就可以结合STL语言轻轻松松来建设和管理你的网站。
+ 如果你是一个懂C#开发的人，可以利用SiteServer CMS 强大的自定义辅助表、内容模型、静态生成功能和丰富的API以及良好的扩展性，在SiteServer CMS 基础上定制开发出符合自己需求的个性化应用系统，并和第三方系统充分打通进行数据对接。

更详细的介绍请参考：http://docs.siteserver.cn/getting-started/what-can-do.html

#### 5、安装SiteServer CMS系统需要准备什么样的服务器环境？

只要一台能正常开机的操作系统是Win7及后续版本的电脑即可。在这个电脑上安装好以下三个软件：
1、安装IIS（IIS6.0及以后版本）；
2、安装.Net Framework（.Net Framework 4.5.2及以后版本）；
3、安装数据库软件（Sql Server 或 MySql，无版本要求）；

这样就可以开始安装SiteServer CMS系统了。

#### 6、如何备份和恢复站点数据？

SiteServer CMS 备份与恢复主要有三种方案：
+ 通过系统自带的数据备份与恢复功能；
+ 通过系统的站点模板功能来备份与恢复；
+ 通过第三方系统进行备份与恢复；

更详细的介绍请参考：http://bbs.siteserver.cn/t/siteserver-cms/1112/2

#### 7、Visual Studio 源码调试时无法登录后台怎么办？

用Visual Studio进行源码调试，程序正常运行后，用正常的帐号和密码登录后台报错：<br />
值不能为 null。参数名: key

解决方法：<br />
`C:\Windows\Microsoft.NET\Framework\v4.0.30319\Config\web.config ` <br />
删除 <br />
`<add assembly="Microsoft.VisualStudio.Web.PageInspector.Loader, Version=1.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" />`

或者在web.config中的appSettings节点添加 <br />
`<add key="PageInspector:ServerCodeMappingSupport" value="Disabled" />`

#### 8、如何上传大文件？

有时上传文件太大会导致出现404错误或者点击完上传按钮没有反应，解决方法是SiteServer CMS系统根目录下的web.config配置一下上传文件大小限制：

`<system.webServer>`  <br />
`   <security>` <br />
`     <requestFiltering >` <br />
`        <!--上传文件限制-->` <br />
`        <requestLimits maxAllowedContentLength="2147483647" ></requestLimits>` <br />
`     </requestFiltering>` <br />
`   </security>` <br />
`</system.webServer>` <br />

#### 9、系统突然跳到安装界面是怎么回事？

系统正常运行一段时间后，有时会突然跳到安装界面提示进行重新安装（其实已经安装）。

这种情况一般都是数据库出现了问题，检查数据库能否正常连接。比如数据库服务器是否正常开启并能正常连接、数据库软件服务是否正常运行、连接数据库的帐号和密码是否被修改等。

#### 10、忘记管理员帐号密码了怎么办？

打开数据库bairong_Administrator表，把Password字段改成明文密码，把PasswordFormat字段值改成Clear，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-13/47920685.jpg)

保存好刚才的修改，然后再通过浏览器打开登录后台，输入用户名和刚才的明文密码即可进入后台了。

#### 11、为什么生成静态页面后前台浏览首页是空白页？

许多网友反馈说使用默认模板生成静态页面之后，打开网站前台浏览首页是空白页或者显示您要找的资源已被删除、已更名或暂时不可用。

这种情况应该是这样造成的：<br />
首先SiteServer CMS系统默认首页模板是空的，生成的首页也是空的index.htm，在安装好之后管理员可能无意中点击了生成页面导致生成了一个空白的index.htm。然后才开始嵌套首页模板，并把首页模板生成的页面改成了index.html。这样一来等模板嵌套完之后再生成页面时又生成了一个index.html页面。此时网站根目录下就会有两个首页：一个空白的index.htm和一个进行了模板嵌套后生成的index.html页面。<br />
而IIS默认文档一般是index.htm,也即优先显示这个空白的index.htm。

解决方法：<br />
打开IIS找到相应的站点，把站点默认文档添加一个index.html，并把优先顺序调至最前面即可；或者把空白的index.htm删除也能解决问题。

#### 12、为什么发布的mp4前台无法播放？

有时候我们需要把一些特殊类型的文件发布到IIS站点上，供用户访问和下载，但直接把文件放上去是不行的，访问时会提示“HTTP 错误 404.3 - Not Found”错误，这时就需要配置站点的MIME类型。

解决方法：<br />打开IIS管理器，找到相应站点，然后在中间的窗口中找到“MIME类型”并双击，点击右侧窗口中的操作“添加”，文件扩展名填写 “.mp4” ，MIME类型填写 “application/mp4”。添加完了再访问网页正常是能播放mp4文件了。

#### 13、如何解决从客户端中检测到有潜在危险的 Request.Form 值？

当asp.net提交<>这些字符到aspx页面时，如果未设置validaterequest="false"，就会出现错误：从客户端中检测到有潜在危险的Request.Form 值。

解决方法：<br />修改web.config文件中 requestValidationMode 和 validateRequest 两个属性值。

`<configuration>`  <br />
     `<system.web> ` <br />
       ` <httpRuntime requestValidationMode="2.0" ****** /> ` <br />
        `<pages validateRequest="false"  ****** />`   <br />
    ` </system.web> `  <br />
`</configuration>`

#### 14、如何解决重定向的次数过多的问题？

解决方法：<br />修改web.config文件中 requestValidationMode 属性值。

`<configuration>`  <br />
     `<system.web> ` <br />
       ` <httpRuntime requestValidationMode="2.0" ****** /> ` <br /> 
    ` </system.web> `  <br />
`</configuration>`
