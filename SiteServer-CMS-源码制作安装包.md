**1、运行Git Bash**

![](http://upload-images.jianshu.io/upload_images/5966555-20c913ec33ea7484.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**2、进入SiteServer CMS 源码根目录**

假设从 https://github.com/siteserver/cms 下载下来的源码放在 E:\cms ，具体文件如下图所示：

![](http://upload-images.jianshu.io/upload_images/5966555-75425a2b435c1cba.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

输入以下命令进入SiteServer CMS 源码根目录：

![](http://upload-images.jianshu.io/upload_images/5966555-ec78e4c6354425d7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**3、打包用户中心代码**

首先输入以下命令进入SiteServer CMS 用户中心目录：

![](http://upload-images.jianshu.io/upload_images/5966555-49b174b3f0ab4a49.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

然后安装SiteServer CMS 官方提供的 g3 打包工具：

![](http://upload-images.jianshu.io/upload_images/5966555-63fbdaaa9ac67ddc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如果看到类似下图所示结果表示安装成功：

![](http://upload-images.jianshu.io/upload_images/5966555-1cb910d4add4de65.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

再输入以下命令进行安装其他一些依赖：

![](http://upload-images.jianshu.io/upload_images/5966555-9d7ecb2ad2a5ecb8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

安装完成之后，就可以通过以下命令进行 SiteServer CMS 用户中心的打包工作了：

![](http://upload-images.jianshu.io/upload_images/5966555-c6270356c822e1a0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

 SiteServer CMS 用户中心打包成功之后，通过以下命令退到上一级目录（即源码根目录）：

![](http://upload-images.jianshu.io/upload_images/5966555-02387929a1eca463.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**4、打包 SiteServer CMS 后台代码**

首先通过以下命令安装 gulp 打包工具：

![](http://upload-images.jianshu.io/upload_images/5966555-0c0e94a37efcecfd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如果看到类似下图所示结果表示安装成功：

![](http://upload-images.jianshu.io/upload_images/5966555-9dbc3342ce206593.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

再输入以下命令进行安装其他一些依赖：

![](http://upload-images.jianshu.io/upload_images/5966555-e162ccd440a556bb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

安装完成之后，就可以通过以下命令进行 SiteServer CMS 后台代码的打包工作了：

![](http://upload-images.jianshu.io/upload_images/5966555-4d0ecf2f79a56205.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

最后通过以下命令把 SiteServer CMS 后台代码和用户中心代码统一压缩：

![](http://upload-images.jianshu.io/upload_images/5966555-a1e6240704587d9b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

压缩成功之后，在源代码根目录能看到两个压缩包，即安装包和升级包：

![](http://upload-images.jianshu.io/upload_images/5966555-eec85d4ba95b55de.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

以上两个压缩和SiteServer CMS 官方网站提供下载的包就是一样的了。