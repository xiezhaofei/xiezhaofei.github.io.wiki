## jni是java技术的一部分，可以实现java语言与其他语言，一般是c/c++的互相调用 ##

最终目的生成.so文件，java（Android）程序调用。.so文件是一个动态链接库。

- 编译jni程序需要交叉编译环境，因此需要安装cygwin。
- ndk中集成了交叉编译环境和一些类库。r7版本后，ndk中的ndk-build.cmd完成了交叉编译的功能，因此不需要安装cygwin，但是r7版本前仍然是需要cygwin的。
- ndk里面包含的一些工具，使得开发.so文件可以直接打包都apk文件中发布，没有ndk是做不到这点的。同时免去了在不同环境下编译c语言程序跟java语言程序。
- 在eclipse中开发ndk跟在Android studio中开发有一些不同，eclipse中需要application.mk跟android.mk文件。android.mk文件指定了一些路径等信息，以及那些文件需要编译。在Android studio中只需要在app的build.gradle文件中defaultconfig代码块中添加ndk配置就好，不需要编写.mk文件。
- 拿到c/c++语言写的程序，可以借助一个java类，在java类中声明native方法，编译java类，得到.class文件，然后借助.class文件生成.h文件，.h头文件中就有了native方法对于的c语言方法，然后定义一个.c文件实现.h中声明的方法。

## ndk与jni有什么关系？ ##
ndk是Android提供的一个工具集合，通过ndk可以在Android中更加方便的通过jni来访问本地的代码，ndk还提供了交叉编译器(没有ndk，你就乖乖的去安装cygwin，在上面模拟Linux环境编译吧~~),开发人员只需要简单的修改.mk文件就可以生成特定cpu平台的动态库。

## 一些网友的精彩著作 ##

[http://www.cnblogs.com/devinzhang/archive/2012/02/29/2373729.html](http://www.cnblogs.com/devinzhang/archive/2012/02/29/2373729.html)


[http://www.cnblogs.com/yejiurui/p/3476565.html](http://www.cnblogs.com/yejiurui/p/3476565.html)


## Android studio，gradle，ndk ##
1.Android Studio 0.4.2 使用gradle对jni中的代码进行自动编译。新增了ndk类，可以在build.gradle文件中，添加defaultconfig代码块，同时在defaultconfig代码块中添加ndk{}代码块，在ndk代码块中完成对jni代码的配置。在ndk中配置后，as会自动的帮我们生成Android.mk文件。

2.右击项目，点击make module可以编译文件。在project struct中可以设置依赖的模块。

3.buildtoolsverson大于19.0.0

4.本地so一般放在src/main/jniLibs/目录下（Gradle默认会将该目录的库打包到apk），也可在sourceSets.main中自己配置路径 jniLibs.srcDirs。
