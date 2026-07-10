---
title: "iOS 定位伪造"
---

<!--more-->

## 0x1 如何获取定位
在iOS中，普通App通过调用CoreLocation框架获取定位信息。在CoreLocation内部会通过进程间通信向更底层系统进程locationd请求定位数据，因此实际的定位数据由locationd负责获取，locationd使用多个数据源来获取位置信息：

* GPS数据
* WIFI数据
* 蜂窝基站数据

## 0x2 定位伪造方案

### 0x2_1 系统调试通道
iOS系统为开发者调试提供了修改定位的功能，方便软件调试使用，设备必须开启开发者模式。Xcode和爱思助手的改定位都是基于该原理。

![i4_fake_location]({{ '/assets/images/i4_fake_location.jpg' | relative_url }})

这种方式只能修改经纬度，其他参数为固定值：
* Altitude为0
* Horizontal accuracy为5
* Vertical accuracy为-1

在iOS 15以上系统中，定位数据中的isSimulatedBySoftware字段标识当前定位是通过这种方式生成的。

### 0x2_2 GPS配件伪装

通过模拟GPS配件和设备连接，发送虚假的定位数据给设备，这种方案核心是需要有一个苹果认证的MFi密钥对，否则无法和苹果设备进行通信，然后模拟出通信协议iAP2，设备和配件之间的连接可以通过USB或蓝牙。

基于该原理的工具有付费软件[AnyGo](https://itoolab.com/ad/g/gps-simulator/)、[爱思盒子](https://u.i4.cn/checkTool/appItem/?type=13#/aisiboxProduct13)。这里我实现了一个定位修改软件，运行在Mac电脑上，将电脑伪装成CarPlay配件，向手机发送虚假定位：

<video controls playsinline preload="none" width="1202" height="754" style="display: block; max-width: 100%; height: auto; aspect-ratio: 1202 / 754;" aria-label="iOS 定位伪造演示">
  <source src="{{ '/assets/videos/ios-fake-location-demo.mp4' | relative_url }}" type="video/mp4">
</video>

该项目中用到的MFi密钥提取自[DiPlay](https://shihabal3amri.github.io/DiPlay/)项目。

该定位伪造方法也可以直接被检测，在iOS 15以上系统中，定位数据中的isProducedByAccessory字段标识当前定位是通过外部配件生成的。

### 0x2_3 中间人修改定位

系统进程locationd在获取定位时，会优先使用WIFI数据，具体来说是将设备周围WIFI的MAC地址提交给苹果定位服务器，服务器返回当前设备的位置信息，因此可以通过中间人抓包的方式修改服务器返回的定位数据，参考项目 [https://github.com/mekos2772/ios-location-spoofer](https://github.com/mekos2772/ios-location-spoofer)。该方法在iOS 27正式版已被修复。

### 0x2_4 Hook定位函数

Hook定位函数返回指定数据，通常需要越狱设备能够进行代码注入。

<details markdown="1">
<summary>Frida Hook定位函数 </summary>
```js
'use strict';

/*
 *   -[CLLocation coordinate]          → FAKE_LATITUDE / FAKE_LONGITUDE
 *   -[CLLocation horizontalAccuracy]  → FAKE_HORIZONTAL_ACCURACY
 *   -[CLLocation altitude]             → FAKE_ALTITUDE
 *   -[CLLocation verticalAccuracy]    → FAKE_VERTICAL_ACCURACY
 *   -[CLLocationManager location]      → 用上面的值构造的 CLLocation
 *
 * 用法：
 *   frida -U -f <bundle id> -l location_hook.js
 *   frida -U <进程名>  -l location_hook.js
 */

// ───────────────────────── 伪装参数（按需修改） ─────────────────────────
const FAKE_LATITUDE = 31.2304;             // 纬度
const FAKE_LONGITUDE = 121.4737;           // 经度
const FAKE_HORIZONTAL_ACCURACY = 100.0;     // 水平精度（米），<=0 时按 30 处理
const FAKE_ALTITUDE = 100.0;                 // 海拔（米）
const FAKE_VERTICAL_ACCURACY = 100.0;       // 垂直精度（米），-1 = 未知
const FAKE_COURSE = -1.0;                  // 航向，-1 = 未知（仅用于 -[CLLocationManager location] 构造的对象）
const FAKE_SPEED = -1.0;                   // 速度 m/s，-1 = 未知（同上）

// ───────────────────────── 工具 ─────────────────────────

// CLLocationCoordinate2DIsValid
function isCoordinateValid(latitude, longitude) {
    return Number.isFinite(latitude) && Number.isFinite(longitude) &&
        Math.abs(latitude) <= 90 && Math.abs(longitude) <= 180;
}

// BuildConfiguredLocation()：用伪装参数构造一个 CLLocation
function buildFakeLocation() {
    if (!isCoordinateValid(FAKE_LATITUDE, FAKE_LONGITUDE)) return null;
    // CLLocationCoordinate2D 是结构体参数，用数组 [lat, lng] 传
    return ObjC.classes.CLLocation.alloc().initWithCoordinate_altitude_horizontalAccuracy_verticalAccuracy_course_speed_timestamp_(
        [FAKE_LATITUDE, FAKE_LONGITUDE],
        FAKE_ALTITUDE,
        FAKE_HORIZONTAL_ACCURACY,
        FAKE_VERTICAL_ACCURACY,
        FAKE_COURSE,
        FAKE_SPEED,
        ObjC.classes.NSDate.date()
    );
}

// 把 CLLocation 的某个 getter 替换成固定返回 fn() 的实现
function replaceGetter(method, fn) {
    method.implementation = ObjC.implement(method, function (self, _cmd) {
        return fn();
    });
}

// ───────────────────────── hook 安装 ─────────────────────────

function installLocationHooks() {
    const CLLocation = ObjC.classes.CLLocation;
    const CLLocationManager = ObjC.classes.CLLocationManager;

    // ── fake_CLLocation_coordinate ──
    // CLLocationCoordinate2D = {double, double}，结构体返回值用数组 [lat, lng]
    replaceGetter(CLLocation['- coordinate'], function () {
        if (!isCoordinateValid(FAKE_LATITUDE, FAKE_LONGITUDE)) return [91.0, 181.0]; // 非法坐标
        return [FAKE_LATITUDE, FAKE_LONGITUDE];
    });

    // ── fake_CLLocation_horizontalAccuracy ──
    replaceGetter(CLLocation['- horizontalAccuracy'],  function () {
        return FAKE_HORIZONTAL_ACCURACY;
    });

    // ── altitude / verticalAccuracy ──
    // delegate 回调拿到的是系统构造的真实 CLLocation，不 hook 这两个 getter 的话改参数不会生效
    replaceGetter(CLLocation['- altitude'], function () {
        return FAKE_ALTITUDE;
    });
    replaceGetter(CLLocation['- verticalAccuracy'], function () {
        return FAKE_VERTICAL_ACCURACY;
    });

    // ── -[CLLocationManager location] ──
    CLLocationManager['- location'].implementation = ObjC.implement(
        CLLocationManager['- location'],
        function (self, _cmd) {
            const location = buildFakeLocation();
            return location === null ? NULL : location.handle;
        }
    );

    console.log('[location_hook] 已安装: -[CLLocation coordinate] / horizontalAccuracy / altitude / verticalAccuracy, -[CLLocationManager location]');
}

// 自检：构造一个 (0,0)、海拔 123 的 CLLocation，读出来应当全是伪装值
function selfTest() {
    const probe = ObjC.classes.CLLocation.alloc().initWithCoordinate_altitude_horizontalAccuracy_verticalAccuracy_course_speed_timestamp_(
        [0, 0], 123, 5, 10, -1, -1, ObjC.classes.NSDate.date());
    const c = probe.coordinate();
    console.log(`[location_hook] 自检: 真实 (0, 0, 123m) → (${c[0]}, ${c[1]}) acc=${probe.horizontalAccuracy()} alt=${probe.altitude()} vAcc=${probe.verticalAccuracy()}`);
    console.log(`[location_hook] 期望: (${FAKE_LATITUDE}, ${FAKE_LONGITUDE}) acc=${FAKE_HORIZONTAL_ACCURACY} alt=${FAKE_ALTITUDE} vAcc=${FAKE_VERTICAL_ACCURACY}`);
}

// ───────────────────────── 入口 ─────────────────────────

(function main() {
    if (!ObjC.available) {
        console.error('[location_hook] ObjC runtime 不可用');
        return;
    }
    if (ObjC.classes.CLLocation === undefined) {
        // spawn 早期注入时 CoreLocation 可能尚未初始化
        try { Module.ensureInitialized('CoreLocation'); } catch (e) { /* ignore */ }
    }
    installLocationHooks();
    selfTest();
})();
```
</details>

![location_hook]({{ '/assets/images/location_hook.webp' | relative_url }}){: .jailbreak-screenshot}


## 0x3 检测方案

* 定位来源检测

    在iOS 15以上可以读取isSimulatedBySoftware和isProducedByAccessory字段判断是否是虚拟定位或外部配件生成的定位。

* Hook检测

    检测定位函数是否被Hook，可以读取定位函数入口指令判断是否发生修改。

* 定位轨迹

    持续采集设备定位信息，计算设备移动速度，如果位置突然发生很大的跳变，则有可能是伪造的定位数据。

* WIFI地址

    类似苹果的定位方案，采集设备WIFI的MAC地址，以及设备附近扫描到的WIFI Mac地址，记录MAC地址对应的真实地区，需要大量终端设备数据采集。

## 0x4 References

[https://support.apple.com/en-us/102515](https://support.apple.com/en-us/102515)

[https://nvme0n1p.dev/posts/ios-location-modify#iap2fakelocation](https://nvme0n1p.dev/posts/ios-location-modify#iap2fakelocation)

[https://wiomoc.de/misc/posts/mfi_iap.html](https://wiomoc.de/misc/posts/mfi_iap.html)

[https://github.com/mekos2772/ios-location-spoofer](https://github.com/mekos2772/ios-location-spoofer)
