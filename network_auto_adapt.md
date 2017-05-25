SDK支持自动实时计算实际网络状况，并据此调整视频码率，以保证直播的流畅性。
- 网络较差时下调视频码率，牺牲视频质量换取流畅度
- 网络变好时上调视频码率，提供较好的视频质量
视频码率有三个配置参数.
- 初始码率 initVideoKbps:
    - 刚启动编码时，网络状态未知，可以从较低的码率开始，让码率自适应调整到合适的值
- 最高码率 maxVideoBps:
    - 码率自适应的调整上限，表示当网络状况良好时，视频编码所能达到的最大平均码率值
- 最低码率 minVideoKbps:
    - 码率自适应的调整下限，可根据需求设置

* 设置视频码率并关闭码率自适应：[setVideoKBitrate(int kbps)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoKBitrate(int)) 或者 [setVideoBitrate(int bps)](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoBitrate(int))
* 设置视频三种码率并开启码率自适应：[setVideoKBitrate(int initVideoKbps, int maxVideoKbps, int minVideoKbps) ](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoKBitrate(int,%20int,%20int)) 或者 [setVideoBitrate(int initVideoBps, int maxVideoBps, int minVideoBps) ](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setVideoBitrate(int,%20int,%20int))

> 接口在推流过程中设置，只能在下一次调用[startStream](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#startStream())时生效  
setXXXKBitrate型接口的码率单位为**kbps**, setXXXBitrate型接口的码率单位为**bps**  


开启码率自适应的时候，会同步开启帧率动态变化。