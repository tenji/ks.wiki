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
7. resources.arsc，记录了所有的应用程序资源目录的信息，将其想象成是一个**资源索引表**，这个资源索引表在给定资源 ID 和设备配置信息的情况下，能够在应用程序的资源目录中快速地找到最匹配的资源。

## 三、APK 打包流程

### 3.1 aapt 阶段，打包资源文件，生成 `R.java` 文件

使用 aapt 工具来打包 res 资源文件，生成 `R.java`、`resources.arsc` 和 `res` 文件。

其中：

1. 除了 assets 和 res/raw 资源被原装不动地打包进 APK 包中，其它的资源文件都会被编译或者特殊处理（压缩，过滤等）；
2. 除了 assets 资源外，其他资源都会被赋予一个资源 ID，res/raw 也会有资源 ID；
3. 打包工具负责编译和打包资源，编译完成之后，会生成一个 resources.arsc 文件和一个 R.java，前者保存的是一个**资源索引表**，后者定义了各个资源 ID 常量。

R 文件存的全部是资源 ID，而 resources.arsc 则存储的是所有资源文件的信息表，包括不同设备下的资源准确定位。

### 3.2 aidl 阶段，处理 aidl 文件，生成相应的 .java 文件

aidl 工具解析 aidl 接口定义文件，生成对应的 Java 文件，供下一步程序调用。对于没有使用到 aidl 的 android 工程，可以跳过此步骤。

### 3.3 Java Compile 阶段，编译工程源码，生成相应的 class 文件

这里调用了 javac 工具编译工程的 src 目录下所有的 java 源文件（R.java、Java 接口文件、Java 源文件），生成的 class 文件位于工程的 bin\classess 目录下。

实际开发过程中，也有可能会使用 android NDK 来编译 native 代码（android SDK 开发），因此，如果可能的话，这一步还需要使用 android NDK 编译 C/C++ 代码。

### 3.4 dex 阶段，转换所有的 class 文件，生成 classes.dex 文件

通过 `dx` 工具将 .class 文件和第三方库中的 .class 文件处理生成 classes.dex。`dx` 工具主要的工作是将 java 字节码转换为 dalvik 字节码、压缩常量池、消除冗余信息等。

### 3.5 apkbuilder 阶段，打包生成 apk

通过系统构建 apk 脚本，将 classes.dex、resources.arsc、res 文件夹(res/raw 资源被原装不动地打包进 APK 之外，其它的资源都会被编译或者处理)、Other Resources(assets文件夹)、AndroidManifest.xml 打包成 apk 文件。

res/raw 和 assets 的相同点：

两者目录下的文件在打包后会原封不动的保存在 apk 包中，不会被编译成二进制。

res/raw和assets的不同点：

1. res/raw 中的文件会被映射到 R.java 文件中，访问的时候直接使用资源 ID 即 R.id.filename；assets 文件夹下的文件不会被映射到 R.java 中，访问的时候需要 AssetManager 类；
2. res/raw 不可以有目录结构，而 assets 则可以有目录结构，也就是 assets 目录下可以再建立文件夹。

### 3.6 JarSigner 阶段，对 apk 文件进行签名

通过 jarsigner 工具对 apk 文件进行签名。

android 的应用程序需要签名才能在 android 设备上安装，签名 apk 文件有两种情况：

1. 在平时开发的时候，在编译调试程序时会自己使用一个 debug.keystore 对 apk 进行签名，该文件位于 `C:\Users\{用户}\.android\` 目录下；
2. 正式发布时对应用程序打包进行签名，这种情况下需要提供一个符合 android 开发文档中要求的签名文件。

### 3.7 zipalign 阶段，对签名后的 apk 进行对齐处理，这个过程一般是 release 包条件下

release 模式下通过 zipalign 工具对签名后的apk进行对齐处理。

Zipalign 是一个 android 平台上整理 APK 文件的工具，它对 apk 中未压缩的数据进行 4 字节对齐，对齐后就可以使用 mmap 函数读取文件，每个资源的开始位置上都是上一个资源之后的4字节，访问下一个资源就不用遍历了，有点类似于资源数组化，加快访问速度。

## 四、Android Studio 打包生成 APK

待更新...

## 五、APK 安装流程

### 5.1 拷贝文件到指定的目录

### 5.2 解压缩 apk，保存文件，创建应用的数据目录

### 5.3 解析 apk 的 AndroidManifest.xml 文件

### 5.4 显示快捷方式

## 参考链接

- [浅谈 Android 编译打包流程](https://blog.csdn.net/li0978/article/details/115364193)