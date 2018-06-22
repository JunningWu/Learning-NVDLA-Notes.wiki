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

![Board USB](https://github.com/JunningWu/Learning-NVDLA-Notes/blob/master/ZCU104/Board-usb-power.jpg)

3.对串口进行配置。并启动串口调试程序，这里使用的是PuTTY，也可以使用其他工具。

![COM Setup](https://github.com/JunningWu/Learning-NVDLA-Notes/blob/master/ZCU104/COM-setup.png)

接通电源以后，应该可以通过终端看到如下的booting信息（**有略节**）：

```
84510356 bytes read in 5614 ms (14.4 MiB/s)
## Loading kernel from FIT Image at 10000000 ...
   Using 'conf@system-top.dtb' configuration
   Trying 'kernel@1' kernel subimage
     Description:  Linux kernel
     Type:         Kernel Image
     Compression:  gzip compressed
     Data Start:   0x10000108
     Data Size:    6960378 Bytes = 6.6 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: 0x00080000
     Entry Point:  0x00080000
     Hash algo:    sha1
     Hash value:   d1fff2b0bd2a7e08ca118b5d8471e5a4cce9d488
   Verifying Hash Integrity ... sha1+ OK
## Loading ramdisk from FIT Image at 10000000 ...
   Using 'conf@system-top.dtb' configuration
   Trying 'ramdisk@1' ramdisk subimage
     Description:  petalinux-user-image
     Type:         RAMDisk Image
     Compression:  gzip compressed
     Data Start:   0x106ac8c4
     Data Size:    77510718 Bytes = 73.9 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: unavailable
     Entry Point:  unavailable
     Hash algo:    sha1
     Hash value:   e61bf4564b78dc6aa6d6edef8fb5bf693542dee7
   Verifying Hash Integrity ... sha1+ OK
## Loading fdt from FIT Image at 10000000 ...
   Using 'conf@system-top.dtb' configuration
   Trying 'fdt@system-top.dtb' fdt subimage
     Description:  Flattened Device Tree blob
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x106a3708
     Data Size:    37110 Bytes = 36.2 KiB
     Architecture: AArch64
     Hash algo:    sha1
     Hash value:   987e376db6912a65b0115cf38fecafdf02bb1643
   Verifying Hash Integrity ... sha1+ OK
   Booting using the fdt blob at 0x106a3708
   Uncompressing Kernel Image ... OK
   Loading Ramdisk to 03614000, end 07fff83e ... OK
   Loading Device Tree to 0000000003607000, end 00000000036130f5 ... OK

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 4.14.0-xilinx-v2018.2 (oe-user@oe-host) (gcc versio                                                                                                             n 7.2.0 (GCC)) #1 SMP Fri Jun 15 04:52:59 MDT 2018
[    0.000000] Boot CPU: AArch64 Processor [410fd034]
[    0.000000] Machine model: ZynqMP ZCU104 RevC
[    0.000000] earlycon: cdns0 at MMIO 0x00000000ff000000 (options '115200n8')

。。。。。。


Fingerprint: md5 61:68:b4:a0:34:f0:2f:59:b9:b5:ef:95:1d:6e:ea:d0
dropbear.
Starting syslogd/klogd: done
Starting tcf-agent: OK

PetaLinux 2018.2 xilinx-zcu104-2018_2 /dev/ttyPS0

xilinx-zcu104-2018_2 login:
```

4. 使用默认的用户名root和密码root登陆之后，执行uname -a，可以查看系统信息。

![Loged In](https://github.com/JunningWu/Learning-NVDLA-Notes/blob/master/ZCU104/loged_in.png)

5. 按照惯例，Hello World。通过交叉编译器，编译一个简单的hello world程序，打印“Hello World for HAI-1.0”，编译之后将可执行文件a.out拷贝到SD卡，boot分区或者root分区。在终端将sd卡mount到/mnt目录下，直接执行就可以看到输出结果。

![Hello World](https://github.com/JunningWu/Learning-NVDLA-Notes/blob/master/ZCU104/hello_world.png)



