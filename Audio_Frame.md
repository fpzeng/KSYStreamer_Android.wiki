SDK提供OnAudioRawData回调返回原始的音频数据，开发者可以通过原始数据自定义处理（例如：噪声消除、变调等）  
对于该回调的提供方式，v3.x和v4.x有所区别
> 注：  
v3.x代表版本号为3.x.x的推流SDK  
v4.x代表版本号为4.x.x的推流SDK

# 1. v4.x 说明  

* 接口：`com.ksyun.media.streamer.kit.OnAudioRawDataListener`
* 设置方式：通过[KSYStreamer](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html)的接口[setOnAudioRawDataListener](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setOnAudioRawDataListener(com.ksyun.media.streamer.kit.OnAudioRawDataListener))接口来设置
* 回调触发时机：硬编、软编、软编兼容模式下均在推流过程中触发
* 自定义音频帧数据处理生效：三种模式下，预览和播放端均可体现

> 注：v4.x该接口不再维护，不建议您使用该回调，您可以通过自定义音频滤镜来实现，方式参考[自定义音频滤镜](https://github.com/ksvc/KSYStreamer_Android/wiki/Audio_Filter)的<1.2 自定义音频滤镜>

# 2. v3.x 说明

* 接口：`com.ksy.recordlib.service.streamer.OnAudioRawDataListener`
* 设置方式：通过`KSYStreamer`的接口`setOnAudioRawDataListener`接口来设置
* 回调触发时机：硬编、软编模式下均在推流过程中触发
* 自定义音频帧数据处理生效：硬编和软编模式下，预览和播放端均可体现

# 3. 接口说明

````java
public interface OnAudioRawDataListener {
    /**
     * Called on every audio frame captured.
     *
     * @param data  audio frame data in 44100Hz 16bit mono.
     * @param count sample count
     * @return filtered audio data in the same format.
     */
    short[] OnAudioRawData(short[] data, int count);
}
````
***
```java
    mStreamer.setOnAudioRawDataListener(mOnAudioRawDataListener);
    private OnAudioRawDataListener mOnAudioRawDataListener = new OnAudioRawDataListener() {
        @Override
        public short[] OnAudioRawData(short[] data, int count) {
            //audio pcm data
            return data;
        }
    };
```