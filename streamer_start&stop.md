# 推流开始停止说明

## 推流流程如下：  

![](http://ksy.vcloud.sdk.ks3-cn-beijing.ksyun.com/Android/streamer/android_streamer.png) 
上图中，左侧的部分为直播推流的主干环节，右侧的部分为在推流过程中，本SDK提供的一些特色功能。  

## 开始推流

``` java
mStreamer.startStream();
```  

## 停止推流

``` java
mStreamer.stopStream();
```