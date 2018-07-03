# 如何通过逆向方式开启微信日志系统
## 目标
&emsp;&emsp;微信Android版客户端是Android开发者很好的学习范例，为了能够深入了解微信某些特性的实现原理，需要开启客户端自带的日志系统来方便分析研究。本文旨在通过修改Smali代码的方式来打开该日志系统，文中介绍的逆向方法和步骤具有较强的通用性，也可适用于其它项目的使用。
## 开发环境及所需工具
* [Ubuntu](https://www.ubuntu.com/download/desktop)
* [unzip](http://manpages.ubuntu.com/manpages/xenial/man1/unzip.1.html)
* [smali/baksmali](https://bitbucket.org/JesusFreke/smali/downloads/)
* [zipalign](https://developer.android.google.cn/studio/command-line/zipalign)
* [apksigner](https://developer.android.google.cn/studio/command-line/apksigner)
* [微信 6.6.7 for Android](http://dldir1.qq.com/weixin/android/weixin667android1320.apk)
