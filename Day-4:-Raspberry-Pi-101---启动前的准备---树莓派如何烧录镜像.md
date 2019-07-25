### 本节我们将讲解树莓派如何烧录镜像，这也是使用树莓派的第一步。

首先需要**安装Raspbian** - 树莓派的官方系统 [Raspbian系统下载](https://www.raspberrypi.org/downloads/raspbian/)

这里有三种版本的镜像：

1.带图形桌面和推荐软件：Raspbian Stretch with desktop and recommended software

2.带图形桌面：Raspbian Stretch with desktop

3.最简版：Raspbian Stretch Lite

大家可以根据需要选择相应的版本，这里我们先选择第二种。

### 格式化内存卡

SD Formatter 4.0 软件 [下载地址](https://pan.baidu.com/s/1l54wL7f8TjQE1nll0bC4Qg)

将内存卡放入读卡器，插入电脑。

打开SD Formatter软件，选择内存卡，点击格式化。

![SD card Format](https://img-blog.csdnimg.cn/20181217161425261.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3poc2hoMTIz,size_16,color_FFFFFF,t_70)

一直确定，直到格式化成功。

注：这也是内存卡刻录镜像后，恢复内存卡原大小的方法。

### 烧录镜像到内存卡

Win32DiskImager软件：[下载地址](https://pan.baidu.com/s/1Qt8km7Rdyqbk-uQp8AhSWg)

打开Win32DiskImager软件，Image File处选择刚刚下载的img格式镜像文件，并且Device处选择内存卡的盘符，点击write开始烧录。

![开始烧录](https://img-blog.csdnimg.cn/20181217162150785.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3poc2hoMTIz,size_16,color_FFFFFF,t_70)

在烧录完成后，如果系统提示格式化内存卡，点击取消，**不要进行格式化**。直接桌面右下角弹出内存卡。

### 启动树莓派

如果你有HDMI接口显示器的话，可以把内存卡直接插到树莓派上，连接显示器鼠标，直接通电启动。

***
接下来继续下一节课程：[启动树莓派](https://github.com/litcheelab/coral-incubator/wiki/Day-4%EF%BC%9ARaspberry-Pi-101---%E4%BA%86%E8%A7%A3%E6%A0%91%E8%8E%93%E6%B4%BE%E5%92%8C%E5%90%AF%E5%8A%A8)
***