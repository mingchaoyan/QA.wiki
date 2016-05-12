# UpdateDLL

## 原理
DLL 热更的基础是C＃对程序集反射的支持。Unity有[4个编译阶段](http://docs.unity3d.com/Manual/ScriptCompileOrderFolders.html)，产生以下4个程序集：

* Assembly-CSharp-Editor-firstpass
* Assembly-CSharp-firstpass
* Assembly-CSharp
* Assembly-CSharp-Editor

热更主要涉及两个程序集，`Aseembly-CSharp-firstpass`和`Assembly-CSharp`,在我们项目中可以简单认为分别是[Assets/Plugins下的代码和其余代码](http://docs.unity3d.com/Manual/SpecialFolders.html)。把需要做热更的脚本编译进`Assembly-CSharp`，然后在Plugins下的脚本中通过反射加载到`Assembly-CSharp`程序集的入口。

## 流程

## 注意