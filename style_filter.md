特效滤镜  

特效滤镜需要使用demo中assets目录下的资源文件，使用方法如下：

````java
// 创建风格滤镜
ImgBeautySpecialEffectsFilter effectsFilter = new ImgBeautySpecialEffectsFilter(
    mStreamer.getGLRender(), 
    CameraActivity.this, 
    ImgBeautySpecialEffectsFilter.KSY_SPECIAL_EFFECT_BLUE);
// 设置风格滤镜
mStreamer.getImgTexFilterMgt().setFilter(effectsFilter);
````

支持的特效滤镜及其所依赖的资源文件：

|常量索引|名称及效果|资源依赖|
|:----:|:------:|:-----:|
|KSY_SPECIAL_EFFECT_FRESHY|小清新|1_freshy.png|
|KSY_SPECIAL_EFFECT_BEAUTY|青春靓丽|2_beauty.png|
|KSY_SPECIAL_EFFECT_SWEETY|甜美可人|3_sweety.png|
|KSY_SPECIAL_EFFECT_SEPIA|怀旧|4_sepia.png|
|KSY_SPECIAL_EFFECT_BLUE|蓝调|5_blue.png|
|KSY_SPECIAL_EFFECT_NOSTALGIA|老照片|6_nostalgia.png|
|KSY_SPECIAL_EFFECT_SAKURA | 樱花 |7_sakura.png |
|KSY_SPECIAL_EFFECT_SAKURA_NIGHT | 樱花（光线较暗） |8_sakura_night.png | 
|KSY_SPECIAL_EFFECT_RUDDY_NIGHT | 红润（光线较暗） |9_ruddy_night.png | 
|KSY_SPECIAL_EFFECT_SUNSHINE_NIGHT | 阳光（光线较暗） |10_sunshine_night.png | 
|KSY_SPECIAL_EFFECT_RUDDY | 红润 |11_ruddy.png | 
|KSY_SPECIAL_EFFECT_SUSHINE | 阳光 |12_sunshine.png | 
|KSY_SPECIAL_EFFECT_NATURE | 自然 |13_nature.png | 