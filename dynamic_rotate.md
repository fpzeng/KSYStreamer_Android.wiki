= 动态横竖屏(分辨率)支持

从v4.1.2版本开始Android推流端支持推流过程中改变推流分辨率，以及改变推流的横竖屏模式。

具体可参照demo中的处理。

== 横竖屏切换

推流过程中可以根据推流端的手机方向来动态调整推流方向。

.推流过程中切换横竖屏
[source, java]
----
// 根据Activity的方向（0, 90, 180, 270），设置推流旋转方向
mStreamer.setRotateDegrees(rotation);
----

== 动态分辨率切换

可以在推流过程中动态降低或升高推流分辨率。

.推流过程中改变分辨率

[source, java]
----
// 动态设置分辨率
mStreamer.setTargetResolution(mTargetWidth, mTargetHeight);
----
