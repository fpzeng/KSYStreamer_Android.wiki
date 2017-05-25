音视频推流需要Android的录音权限和摄像头权限：
* **摄像头权限：**android.permission.CAMERA    
* **录音权限：**android.permission.RECORD_AUDIO 

没有权限时，SDK内部会上报相应的错误  

没有`录音权限`时，android版本不同，可能上报如下两个错误中的一种：  
KSY_STREAMER_AUDIO_RECORDER_ERROR_START_FAILED -2005  
KSY_STREAMER_AUDIO_RECORDER_ERROR_UNKNOWN  -2003

没有`摄像头权限`时，android版本不同，可能上报如下两个错误中的一种：  
KSY_STREAMER_CAMERA_ERROR_UNKNOWN －2001  
KSY_STREAMER_CAMERA_ERROR_START_FAILED -2002

出现CAMERA错误时，需要打开权限后，重新开启预览；  
出现AUDIO_RECORDER错误时，需要停止推流并开启权限后重试。

