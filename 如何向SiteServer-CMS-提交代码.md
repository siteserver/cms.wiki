SiteServer CMS宣布彻底开放源代码并融入开源社区，让开发人员可以更轻松地集成与定制系统。遵循GPL 开源许可，将所有源代码在 GitHub 上托管并开源（https://github.com/siteserver/cms）。你可以查看代码、建立自己的代码分支并且重新使用它，也可以加入SiteServer CMS开源团队，共同维护并完善产品。

本文旨在说明如何向官方提交自己修改过的代码。在继续下面的操作之前，必须具备以下条件：
+ 有一个Github帐号，如果没有可以到这注册：https://github.com/join
+ 本机已经安装了Git，如果没有可以到这下载：https://git-scm.com/downloads

以上工作都准备好之后，就可以开始以下的操作流程了。

#### 1、Fork SiteServer CMS 项目

通过浏览器输入：
`https://github.com/siteserver/cms`
进到SiteServer CMS系统托管在Github上的源码库，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-19/2520933.jpg) 

点击上图中右上角红框位置的 “Fork” 按钮即可完成项目的Fork工作了。为了更好的推广SiteServer CMS项目，可以点击“Fork” 按钮前面的五星按钮给项目一个星级评价。

在自己的Github主页上就可以看到Fork过来的项目了，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-19/42121505.jpg)

项目地址也由：`https://github.com/siteserver/cms` 变成了： `https://github.com/yourname/cms`。

#### 2、Clone 项目到本地

**注意，这里说的是把刚刚Fork好的项目（即项目地址：`https://github.com/yourname/cms`）Clone到本地，并不是指SiteServer CMS项目。**

Clone项目的具体步骤是这样的：

首先是运行Git Bash，通过 `cd e:/siteserver `命令进到准备把项目Clone到的路径下，如下图所示：

![](http://osiu19fm4.bkt.clouddn.com/17-7-19/40638261.jpg)

然后输入：`git clone https://yourname:password@github.com/yourname/cms` 命令进行项目的clone工作。

其中 yourname 是指Github上的帐号，password是帐号登录的密码，这样方便以后提交代码时再次输入帐号密码的繁琐工作了。如果看到类似以下结果，表示项目clone成功。

![](http://osiu19fm4.bkt.clouddn.com/17-7-19/32649337.jpg)

在打开本地 `e:/siteserver` 文件夹应该能看到一个cms文件夹，打开此文件夹进去看到如下图所示内容：

![](http://osiu19fm4.bkt.clouddn.com/17-7-19/26248721.jpg)



