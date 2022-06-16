# Android 应用编译、打包和发布

## 一、APK 是什么？

APK 是 Android Package 的缩写，即 Android 安装包。`.apk` 文件其实就是一个压缩包，把文件的后缀改成 `.zip`，就可以正常解压，查看内部的相关文件信息了。

## 二、APK 包含哪些东西？

1. assets 资源（不是每个项目都有）；
2. lib 包（不是每个项目都有），lib 文件夹里面存放的是 so 动态链接库，so 动态链接库是不需要 apk 打包一些压缩处理的；
3. META-INF，签名文件夹；
4. res 资源，里面是二进制的 xml 资源和其他非代码类的资源文件；
5. AndroidManifest.xml，二进制的；
6. classes.dex，.dex 文件，就是我们写的 java 代码经过处理得到的；
7. resources.arsc，记录了所有的应用程序资源目录的信息，将其想象成是一个资源索引表，这个资源索引表在给定资源 ID 和设备配置信息的情况下，能够在应用程序的资源目录中快速地找到最匹配的资源。

## 三、APK 打包流程

### 3.1 aapt 阶段，打包资源文件，生成 `R.java` 文件；

### 3.2 aidl 阶段，处理 aidl 文件，生成相应的 .java 文件；

### 3.3 Java Compile 阶段，编译工程源码，生成相应的 class 文件；

### 3.4 dex 阶段，转换所有的 class 文件，生成 classes.dex 文件；

### 3.5 apkbuilder 阶段，打包生成 apk；

### 3.6 JarSigner 阶段，对 apk 文件进行签名；

### 3.7 zipalign 阶段，对签名后的 apk 进行对齐处理，这个过程一般是 release 包条件下。

## 四、APK 安装流程

### 4.1 拷贝文件到指定的目录

### 4.2 解压缩 apk，保存文件，创建应用的数据目录

### 4.3 解析 apk 的 AndroidManifest.xml 文件

### 4.4 显示快捷方式

## 参考链接

- [浅谈 Android 编译打包流程](https://blog.csdn.net/li0978/article/details/115364193)