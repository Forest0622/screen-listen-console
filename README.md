# 屏幕监听控制（Screen Listen Console）

**跨平台局域网只读屏幕查看控制台** — 支持 macOS 与 Windows 双平台，在局域网任意设备上用浏览器即可免客户端查看另一台电脑的当前屏幕。

[![Release](https://img.shields.io/github/v/release/Forest0622/screen-listen-console?style=flat-square&color=0969da)](https://github.com/Forest0622/screen-listen-console/releases)
![Platform](https://img.shields.io/badge/platform-macOS%2011%2B%20%7C%20Windows%2010%2F11-555555?style=flat-square)
![Runtime](https://img.shields.io/badge/runtime-Python%203-3776ab?style=flat-square)
[![Build](https://img.shields.io/github/actions/workflow/status/Forest0622/screen-listen-console/build.yml?style=flat-square&label=build)](https://github.com/Forest0622/screen-listen-console/actions/workflows/build.yml)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

[English README](README.en.md) · [快速下载](#快速下载) · [界面预览](#界面预览) · [核心功能](#核心功能) · [工作原理](#工作原理) · [源码构建](#源码构建与打包) · [配置与限制](#自定义与已知限制) · [安全提示](#安全提示)

---

> [!NOTE]
> 控制台本身是一个轻量外壳，专注于 **服务启停、状态展示、访问地址分发与访问者审计**。控制台窗口不渲染实时画面，服务亦完全只读，不提供任何鼠标或键盘远程控制。

## 快速下载

前往 [GitHub Releases](https://github.com/Forest0622/screen-listen-console/releases/latest) 下载对应平台安装包，或直接运行下方命令：

**macOS（DMG）**

```bash
curl -L -o ~/Downloads/ScreenListenConsole.dmg \
  https://github.com/Forest0622/screen-listen-console/releases/latest/download/ScreenListenConsole-v1.3.6.dmg \
  && open ~/Downloads/ScreenListenConsole.dmg
```

**Windows（PowerShell）**

```powershell
Invoke-WebRequest -Uri "https://github.com/Forest0622/screen-listen-console/releases/latest/download/ScreenListenConsoleSetup-1.3.6.exe" -OutFile "$env:USERPROFILE\Downloads\ScreenListenConsoleSetup.exe"
```

> [!TIP]
> - **macOS**：安装包为本机自签 / ad-hoc 签名，未做 Apple 公证，首次运行请在「系统设置 → 隐私与安全性」放行（或右键 → 打开），并授予一次「屏幕录制」权限。
> - **Windows**：安装包无需管理员权限，自带 Python 运行时，无需屏幕录制授权；首次运行若出现 SmartScreen 提示，点击「更多信息 → 仍要运行」；防火墙弹窗请选择「允许专用网络」。

## 界面预览

| macOS 主界面 | macOS 修改账号密码 |
| :---: | :---: |
| ![macOS 主界面](docs/images/ui-main.png) | ![macOS 修改账号密码](docs/images/ui-password.png) |

<details>
<summary><strong>展开查看 Windows 控制台与 Windows 11 ARM64 实机验证截图</strong></summary>

Windows 控制台（GitHub Actions Windows 运行器实拍，密码为当次临时生成值）：

![Windows 控制台界面](docs/images/windows-main.png)

Windows 11 ARM64 实机验证（VMware Fusion 原生虚拟机，v1.2.0）：

![Windows 11 真机界面](docs/images/windows11-arm.png)

*注：截图中账号密码均为演示值；Windows 11 截图中的虚拟机未挂载网络适配器，因此局域网地址回落为 `127.0.0.1`。*

</details>

## 核心功能

- **实时状态监控**：清晰呈现服务开关、监听端口与抓屏健康状态（含最近成功出帧时间）。
- **一键控制**：提供开启服务 / 关闭服务 / 刷新状态操作。
- **多入口访问卡片**：同时给出本机地址、局域网 IP、`.local` 主机名（Windows 为计算机名）与账号密码，每项独立成行并配备单键复制，另支持「复制全部」与「在本机打开」。
- **凭据热更新**：支持一键生成 14 位强密码，保存后服务端即时生效，无需重启服务。
- **访问者审计**：按客户端 IP 自动统计首次访问时间、最近访问时间、累计次数及访问过的路径。
- **轻量浏览器查看页**：任意现代浏览器直连，内置暂停、缩放与全屏工具栏。

## 工作原理

采用 **定时截图 + HTTP 网页轮询** 方案，不依赖系统自带屏幕共享，也不使用 VNC 协议：

```text
macOS:   screencapture -x -t jpg  →  sips 缩至 1600px 宽 / JPEG 质量 55
Windows: Pillow.ImageGrab（多屏合并）→  缩至 1600px 宽 / JPEG 质量 55
                                │
                                ▼ 每 1 秒（空闲自动降频至 2 秒）
                         内存保留最新一帧  ──▶  HTTP 服务（端口 6080，Basic 认证）
                                │
                                ├── /           带工具栏的查看页（暂停、缩放、全屏）
                                ├── /frame.jpg  最新画面帧
                                └── /status     JSON 健康状态
```

- **动态节流**：抓屏线程空闲时自动降频至 2 秒/帧，检测到客户端请求后立即恢复 1 秒/帧。
- **指数退避**：抓屏失败按指数退避（最短 2 秒、最长 60 秒）；权限类异常至少退避 30 秒，避免反复触发系统授权弹窗。
- **真实健康校验**：`/status` 中的 `ok` 字段要求 20 秒内成功抓取过新帧，杜绝「服务在线但因缺权限黑屏」的假阳性。
- **持久化审计**：访问记录按 IP 累计并原子替换写入 `clients.json`（3 秒节流），页面级请求明细记录至 `access.log`。

### 账号与密码机制

- 首次运行自动生成 **12 位随机密码**（字符集排除易混淆字符 `l`、`I`、`0`、`O`），写入配置文件并设置 `600` 权限，同时在 `~/.remote-view/logs/service.log` 记录一行初始日志。
- 支持在控制台「修改账号密码」，或直接编辑 JSON 配置文件（`{"user": "admin", "password": "…"}`）。
- 服务端每次请求比对配置文件 `mtime`，修改即时生效；客户端每 1.5 秒重读并同步界面展示。
- 校验规则：密码长度 ≥ 6 位，账号不能为空。

## 环境要求与平台差异

| 对比项 | macOS 版 | Windows 版 |
| --- | --- | --- |
| **系统要求** | macOS 11 及以上 | Windows 10 / 11 |
| **运行时** | Python 3（命令行工具自带，缺失执行 `xcode-select --install`） | 安装包自带独立运行时，无需预装 Python |
| **控制台实现** | 原生 AppKit（`Console.swift`，`swiftc` 编译） | Python + Tkinter（`windows/console.py`） |
| **抓屏引擎** | `screencapture` + `sips`（Python 标准库，零第三方依赖） | `Pillow.ImageGrab`（多显示器合并抓取） |
| **系统权限** | 需每台机器授予一次「屏幕录制」权限 | 无需屏幕录制权限，首次放行防火墙即可 |
| **配置文件** | `~/.remote-view/config.json` | `%LOCALAPPDATA%\ScreenListenConsole\config.json` |
| **访问记录** | `~/.remote-view/logs/clients.json` | `%LOCALAPPDATA%\ScreenListenConsole\logs\clients.json` |

*两端在服务端接口（`/`、`/frame.jpg`、`/status`）、默认端口（`6080`）、画质参数、Basic 认证与配置格式上完全保持一致。*

## 源码构建与打包

### macOS 从源码构建

```bash
git clone https://github.com/Forest0622/screen-listen-console.git
cd screen-listen-console
./make-app.sh            # 编译并产出 dist/屏幕监听控制.app
open "dist/屏幕监听控制.app"
```

首次使用步骤：
1. 点击「开启服务」。
2. 授予「屏幕录制」权限：**系统设置 → 隐私与安全性 → 录屏与系统录音** → 添加并启用开关 → 按 `⌘Q` 彻底退出后重新打开应用。
3. 确认抓屏状态显示「正常」，使用「设备访问地址」中的链接与账号密码在同局域网设备登录。

打包 DMG 安装镜像：

```bash
./make-dmg.sh            # 产出 dist/屏幕监听控制-安装包.dmg
```

DMG 内含 `.app`、指向「应用程序」的软链接及使用说明。分发至其他 Mac 时，由于采用 ad-hoc 签名且「屏幕录制」权限与机器绑定，接收方需右键「打开」并自行授权一次。

<details>
<summary><strong>展开查看 Windows 自行构建与 CI 自动发布流程</strong></summary>

**Windows 本地构建**

```bat
pip install pillow pyinstaller
python -m PyInstaller --noconfirm --onefile --windowed --name ScreenListenConsole ^
  --icon windows\assets\AppIcon.ico --add-data "windows/assets/AppIcon.ico;assets" ^
  --distpath windows\dist --workpath windows\build windows\app.py
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" windows\installer.iss
```

**GitHub Actions 自动构建与发布**

`.github/workflows/build.yml` 在每次 `push` / `PR` 时并行触发双平台 runner：
- **macOS runner**：编译应用并生成 DMG。
- **Windows runner**：先运行源码级自检（覆盖配置生成、401/200 认证、出帧、配置热加载、页面内容与 `.exe` 产物验证），全部通过后再用 PyInstaller + Inno Setup 打包安装包。
- 推送 `v*` 标签时自动创建 GitHub Release，并同步附带 macOS DMG 与 Windows 安装包。

</details>

## 自定义与已知限制

### 自定义参数

| 自定义项 | 配置位置 / 方式 |
| --- | --- |
| **账号密码** | 控制台内修改，或编辑 macOS `~/.remote-view/config.json` / Windows `%LOCALAPPDATA%\ScreenListenConsole\config.json` |
| **监听端口** | 修改 `server.py` / `windows/server.py` 的 `PORT`，或通过 `RV_PORT` 环境变量覆盖（macOS 源码编译时需同步 `Console.swift`） |
| **画质与分辨率** | 调整对应平台 `server.py` 中的 `TARGET_WIDTH` 与 `INTERVAL` |
| **数据目录** | macOS 默认 `~/.remote-view`，Windows 默认 `%LOCALAPPDATA%\ScreenListenConsole`，均支持 `RV_DATA_DIR` 环境变量覆盖 |

### 已知限制

- **为何不接入 noVNC**：macOS 原生「屏幕共享」仅支持 Apple 私有认证（`RFB 003.889`，安全类型 30/33/36/35），缺少标准 VNC 密码类型 2，第三方客户端会在握手阶段直接被拒，因此本项目采用截图 + HTTP 方案。
- **不支持 `launchd` 常驻或开机自启**：`launchd`（`gui` 域）拉起的后台进程无法获取 macOS「屏幕录制」权限且无法在系统设置中单独授权，必须手动启动应用并点击开启。
- **仅限局域网使用**：未内置内网穿透或反向代理；如需公网访问请自行结合 VPN / Tailscale / HTTPS 反向代理并更换强密码。
- **纯只读模式**：不支持远程键鼠控制，不传输剪贴板数据。

## 安全提示

> [!CAUTION]
> - HTTP Basic 认证在局域网内以 **明文** 传输，**切勿在公共 Wi-Fi 环境使用**。
> - 服务默认监听 `0.0.0.0:6080`，同网段任意设备均可访问登录框，**密码泄露等同于屏幕内容泄露**。
> - 账号密码在控制台界面与配置文件中均为明文显示，截图或分享界面时请注意遮蔽。
> - 访问日志包含客户端 IP 等隐私信息，已通过 `.gitignore` 默认排除。

## 目录结构

```text
screen-listen-console/
├── server.py                  # macOS 截图服务（Python 标准库，零依赖）
├── Console.swift              # macOS 原生控制台（AppKit 手写布局，swiftc 编译）
├── make-app.sh                # 编译并组装 .app
├── make-dmg.sh                # 打包 DMG 安装镜像
├── assets/AppIcon.icns        # macOS 应用图标
├── docs/                      # 使用说明与界面截图
├── windows/
│   ├── server.py              # Windows 截图服务（Pillow ImageGrab）
│   ├── console.py             # Windows 控制台（Tkinter）
│   ├── app.py                 # Windows 入口（支持 --selftest）
│   ├── selftest.py            # 源码级自检套件
│   ├── installer.iss          # Inno Setup 安装脚本
│   └── assets/AppIcon.ico     # Windows 应用图标
└── .github/workflows/         # 双平台自动构建与发布流水线
```

## License

本项目基于 [MIT License](LICENSE) 开源。
