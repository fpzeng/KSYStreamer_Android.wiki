对于Camera，SDK提供触摸对焦和变焦功能  
当然设备需要支持`FLASH_MODE_AUTO`和`KEY_ZOOM_SUPPORTED`  


## 1. 说明
提供以下三个类来使用对焦和变焦功能：  
[CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)：处理Camera的glsurfaceView的touch事件，提供对焦及变焦的支持  
[ICameraHintView](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/ICameraHintView.html)：显示变焦比例及焦点范围的view的接口类，您可以实现该接口类，自定义变焦显示view，也可以使用下面的类  
CameraHintView：实现了ICameraHintView

### 1.1 触摸对焦功能  
可以通过单指触摸预览区实现针对该区域的对焦和测光。

> 注意：绝大部分手机是不支持前置摄像头的手动对焦的。

使用方法：  
1. 创建 [CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)实例，并且为该实例设置[CameraCapture](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/CameraCapture.html)，主要用来获取和设置Camera的参数  
2. 设置GLSurfaceView或TextureView的touch事件为[CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)，此类拦截了GlSurfaceView的onTouch事件  
3. UI的xml中添加CameraHintView，并调用[CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)的接口setCameraHintView，将实例设置给CameraHintView  
4. 调用[CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)接口setEnableTouchFocus打开触摸对焦功能（该接口在推流过程中实时生效）

### 1.2 变焦功能  
可以通过双指缩放手势来拉近、拉远摄像头预览区。  
使用方法：  
1. 创建 [CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)实例，并调用接口setCameraCapture为该实例设置[CameraCapture](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/CameraCapture.html)，主要用来获取和设置Camera的参数  
2. 设置GlSurfaceView的touch事件为[CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)，此类拦截了GlSurfaceView的onTouch事件  
3. UI的xml中添加CameraHintView，并调用[CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)的接口setCameraHintView，将实例设置给CameraHintView  
4. 调用[CameraTouchHelper](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)接口setEnableZoom打开变焦功能（该接口在推流过程中实时生效）

### 1.3 参考代码：  
```` java
CameraTouchHelper cameraTouchHelper = new CameraTouchHelper();
cameraTouchHelper.setCameraCapture(mStreamer.getCameraCapture());
mCameraPreviewView.setOnTouchListener(cameraTouchHelper);
// set CameraHintView to show focus rect and zoom ratio
 cameraTouchHelper.setCameraHintView(mCameraHintView);
cameraTouchHelper.setEnableZoom(true);
cameraTouchHelper.setEnableTouchFocus(true);
````
> 注：CameraTouchHelper中还提供了其它接口用于控制对焦和变焦的参数（比如手动对焦区域的大小，手动对焦后多久恢复到持续对焦模式下等等），接口详细说明参考[API接口速查](http://ksvc.github.io/KSYStreamer_Android/docs/reference/com/ksyun/media/streamer/capture/camera/CameraTouchHelper.html)

## 2. 自定义camera 参数
SDK提供的CameraTouchHelper，是一种实现示例。开发者需要更进一步的操纵camera，请自行操作Camera的相关参数即可。
请参考 [wiki](camera_customize)
