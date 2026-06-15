---
title: "frida-local"
---

使用AI开发的iOS应用，实现在设备上直接运行frida脚本，无需连接电脑frida客户端。

<!--more-->


项目地址：[frida-local](https://github.com/onlyvae/frida-local)

支持环境：Dopamine-Roothide越狱

演示视频：将机型从iPhone X改机型为iPhone Air
{% assign demo_video = '/assets/videos/frida-local-demo.mp4' | relative_url | append: '?v=1' %}
<video controls playsinline preload="none" width="320" style="display: block; max-width: 100%; height: auto; aspect-ratio: 886 / 1920;" aria-label="Frida Local iPhone 实机演示">
  <source src="{{ demo_video }}" type="video/mp4">
</video>


## 主要功能

- frida管理
  
  支持启停 `frida-server`、修改监听地址与端口，下载和切换frida服务端版本。

- 脚本管理
  
  导入frida `.js` 文件、预览带语法高亮的源码，以attach或spawn方式启动脚本。

- 日志模块
  
  在桌面实时显示脚本日志，支持ANSI颜色。浮层可拖动、调整背景透明度、切换日志显示方式，也可直接停止会话。


## 项目架构

```
   前台App                  运行时浮层
     │                         │
     └────────────┬────────────┘
                  │ Mach XPC
                  ▼
              fridalocald 
                  │ Frida Core / 本机 TCP
                  ▼
             frida-server
                  │ 加载 JavaScript
                  ▼
               目标进程
```

App从GitHub Releases查询版本列表，后台服务下载对应的 Frida 服务端安装包。

- 前台App
  
  应用入口，负责导入frida脚本、指定进程/应用启动脚本、运行时日志查看、frida版本管理。

- fridalocald 

  后台守护进程，基于Objective-C源码构建，分别链接frida16和17内核，对应的服务启动 `frida-server`，经本机 TCP 连接管理会话，并记录脚本输出和异常。

- 运行时浮层

  在桌面(SpringBoard)中显示当前脚本、运行时间和实时日志。
