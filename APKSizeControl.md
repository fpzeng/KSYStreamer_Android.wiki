## APK瘦身说明

让提交应用商店的apk足够小，可以减少用户下载、安装apk的时间，提升用户体验。

基于[金山云直播SDK][KSYLive]的直播、短视频APP，大致瘦身思路有两方面：
* 体系结构
* so动态加载

### 1. 体系结构的选择
armv7a

### 2. so动态加载
动态加载的含义是：so文件不打包进apk，在安装应用打开app的时候通过后台下载so库到本地apk的安装路径，然后使用System.load()函数进行加载  



[KSYLive]:https://github.com/ksvc/KSYLive_Android