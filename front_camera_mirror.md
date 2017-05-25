前置镜像功能效果：主播端预览画面和播放端画面一致。  

正常推流的时候，使用前置摄像头，我们希望主播本身看到的画面跟镜面一致，但是希望播放端看到的是正常的画面。  
比如拿个写字的纸片，放到前置摄像头之前，主播看到的文字是倒的，而观众看到的文字是正的。  
开启前置镜像功能后，则让播放端画面和主播预览画面一致，也就是观众端看到的也是倒的文字。

该功能只针对前置摄像头, 默认不开启。


# 设置方式
调用[KSYStreamer](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html)的接口[setFrontCameraMirror](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setFrontCameraMirror(boolean))来设置（推流过程中设置可动态生效）  
```` java
mStreamer.setFrontCameraMirror(isChecked);
````

