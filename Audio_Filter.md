SDK提供对原始的音频数据进行处理，来产生不同的音频滤镜   
包含内置音频滤镜和自定义音频滤镜  
自定义滤镜的方法v3.x和v4.x存在区别  
> 注：  
v3.x代表版本号为3.x.x的推流SDK  
v4.x代表版本号为4.x.x的推流SDK

# 1. v4.0 音频处理说明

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
v4.0混响效果，值越大，混响效果越明显

|        常量名    	 |       value      |
|:------------------:|:---------------:|
|[AUDIO_REVERB_LEVEL_1](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_1)|1|
|[AUDIO_REVERB_LEVEL_2](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_3)|2|
|[AUDIO_REVERB_LEVEL_3](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_3)|3|
|[AUDIO_REVERB_LEVEL_4](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_4)|4|
|[AUDIO_REVERB_LEVEL_5](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/filter/audio/AudioReverbFilter.html#AUDIO_REVERB_LEVEL_5)|5|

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
v4.0.0 版本暂时不支持音频升降调功能，v4.0.1 将会实装该功能，v3.x支持该功能

# 2. v3.x 音频处理说明  
## 2.1 内置音频滤镜  
v3.x提供了两种内置音频滤镜，美声和音频升降调，分别通过以下方法开启
* 开启美声：KSYStreamer的接口setEnableReverb  
* * 美声类型选择：KSYStreamer的接口setReverbLevel
* 开启音频升降调：KSYStreamer的接口setEnableAudioEffect
* * 音频升降调参数设置：KSYStreamer的接口setTempo,setPitch,setSpeed

参考代码如下：
```` java
//开启音频升降调
mStreamer.setEnableAudioEffect(true);
mStreamer.setPitch(-0.318f);
mStreamer.setSpeed(1 / 0.7f);
mStreamer.setTempo(0.7f);

//开启音频美声
mStreamer.setEnableReverb(true);
mStreamer.setReverbLevel(4);  //值范围1～5，值越大，混响效果越明显
````

## 2.2 自定义音频滤镜
v3.x可以通过回调OnAudioRawData来处理原始的音频数据，增加音频滤镜，详细参考[自定义音频数据](https://github.com/ksvc/KSYStreamer_Android/wiki/Audio_Frame)