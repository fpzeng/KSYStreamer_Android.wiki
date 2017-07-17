## 音频降噪

降噪功能，主要是针对主播端环境噪音较大或者设备内部电噪声较明显时，影响采集到声音的纯净度以及影响观众听觉体验的问题。

### 1 开启或关闭降噪功能
SDK中默认关闭降噪功能，如果需要此功能请调用下面接口打开，打开降噪功能后环境噪音及其他噪音会有很大程度的降低。
```java
mStreamer.setEnableAudioNS(boolean);
```
### 2 设置降噪等级
打开降噪功能后可调用下面接口设置降噪的等级，具体降噪等级结合要求进行设置。降噪等级范围:AUDIO_NS_LEVEL_0 ～ AUDIO_NS_LEVEL_3，AUDIO_NS_LEVEL_3为最高降噪等级，降噪效果会随等级提高而提高，但噪音消除的同时音量也会略有降低，默认设置等级为AUDIO_NS_LEVEL_1。

```java
//示例代码
mStreamer.setAudioNSLevel(StreamerConstants.AUDIO_NS_LEVEL_0);
```