---
title: "iOS 设备群控"
---
XCTest、WebDriverAgent、云手机、模拟HID、模拟点击、自动化
<!--more-->

群控是指可以通过一台电脑上集中控制许多台设备，Android群控中设备有可能是虚拟出来的主板机，但在iOS群控中设备都是真机设备，另外云手机也是基于群控的技术，相当于将设备出租给其他人使用。

![iOS 群控概览]({{ '/assets/images/ios_farm_overview.webp' | relative_url }}){: .group-control-img}

iOS群控从实现上可分为：

- 免越狱版本
  
  有纯软件方案(XCTest)和硬件方案(模拟HID)两种，相比越狱版本支持的iOS系统范围更广。

- 越狱版本
  
  要求设备能够越狱，目前仅部分低版本iOS系统和设备可以越狱，但优势是越狱设备可以进行改机来规避风控。

## 0x1 免越狱方案

### 0x1_1 XCTest(**WebDriverAgent**)

XCTest是Apple官方提供的自动化测试框架，主要用于对App进行单元测试、UI自动化测试，XCTest底层调用系统特权进程testmanagerd，拥有查询其他进程无障碍UI树、触发触控事件、屏幕截图等能力。

原生的XCTest只能提前写死固定的测试代码，WebDriverAgent将XCTest的设备控制能力封装成接口暴露出来，使得能够通过接口调用来控制设备，接口为WebDriver协议，与网页端Selenium相同的标准协议，目前很多利用AI来操控iPhone的项目都是在WebDriverAgent的基础上实现了一个mcp。

![WebDriverAgent 原理]({{ '/assets/images/ios_farm_wda.webp' | relative_url }}){: .group-control-img}

群控软件也可以利用XCTest的底层能力实现设备控制，XCTest默认不存在iOS系统中，所有基于XCTest的群控软件需要设备开启开发者模式，挂载开发者镜像。并且还要在设备上安装一个客户端，用于接收控制端操控指令以及推送设备实时画面。

获取设备实时画面通常也有两种实现方案：

1. 持续调用XCTest获取屏幕截图
2. 屏幕镜像：
   * AirPlay：系统自带的投屏功能，传输用 AirPlay 协议。
   * ReplayKit：系统把屏幕画面传给App，由App负责数据传输。

基于XCTest的iOS群控系统有：

[EasyClick](https://ieasyclick.net/iostjdocs/)

![EasyClick]({{ '/assets/images/ios_farm_easyclick.webp' | relative_url }}){: .group-control-img}

[鹰眼中控免越狱版](https://ent.mobileanjian.com/)

![鹰眼中控免越狱版]({{ '/assets/images/ios_farm_yingyan_unjailbroken.webp' | relative_url }}){: .group-control-img}

### 0x1_2 模拟HID设备

HID(Human Interface Device)是人机交互设备，鼠标、键盘、触控板等都是HID设备，前面提到的XCTest是纯软件方案，模拟HID设备是硬件方案，通过定制硬件模拟成鼠标和键盘，连接方式可以是USB或蓝牙，控制端将操控指令先发送给模拟HID设备，然后模拟HID设备在手机上生成真实的触控事件。

这种方式在系统层面完全合法，无需开启开发者模式，但是设备需要开启辅助触控(AssisiveTouch)，否则无法看到鼠标在哪，可以作为检测特征。

控制端获取设备画面通常使用屏幕镜像功能，投屏也可以作为该方案的一个检测特征。

在网上能找到基于模拟HID的群控有：

[iMouse XP](https://doc.some3c.com/iphone-farm-setup/imouse-xp-new-version)

![iMouse XP]({{ '/assets/images/ios_farm_imouse_xp.webp' | relative_url }}){: .group-control-img}

[iClick](https://iosclick.com/zh/)

![ios_farm_iclick]({{ '/assets/images/ios_farm_iclick.webp' | relative_url }}){: .group-control-img}



## 0x2 越狱方案

越狱设备上实现设备控制要简单很多，通常会注入代码都桌面进程SpringBoard，在桌面进程内使用dlsym动态解析私有IOHID函数，然后直接构造触控事件IOHIDEvent，例如自动化工具XXTouchNG构造触控事件代码：

[XXTouchNG: STHIDEventGenerator.m#L344-L357](https://github.com/XXTouchNG/XXTouchNG/blob/98a33aa68ee94c053ed2b613fdceb15ef5a82243/touch/hid/STHIDEventGenerator.m#L344-L357)

```c
IOHIDEventRef eventRef = IOHIDEventCreateDigitizerEvent(kCFAllocatorDefault, machTime,
               transducerTypeFromString(info[HIDEventInputType]),  // transducerType
               0,      // index
               0,      // identifier
               eventMask,  // event mask
               0,      // button event
               0,      // x
               0,      // y
               0,      // z
               0,      // presure
               0,      // twist
               isRange,  // range
               isTouching,  // touch
               kIOHIDEventOptionNone
);
```

关于实时画面采集，可以通过调用系统框架QuartzCore中的私有函数 `CARenderServerRenderDisplay` 将当前屏幕内容写入到共享内存IOSurface中，再将IOSurface推送到控制端。

越狱版iOS群控有：

[鹰眼中控越狱版](https://ent.mobileanjian.com/Manual/Index_2.html)

![鹰眼中控越狱版]({{ '/assets/images/ios_farm_yingyan_jailbroken.webp' | relative_url }}){: .group-control-img}

[AIR 云控](https://air.imastery.cn/)

![AIR云控]({{ '/assets/images/ios_farm_air.webp' | relative_url }}){: .group-control-img}

## 0x3 检测方案

### 0x3_1 触控事件

不论是哪种控制方式，其底层的触控事件和真人在屏幕上触发的触控事件在底层参数(UITouch/IOHIDEvent)上存在明显区别。

分别采集真人触控事件和7种不同群控软件/方案触发的触控事件，每次采集进行10次点击和10次滑动操作：

| 组 | 群控软件/方案 | 设备 |
| --- | --- | --- |
| 真人 | 无 | iPhone X / 16.7.16 |
| XCTest 群控 | EasyClick、鹰眼中控免越狱版 | iPhone X / 16.7.16 |
| 越狱群控 | XXTouch、air云控、鹰眼中控越狱版 | iPhone X / 16.7.16 |
| 模拟HID | 模拟成鼠标 | iPhone SE2 / 15.2.1 (采集自某iOS云手机) |
| 真实蓝牙鼠标 | 为了和模拟HID鼠标进行对比 | iPhone X / 16.7.16 |

原始采集数据下载：[ios-group-control-trace.zip]({{ '/assets/files/ios-group-control-trace.zip' | relative_url }}){: download="ios-group-control-trace.zip"}（包含上述 9 份 JSON 采集样本）。

以下是使用Cloude Opus 5.5对采集数据信息分析，给出的检测规则：

**L1：基于UITouch**

| 规则 | 判定 | 覆盖 |
| --- | --- | --- |
| `majorRadiusTolerance == 0`（连续 N 次） | 强 | 全部 |
| `majorRadius` 不是 tolerance 的整数倍，或超出 [1, 100]pt | 强 | 全部 |
| 抬起时 `maximumPossibleForce` 跳变，或 3D Touch 机型上为 0 | 强 | EasyClick、鹰眼免、外接鼠标 |
| 非抬起阶段 `force` 恒定且大于 0（真人在非 3D Touch 机型上 force=0） | 中 | EasyClick、air |
| 一次会话内的滑动 `predictedTouches(for:)` 全部为空 | 中 | 鹰眼免、鼠标、模拟HID |
| `coalescedTouches` 数量异常（≥8，或恒为 1） | 弱 | 鹰眼免、模拟HID |

**L2：基于IOHIDEvent**

| 规则 | 判定 | 覆盖 |
| --- | --- | --- |
| `generationCount` 恒为 0 / 不递增 | 强 | 全部 |
| 子事件 `accuracy == 0` | 强 | 全部 |
| quality = density = irregularity = 1.0 | 强 | XCTest + 3 个越狱工具 |
| 会话内 senderID 变化（XCTest 每个手势都换一个） | 强 | XCTest |
| senderID 和本机内置 digitizer 不一致（首次启动或高可信时学到的值）；BuiltIn=0 | 强 | 外接鼠标、模拟HID、air |
| 子事件 flags 带 0x40；eventMask 带 0x20000；抬起时缺 Range 位；移动时缺 Position 位 | 强 | 分别对应各工具 |
| 子事件 `isDisplayIntegrated=1`、`digitizerType != Finger` | 强 | air、模拟HID |
| AttributeData 长度和本机型基线不同；抬起时 `0x2d` 字段为 NaN/0（真人是 -inf） | 中 | XXTouch、鹰眼免、EasyClick |

**L3：基于行为轨迹**

- 点击时长分布：真人中位数 74–91ms，CV 0.13–0.16；EasyClick 恒为 58.3ms、外接鼠标恒为 103ms，CV 低于 0.05。点击时长小于 15ms 直接判异常（air 出现过 0.2ms）。
- 滑动结束方式：“停住再抬起”的比例，以及抬起前停顿是否超过 80ms。
- 滑动时长 / 速度曲线：真人短而快（≈200ms）、峰值速度靠前；工具慢而匀速。
- 轨迹直线度：最大偏离小于 0.5px 判为插值（EasyClick）。
- 瞬时速度上限：单步超过 5px/ms（鹰眼越狱 5ms 移动 68px）。
- 采样间隔：注入事件的 dt 恰好是 8.33ms 的整数倍，并且 coalescedCount 和 dt 严格成比例（EasyClick）。
- 会话级：手势间隔分布、点击落点分布熵、多台设备之间的轨迹相似度（群控聚类，在服务端做）。

处置建议：

L1 或 L2 任一强规则命中，并且同一会话内连续命中 ≥3 次：直接判为非真人。

只命中 L3：降级为人机验证，同时上报特征，用于训练模型。

### 0x3_2 设备状态

1. 投屏检测

   部分群控使用屏幕镜像获取设备实时画面，当开启屏幕镜像时，可检测 `UIScreen.main.isCaptured` 字段是否true，`UIScreen.screens.count` 屏幕数量是否大于1。

   ![投屏检测]({{ '/assets/images/ios_farm_screen_mirror.webp' | relative_url }}){: .group-control-img}

2. 辅助触控检测

   模拟HID方案需要设备开启辅助主控，否则无法看到鼠标位置。

   ![辅助触控检测]({{ '/assets/images/ios_farm_assistive_touch.webp' | relative_url }}){: .group-control-img}

3. 键盘/鼠标检测

   模拟HID设备会让设备以为接入了键盘和鼠标，可以利用GameController框架中的API检测设备是否接入了键盘和鼠标，甚至可以读取键盘/鼠标名称来聚类。

   ![键盘鼠标检测]({{ '/assets/images/ios_farm_hid_device.webp' | relative_url }}){: .group-control-img}

4. 网络接口检测

   检测设备网络接口类型是否为以太网，家用路由器最多支持六十多台设备，所以有些群控设备会使用网线来提高网络稳定性，市面上的硬件方案中都会预留网口给设备使用。

   ![网络接口检测]({{ '/assets/images/ios_farm_ethernet.webp' | relative_url }}){: .group-control-img}

5. 电量/亮度/传感器检测

   iOS群控设备都是真机，可能长期放在机箱中，设备长期处于电量100%状态，屏幕亮度可能会设置为0%(因为都是通过控制端投屏查看)，运动传感器检测设备是否长期静置。

   ![电量亮度传感器检测]({{ '/assets/images/ios_farm_rack.webp' | relative_url }}){: .group-control-img}

6. 越狱检测

   针对越狱群控方案，检测设备是否越狱，检测到越狱不一定说明设备是群控设备，只能说明设备风险比较高。
   [越狱检测](/2026/04/10/ios-jailbreak/#0x4-%E8%B6%8A%E7%8B%B1%E6%A3%80%E6%B5%8B%E6%96%B9%E6%B3%95%E)

### 0x3_3 行为分析

核心思路是从各个维度寻找聚集性：

1. 时间同步

   群控系统都提供批量控制功能，可以将一台设备作为主控，同步控制多台设备，例如同时打开某个App，同时进行某个业务操作。
   因此可以检测是否有多个设备同时进行相同的业务操作，按照时间+操作集合，看同时间窗口内的设备是否有明显异常数量。

2. 行为序列相似

   群控系统通常还提供自动化脚本能力，在设备上执行脚本进行自动化操作，脚本中的动作通常是固定的，可以将每台设备的行为序列进行编码，进行聚类操作，寻找相似度高的设备集群。

3. 设备和网络聚集
   1. 同设备机型
   2. 同系统版本
   3. 同IP出口、
   4. 同IP C段出口
   5. 同内网IPv6网络地址
   6. 同WIFI MAC地址
