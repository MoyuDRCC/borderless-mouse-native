# 无界键鼠 · BorderlessMouse

[![Release](https://img.shields.io/github/v/release/MoyuDRCC/borderless-mouse-native)](https://github.com/MoyuDRCC/borderless-mouse-native/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4)](#系统要求)
[![C++](https://img.shields.io/badge/C%2B%2B-20-00599C)](#构建)

一套键盘鼠标，多台 Windows 电脑。鼠标滑到屏幕边缘即可控制相邻电脑，剪贴板里的文本、图片和文件也能跨设备同步。

原生 C++20 + Win32 实现，静态 CRT，发布物只有一个约 1.3 MB 的 `BorderlessMouse.exe`，无需 .NET、VC 运行库或任何第三方依赖。

![概览页](docs/screenshots/overview.png)

## 功能亮点

- **键鼠共享**：鼠标越界即切换设备，键盘自动跟随；支持「控制 / 镜像」两种指针模式，`Ctrl+Alt+Esc` 或 `Win` 随时回切本机。
- **布局**：3×3 网格拖拽摆放设备，最多支持 9 台；布局可撤销，多端同时修改会先预览合并。
- **剪贴板与文件**：文本、PNG 图片和文件清单同步，分块流式传输；单条上限 1–64 MB 可调。
- **安全配对**：P-256 设备身份和 DPAPI 私钥保护，首次配对需核对 12 位校验码，之后公钥固定。
- **原生轻量**：Win32 自绘界面、Per-Monitor V2 DPI；空闲工作集约 30 MB，CPU 占用低于 1%。
- **省心**：局域网自动发现、断线退避重连、锁屏与休眠自动暂停；支持开机静默自启和托盘常驻。

## 界面

| 设备 | 布局 |
| :---: | :---: |
| ![设备页](docs/screenshots/devices.png) | ![布局页](docs/screenshots/layout.png) |
| **设置** | **日志** |
| ![设置页](docs/screenshots/settings.png) | ![日志页](docs/screenshots/logs.png) |

每台设备都可在「设备」页单独设置别名、指针 DPI 换算、滚轮方向与倍率，以及是否参与剪贴板同步。

## 快速开始

1. 从 [Releases](https://github.com/MoyuDRCC/borderless-mouse-native/releases) 下载最新的 `BorderlessMouse-*-win64.zip`，解压后运行 `BorderlessMouse.exe`。首次启动时在 Windows 防火墙提示中允许「专用网络」访问。
2. 在「设备」页等待自动发现，或点「添加设备」填写对端 `IP:端口`（默认 `35100`）。
3. 首次连接时核对两端显示的 12 位校验码，一致后接受配对。
4. 在「布局」页把设备块拖到 3×3 网格里相应的位置，本机必须留在网格内。
5. 鼠标移到相邻屏幕边缘即可控制对端；也可在「设备」页点「控制」或「镜像」。
6. 关闭窗口后程序驻留托盘；托盘菜单可打开日志或退出。设置页可开启「开机自动启动」，登录 Windows 后静默运行在托盘。

## 系统要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows 10（1809 及以上）/ Windows 11，x64 |
| 运行时 | 无需安装，单文件可执行 |
| 网络 | 设备处于同一局域网，IPv4 广播互通 |
| 构建 | Visual Studio 2022（MSVC C++20）、CMake 3.25+ |

## 构建

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

产物为 `build/Release/BorderlessMouse.exe`，可直接运行或复制到其他机器。

需要定位内存问题时改用 AddressSanitizer 构建（会切换为动态 CRT，仅用于调试）：

```powershell
cmake -S . -B build-asan -G "Visual Studio 17 2022" -A x64 -DBM_ASAN=ON
cmake --build build-asan --config Debug
```

## 配置与数据

| 内容 | 位置 |
| --- | --- |
| 配置（设备名、端口、配对记录、布局、开关） | `%APPDATA%\BorderlessMouse\config.json` |
| 接收的文件 | `%USERPROFILE%\Downloads\无界键鼠接收文件` |
| 崩溃日志 | `%TEMP%\borderless-crash.log` |
| 监听端口 | TCP `35100`（可用环境变量 `BORDERLESS_PORT` 覆盖） |
| 设备发现 | UDP `35101`，向每块在用网卡发定向广播 |

`config.json` 与原 .NET 版结构一致，可直接沿用。日志最多保留 500 条，可在「日志」页筛选并导出脱敏诊断包。

## 协议与安全

- **传输**：20 字节定长帧头 + AES-256-GCM 密文与认证标签，单帧负载上限 64 KB，帧头同时作为附加认证数据。
- **会话密钥**：P-256 临时 ECDH → HKDF-SHA256 派生，收发双向使用独立密钥与 nonce 前缀，序号严格递增。
- **身份与信任**：设备长期 P-256 密钥签名握手，私钥经 DPAPI 加密保存；广播只提供地址线索，可信连接由人工核对校验码建立。
- **协议版本**：3，消息布局与原 .NET 版保持一致。

## 项目结构

| 路径 | 职责 |
| --- | --- |
| `src/app/` | 入口、托盘、主窗口、页面与对话框、Win32 自绘控件 |
| `src/core/input/`、`src/core/layout/` | 键鼠钩子、输入路由与注入，设备拓扑和屏幕布局 |
| `src/core/net/`、`src/core/protocol/`、`src/core/crypto/` | 设备发现、对等会话、消息编解码、设备身份与会话加密 |
| `src/core/clipboard/` | 剪贴板内容处理与文件收发 |
| `src/core/config/`、`src/core/platform/` | 配置读写、Win32 公共能力与事件日志 |

界面只读 `UiModel`、只通过 `UiActions` 触发动作，`AppController` 不持有任何控件。

## 开发约定

- 源码为 UTF-8、LF 换行；编译选项 `/utf-8 /W4 /permissive- /EHsc`。
- 核心逻辑用中文注释；只在确有必要处做边界校验，不用防御性代码掩盖设计问题。
- 版本号在三处同步：`src/app/resources/app.rc`、`src/app/resources/app.manifest` 与 `AppController::Start` 中的 `SetAppVersion`。
- 更完整的目录职责与构建说明见 [AGENTS.md](AGENTS.md)。

## 版本

当前版本 **1.1.1**，变更记录见 [Releases](https://github.com/MoyuDRCC/borderless-mouse-native/releases)。
