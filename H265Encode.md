## 使用H.265进行视频编码和推流

## 1.  RTMP中H.265扩展
由于RTMP/FLV并不支持H.265的编码，所以金山云对协议进行了扩展。

扩展说明及对应的FFmpeg代码实现请见：[金山云FFmpeg扩展][ffmpeg]

## 2. 准备工作

SDK从v4.1.0开始支持H.265推流，可通过 [setVideoCodecId(int)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoCodecId(int)) 接口设置。

设置以下值：

* AVConst.CODEC_ID_HEVC 使用H265编码

该属性与软硬编设置是独立的，如果设置为硬编265模式，而机型不支持的话，会fallback到265软编模式。



[ffmpeg]:https://github.com/ksvc/FFmpeg/wiki