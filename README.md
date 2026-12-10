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

另外，也请查阅常见问题解答[FAQ](Documentation/FAQ.md）。

如果您发现了 Bug 或有改进建议，请为此创建一个 Issue（问题反馈）。

如有常规问题或想参与讨论，加入 [LibreVNA 讨论组](https://groups.io/g/LibreVNA-support/)可能是最好的选择。

### Preliminary specifications
Some [specifications](Documentation/UserManual/specsheet.pdf) are available but this project is still under development and the specifications might change.

There are also some initial [example measurements](Documentation/Measurements/Measurements.md).

## How does it work?
The PCB is really only the RF frontend with some processing power. Everything else is handled in the PC application once the data is transferred via USB. You can try out the application without the PCB (obviously no measurements are possible, but you can import provided example measurements and get an idea about what it can and can't do).
### RF path:
![](Documentation/DeveloperInfo/RFBlockdiagram.svg)

* The main clock source is an Si5351C, providing all the required clocks for the different blocks. It also serves as the stimulus source for frequencies below 25MHz. Its own reference clock is either a 26MHz crystal or an external 10MHz signal.
* The stimulus source for frequencies above 25MHz is a MAX2871. Its output signal is slightly filtered to reduce the amount of harmonics.
* The stimulus signal power can be adjusted between approximately -42 and -10dbm with a digital attenuator (RFSA3714).
* After the amplifier(TRF37A73) the signal is split and the weaker part of it fed into the reference receiver.
* The stronger part of the signal can be routed to either port. In each signal path, two RF switches are used in series to achieve higher isolation between the ports.
* Instead of directional couplers, resistive return-loss-bridges are used (easier to implement for wide bandwidth).
* Both ports have completely separated receive paths. This increases BOM cost but allows measuring two parameters at once (S11 and S21 or S22 and S12). It also avoids potential isolation issues that could arise if the receive paths would merge into a single mixer/ADC.
* Each receiver consists of two down-convert mixers. The 1.IF sits at 60MHz, the 2.IF 250kHz.
* The ADCs are sampling the final IF with 16bit@800kHz.

### Digital section:
![](Documentation/DeveloperInfo/DigitalBlockdiagram.svg)

* The central element is the Spartan6 FPGA. It handles all communication with the RF blocks and samples the ADCs. This allows for nearly instant switching of the measurement frequency, only limited by the settling time of the PLLs.
* The microcontroller handles the setup of the sweep in the FPGA, extracts and preprocesses the measurements and passes them on through USB.
* The flash contains the FPGA bitstream. Because the microcontroller has access to the flash, no FPGA-related hardware tools (such as JTAG programmers) are needed, everything can be updated via USB.

### Power supply:
![](Documentation/DeveloperInfo/PowerBlockdiagram.svg)

* Everything is powered from USB (or optionally by external 5V DC)
* Almost every RF block has its own local regulater, preventing noise and signals coupling into the supply lines from propagating across the whole PCB
