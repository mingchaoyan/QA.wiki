# UpdateDLL

## 原理

### 程序集和反射
DLL 热更的基础是C＃对程序集反射的支持。Unity有[4个编译阶段](http://docs.unity3d.com/Manual/ScriptCompileOrderFolders.html)，产生以下4个程序集：

* Assembly-CSharp-Editor-firstpass
* Assembly-CSharp-firstpass
* Assembly-CSharp
* Assembly-CSharp-Editor

热更主要涉及两个程序集，`Aseembly-CSharp-firstpass`和`Assembly-CSharp`,在我们项目中可以简单认为分别是[Assets/Plugins下的代码和其余代码](http://docs.unity3d.com/Manual/SpecialFolders.html)。把需要做热更的脚本编译进`Assembly-CSharp`，然后在Plugins下的脚本中通过反射加载到`Assembly-CSharp`程序集的入口。

### 本地资源
虽然Unity提供WWW.LoadFromCacheOrDownload 这样的API，但是由于这个操作对程序员透明且还有[另外因素](http://www.xuanyusong.com/archives/2405)，我们采用自己管理资源版本。
Unity支持从将资源文件[分离到本地](http://docs.unity3d.com/Manual/StreamingAssets.html)，因此我们在安装完游戏，首次登录之后把资源文件分离在本地，然后比对更新本地资源，达到热更的目的。

## 流程
```
                                     
                  /------------\                                                                                               
                 X 检测资源分离 X-----+                                                                                            
                  \-----|------/      |                                                                                        
                        |             |                                                                                        
                 未分离 |             |                                                                                        
                        |             |  已分离                                                                                      
                        v             |                                                                                        
                    +--------+        |                                                                                        
                    |资源分离|        |                                                                                            
                    +---|----+        |                                                                                        
                        |             |                                                                                        
                        |-------------+                                                                                        
                        v                                                                                                     
                    /--------\                                                                                                 
                   X 版本检测 X-------+                                                                                          
                    \---+----/        |                                                                                        
                        |             |                                                                                        
                有更新  |             |                                                                                        
                        |             |                                                                                        
                        v             | 未更新                                                                                       
                    +-----------+     |                                                                                        
                    |下载新资源 |     |                                                                                             
                    +----+------+     |                                                                                        
                         |            |                                                                                        
                         |            |                                                                                        
                         +------------+                                                                                        
                         v                                                                                                     
                    +------------+                                                                                             
                    | 加载程序集 |                                                                                                  
                    +------------+                                                                                             
                                                                                                                               
 ```                                                                                                                             

## 注意
* 因为脚本需要热更新，所以Prefab上不能挂脚本，需要动态通过AddComponet添加。
* iOS 不支持
