## 推流信息

## 1. 获取SDK版本号
[getVersion()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getVersion())
## 2.推流参数相关（用户设置）  
### 获取推流地址  
[getUrl()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getUrl())
### 获取预览分辨率  
[getPreviewHeight()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getPreviewHeight())&[getPreviewWidth()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getPreviewWidth())
### 获取预览帧率
[getPreviewFps()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getPreviewFps())
### 获取推流帧率
[getTargetFps()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getTargetFps())
### 获取推流分辨率
[getTargetHeight()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getTargetHeight())&[getTargetWidth()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getTargetWidth())
### 获取视频初始码率
[getInitVideoBitrate()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getInitVideoBitrate())
### 获取视频最大码率
[getMaxVideoBitrate()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getMaxVideoBitrate())
### 获取视频最小码率
[getMinVideoBitrate()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getMinVideoBitrate())
### 获取麦克风采集音频的音量 
[getVoiceVolume()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getVoiceVolume())
### 获取摄像头数据的旋转角度
[getRotateDegrees()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getRotateDegrees())
### 获取当前是否支持码率自适应
[isAutoAdjustVideoBitrate()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#isAutoAdjustVideoBitrate())
### 获取当前是否开启了耳返
[isAudioPreviewing()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#isAudioPreviewing())
### 获取当前是前置摄像头
[isFrontCamera()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#isFrontCamera())
### 获取当前是否静音
[isAudioMuted()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#isAudioMuted())

## 2.推流状态相关  
### 当前是否正在推流 
[isRecording()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#isRecording())
### 获取当前上传数据，单位为KBytes
[getUploadedKBytes()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getUploadedKBytes())
### 获取当前编码帧数    
[getEncodedFrames()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getEncodedFrames())
### 获取当前丢帧数 
[getDroppedFrameCount()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getDroppedFrameCount())
### 获取当前推流dns的解析时间
[getDnsParseTime()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getDnsParseTime())
### 获取当前上传速率
[getCurrentUploadKBitrate()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getCurrentUploadKBitrate())
### 获取当前推流的连接时间
[getConnectTime()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getConnectTime())
### 获取hostIP 
[getRtmpHostIP()](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#getRtmpHostIP())  