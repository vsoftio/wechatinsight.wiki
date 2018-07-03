# 如何通过逆向方式开启微信日志系统
## 目标
&emsp;&emsp;微信Android版客户端是Android开发者很好的学习范例，为了能够深入了解微信某些特性的实现原理，需要开启客户端自带的日志系统来方便分析研究。本文旨在通过修改Smali代码的方式来打开该日志系统，文中介绍的逆向方法和步骤具有较强的通用性，也可适用于其它项目的使用。
## 开发环境及所需工具
* [Ubuntu](https://www.ubuntu.com/download/desktop)
* [zip](http://manpages.ubuntu.com/manpages/xenial/man1/zip.1.html)/[unzip](http://manpages.ubuntu.com/manpages/xenial/man1/unzip.1.html)
* [smali/baksmali](https://bitbucket.org/JesusFreke/smali/downloads/)
* [jadx](https://github.com/skylot/jadx/releases)
* [zipalign](https://developer.android.google.cn/studio/command-line/zipalign)
* [apksigner](https://developer.android.google.cn/studio/command-line/apksigner)
* [微信 6.6.7 for Android](http://dldir1.qq.com/weixin/android/weixin667android1320.apk)
## 获取Dex文件
&emsp;&emsp;Android Package (APK)文件就是一个Zip格式的压缩文件，直接使用unzip命令就可以解压缩，得到7个dex文件。  
```
  unzip weixin667android1320.apk -d apkout
```
## 获取Smali文件
&emsp;&emsp;使用baksmali命令分别将7个dex文件反汇编为smali文件。  
```
  java -jar baksmali-2.2.4.jar d classes.dex classes
  java -jar baksmali-2.2.4.jar d classes2.dex classes2  
  java -jar baksmali-2.2.4.jar d classes3.dex classes3  
  java -jar baksmali-2.2.4.jar d classes4.dex classes4  
  java -jar baksmali-2.2.4.jar d classes5.dex classes5  
  java -jar baksmali-2.2.4.jar d classes6.dex classes6  
  java -jar baksmali-2.2.4.jar d classes7.dex classes7  
```
## 使用JADX
&emsp;&emsp;jadx是一款免费的Android反编译器，能够实现Dex到Java代码的反编译。同类型工具中较为出色的还有需付费使用的[JEB Decompiler](https://www.pnfsoftware.com/)。本文将使用jadx进行示例说明。
```
  cd /path/to/jadx-0.7.1/bin
  JAVA_OPTS="-Xmx6G" ./jadx-gui /path/to/weixin667android1320.apk
```
![jadx_main](https://github.com/vsoftio/wechatinsight/wiki/jadx_main.png)
