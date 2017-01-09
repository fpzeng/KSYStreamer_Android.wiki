# 视频录制和边推边录

在v4.0.5版本后，[KSYStreamer_Android](https://github.com/ksvc/KSYStreamer_Android)支持视频录制和边推边录功能.  
视频录制是指，用户可以用录制KSYStreamer_Android录制属于自己的有趣个性短视频(美颜、美声等)保存到本地，目前支持MP4文件和FLV文件.  
我们的[视频录制模块](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/publisher/FilePublisher.html)和[推流模块](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/publisher/RtmpPublisher.html)是独立的，可以在kit类中进行自由组合(参考[KSYStreamer](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html).)，实现边推边录、只录制不推流等功能. 

## FilePublisher使用说明
视频录制的使用方法:  
  
    ```java
       
       private String mRecordUrl = "/sdcard/test.mp4";
       mStreamer.startRecord(mRecordUrl);
       //...
       mStreamer.stopRecord();
    ```
涉及接口主要是：  
[startRecord](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#startRecord(java.lang.String))  
[stopRecord](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#stopRecord())

## FilePublisher错误码说明
[StreamerConstants](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/StreamerConstants.html)取值|说明|
| :--- | :---|
|KSY_STREAMER_FILE_PUBLISHER_ERROR_UNKNOWN|未知错误|
|KSY_STREAMER_FILE_PUBLISHER_OPEN_FAILED|打开文件错误|
|KSY_STREAMER_FILE_PUBLISHER_WRITE_FAILED|写入视频文件错误|
|KSY_STREAMER_FILE_PUBLISHER_CLOSE_FAILED|关闭文件错误|