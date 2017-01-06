## 音量调节

### 1 调节背景音乐本身输出的音量
若通过接口mStreamer.getAudioPlayerCapture().setEnableMediaPlayer(bool)设置为使用MediaPlayer播放背景音乐，则使用下面的接口设置音量 
```
mStreamer.getAudioPlayerCapture().getMediaPlayer().setVolume(float); 
```
否则，使用下面的接口设置音量：  
```
mStreamer.getAudioPlayerCapture().getBgmPlayer().setVolume(float);
```

### 2 mute背景音乐  
```` java
mStreamer.getAudioPlayerCapture().setMute(bool);
````

### 3 调节麦克风的音量  
麦克风的音量默认是1.0，可以通过下面的接口进行调节：
```` java
mStreamer.setVoiceVolume(1.5f);  
````

### 4 静音(所有音频)  
该设置对所有音频生效  
```` java
mStreamer.setMuteAudio(bool);  
````


