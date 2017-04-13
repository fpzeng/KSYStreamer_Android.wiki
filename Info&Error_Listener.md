状态错误回调区分v3.x和v4.x  
* v3.x代表版本号为3.x.x的推流SDK
* v4.x代表版本号为4.x.x的推流SDK

***

# 1. v4.x 状态错误回调说明  
[KSYStreamer](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html)中提供以下两种回调接口：
- [OnInfoListener](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.OnInfoListener.html)  推流过程中状态变更事件回调，事件触发时不影响推流，状态码为正数
- [OnErrorListener](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.OnErrorListener.html) 推流路过程中错误事件回调，事件触发时，sdk内部会停止推流。状态码为负数

注：
* 和v3.x不同，v4.x所有的回调都在主线程，不需要再切换回主线程    
* v4.x不再提供StreamStatusEventHandler类    
* v4.x状态码和错误码的定义在[StreamerConstants](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html)中，不要使用RecordConstants中的定义

## 1.1 状态码表  

|        名称    	 |       数值      |       含义      |     msg1      |
|------------------|:----------:|-------------------|-------------------|
|KSY_STREAMER_CAMERA_INIT_DONE|1000|初始化完毕|N/A|
|KSY_STREAMER_OPEN_STREAM_SUCCESS|0|推流成功|N/A|
|KSY_STREAMER_FRAME_SEND_SLOW|3001|网络状态不佳，数据发送可能有延迟|发送当前帧的时长|
|KSY_STREAMER_EST_BW_RAISE|3002|码率上调了|码率上调的目标值 单位bps|
|KSY_STREAMER_EST_BW_DROP|3003|码率下调了|码率下调到的值 单位bps|

## 1.2 错误码表

|        名称    	 |       数值      |       含义      |     msg1      |
|------------------|:----------:|-------------------|-------------------|
|KSY_STREAMER_ERROR_DNS_PARSE_FAILED|-1009|url域名解析失败|N/A|
|KSY_STREAMER_ERROR_CONNECT_FAILED|-1006|网络连接失败，无法建立连接|N/A|
|KSY_STREAMER_ERROR_PUBLISH_FAILED|-1010|跟RTMP服务器完成握手后,向{streamname}推流失败)|N/A|
|KSY_STREAMER_ERROR_CONNECT_BREAKED|-1007|网络连接断开|N/A|
|KSY_STREAMER_ERROR_AV_ASYNC|-2004|音视频采集pts差值超过5s|音视频采集pts具体差值，单位ms|
|KSY_STREAMER_VIDEO_ENCODER_ERROR_UNSUPPORTED|-1004|编码器初始化失败|N/A|
|KSY_STREAMER_VIDEO_ENCODER_ERROR_UNKNOWN|-1003|视频编码失败|N/A|
|KSY_STREAMER_AUDIO_ENCODER_ERROR_UNSUPPORTED|-1008|音频初始化失败|N/A|
|KSY_STREAMER_AUDIO_ENCODER_ERROR_UNKNOWN|-1011|音频编码失败|N/A|
|KSY_STREAMER_CAMERA_ERROR_UNKNOWN|-2001|摄像头未知错误|N/A|
|KSY_STREAMER_CAMERA_ERROR_START_FAILED|-2002|打开摄像头失败|N/A|
|KSY_STREAMER_CAMERA_ERROR_SERVER_DIED|-2006|系统Camera服务进程退出|N/A|
|KSY_STREAMER_AUDIO_RECORDER_ERROR_START_FAILED|-2003|录音开启失败|N/A|
|KSY_STREAMER_AUDIO_RECORDER_ERROR_UNKNOWN|-2005|录音开启未知错误|N/A|
|KSY_STREAMER_CAMERA_ERROR_EVICTED|-2007|Camera服务异常退出|N/A|

示例代码(CameraActiviy中mOnInfoListener和mOnErrorListener)

```java
  //状态回调
  private KSYStreamer.OnInfoListener mOnInfoListener = new KSYStreamer.OnInfoListener() {
        @Override
        public void onInfo(int what, int msg1, int msg2) {
            switch (what) {
                case StreamerConstants.KSY_STREAMER_CAMERA_INIT_DONE:
                    Log.d(TAG, "KSY_STREAMER_CAMERA_INIT_DONE");
                    setCameraAntiBanding50Hz();
                    if (mAutoStart) {
                        startStream();
                    }
                    break;
                case StreamerConstants.KSY_STREAMER_OPEN_STREAM_SUCCESS:
                    Log.d(TAG, "KSY_STREAMER_OPEN_STREAM_SUCCESS");
                    mChronometer.setBase(SystemClock.elapsedRealtime());
                    mChronometer.start();
                    beginInfoUploadTimer();
                    break;
                case StreamerConstants.KSY_STREAMER_FRAME_SEND_SLOW:
                    Log.d(TAG, "KSY_STREAMER_FRAME_SEND_SLOW " + msg1 + "ms");
                    Toast.makeText(CameraActivity.this, "Network not good!",
                            Toast.LENGTH_SHORT).show();
                    break;
                case StreamerConstants.KSY_STREAMER_EST_BW_RAISE:
                    Log.d(TAG, "BW raise to " + msg1 / 1000 + "kbps");
                    break;
                case StreamerConstants.KSY_STREAMER_EST_BW_DROP:
                    Log.d(TAG, "BW drop to " + msg1 / 1000 + "kpbs");
                    break;
                default:
                    Log.d(TAG, "OnInfo: " + what + " msg1: " + msg1 + " msg2: " + msg2);
                    break;
            }
        }
    };
    //错误回调
    private KSYStreamer.OnErrorListener mOnErrorListener = new KSYStreamer.OnErrorListener() {
        @Override
        public void onError(int what, int msg1, int msg2) {
            switch (what) {
                case StreamerConstants.KSY_STREAMER_ERROR_DNS_PARSE_FAILED:
                    Log.d(TAG, "KSY_STREAMER_ERROR_DNS_PARSE_FAILED");
                    break;
                case StreamerConstants.KSY_STREAMER_ERROR_CONNECT_FAILED:
                    Log.d(TAG, "KSY_STREAMER_ERROR_CONNECT_FAILED");
                    break;
                case StreamerConstants.KSY_STREAMER_ERROR_PUBLISH_FAILED:
                    Log.d(TAG, "KSY_STREAMER_ERROR_PUBLISH_FAILED");
                    break;
                case StreamerConstants.KSY_STREAMER_ERROR_CONNECT_BREAKED:
                    Log.d(TAG, "KSY_STREAMER_ERROR_CONNECT_BREAKED");
                    break;
                case StreamerConstants.KSY_STREAMER_ERROR_AV_ASYNC:
                    Log.d(TAG, "KSY_STREAMER_ERROR_AV_ASYNC " + msg1 + "ms");
                    break;
                case StreamerConstants.KSY_STREAMER_VIDEO_ENCODER_ERROR_UNSUPPORTED:
                    Log.d(TAG, "KSY_STREAMER_VIDEO_ENCODER_ERROR_UNSUPPORTED");
                    break;
                case StreamerConstants.KSY_STREAMER_VIDEO_ENCODER_ERROR_UNKNOWN:
                    Log.d(TAG, "KSY_STREAMER_VIDEO_ENCODER_ERROR_UNKNOWN");
                    break;
                case StreamerConstants.KSY_STREAMER_AUDIO_ENCODER_ERROR_UNSUPPORTED:
                    Log.d(TAG, "KSY_STREAMER_AUDIO_ENCODER_ERROR_UNSUPPORTED");
                    break;
                case StreamerConstants.KSY_STREAMER_AUDIO_ENCODER_ERROR_UNKNOWN:
                    Log.d(TAG, "KSY_STREAMER_AUDIO_ENCODER_ERROR_UNKNOWN");
                    break;
                case StreamerConstants.KSY_STREAMER_AUDIO_RECORDER_ERROR_START_FAILED:
                    Log.d(TAG, "KSY_STREAMER_AUDIO_RECORDER_ERROR_START_FAILED");
                    break;
                case StreamerConstants.KSY_STREAMER_AUDIO_RECORDER_ERROR_UNKNOWN:
                    Log.d(TAG, "KSY_STREAMER_AUDIO_RECORDER_ERROR_UNKNOWN");
                    break;
                case StreamerConstants.KSY_STREAMER_CAMERA_ERROR_UNKNOWN:
                    Log.d(TAG, "KSY_STREAMER_CAMERA_ERROR_UNKNOWN");
                    break;
                case StreamerConstants.KSY_STREAMER_CAMERA_ERROR_START_FAILED:
                    Log.d(TAG, "KSY_STREAMER_CAMERA_ERROR_START_FAILED");
                    break;
                case StreamerConstants.KSY_STREAMER_CAMERA_ERROR_SERVER_DIED:
                    Log.d(TAG, "KSY_STREAMER_CAMERA_ERROR_SERVER_DIED");
                    break;
                default:
                    Log.d(TAG, "what=" + what + " msg1=" + msg1 + " msg2=" + msg2);
                    break;
            }
            switch (what) {
                case StreamerConstants.KSY_STREAMER_CAMERA_ERROR_UNKNOWN:
                case StreamerConstants.KSY_STREAMER_CAMERA_ERROR_START_FAILED:
                case StreamerConstants.KSY_STREAMER_AUDIO_RECORDER_ERROR_START_FAILED:
                case StreamerConstants.KSY_STREAMER_AUDIO_RECORDER_ERROR_UNKNOWN:
                    break;
                case StreamerConstants.KSY_STREAMER_CAMERA_ERROR_SERVER_DIED:
                    mStreamer.stopCameraPreview();
                    mMainHandler.postDelayed(new Runnable() {
                        @Override
                        public void run() {
                            startCameraPreviewWithPermCheck();
                        }
                    }, 5000);
                    break;
                default:
                    stopStream();
                    mMainHandler.postDelayed(new Runnable() {
                        @Override
                        public void run() {
                            startStream();
                        }
                    }, 3000);
                    break;
            }
        }
    };
```
# 2. v3.x 状态错误回调说明  

在类KSYStreamer中定义了以下三种状态回调接口，开始着实现并设置给SDK后，可通过调收到相应的状态信息。

- OnStatusListener  可以接收到所有的事件
- StreamStatusEventHandler.OnStatusInfoListener  可以接收到状态变更事件，事件触发时不会影响推流，状态码为正数。
- StreamStatusEventHandler.OnStatusErrorListener 可以接收到状态错误事件，事件触发时，sdk内部会停止推流。状态码为负数。

> 注：后两种 在v3.3.0.5以上(不包含v4.x以上)版本才支持

## 2.1 状态码表

|        名称    	 |       数值      |       含义      |msg1|
|------------------|:----------:|-------------------|-------------------|
|KSYVIDEO_OPEN_STREAM_SUCC|0|推流成功|N/A|
|KSYVIDEO_INIT_DONE|1000|开启预览完成初始化的通知,默认整个KSYStreamer生命周期只会回调一次，推流开始必须在接收到该状态码之后进行|N/A|
|KSYVIDEO_ADJUST_BITRATE|100|即将开始码率自适应|N/A|
|KSYVIDEO_FRAME_DATA_SEND_SLOW|3001|网络状态不佳，数据发送可能有延迟|发包当前帧的时长|
|KSYVIDEO_EST_BW_RAISE|3002|码率上调了|码率上调到的值单位kbps|
|KSYVIDEO_EST_BW_DROP|3003|码率下调了|码率下降到的值单位kbps|
|KSYVIDEO_PIP_EXCEPTION|5001|画中画处理异常，不影响推流|N/A|
|KSYVIDEO_RENDER_EXCEPTION|5002|画中画绘制处理异常，不影响推流|N/A|

## 2.2 错误码表

|        名称    	 |       数值      |       含义      |     msg1      |
|------------------|:----------:|-------------------|-------------------|
|KSYVIDEO_DNS_PARSE_FAILED|-1009|url域名解析失败|N/A|
|KSYVIDEO_CONNECT_FAILED|-1006|网络连接失败，无法建立连接|N/A|
|KSYVIDEO_RTMP_PUBLISH_FAILED|-1010|向服务端推流失败|N/A|
|KSYVIDEO_CONNECT_BREAK|-1007|网络连接断开|N/A|
|KSYVIDEO_AV_SYNC_ERROR|-2004|音视频采集pts差值超过5s|音视频采集pts具体差值，单位ms|
|KSYVIDEO_CODEC_OPEN_FAILED|-1004|编码器初始化失败|N/A|
|KSYVIDEO_ENCODED_FRAMES_FAILED|-1003|视频编码失败|N/A|
|KSYVIDEO_AUDIO_INIT_FAILED|-1008|音频初始化失败|N/A|
|KSYVIDEO_AUDIO_COVERT_FAILED|-1011|音频转码失败|N/A|
|KSYVIDEO_OPEN_CAMERA_FAIL|-2001|摄像头未知错误|N/A|
|KSYVIDEO_CAMERA_PARAMS_ERROR|-2002|打开摄像头失败|N/A|
|KSYVIDEO_AUDIO_START_FAILED|-2003|录音开启失败|N/A|

示例代码如下：
```java

mStreamer.setOnStatusListener(mOnErrorListener);

private OnStatusListener mOnErrorListener = new OnStatusListener() {
    @Override
    public void onStatus(int what, int arg1, int arg2, String msg) {
        // msg may be null
        switch (what) {
            case RecorderConstants.KSYVIDEO_OPEN_STREAM_SUCC:
                // 推流成功
                Log.d("TAG", "KSYVIDEO_OPEN_STREAM_SUCC");
                mHandler.obtainMessage(what, "start stream succ")
                        .sendToTarget();
                break;
          
            case RecorderConstants.KSYVIDEO_ENCODED_FRAMES_FAILED:
                //编码失败
                Log.e(TAG, "---------KSYVIDEO_ENCODED_FRAMES_FAILED");
                break;
            case RecorderConstants.KSYVIDEO_FRAME_DATA_SEND_SLOW:
                //网络状况不佳
                if (mHandler != null) {
                    mHandler.obtainMessage(what, "network not good").sendToTarget();
                }
                break;
            case RecorderConstants.KSYVIDEO_EST_BW_DROP:
                break;
            case RecorderConstants.KSYVIDEO_EST_BW_RAISE:
                break;
            case RecorderConstants.KSYVIDEO_AUDIO_INIT_FAILED:
                break;
            case RecorderConstants.KSYVIDEO_INIT_DONE:
                mHandler.obtainMessage(what, "init done")
                        .sendToTarget();
                break;
            default:
                if (msg != null) {
                    // 可以在这里处理断网重连的逻辑
                    if (TextUtils.isEmpty(mUrl)) {
                        mStreamer
                                .updateUrl("rtmp://test.uplive.ksyun.com/live/androidtest");
                    } else {
                        mStreamer.updateUrl(mUrl);
                    }
                    if (!executorService.isShutdown()) {
                        executorService.submit(new Runnable() {

                            @Override
                            public void run() {
                                boolean needReconnect = true;
                                try {
                                    while (needReconnect) {
                                        Thread.sleep(3000);
                                        //只在Activity对用户可见时重连
                                        if (mAcitivityResumed) {
                                            if (mStreamer.startStream()) {
                                                recording = true;
                                                needReconnect = false;
                                            }
                                        }
                                    }
                                } catch (InterruptedException e) {
                                    e.printStackTrace();
                                }
                            }

                        });
                    }
                }
                if (mHandler != null) {
                    mHandler.obtainMessage(what, msg).sendToTarget();
                }
        }
    }

};
```
# 3. v3.x和v4.x对比
## 3.1 回调对比
|        v3.x    |       v4.x     |       说明      | 
|------------------|----------|-------------------|
|StreamStatusEventHandler|N/A|状态错误回调管理类，4.0中被删除|
|StreamStatusEventHandler.OnStatusInfoListener|KSYStreamer.OnInfoListener|状态变更事件回调|
|StreamStatusEventHandler.OnStatusErrorListener|KSYStreamer.OnErrorListener|错误事件回调|
|StreamStatusEventHandler.OnStatusListener |KSYStreamer.OnErrorListener|错有事件回调，4.0中无|

## 3.2 状态码对比

|value |        v3.x    |       v4.x     |   含义    | 
|------|------------|----------|-------------------|
|1000|KSYVIDEO_<br>INIT_DONE|KSY_STREAMER_<br>CAMERA_INIT_DONE|初始化完毕|
|0|KSYVIDEO_<br>OPEN_STREAM_SUCC|KSY_STREAMER_<br>OPEN_STREAM_SUCCESS|推流成功|
|100|KSYVIDEO_<br>ADJUST_BITRATE|N/A|N/A|
|3001|KSYVIDEO_<br>FRAME_DATA_SEND_SLOW|KSY_STREAMER_<br>FRAME_SEND_SLOW|网络状态不佳，数据发送可能有延迟|
|3002|KSYVIDEO_<br>EST_BW_RAISE|KSY_STREAMER_<br>EST_BW_RAISE|码率上调了|
|3003|KSYVIDEO_<br>EST_BW_DROP|KSY_STREAMER_<br>EST_BW_DROP|码率下调了|
|5001|KSYVIDEO_<br>PIP_EXCEPTION|N/A|N/A|
|5002|KSYVIDEO_<br>RENDER_EXCEPTION|N/A|N/A|
|4001|KSYVIDEO_<br>WLD_UPLOAD|N/A|N/A|

## 3.2 错误码对比

|value |        v3.x    |       v4.x     |   含义    | 
|------|------------|----------|-------------------|
|-1009|KSYVIDEO_<br>DNS_PARSE_FAILED|KSY_STREAMER_<br>ERROR_DNS_PARSE_FAILED|url域名解析失败|
|-1006|KSYVIDEO_<br>CONNECT_FAILED|KSY_STREAMER_<br>ERROR_CONNECT_FAILED|网络连接失败，无法建立连接|
|-1010|KSYVIDEO_<br>RTMP_PUBLISH_FAILED|KSY_STREAMER_<br>ERROR_PUBLISH_FAILED|向服务端推流失败|
|-1007|KSYVIDEO_<br>CONNECT_BREAK|KSY_STREAMER_<br>ERROR_CONNECT_BREAKED|网络连接断开|
|-2004|KSYVIDEO_<br>AV_SYNC_ERROR|KSY_STREAMER_<br>ERROR_AV_ASYNC|音视频采集pts差值超过5s|
|-1004|KSYVIDEO_<br>CODEC_OPEN_FAILED|KSY_STREAMER_<br>VIDEO_ENCODER_ERROR_UNSUPPORTED|编码器初始化失败|
|-1003|KSYVIDEO_<br>ENCODED_FRAMES_FAILED|KSY_STREAMER_<br>VIDEO_ENCODER_ERROR_UNKNOWN|视频编码失败|
|-1008|KSYVIDEO_<br>AUDIO_INIT_FAILED|KSY_STREAMER_<br>AUDIO_ENCODER_ERROR_UNSUPPORTED|音频初始化失败|
|-1010|KSYVIDEO_<br>AUDIO_COVERT_FAILED|KSY_STREAMER_<br>AUDIO_ENCODER_ERROR_UNKNOWN|音频转码失败|
|-2001|KSYVIDEO_<br>OPEN_CAMERA_FAIL|KSY_STREAMER_<br>CAMERA_ERROR_UNKNOWN|摄像头未知错误|
|-2002|KSYVIDEO_<br>CAMERA_PARAMS_ERROR|KSY_STREAMER_<br>CAMERA_ERROR_START_FAILED|打开摄像头失败|
|-2006|N/A|KSY_STREAMER_<br>CAMERA_ERROR_SERVER_DIED|摄像头硬件错误|
|-2003|KSYVIDEO_<br>AUDIO_START_FAILED|KSY_STREAMER_<br>AUDIO_RECORDER_ERROR_START_FAILED|录音开启失败|
|-2005|N/A|KSY_STREAMER_<br>AUDIO_RECORDER_ERROR_UNKNOWN|录音开启未知错误|