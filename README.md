# LibreVNA

![Build workflow status](https://github.com/jankae/LibreVNA/actions/workflows/Build.yml/badge.svg) ![Build workflow status](https://github.com/jankae/LibreVNA/actions/workflows/Test.yml/badge.svg) ![Build workflow status](https://github.com/jankae/LibreVNA/actions/workflows/HIL_Tests.yml/badge.svg)

![LibreVNA](Software/PC_Application/LibreVNA-GUI/resources/banner.png)

**100kHz to 6GHz VNA**

这是我[首次](https://www.github.com/jankae/VNA)尝试制作 VNA 的改进版本。

![](Documentation/Pictures/RevisionB6LTop.JPG)

## GUI 安装

### Windows

- 下载最新的 [Release](https://github.com/jankae/LibreVNA/releases)并解压 zip 文件

- 运行压缩包内附带的 LibreVNA-GUI.exe 程序

- 无需安装，也无需安装驱动程序，只需将解压后的文件夹移动到任意方便的位置即可

### Ubuntu
* 下载最新的 [Release](https://github.com/jankae/LibreVNA/releases) 并解压 zip 文件
* 安装所需的依赖库:
```console
sudo apt install libusb-1.0-0 libqt6widgets6 libqt6svg6 libqt6network6
```
* 安装 udev 规则（否则您将没有权限访问该 USB 设备）:
```console
wget https://raw.githubusercontent.com/jankae/LibreVNA/master/Software/PC_Application/51-vna.rules
sudo cp 51-vna.rules /etc/udev/rules.d
```
* 重启系统，或手动重新加载 udev 规则:
```console
sudo udevadm control --reload-rules
sudo udevadm trigger
```
* 现在您可以启动 GUI（图形用户界面）了:
```console
cd $UNPACKED_ZIP_FOLDER$
./LibreVNA-GUI
```

### MacOS
* 下载最新的 [Release](https://github.com/jankae/LibreVNA/releases)
  * 如果你使用的是 macOS 14 或更高版本，请下载文件名中带有  latest （最新版）字样的发布版。
  * 如果你使用的是 macOS 13.7 以上版本，请下载文件名中带有  13.7  字样的发布版。
* 解压 zip 文件，并将 LibreVNA-GUI.app 移动到你的  /Applications （应用程序）文件夹中。
* 启动 LibreVNA-GUI.app，并添加一条安全例外，允许 Mac 运行这个使用了"不受信任"签名密钥的应用。
* 再次启动该应用。

## 快速入门
* 您可以在此处找到已发布的 GUI 应用程序和[设备固件版本](https://github.com/jankae/LibreVNA/releases)
* 如果您想体验最新功能，可以在[此处](https://github.com/jankae/LibreVNA/actions)获取每次代码提交（commit）的编译版本（但请注意，部分功能可能尚不稳定或未完全实现）。如果在下载时遇到问题，请参阅本[指南](Documentation/DeveloperInfo/DownloadActionBuilds.md)。
* 此外，我们还提供了一份（尚不完整的）[用户手册](Documentation/UserManual/manual.pdf)。
* 如果您希望通过脚本控制 LibreVNA，请参阅 [SCPI 编程指南](Documentation/UserManual/ProgrammingGuide.pdf)。

另外，也请查阅常见问题解答[FAQ](Documentation/FAQ.md)。

如果您发现了 Bug 或有改进建议，请为此创建一个 Issue（问题反馈）。

如有常规问题或想参与讨论，加入[LibreVNA 讨论组](https://groups.io/g/LibreVNA-support/)可能是最好的选择。

### 初步规格说明书

目前部分[技术规格](Documentation/UserManual/specsheet.pdf)已经公布，但由于该项目仍在开发中，相关规格可能会有所变动。

此外，文档中还包含了一些初步的[实测示例](Documentation/Measurements/Measurements.md)。

## 它的工作原理是怎样的？

这块 PCB 其实仅仅是一个带有部分处理能力的射频前端。一旦数据通过 USB 传输到电脑，剩下的所有工作都由 PC 端的应用程序来处理。即使没有这块 PCB，你也可以先试用一下这款应用程序（虽然显然无法进行实际测量，但你可以导入提供的示例测量数据，从而对它的功能边界有个大致了解）。
### RF 路径:
![](Documentation/DeveloperInfo/RFBlockdiagram.svg)

- 主时钟源采用 Si5351C 芯片，为各个功能模块提供所需的所有时钟信号。它还兼作 25MHz 以下频率的激励源。其自身的参考时钟可以是 26MHz 晶振，也可以是外部的 10MHz 信号。

- 25MHz 以上频率的激励源由 MAX2871 芯片提供。其输出信号经过了轻微滤波，以减少谐波分量。

- 激励信号的功率可通过数字衰减器（RFSA3714）在约 -42 dBm 至 -10 dBm 之间进行调节。

- 信号经过放大器（TRF37A73）后被一分为二，其中较弱的一路被送入参考接收机。

- 信号的较强一路可被路由至任意一个测试端口。每条信号路径中都串联了两个射频开关，以实现端口间更高的隔离度。

- 该设计采用电阻式回波损耗电桥（Resistive return-loss-bridges）代替了定向耦合器（这种方案更容易实现超宽带宽）。

- 两个端口拥有完全独立的接收通道。这虽然增加了物料清单（BOM）的成本，但允许同时测量两个参数（如 S11 和 S21，或 S22 和 S12）。同时，这也避免了如果接收通道合并至单一混频器/ADC 时可能出现的隔离度问题。

- 每个接收通道均由两级下变频混频器组成。第一中频（1.IF）为 60MHz，第二中频（2.IF）为 250kHz。

- ADC 以 16位分辨率、800kHz 采样率对最终的中频信号进行采样。

### 数字电路部分:
![](Documentation/DeveloperInfo/DigitalBlockdiagram.svg)

* 核心元件是 Spartan6 FPGA。它负责与所有射频模块进行通信并对 ADC（模数转换器）进行采样。这使得测量频率的切换几乎是瞬时的，其速度仅受限于锁相环（PLLs）的稳定时间。

- 微控制器（MCU）负责在 FPGA 中配置扫描（sweep）参数，提取并预处理测量数据，然后通过 USB 接口将数据传出。

- Flash（闪存）中存储着 FPGA 的比特流（bitstream）。由于微控制器可以直接访问这块 Flash，因此无需使用 FPGA 相关的专用硬件工具（如 JTAG 编程器），所有固件均可通过 USB 进行更新。

### 电源部分:
![](Documentation/DeveloperInfo/PowerBlockdiagram.svg)

- 所有模块均由 USB 供电（也可选外接 5V 直流电源供电）。

- 几乎每个射频模块都配备了独立的本地稳压器，以防止噪声和信号通过电源线耦合，并避免其在整块 PCB 上传播。
