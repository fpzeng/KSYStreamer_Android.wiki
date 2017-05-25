SDK提供两种初始化参数设置方式：  
1. KSYStreamer类的setXXX接口 （仅v.4.x支持）  
2. KSYStreamerConfig.Builder接口 （v3.x支持）  

第二种方式在v4.x也支持，但是只是保留，不会继续维护  
如果您是v4.x的用户，请直接使用第一种方式，废弃第二种方式  

> 注：  
v3.x代表版本号为3.x.x的推流SDK  
v4.x代表版本号为4.x.x的推流SDK

***

# 1. 推流前必须设置的参数：  
* [rtmp服务器地址](#rtmp服务器地址)
* [编码类型](#编码类型)，默认[ENCODE_METHOD_SOFTWAR](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#ENCODE_METHOD_SOFTWARE)（软编模式）
* [视频编码模式](#视频编码模式)，默认[AVConst.CODEC_ID_AVC](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/framework/AVConst.html#CODEC_ID_AVC)
* [预览分辨率](#预览分辨率)，默认[VIDEO_RESOLUTION_360P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_360P)（仅v4.x支持）
* [推流分辨率](#推流分辨率)，默认[VIDEO_RESOLUTION_360P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_360P)
* [视频码率及码率自适应](#视频码率及码率自适应)，码率自适应默认true
* [最大关键帧间隔](#最大关键帧间隔)，默认值3.0
* [音频编码参数](#音频编码参数)
* [音频编码profile设置](#音频编码profile设置)
* [横竖屏设置](#横竖屏设置)，默认竖屏

### rtmp服务器地址
本SDK 对推流地址没有限制，可以自由设置推流的RTMP服务器地址。

一般rtmp服务器地址由三部分构成： host + appName + streamName   
例如： rtmp://test.uplive.ksyun.com/live/888 

v4.x 设置接口:[setUrl](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setUrl(java.lang.String))，该接口在推流过程中设置不会生效

v3.x 设置接口:KSYStreamerConfig.Builder.setUrl

### 编码类型
#### v4.x 支持以下三种编码模式：  
* 软编模式：[ENCODE_METHOD_SOFTWARE](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#ENCODE_METHOD_SOFTWARE)  
支持所有GPU滤镜，cpu占用较高，支持4.4及以上系统，相对硬编有更好的机型兼容性，而且相同码率下有更好的视频质量。  
该模式下如果设置了比较高的编码参数（比如720p分辨率），长时间推流可能会导致手机发热严重，帧率下降等问题。  
如4.4以下的系统设置了该编码模式，则系统会自动fallback至软编兼容模式。
* 硬编模式：[ENCODE_METHOD_HARDWARE](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#ENCODE_METHOD_HARDWARE)   
支持所有GPU滤镜，cpu占用最低，支持4.3及以上系统。  
该模式下推流，功耗最低，不过相对于软编，同码率下的画面质量差很多，
而且**在某些机型上可能会导致应用crash，不建议全部设置成硬编**，
可以通过测试过的硬编白名单来设置。  
如4.3以下的系统设置了该编码模式，则系统会自动fallback至软编兼容模式。
* 软编兼容模式（同v3.x软编模式）：[ENCODE_METHOD_SOFTWARE_COMPAT](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#ENCODE_METHOD_SOFTWARE_COMPAT)   

设置接口：[setEncodeMethod](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setEncodeMethod(int))，该接口在推流过程中设置会抛异常IllegalStateException

#### v3.x 支持以下两种编码模式：
- 软编模式：KSYStreamerConfig.ENCODE_METHOD.SOFTWARE  
cpu占用较高，但有良好的设备兼容性，而且相同码率下有更好的视频质量

- 硬编模式：KSYStreamerConfig.ENCODE_METHOD.HARDWARE  
cpu占用率较低，仅支持4.3版本以上机型

设置接口：KSYStreamerConfig.Builder.setEncodeMethod
````java
builder.setEncodeMethod(KSYStreamerConfig.ENCODE_METHOD.SOFTWARE);
````

#### 配置建议
我们建议，低参数推流（比如使用360p/480p分辨率，帧率15fps）时可以设置为软编模式以获得较好的画面质量，
如果需要长时间高参数推流（比如使用720p30fps），可以优先使用硬编码以避免长时间推流后大量发热引起的性能下降，
即建立一个硬编白名单，在白名单内的机型设置为硬编模式，否则再设置为软编模式。

### 视频编码模式
SDK从v4.1.0开始支持265推流，可通过 [setVideoCodecId(int)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoCodecId(int)) 接口设置。可取值有：
* AVConst.CODEC_ID_AVC 使用H264编码
* AVConst.CODEC_ID_HEVC 使用H265编码

该属性与软硬编设置是独立的，如果设置为硬编264模式，而机型不支持的话，会fallback到264软编模式。

### 预览分辨率
只有v4.x 版本才支持预览分辨率设置，设置方法有以下两种：
* 固定分辨率设置：[setPreviewResolution(int)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setPreviewResolution(int))  
定义的分辨率指明了推流分辨率短边的长度，长边会根据推流设备屏幕比例计算(不包括navigation bar的高度)  
此种方式支持以下四种type

|        type   | 
|:------------------:|
|[VIDEO_RESOLUTION_360P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_360P)|
|[VIDEO_RESOLUTION_480P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_480P)|
|[VIDEO_RESOLUTION_540P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_540P)|
|[VIDEO_RESOLUTION_720P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_720P)|


* 自定义分辨率设置：[setPreviewResolution (int width, int height)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setPreviewResolution(int,%20int))  

默认值：[VIDEO_RESOLUTION_360P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_360P)  

> 该接口在推流过程中设置无效，设置会在下一次[startCameraPreview](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#startCameraPreview())时生效  

### 推流分辨率
#### v4.x推流分辨率设置
支持以下两种方式设置：  
* 固定分辨率设置：[setTargetResolution(int)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setTargetResolution(int))  
定义的分辨率指明了推流分辨率短边的长度，长边会根据推流设备屏幕比例计算(不包括navigation bar的高度)  
此种方式支持以下四种type

|        type   | 
|:------------------:|
|[VIDEO_RESOLUTION_360P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_360P)|
|[VIDEO_RESOLUTION_480P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_480P)|
|[VIDEO_RESOLUTION_540P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_540P)|
|[VIDEO_RESOLUTION_720P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_720P)|

* 自定义分辨率设置：[setTargetResolution (int width, int height)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setTargetResolution(int,%20int))  

默认值[VIDEO_RESOLUTION_360P](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html#VIDEO_RESOLUTION_360P)  

> 该接口在推流过程中设置无效，设置只在下一次调用[startStream](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#startStream())时生效  

#### v3.x推流分辨率设置
只支持固定分辨率设置：KSYStreamer.Builder.setVideoResolution(int)
定义的分辨率指明了推流分辨率短边的长度，长边会根据推流设备屏幕比例计算(不包括navigation bar的高度)

此种方式支持以下四种type

|        type   | 
|:------------------:|
|RecorderConstants.VIDEO_RESOLUTION_360P|
|RecorderConstants.VIDEO_RESOLUTION_480P|
|RecorderConstants.VIDEO_RESOLUTION_540P|
|RecorderConstants.VIDEO_RESOLUTION_720P|

````java
builder.setVideoResolution(RecorderConstants.VIDEO_RESOLUTION_360P);
````

### 视频码率及码率自适应

SDK支持自动实时计算实际网络状况，并据此调整视频码率，以保证直播的流畅性。
- 网络较差时下调视频码率，牺牲视频质量换取流畅度
- 网络变好时上调视频码率，提供较好的视频质量
视频码率有三个配置参数.
- 初始码率 initVideoKbps:
    - 刚启动编码时，网络状态未知，可以从较低的码率开始，让码率自适应调整到合适的值
    - v3.x下如关闭码率自适应，编码器会以该参数为目标码率
- 最高码率 maxVideoBps:
    - 码率自适应的调整上限，表示当网络状况良好时，视频编码所能达到的最大平均码率值
    - v3.x如关闭码率自适应，该值无效
- 最低码率 minVideoKbps:
    - 码率自适应的调整下限，可根据需求设置
    - v3.x如关闭码率自适应，该参数无效

#### v4.x码率设置方式
* 设置视频码率并关闭码率自适应：[setVideoKBitrate(int kbps)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoKBitrate(int)) 或者 [setVideoBitrate(int bps)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoBitrate(int))
* 设置视频三种码率并开启码率自适应：[setVideoKBitrate(int initVideoKbps, int maxVideoKbps, int minVideoKbps) ](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoKBitrate(int,%20int,%20int)) 或者 [setVideoBitrate(int initVideoBps, int maxVideoBps, int minVideoBps) ](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoBitrate(int,%20int,%20int))

> 接口在推流过程中设置，只能在下一次调用[startStream](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#startStream())时生效  
setXXXKBitrate型接口的码率单位为**kbps**, setXXXBitrate型接口的码率单位为**bps**

#### v3.x码率设置方式
* 开启/关闭码率自适应:KSYStreamerConfig.Builder.setAutoAdjustBitrate()
* 设置码率初始值：KSYStreamerConfig.Builder.setMinAverageVideoBitrate(int)  
* 设置码率最大值：KSYStreamerConfig.Builder.setMaxAverageVideoBitrate(int) 
* 设置码率最小值：KSYStreamerConfig.Builder.setMinAverageVideoBitrate(int)

>只能在推流开始时设置  
码率单位为**kbps**  
例如：
````java
builder.setMaxAverageVideoBitrate(800);
builder.setMinAverageVideoBitrate(200);
builder.setMinAverageVideoBitrate(500);
builder.setAutoAdjustBitrate(true);
````

#### 码率调整事件通知
当码率调整时，会有相应的事件通知  
v4.x 事件和v3.x事件通知存在一定的区别，详细参考[状态和错误回调](https://github.com/ksvc/KSYStreamer_Android/wiki/Info&Error_Listener)

#### 视频码率推荐值

码率的设置都需要跟分辨率以及应用场景相关。大致的选择规律如下：

- 分辨率越高，需要的码率越高。
- 视频场景越复杂，运动越剧烈，需要的码率也越高。

硬编模式下，不同机型的编码质量差异较大，还请自行斟酌。

软编模式下推流分辨率及码率推荐值可对应下表（帧率统一为15fps）:

|分辨率|推荐码率|
|:---:|:---:|
|360p|400|
|480p|600|
|540p|700|
|720p|1000|

### 最大关键帧间隔

最大关键帧间隔，一般说的GOP长度。每一个关键帧表示随机访问的点，但是关键帧的大小比非关键帧大很多。

关键帧间隔越小，表示关键帧越多，但是压缩率也会越低，请合理选择。  
默认值为 3秒。实际生效方式为 3* videoFPS。 比如15帧每秒，则每45帧有一个关键帧。

#### v4.x设置接口：[setIFrameInterval(float)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setIFrameInterval(float))
> 接口在推流过程中设置，只能在下一次调用[startStream](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#startStream())时生效  

#### v3.x设置接口：KSYStreamConfig.Builder.setIFrameIntervalSec
```java
// 默认参数:  
builder.setIFrameIntervalSec(3);
```

### 音频编码参数
#### 音频采样率
* v4.x设置接口：[setAudioSampleRate(int)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setAudioSampleRate(int))
* v3.x设置接口：KSYStreamer.Builder.setSampleAudioRateInHz

#### 音频码率
* v4.x设置接口：[setAudioKBitrate(int kbps)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setAudioKBitrate(int)) 或者 [setAudioBitrate(int bps)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setAudioBitrate(int))
* v3.x设置接口：KSYStreamer.Builder.setAudioBitrate 设置音频码率, 单位为kbps

当前硬编模式下采样率固定为44100, 码率推荐设置为48kbps

软编模式下采样率及码率推荐值可对应下表：

|采样率|推荐码率|
|:---:|:---:|
|44100|32|
|32000|24|
|22050|16|

#### 音频声道数
只有v4.x支持设置音频ChannelNumber，可选值为1（单声道）或2（双声道），默认是1.  
参见: [setAudioChannels(int)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setAudioChannels(int))  
建议在开启背景音乐推流时设置为双声道(立体声)。

#### 音频编码profile设置
从v4.1.4开始，SDK支持配置AAC编码的profile，参见接口[setAudioEncodeProfile](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setAudioEncodeProfile(int))  
可以配置如下profile参数：
* AVConst.PROFILE_AAC_LOW 表示AAC LC档次，编码复杂度较低，单声道模式需要48kbps码率来保证声音质量
* AVConst.PROFILE_AAC_HE 推流的默认档次，编码效率较LC档次有提升，可以较LC档次降低一半码率而声音质量没有太大下降
* AVConst.PROFILE_AAC_HE_V2 在HE档次的基础上加入了对双声道的优化，立体声推流时，选择该档次可以设置低于2倍单声道的码率

> 接口在推流过程中设置，只能在下一次调用[startStream](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#startStream())时生效  

### 横竖屏设置
设置横竖屏代表预览画面需要旋转的角度，对于横屏，需要旋转90或者270度，对于竖屏需要旋转0或者180度

* v3.x 直接调用接口KSYStreamer.Builder.setDefaultLanscape来设置横竖屏
* v4.x 通过接口[setRotateDegrees](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setRotateDegrees(int))
参考代码
```java
mStreamer.setRotateDegrees(mIsLandscape ? 90 : 0);
```
# 2. v3.x参数表
KSYStreamerConfig.Builder中

|        方法    	 |       功能      |  推荐值  
|:------------------:|:---------------:|:------------:|
|setSampleAudioRateInHz|设置音频采样率|44100 Hz|
|setFrameRate|设置推流编码帧率|15 fps|
|setInitVideoBitrate|设置初始视频编码平均码率| 500 kbps|
|setMaxVideoBitrate|设置最大视频编码平均码率(目标平均码率)| 800 kbps|
|setMinVideoBitrate|设置最小视频编码平均码率|200 kbps|
|setAudioBitrate|设置音频编码码率|48 kbps|
|setVideoResolution|设置分辨率等级|VIDEO_RESOLUTION_480P|
|setIFrameIntervalSec|设置视频编码时的I帧间隔，单位为秒，float型|默认值为 3秒。实际生效方式为 3* videoFPS。 比如15帧每秒，则每45帧有一个关键帧。|
|setDefaultLandscape|是否以横屏推流，必须同时在manifest或代码里设置Activity为landscape|false|
|setmUrl|设置推流地址|-|
|setAutoAdjustBitrate|是否打开自适应码率功能，关闭后以MaxVideoBitrate为目标码率|默认打开|
|setStartPreviewManual|设置手动启动预览,除非调用startCameraPreview接口否则不自动预览|默认关闭|
|setEnableCameraMirror|设置开启前置摄像头镜像|默认关闭|
|setManualFocus|设置开启手动指定对焦测光区域|默认关闭|

# 2. v4.x参数表
KSYStreamer中方法,javadoc 参考[KSYStreamer](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html)

|        方法    	 |       功能      |  推荐值  
|:------------------:|:---------------:|:------------:|
|setAudioSampleRate|设置音频采样率|44100 Hz|
|setPreviewFps|设置预览编码帧率|15 fps|
|setTargetFps|设置推流编码帧率|15 fps|
|setVideoBitrate(int initbitrate) |设置初始视频码率| 500 kbps|
|setVideoBitrate(int initVideoBitrate,<br> int maxVideoBitrate, int minVideoBitrate)|设置初始、最大、最小视频码率)| 800 kbps、200kbps|
|setAudioBitrate|设置音频编码码率|48 kbps|
|setPreviewResolution|设置预览分辨率|VIDEO_RESOLUTION_480P|
|setTargetResolution|设置推流分辨率|VIDEO_RESOLUTION_480P|
|setIFrameInterval|设置视频编码时的I帧间隔，单位为秒，float型|默认值为 3秒。实际生效方式为 3* videoFPS。 比如15帧每秒，则每45帧有一个关键帧。|
|setRotateDegrees|旋转角度|横屏：90/270；竖屏：0/180|
|setUrl|设置推流地址|-|
|setEncodeMethod|编码方式|ENCODE_METHOD_SOFTWARE|
|setFrontCameraMirror|设置开启前置摄像头镜像|默认关闭|

# 3. v4.x推流过程中可动态调整参数
* 美颜切换：  
参考Demo中onBeautyChecked函数
* 美声及其它音频滤镜切换：  
参考Demo中onAudioFilterChecked函数;
* 背景音切换：  
参考Demo中onBgmChecked函数
* 耳返切换：  
参考Demo中onAudioPreviewChecked函数
* 静音切换：  
参考demo中onMuteChecked函数
* 水印切换：  
参考demo中onWaterMarkChecked函数
* 镜像切换：  
参考demo中onFrontMirrorChecked函数
* 摄像头切换（不受时间限制）：  
参考demo中onSwitchCamera函数
