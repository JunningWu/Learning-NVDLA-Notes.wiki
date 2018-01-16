# **目录**

0.[先验知识](https://github.com/wujunning2011/Learning-NVDLA-Notes/wiki/Learning-NVDLA-Notes-by-Junning#0-%E5%85%88%E9%AA%8C%E7%9F%A5%E8%AF%86)

1.[测试例介绍](https://github.com/wujunning2011/Learning-NVDLA-Notes/wiki/Learning-NVDLA-Notes-by-Junning#1-%E6%B5%8B%E8%AF%95%E4%BE%8B%E4%BB%8B%E7%BB%8D)

2.[总线接口](https://github.com/wujunning2011/Learning-NVDLA-Notes/wiki/Learning-NVDLA-Notes-by-Junning#2-%E6%80%BB%E7%BA%BF%E6%8E%A5%E5%8F%A3)

3.[配置信息](https://github.com/wujunning2011/Learning-NVDLA-Notes/wiki/Learning-NVDLA-Notes-by-Junning#3-%E9%85%8D%E7%BD%AE%E4%BF%A1%E6%81%AF)




![RoadMap of NVDLA](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/NVDLA%20RoadMap.png)

**RoadMap of NVDLA**

# 0 先验知识
如果你对神经网络不熟悉，或者初次接触神经网络，那么这篇教程会是一个很好的入门资料。

1.[深度学习初学者了解CNN卷积神经网络的黄金指南](https://www.toutiao.com/i6487345209884541454/)

2.[深度学习初学者了解CNN卷积神经网络的黄金指南（第二部分）](http://toutiao.com/item/6488432544835437069/)


# 1 测试例介绍

## 1.1 基本测试

### 1.1.1 sanity0

基本的寄存器读写，先写后读，比较写后读的结果是否一致。

### 1.1.2. sanity1

存储器传输，使用BDMA将数据从dbb复制到dbb，通过轮训寄存器来判断结束。

### 1.1.3. sanity2

与sanity1类似，换成使用中断方式判断结束。

### 1.1.4. sanity3

卷积测试。使用轮训寄存器判断结束，并比较输出存储器结果。

### 1.1.5. sanity3_cvsram

与sanity3类似，存储器换成cvsram通路。

## 1.2. 单功能测试
### 1.2.1. conv_8x8_fc_int16
完成一个卷积层（全连接层-fully-connected layer）的计算，数据类型为int16，输入特征为8x8x32，权值为16个8x8x32的向量，输出为16个int16的数值。具体可参见介绍CMAC的小节。

### 1.2.2. pdp_max_pooling_int16

### 1.2.3. sdp_relu_int16

## 1.3. 实例功能测试
### 1.3.1. googlenet_conv2_3x3_int16（30min）

### 1.3.2. cc_alexnet_conv5_relu5_int16_dtest_cvsram（156min）
完成AlexNet的卷积层/ReLU层的操作。输入为13x13x384，权值为256个3x3x384的向量。

## 1.3 测试格式
支持cpu寄存器读/写、mem读/写、mem加载（load）/转储（dump）、中断等待等7条命令。

CSB_MASTER从文件input.txn中读取指令（包括一系列寄存器、存储器访问指令），脚本文件synth_tb/inp_txn_to_hexdump.pl将input.txn转成类似于指令二进制码形式input.txn.raw以供CSB_MATER_SEQ读取并执行。

 ![input.txn](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/input.txn.png)

**一个input.txn的示例**
### 1.3.1. write_reg
write_reg \<misc:16\>\<addr:16\>\<data:32\>

将32位数据写入16位地址中。

Bit17:1-CSB MASTER等待wr_complete或者ERROR才发出下一条读写命令;0-不等待。

Bit16:1-write,0-read

### 1.3.2. read_reg
read_reg \<misc:16\>\<addr:16\>\<bitmask:32\>\<expectedData:32\>

从16位地址中读取32位数据，与期望值进行比较。轮训寄存器，轮训次数由+read_reg_poll_retries决定，默认50。


### 1.3.3. write_mem
write_mem \<addr:64\>\<bytemask:16\>\<wdata:128\>

将128位数据写入64位地址中，带16比特字节掩码。

### 1.3.4. read_mem
read_mem \<addr:64\>\<bitmask:128\>\<expectedData: 128\>

与read_reg类似，轮询方式读写。

### 1.3.5. load_mem/dump_mem
load_mem \<addr:64\>\<num_bytes:32\>\<string\>

dump_mem \<addr:64\>\<num_bytes:32\>\<sting\>

分别使用Verilog的系统调用进程$readmemh()和$writememh()完成数据直接从文件中读取或者写入。提升仿真速度。

### 1.3.6. wait
四种中断方式，wait high/low/posedge/negedge dla_intr

## 1.4. 结束
还有一些其他的测试参数，可以参考nvdla.org/integration_guide.html。

# 2. 总线接口
NVDLA的顶层接口包括控制总线，数据总线以及时钟复位和中断信号，比较简洁。控制总线CSB遵循简单地握手协议，而数据总线则采用简化版的AXI4.0协议。
## 2.1. Configuration Space Bus
控制总线CSB，即Configuration Space Bus，主要包括请求通道，读数据通道和写响应通道，包括12组信号线，具体信号线个数与所选择的AXI总线位宽有关。

![CSB Signals](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/csb-signals.png)

请求通道，Request Channel，主要完成CSB Master对NVDLA的读写操作。其支持简单的valid/ready握手协议，地址位宽固定为16比特，数据位宽固定为32比特，且不支持burst操作，各个读写命令之间相互独立，不支持乱序完成和发射。

![Request Channel](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/request%20channel.png)

读数据通道，Read Data Channel，主要返回CSB  Master读请求命令的数据，valid为高时，数据有效。也不支持乱序响应。

![Read Data Channel](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/read%20data%20channel.png)

写响应通道，Write Response Channel，也遵循valid协议，针对no-posted模式，返回写响应信号，同时也不支持乱序响应。

![Write Response Channel](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/write%20response%20channel.png)

下图是一个简单的两写两读的时序图，第二个写操作为no-posted模式。

![Two-Read Two-Write](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/2read2write.png)

## 2.2. Data Bus
NVDLA的存储器接口比较简单，采用了简化版的AXI4.0协议，比如支持的burst类型仅为Incr类型，且burstsize也与数据位宽对齐，保持一致等。

![Data Bus](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/dbb-sramif.png)

同时为了隐藏配置NVDLA寄存器带来的延迟和增加的神经网络处理时间，NVDLA采用了ping-pong寄存器模式，在group0寄存器工作的同时，CSB Master可以配置下一层的group1寄存器。这里需要注意的是，为了简化硬件设计，NVDLA子模块间的工作时序以及启动的依赖关系，都是由软件负责，这也与TPU相类似。可见，仅流片NVDLA，是没有任何实际意义的。

![Dual Register](https://github.com/wujunning2011/Learning-NVDLA-Notes/blob/master/register.png)


# 3. 配置信息
NVDLA的硬件参数列表，用户可以通过合理设置在面积、功耗和性能之间取得最佳组合。

| 序号          | 名称           | 可选项         | 备注 | 
| ------------- |:-------------:|:-------------:| -----:|
|001|Data Type |	B/int4/int8/int16/int32/fp16/fp32/fp64	| 功能模块支持的数据类型|
|002|Input image memory formats	|Planar images/semi-planar images/other format	| | |
|003|Weight compression	| 
|004|Winograd convolution|		
|005|Batched convolution|
|006|Convolution buffer size|bank-num:2-32,bank-size:4KiB-8KiB|
|007|MAC array size|C:8-64;K:4-64	
|008|Second memory interface|SRAM接口
|009|Non-linear activation functions|非线性函数，LUT实现|
|010|Activation engine size|每拍输出个数1-16
|011|Bridge DMA engine|
|012|Data reshape engine|	
|013|Pooling engine size|1-4
|014|Pooling engine presence|
|015|Local response normalization engine presence|		
|016|Local response normalization engine size |	每拍输出1-4	
|017|Memory interface bit width	|
|018|Memory read latency tolerance|	

NVDLA的配置寄存器需要256KiB的MMIO地址空间。CSB接口的起始地址（在系统实现的时候需要加上基地址，此处为偏移地址）为0x0000_0000，每个子模块的配置寄存器地址4KiB对齐。其中，CBUF没有配置寄存器。

对于某些配置，可能不包括一些子模块，诸如SDP、PDP、CDP等，其配置寄存器的地址空间则处于保留状态，且不能访问。

|DLA Sub-unit|Start Address|End Address	| Size（KiB）|
|------------- |:-------------:|:-------------:| -----:|
|GLB|0x0000_0000|0x0000_0FFF|4|
|Reserved|0x0000_1000|0x0000_1FFF|4|
|MCIF|0x0000_2000|0x0000_2FFF|4|
|CVIF|0x0000_3000|0x0000_3FFF|4|
|BDMA|0x0000_4000|0x0000_4FFF|4|
|CDMA|0x0000_5000|0x0000_5FFF|4|
|CSC|0x0000_6000|0x0000_6FFF|4|
|CMAC_A|0x0000_7000|0x0000_7FFF|4|
|CMAC_B|0x0000_8000|0x0000_8FFF|4|
|CACC|0x0000_9000|0x0000_9FFF|4|
|SDP(RDMA)|0x0000_A000|0x0000_AFFF|4|
|SDP|0x0000_B000|0x0000_BFFF|4|
|PDP(RDMA)|0x0000_C000|0x0000_CFFF|4|
|PDP|0x0000_D000|0x0000_DFFF|4|
|CDP(RDMA)|0x0000_E000|0x0000_EFFF|4|
|CDP|0x0000_F000|0x0000_FFFF|4|
|RUBIK|0x0001_0000|0x0001_0FFF|4|
|Reserved|0x0001_1000|0x0003_FFFF|188|


## 3.1 CDMA配置寄存器



