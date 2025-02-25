### 原因
开发时因为控制压缩包大小，把Qt库瘦身了，所以可能在各种情况弹出奇怪的报错弹窗

> 仅windows用绿色包才会有这类问题

### 解决手段❗️

1. 在 readme 拉到最下看企鹅群号进去，看群文件，下载 `PyQt5.7z` (2024-12-08 77.4MB)，解压  
2. 根据下面群友样例针对性搞搞（体积小点）  
3. 没相同样例啊岂可修！直接覆盖！ 把解压后的文件覆盖到 `site-packages\PyQt5`，然后开程序看看  
4. 全覆盖还是不行时~~开喷开发者~~，尝试在解压目录使用cmd运行`./CGS.bat`，然后截图错误信息发群里反馈

### 群友提供的样例
> 以下将群里下的包解压后的目录称为`PyQt5_from_folder`
1. 将`PyQt5_from_folder\Qt5\bin`里的 `libEGL.dll` `libGLESv2.dll` `d3dcompiler_47.dll`  复制到 `site-packages\PyQt5\Qt5\bin`  

![26d8cdbd1962f2458906a31574ecdd0c](https://github.com/user-attachments/assets/036b079e-9060-414c-a808-d3093ee69038)
