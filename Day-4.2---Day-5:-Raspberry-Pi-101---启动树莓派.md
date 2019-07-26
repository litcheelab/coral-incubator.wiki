## 本节我们将讲解树莓派如何安装系统，这也是使用树莓派的第一步。

### 格式化内存卡

SD Formatter 4.0 软件 [下载地址](https://pan.baidu.com/s/1l54wL7f8TjQE1nll0bC4Qg)

将内存卡放入读卡器，插入电脑。

打开SD Formatter软件，选择内存卡，点击格式化。

![SD card Format](https://img-blog.csdnimg.cn/20181217161425261.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3poc2hoMTIz,size_16,color_FFFFFF,t_70)

一直确定，直到格式化成功。

注：这也是内存卡刻录镜像后，恢复内存卡原大小的方法。

### 启动树莓派

> 安装系统

* 使用` NOOBS `这个安装软件 - The Raspbian operating system via NOOBS
* 官方推荐 `Using the NOOBS software is the easiest way to install Raspbian on your SD card.`

下载 NOOBS：[官网下载](https://www.raspberrypi.org/downloads/)
![下载NOOBS2](https://projects-static.raspberrypi.org/projects/raspberry-pi-setting-up/e22d152dd4f5bee4e6c932d716bc74c6a2098b69/en/images/click-noobs.png)

* 然后，解压缩NOOBS文件到MicroSD卡
* 把MicroSD卡放入树莓派中
![MicroSD](https://projects-static.raspberrypi.org/projects/raspberry-pi-setting-up/e22d152dd4f5bee4e6c932d716bc74c6a2098b69/en/images/sd-card-holder.png)
* 如果有HDMI接口显示器的话，可以直接连接显示器鼠标，直接通电启动，不要忘记连接键盘鼠标。
![连接树莓派](https://camo.githubusercontent.com/9daaefe82dd5da54880a570f0a8a2b8fd0c3b501/687474703a2f2f7368756d65697061692e6e78657a2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031332f30392f32303139303431373137323530333633382e676966)

***
> 然后跟随系统提示，开始配置并完成树莓派的安装。
***

### 安装中文字库和输入法

树莓派默认是采用英文字库的，而且系统里没有预装中文字库，所以即使你在locale中改成中文，也不会显示中文，只会显示一堆方块。因此需要我们手动来安装中文字体。

安装中文：[链接文章](http://shumeipai.nxez.com/2016/03/13/how-to-make-raspberry-pi-display-chinese.html)

配置完成之后，输入命令

> sudo reboot

重启完成好就可以在VNC连接上去后使用中文显示和中文输入法了，切换中文输入法一样也是ctrl+space。

***