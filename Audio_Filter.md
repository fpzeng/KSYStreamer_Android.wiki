SDK提供对原始的音频数据进行处理，来产生不同的音频滤镜   
包含内置音频滤镜和自定义音频滤镜  

# 1. 音频处理说明

## 1.1 内置音频滤镜
* v4.0 的音频滤镜在`com.ksyun.media.streamer.filter.audio`下面，参考[API接口速查](http://ksvc.github.io/KSYStreamer_Android/docs/reference/packages.html)  
* 当前仅提供了[AudioReverbFilter](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html)一种滤镜，该滤镜为音频提供混响效果
* 后续v4.0 将增加音频升降调滤镜  

### 1.1.1 设置方法
1. 创建[AudioReverbFilter](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html)实例  
2. 调用[AudioFilterMgt](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioFilterMgt.html)的接口`setFilter`将实例设置给SDK  

参考代码：
```java
AudioReverbFilter reverbFilter = new AudioReverbFilter();   
reverbFilter.setReverbLevel(AudioReverbFilter.AUDIO_REVERB_LEVEL_1);
mStreamer.getAudioFilterMgt().setFilter(reverbFilter); 
```
混响预设效果：

|        常量名    	 |       说明      |
|:------------------:|:---------------:|
|[AUDIO_REVERB_LEVEL_1](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_1)|录音棚|
|[AUDIO_REVERB_LEVEL_2](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_3)| KTV |
|[AUDIO_REVERB_LEVEL_3](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_3)|小舞台|
|[AUDIO_REVERB_LEVEL_4](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_4)|演唱会|

## 1.2 自定义音频滤镜
SDK提供基类 [AudioFilterBase](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioFilterBase.html) 供开发者自定义音频滤镜  
### 1.2.1 设置方法
1. 继承 [AudioFilterBase](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioFilterBase.html) 来创建和实现自己的音频滤镜类，例如Demo中的 `DemoAudioFilter` 类  
2. 调用接口调用 [AudioFilterMgt](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioFilterMgt.html) 的接口setFilter将实例设置给SDK  

参考代码：

```java
DemoAudioFilter demofilter = new DemoAudioFilter(); 
mStreamer.getAudioFilterMgt().setFilter(demofilter); 
```
## 1.3 设置多种音频滤镜
[AudioFilterMgt](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioFilterMgt.html)的接口setFilter的的多个重载，可以让开发者同时设置多个音频滤镜  

参考代码：
```` java
List<AudioFilterBase> filters = new LinkedList<>();                         
AudioReverbFilter reverbFilter = new AudioReverbFilter();                         
DemoAudioFilter demofilter = new DemoAudioFilter();                         
filters.add(reverbFilter);                         
filters.add(demofilter);                         
mStreamer.getAudioFilterMgt().setFilter(filters); 
````
> 注：AudioFilterMgt接口说明参考[API接口速查]([AudioFilterMgt](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioFilterMgt.html))  
所有音频滤镜的设置在推流过程中设置均可生效
