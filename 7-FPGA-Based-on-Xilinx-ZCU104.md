# 7. FPGA Based on Xilinx ZCU104

基于 Xilinx ZCU104开发板，开发一个智能监控摄像头的Demo，第一步基于ARM+DLA实现，最终基于RISCV+DLA实现。姑且成为RvdlaCAM。

## 7.1 Booting Linux Kernel

### 7.1.1 Booting with the **pre-built Linux images**

首先，我们先使用Xilinx发布的boot文件测试一下板子，且熟悉一下具体的流程。这里需要先准备好的设备或者软件如下：
* ZCU104开发板
* SD卡/读卡器
* Micro-USB线
* linux虚拟机或者机器，运行fdisk进行分区
* [2018.2-zcu104-release.tar.xz](https://www.xilinx.com/member/forms/download/xef.html?filename=2018.2-zcu104-release.tar.xz)
* PuTTY客户端[putty-64bit-0.70-installer.msi](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.70-installer.msi)

1. 制作SD卡启动盘。按照[How to format SD card for SD boot](http://www.wiki.xilinx.com/How%20to%20format%20SD%20card%20for%20SD%20boot)说明，对SD卡进行分区，boot分区+设备分区。分区之后，将下载并解压后的BOOT.BIN和image.ub文件拷入boot分区，**确保文件复制完备**。

2. 连接板子。通过Micro-USB将笔记本或者台式机与ZCU104开发板连接，电源线。







