# 3.x到4.0迁移说明
## 替换SDK
从以下地址中下载4.0的最新版本：
  
[4.0Demo](https://github.com/ksvc/KSYStreamer_Android/releases)  
替换根目录中libs下面相应的so和jar到您的libs目录下面
![jar](https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/images/4.0_transform_0.png)  

**注**：如果您在引入jar的时候使用了ksylive3.0.jar的名字，那需要修改jar的名字为ksylive4.0.jar  

## 解决编译错误
替换jar和so后，应该会存在一部分编译错误，下面一一解决各个编译错误
### 包名错误
![error](https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/images/4.0_transform_1.png)

包名变更对照表  

 
|原始包名|替换包名|       备注         |
|------|------|-------------------|
|com.ksy.recordlib.service<br>.core.KSYStreamer|com.ksyun.media.streamer<br>.kit.KSYStreamer|该类负责封装各个积木类，集成了推流所有的操作，后续开放各个积木类，您可以不使用该类，自己搭建积木，该类说明详见javadoc|
|com.ksy.recordlib.service<br>.core.KSYStreamerConfig|com.ksyun.media.streamer<br>.kit.KSYStreamerConfig|推流配置参数类，不建议继续使用该类，可以使用KSYStreamer相应的setXXX接口来替换该类，该类在后期不再维护，如何替换使用参考[StreamerConfig](https://github.com/ksvc/KSYStreamer_Android/wiki/Streamer_Config_Params)|
|com.ksy.recordlib.service<br>.stats<br>.OnLogEventListener|com.ksyun.media.streamer<br>.logstats.StatsLogReport<br>.OnLogEventListener|日志回调接口，返回日志上报的信息，该接口的回调函数onLogEvent参数由StringBuffer修改为StringBuilder，参考Demo中CameraActivity中mOnLogListener成员变量|
|com.ksy.recordlib.service<br>.stats<br>.StreamStatusEventHandler|N/A|状态和错误回调类，该类被删除，替换为KSYStreamer.OnInfoListener和KSYStreamer.OnErrorListener mOnErrorListener；详细参考[InfoError](https://github.com/ksvc/KSYStreamer_Android/wiki/4.0_Info_Error_Listener)|
|com.ksy.recordlib.service<br>.streamer.RecorderConstants|com.ksyun.media.streamer<br>.kit.StreamerConstants|常量定义类，在StreamerConstants中没有的定义，建议不要再使用|
|com.ksy.recordlib.service<br>.streamer<br>.OnPreviewFrameListener|com.ksyun.media.streamer<br>.kit<br>.OnPreviewFrameListener|该接口用来返回视频的原始数据，该接口还是有效，但是后期不建议您再使用该接口，可以继承ImgTexFilter来创建自己Filter，参考[VideoFilter](https://github.com/ksvc/KSYStreamer_Android/wiki/Video_Image_Filter)|
|com.ksy.recordlib.service<br>.streamer.OnStatusListener|N/A|直接删除，不需要了，之前和这关联的代码，您可以替换成KSYStreamer.OnInfoListener和KSYStreamer.OnErrorListener mOnErrorListener，参考[InfoError](https://github.com/ksvc/KSYStreamer_Android/wiki/4.0_Info_Error_Listener)|
|com.ksy.recordlib.service<br>.util.audio<br>.OnAudioRawDataListener|com.ksyun.media.streamer<br>.kit<br>.OnAudioRawDataListener|该接口用来返回音频的原始数据，该接口还是有效，但是后期不建议您再使用，可以继承AudioFilterBase来自定义音频滤镜，详细参考[AudioFilter](https://github.com/ksvc/KSYStreamer_Android/wiki/Audio_filter)|
|com.ksy.recordlib.service<br>.util.audio.KSYBgmPlayer|com.ksyun.media.streamer<br>.util.audio.KSYBgmPlayer|对于KSYBgmPlayer的使用有所变更，详细参考[BgmPlayer](https://github.com/ksvc/KSYStreamer_Android/wiki/BgmPlayer)|
|com.ksy.recordlib.service<br>.hardware.ksyfilter<br>.KSYImageFilter|com.ksyun.media.streamer<br>.filter.imgtex<br>.ImgTexFilter|视频滤镜基类，详细参考[VideoFilter](https://github.com/ksvc/KSYStreamer_Android/wiki/Video_Image_Filter)|
|com.ksy.recordlib.service<br>.view.CameraGLSurfaceView|N/A|该类被删除，直接使用GLSurfaceView|