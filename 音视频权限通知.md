音视频推流需要Android的录音权限和摄像头权限：
* **摄像头权限：**android.permission.CAMERA    
* **录音权限：**android.permission.RECORD_AUDIO 

没有权限时，SDK内部会上报相应的错误
v3.x和v4.x在处理上有点区别  

# v4.x
没有`录音权限`时，android版本不同，可能上报如下两个错误中的一种：  
KSY_STREAMER_AUDIO_RECORDER_ERROR_START_FAILED -2005
KSY_STREAMER_AUDIO_RECORDER_ERROR_UNKNOWN  -2003

没有`摄像头权限`时，android版本不同，可能上报如下三个错误中的一种：  
KSY_STREAMER_CAMERA_ERROR_UNKNOWN －2001
KSY_STREAMER_CAMERA_ERROR_START_FAILED －2002  
KSY_STREAMER_CAMERA_ERROR_SERVER_DIED －2006

出现错误时，SDK内部不会停止推流，需要开发者主动停止推流，打开相应权限后再重新开始推流

# v3.x
没有`录音权限`时，可能上报如下错误：  
KSYVIDEO_AUDIO_START_FAILED -2003

没有`摄像头权限`时，android版本不同，可能上报如下三个错误中的一种：  
KSYVIDEO_OPEN_CAMERA_FAIL －2001
KSYVIDEO_CAMERA_PARAMS_ERROR －2002  

出现错误后，SDK内部会主动停止推流，开发住需要再打开相应权限后再重新开始推流

# 权限检查
建议开发者再推流开始前主动进行权限检查  

如果使用`onRequestPermissionsResult` ，Acitvity需要实现`ActivityCompat.OnRequestPermissionsResultCallback`接口  

参考代码如下：   
```` java
private void startCameraPreviewWithPermCheck() {
        int cameraPerm = ActivityCompat.checkSelfPermission(this, Manifest.permission.CAMERA);
        int audioPerm = ActivityCompat.checkSelfPermission(this, Manifest.permission.RECORD_AUDIO);
        if (cameraPerm != PackageManager.PERMISSION_GRANTED ||
                audioPerm != PackageManager.PERMISSION_GRANTED) {
            if (Build.VERSION.SDK_INT < Build.VERSION_CODES.M) {
                Log.e(TAG, "No CAMERA or AudioRecord permission, please check");
                Toast.makeText(this, "No CAMERA or AudioRecord permission, please check",
                        Toast.LENGTH_LONG).show();
            } else {
                String[] permissions = {Manifest.permission.CAMERA,
                        Manifest.permission.RECORD_AUDIO,
                        Manifest.permission.READ_EXTERNAL_STORAGE};
                ActivityCompat.requestPermissions(this, permissions,
                        PERMISSION_REQUEST_CAMERA_AUDIOREC);
            }
        } else {
            mStreamer.startCameraPreview();
        }
    }

@Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String permissions[],
                                           @NonNull int[] grantResults) {
        switch (requestCode) {
            case PERMISSION_REQUEST_CAMERA_AUDIOREC: {
                // If request is cancelled, the result arrays are empty.
                if (grantResults.length > 0
                        && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                    mStreamer.startCameraPreview();
                } else {
                    Log.e(TAG, "No CAMERA or AudioRecord permission");
                    Toast.makeText(this, "No CAMERA or AudioRecord permission",
                            Toast.LENGTH_LONG).show();
                }
                break;
            }
        }
    }
````
您也可以使用v4包的PermissionChecker.checkCallingOrSelfPermission  

参考代码如下：  
```` jave
  private boolean checkPermission() {
        try {
            int pRecordAudio = PermissionChecker.checkCallingOrSelfPermission(this, "android.permission.RECORD_AUDIO");
            int pCamera = PermissionChecker.checkCallingOrSelfPermission(this, "android.permission.CAMERA");

            if (pRecordAudio != PackageManager.PERMISSION_GRANTED) {
                Log.e(TAG, "do not have AudioRecord permission, please check");
                Toast.makeText(this, "do not have AudioRecord permission, please check", Toast.LENGTH_LONG).show();
                return false;
            }
            if (pCamera != PackageManager.PERMISSION_GRANTED) {
                Log.e(TAG, "do not have CAMERA permission, please check");
                Toast.makeText(this, "do not have CAMERA permission, please check", Toast.LENGTH_LONG).show();
                return false;
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return true;
    }
````