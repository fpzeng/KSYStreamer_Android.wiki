# 3.x到4.0详细迁移说明
阅读详细迁移前，请仔细阅读[总体说明](https://github.com/ksvc/KSYStreamer_Android/wiki/SDK_v3.x_to_v4.x_migration_introduction)
## 1. 替换SDK
从以下地址中下载4.0的最新版本：
  
[4.0Demo](https://github.com/ksvc/KSYStreamer_Android/releases)  
替换根目录中libs下面相应的so和jar到您的libs目录下面
![jar](https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/images/4.0_transform_0.png)  

**注**：如果您在引入jar的时候使用了ksylive3.0.jar的名字，那需要修改jar的名字为ksylive4.0.jar  

## 2. 解决编译错误
替换jar和so后，应该会存在一部分编译错误，下面一一解决各个编译错误
### 2.1 包名错误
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

### 2.2 接口变更错误

### 2.2.1 状态错误回调相关接口 
 
以下的错误代码，可以直接删除，4.0状态错误回调使用参考
![error](https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/images/4.0_transform_2.png)  

### 2.2.2 日志上报相关接口  

`KSYStreamer`的接口`setOnLogListener(mOnLogListener)`被删除了，替换为：  
`StatsLogReport.getInstance().setOnLogEventListener(mOnLogListener);`  
参考Demo中CameraActivity的mOnLogListener成员变量  
![log](https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/images/4.0_transform_3.png)  

### 2.2.3 画中画相关的接口  

4.0版本暂时不支持画中画功能，如果您有画中画功能，建议您等下一个版本  
如果您要使用4.0，则需要注释所有画中画相关代码。  
![pip](https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/images/4.0_transform_4.png)  

### 2.2.4 音频相关接口

* 音频升降调    
4.0版本暂时不支持音频升降调功能，如果您有该功能，建议您等下一个版本  
![audioeffect](https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/images/4.0_transform_5.png)  
* 美声    
setEnableReverb接口被删除，不建议调用单独的接口再对音频数据进行处理，您需要使用AudioFilterMgt类对音频进行控制。  
详细请参考[AudioFilter](https://github.com/ksvc/KSYStreamer_Android/wiki/Audio_filter)    

### 2.2.5 停止推流接口  

* 停止推流的接口没有参数了，不需要设置任何参数，在窗口退出的时候不需要再额外调用stopStream  
* 窗口退出的代码参考CameraActivity的onBackoffClick函数  
![stop](https://raw.githubusercontent.com/wiki/ksvc/KSYStreamer_Android/images/4.0_transform_6.png) 

### 2.2.6 分辨率设置接口  

* 关于分辨率的设置，原有的四种分辨率设置当前依然支持，只需要把`RecorderConstants`的地方修改为`StreamerConstants`使用即可。  
* 通过`KSYStreamer`的接口可以分别设置预览分辨率和推流分辨率  
  * 推流分辨率设置接口：`setTargetResolution(int width, int height)`    
  * 预览分辨率设置接口：`setPreviewResolution(int width, int height)`    

### 2.2.7 编码方式设置接口
  
关于编码方式的设置，Demo中，提供了三种编码方式：  
* 硬编（同原有硬编，StreamerConstants.ENCODE_METHOD_HARDWARE）    
* 软编 (支持所有GPU滤镜和自定义滤镜，性能较软编1有明显提升，StreamerConstants.ENCODE_METHOD_SOFTWARE)   
* 软编1（同原有软编，StreamerConstants.ENCODE_METHOD_SOFTWARE_COMPAT）    

## 推流开始参数设置
参考DemoActivity的onClick函数
````
    @Override
    public void onClick(View view) {
        switch (view.getId()) {
            case R.id.connectBT:
                int frameRate = 0;  //帧率
                int videoBitRate = 0; //视频采样率
                int audioBitRate = 0;  //音频采样率
                int videoResolution;  // 推流分辨率
                int encodeMethod; //编码方式
                boolean landscape;// 横竖屏
                boolean startAuto; //是否自动开始推流
                boolean showDebugInfo;//是否显示推流过程中的debug信息

                if (!TextUtils.isEmpty(mUrlEditText.getText())
					&& mUrlEditText.getText().toString().startsWith("rtmp")) {
                    if (!TextUtils.isEmpty(mFrameRateEditText.getText().toString())) {
                        frameRate = Integer.parseInt(mFrameRateEditText.getText()
                                .toString());
                    }

                    if (!TextUtils.isEmpty(mVideoBitRateEditText.getText().toString())) {
                        videoBitRate = Integer.parseInt(mVideoBitRateEditText.getText()
                                .toString());
                    }

                    if (!TextUtils.isEmpty(mAudioBitRateEditText.getText().toString())) {
                        audioBitRate = Integer.parseInt(mAudioBitRateEditText.getText()
                                .toString());
                    }
                    //推流分辨率设置，可以通过KSYStreamer的接口setTargetResolution来设置
                    if (mRes360Button.isChecked()) {
                        videoResolution = StreamerConstants.VIDEO_RESOLUTION_360P;
                    } else if (mRes480Button.isChecked()) {
                        videoResolution = StreamerConstants.VIDEO_RESOLUTION_480P;
                    } else if (mRes540Button.isChecked()) {
                        videoResolution = StreamerConstants.VIDEO_RESOLUTION_540P;
                    } else {
                        videoResolution = StreamerConstants.VIDEO_RESOLUTION_720P;
                    }
                    //编码方式设置
                    if (mHWButton.isChecked()) {
                        encodeMethod = StreamerConstants.ENCODE_METHOD_HARDWARE;
                    } else if (mSWButton.isChecked()) {
                        encodeMethod = StreamerConstants.ENCODE_METHOD_SOFTWARE;
                    } else {
                        encodeMethod = StreamerConstants.ENCODE_METHOD_SOFTWARE_COMPAT;
                    }

                    landscape = mLandscapeButton.isChecked();
                    startAuto = mAutoStartCheckBox.isChecked();
                    showDebugInfo = mShowDebugInfoCheckBox.isChecked();

                    CameraActivity.startActivity(getApplicationContext(), 0,
                            mUrlEditText.getText().toString(), frameRate, videoBitRate,
                            audioBitRate, videoResolution, landscape, encodeMethod,
                            startAuto, showDebugInfo);
                }
                break;
            default:
                break;
        }
    }
````

 