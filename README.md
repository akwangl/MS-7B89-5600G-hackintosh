# macOS on MS-7B89-5600G

![配置信息.png](images/配置信息.png)

## 配置

Type | Spec
:---------|:---------
Model Name | 台式机
CPU | AMD Ryzen 5 5600G
RAM | 32 GB 3200 MHz DDR4
Wi-Fi | Intel® Wi-Fi 6 AX210
Audio | Realtek ALC892
麦克风 | hp 头戴式（G8 USB Audio）

## 安装时需要关闭的驱动

驱动 | 
:---------|
AirportItlwm |
IntelBluetoothFirmware |
IntelBluetoothInjector | 
IntelBTPatcher | 
BlueToolFixup | 
~~NootedRed~~ | 

> 当系统完全安装完毕时（系统激活完毕）将以上关闭驱动再次打开，如果你是5800H只需要修改AMD内核补丁即可。当前`OpenCore 1.0.5`

## 开启半硬解

驱动 | 
:---------| 
BFixup | 
NootedRed（原版） | 

> 顺序上请注意BFixup需要在NootedRed之前

首次启动先使用终端关闭硬件加速，设置好opengl再开启硬件加速
```shell
# 关闭硬件加速
/Applications/Google\ Chrome.app --args --disable-gpu
```

用chrome浏览器打开`chrome://flags/`
![chrome开启OpenGl](images/chrome开启OpenGl.png)


## 使用RyzenAdj 解锁功耗墙

驱动 | 
:---------| 
DirectHW | 

1. boot-args 添加 `debug=0x144`参数
2. 使用`resource`目录的脚本和二进制文件（ryzenadj）
3. 关闭SIP
4. 使用mac os 自带的`自动操作`应用来设置开机自启（改改脚本的路径就行）
   
> `password.txt`文件是用来存放root密码，再设置功耗墙时请查阅CPU TDP
> 相对于使用`AMDRyzenCPUPowerManagement`性能提升显著

## 虚拟化问题
目前仅只有Ventura（mac os 13.x）运行VirtualBox需要sudo。我只是用来安装Debian然后在里面安装docker完成项目的编译打包工作（内存只需要分配300MB），当然如果你有更复杂的操作可以考虑买一块RK3399开发版来满足你的需求，这两者目前我都有使用。

## 睡眠正常
经过半个月测试，睡眠唤醒正常。BIOS需要设置唤醒热键
```text
~ log show --last 14d | grep "Wake reason"
2025-09-09 11:32:34.898434+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 11:32:34.898436+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 13:49:11.910523+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 13:49:11.910524+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 15:17:16.035586+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 15:17:16.035587+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 15:46:20.191642+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 15:46:20.191643+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 17:44:28.004095+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 17:44:28.004096+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 18:05:51.216259+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-09 18:05:51.216260+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 08:37:45.637222+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 08:37:45.637224+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 10:02:05.370408+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 10:02:05.370409+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 10:23:39.498400+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 10:23:39.498401+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 10:34:33.270971+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 10:34:33.270972+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 11:46:48.438794+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 11:46:48.438795+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 13:38:39.318581+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 13:38:39.318582+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 14:26:06.409811+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 14:26:06.409812+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 18:12:43.652861+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-10 18:12:43.652862+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-11 12:15:25.200820+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-11 12:15:25.200821+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-11 15:47:48.268730+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-11 15:47:48.268731+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-11 18:03:43.583220+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-11 18:03:43.583221+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 10:59:08.250352+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 10:59:08.250353+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 11:32:54.261534+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 11:32:54.261535+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 14:23:13.537331+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 14:23:13.537332+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 15:06:17.374003+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 15:06:17.374004+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 15:56:12.658506+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 15:56:12.658507+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 18:07:51.790989+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-12 18:07:51.790990+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-15 08:27:09.406776+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
2025-09-15 08:27:09.406777+0800 0x77       Default     0x0                  0      0    kernel: (AppleACPIPlatform) AppleACPIPlatformPower Wake reason: GPP0 GPP1 GPP2 GPP5
```

### 查看睡眠唤醒
```text
log show --last 20m | grep "Wake reason"
```
## 内置麦克风
1. Set csr-active-config to 01000000.
2. [Download](https://github.com/qhuyduong/AMDMicrophone/releases/latest) the kext from Github Actions.
3. Copy it to /Library/Extensions/.

```shell
sudo cp -r AMDMicrophone.kext /Library/Extensions/
```

![BetterDisplay](images/内置麦克风.jpg)
