* 适配竖屏，标准1280:720
* 因为使用UGUI，所以适配就简单在Canvas的Canvas Scaler组件上设定 
```
UI Scale Mode: Scale With Screen Size
Referrnce Resolution: 720*1280
Screen Match Mode: Match Width or Height
Match:W:H 0:1
Reference Pixels Per Unit 100
```
* 各个UI元素使用锚点保持在缩放情况下，和父节点相对位置保持不变 