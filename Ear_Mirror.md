# 耳返  
耳返功能：在设备上插入耳机，能从耳机测听到麦克风采集的声音。

> 注：耳返建议用户在插上耳机后再开启，但是并不是不插耳机耳返功能就无效，不插耳机打开耳返时听到的耳返音频会效果不佳(引起[自激](http://baike.baidu.com/link?url=opbdA9Z71NDJp3qGV5ABmMr7yfL8jD-L_ql8AfO8TfNQXqiZB8woF6xZxNClY1Na1b2DsoKy57EUpscTNtvHOJZfGG6w7idVeP2LqR3c9gu)) 

## 1. 耳返关联接口  
[setEnableAudioPreview](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setEnableAudioPreview(boolean))
> 注：SDK未监控耳机插拔状态，未将耳返和耳机插拔做任何关联，用户可以根据自己的实际需求处理 

### 1.1 开启耳返  
```` java
mStreamer.setEnableAudioPreview(true);
````
### 1.2 关闭耳返 
```` java
mStreamer.setEnableAudioPreview(false);
````

## 2. 耳返和背景音乐的关系  
混音功能即将所有音频经过mixer以后生成一路音频  
默认开启耳返后，会将背景音乐mute，若不开启背景音乐的混音，打开背景音乐，耳返时是听不到背景音乐的，用户需要手动设置  
开启耳返的情况下说，耳返听到的声音效果跟推流出去后播放端听到的效果完全一致， 不开启背景音乐混音，打开耳返的情况下推流端也就听不到背景音乐

[setEnableAudioMix](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/kit/KSYStreamer.html#setEnableAudioMix(boolean))  
### 2.1 开启背景音乐的混音  
```` java
mStreamer.setEnableAudioMix(true);
````

### 2.2 关闭背景音乐的混音  
```` java
mStreamer.setEnableAudioMix(false);
````