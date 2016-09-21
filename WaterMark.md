显示、隐藏图片水印时调用如下接口：  
```java
/**
 * 设置并显示logo水印
 *
 * @param path  logo图片文件的路径(支持本地sdcard路径，assets路径，不支持网络路径）
 * @param x     logo的显示位置，0-1之间，相对于视频
 * @param y     logo的显示位置，0-1之间，相对于视频
 * @param w     logo的显示宽度，0-1之间，相对于视频
 * @param h     logo的显示高度，0-1之间，相对于视频
 * @param alpha logo的透明度，0-1之间
 */
void showWaterMarkLogo(String path, float x, float y, float w, float h, float alpha);

/**
 * 隐藏logo水印
 */
void hideWaterMarkLogo();
```

显示、隐藏时间戳水印时调用如下接口：  
```java
/**
 * 在推流视频中显示时间水印
 *
 * @param x     时间戳的显示位置，0-1之间，相对于视频
 * @param y     时间戳的显示位置，0-1之间，相对于视频
 * @param w     时间戳的显示宽度，0-1之间，相对于视频，高度会自适应
 * @param color 时间戳的颜色
 * @param alpha 时间戳的显示透明度，0-1之间
 */
void showWaterMarkTime(float x, float y, float w, int color, float alpha);

/**
 * 隐藏推流视频中的时间水印
 */
void hideWaterMarkTime();
```

例如：  
```java
mStreamer.showWaterMarkLogo("/sdcard/test.png", 0.08f, 0.06f, 0.27f, 0.15f, 0.8f);
mStreamer.showWaterMarkTime(0.02f, 0.015f, 0.4f, Color.RED, 1.0f);
```