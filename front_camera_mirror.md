镜像功能效果：主播端预览画面和播放端画面一致  
该功能只针对前置摄像头  
该功能默认不开启

v3.x和v4.x设置方式有点区别：  

> 注：  
v3.x代表版本号为3.x.x的推流SDK  
v4.x代表版本号为4.x.x的推流SDK

# 1. v4.x 设置方式
调用[KSYStreamer](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html)的接口[setFrontCameraMirror](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setFrontCameraMirror(boolean))来设置（推流过程中设置可动态生效）  
```` java
mStreamer.setFrontCameraMirror(isChecked);
````
> 注：v4.x 对KSYStreamerConfig只保留，不再维护，因此不推荐使用Builder的方式来设置

# 2. v3.x 设置方式  
提供两种设置方式：
1. 推流开始前设置配置参数时，通过Builder类来设置： 
```` java 
builder.setFrontCameraMirror(isFrontCameraMirror);  
```` 
2. 推流过程中通过KSYStreamer的接口setEnableCameraMirror来设置（3.3.1及以上版本支持，不包含v4.x版本）
```` java
mStreamer.setEnableCameraMirror(isChecked);
```` 