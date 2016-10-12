SDK提供onPreviewFrame回调返回原始的视频数据，数据格式为NV21，开发者可以通过原始数据自定义处理（例如：美颜，人脸识别等）  
对于该回调的提供方式，v3.x和v4.x有所区别
> 注：  
v3.x代表版本号为3.x.x的推流SDK  
v4.x代表版本号为4.x.x的推流SDK

# 1. v4.x 说明  

* 接口：`com.ksyun.media.streamer.kit.OnPreviewFrameListener`
* 设置方式：通过[KSYStreamer](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html)的接口[setOnPreviewFrameListener](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setOnPreviewFrameListener(com.ksyun.media.streamer.kit.OnPreviewFrameListener))接口来设置
* 回调触发时机：硬编、软编、软编兼容模式下均在推流过程中触发
* 自定义视频帧数据处理生效：硬编和软编模式下，预览和播放端无法体现；软编兼容模式下推流成功后，只在播放端体现，预览无法体现

> 注：v4.x该接口不再维护，不建议您使用该回调，您可以通过自定义美颜滤镜来实现，方式参考[自定义美颜滤镜](https://github.com/ksvc/KSYStreamer_Android/wiki/Video_Filter)

# 2. v3.x 说明

* 接口：`com.ksy.recordlib.service.streamer.OnPreviewFrameListener`
* 设置方式：通过`KSYStreamer`的接口`setOnPreviewFrameListener`接口来设置
* 回调触发时机：硬编、软编模式下均在推流过程中触发
* 自定义视频帧数据处理生效：硬编模式下，预览和播放端无法体现；软编模式下推流成功后，只在播放端体现，预览无法体现

# 3. 接口说明

```java
public interface OnPreviewFrameListener {  
/**  
* @param 数据格式 NV21  
* @param 相机预览宽度 width  
* @param 相机预览高度 height  
* @param isRecording 当前是否在推流
*/  
    void onPreviewFrame(byte[] data, int width, int height,boolean isRecording);  
} 
```
***
```java
    mStreamer.setOnPreviewFrameListener(new OnPreviewFrameListener() {
                @Override
                public void onPreviewFrame(byte[] data, int width, int height, boolean isRecording) {
                    Log.e(TAG, "setOnPreviewFrameListener" + isRecording);
                }
            });
```

***