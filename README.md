# 屏幕监听控制（Screen Listen Console）

局域网内的只读屏幕查看工具。macOS 与 Windows 双平台构建，功能一致：在任意一台设备上用浏览器查看另一台电脑的当前屏幕。

控制台本身是一个轻量外壳，负责启动与停止服务、显示状态、给出访问地址、记录访问者。它不显示实时画面，也不提供鼠标键盘控制。

![platform](https://img.shields.io/badge/platform-macOS%2011%2B%20%7C%20Windows%2010%2F11-lightgrey)
![runtime](https://img.shields.io/badge/runtime-Python%203-blue)
[![build](https://github.com/Forest0622/screen-listen-console/actions/workflows/build.yml/badge.svg)](https://github.com/Forest0622/screen-listen-console/actions/workflows/build.yml)

[English README](README.en.md)

## 下载

**macOS**

```bash
curl -L -o ~/Downloads/ScreenListenConsole.dmg \
  https://github.com/Forest0622/screen-listen-console/releases/latest/download/ScreenListenConsole-v1.3.6.dmg \
  && open ~/Downloads/ScreenListenConsole.dmg
```

**Windows（PowerShell）**

```powershell
Invoke-WebRequest -Uri "https://github.com/Forest0622/screen-listen-console/releases/latest/download/ScreenListenConsoleSetup-1.3.6.exe" -OutFile "$env:USERPROFILE\Downloads\ScreenListenConsoleSetup.exe"
```

安装后按提示完成。macOS 首次运行需在「系统设置 → 隐私与安全性」放行。

## 界面

| macOS 主界面 | macOS 修改账号密码 |
|---|---|
| ![主界面](docs/images/ui-main.png) | ![修改账号密码](docs/images/ui-password.png) |

Windows 控制台（GitHub Actions Windows 运行器实拍，密码为当次临时生成值）：

![Windows 界面](docs/images/windows-main.png)

Windows 11 ARM64 实机验证（VMware Fusion 原生虚拟机，v1.2.0）：

![Windows 11 真机界面](docs/images/windows11-arm.png)

截图中账号密码均为演示值；Windows 11 截图的虚拟机无网络适配器，局域网地址回落为 `127.0.0.1`。

## 功能

- 状态区：服务开关、监听端口、抓屏状态（含最近一帧时间）
- 操作按钮：开启服务 / 关闭服务 / 刷新状态
- 访问地址：本机地址、局域网 IP、`.local` 主机名、账号、密码，每项独立一行并各自带复制按钮；另有「复制全部」与「在本机打开」
- 账号密码修改：支持随机生成 14 位强密码，保存后立即生效，无需重启服务
- 访问记录：按客户端 IP 统计首次 / 最近访问时间、访问次数、访问过的页面
- 浏览器查看页：暂停、缩放、全屏

## 工作原理

定时截图加网页轮询，不使用系统自带屏幕共享，也不使用 VNC。

```
screencapture -x -t jpg  →  sips 压到 1600px 宽 / 质量 55
        ↓ 每 1 秒
   内存保留最新一帧     →  HTTP 服务（端口 6080，Basic 认证）
        ↓
   /            → 带工具栏的查看页（暂停、缩放、全屏）
   /frame.jpg   → 最新一帧
   /status      → JSON 状态
```

- 抓屏线程空闲时降频到 2 秒一帧，有请求时恢复 1 秒一帧
- 抓屏失败按指数退避，最短 2 秒、最长 60 秒；权限类失败至少 30 秒，避免连续触发系统授权弹窗
- `/status` 的 `ok` 要求 20 秒内抓到过新帧，避免「显示正常但实际缺权限」
- 访问记录按 IP 累计写入 `clients.json`（原子替换、3 秒节流），页面级明细写入 `access.log`

## 账号与密码

- 首次运行生成 12 位随机密码，字符集排除易混淆的 `l` `I` `0` `O`，写入配置文件并设为 `600` 权限，同时在 `~/.remote-view/logs/service.log` 打印一行
- 修改方式：控制台「修改账号密码」，或直接编辑配置文件（`{"user": "admin", "password": "…"}`）
- 服务端每次请求比对文件 `mtime`，改动立即生效；客户端每 1.5 秒重读，界面显示同步更新
- 密码长度要求 ≥ 6 位，账号不能为空

## 环境要求

**macOS**

- macOS 11 及以上
- Python 3（安装命令行工具后自带；缺失时执行 `xcode-select --install`）
- 「屏幕录制」权限，每台机器授权一次

**Windows**

- Windows 10 / 11
- 安装包自带运行时，无需额外安装 Python

## macOS 从源码构建

```bash
git clone https://github.com/Forest0622/screen-listen-console.git
cd screen-listen-console
./make-app.sh            # 产出 dist/屏幕监听控制.app
open "dist/屏幕监听控制.app"
```

1. 点「开启服务」
2. 首次运行时授予「屏幕录制」权限：系统设置 → 隐私与安全性 → 录屏与系统录音 → 添加并打开开关 → `⌘Q` 退出应用后重新打开
3. 抓屏状态显示「正常」即完成
4. 「设备访问地址」区域内为本次生成的账号密码，同局域网设备用它登录

## 安装包

```bash
./make-dmg.sh            # 产出 dist/屏幕监听控制-安装包.dmg
```

DMG 内含应用、指向「应用程序」的软链与使用说明。

分发给其他 Mac 时有两项系统行为属于预期：

- 默认签名为本机自签 / ad-hoc，未做 Apple 公证，首次打开需右键「打开」
- 「屏幕录制」权限按机器授予，无法随安装包携带，使用方需自行授权一次

## Windows 版

独立实现，Python + Tkinter 控制台，截图改用 Pillow（GDI）。服务端接口、端口、认证方式、配置格式与 macOS 版保持一致。

- 安装：运行 `ScreenListenConsoleSetup-1.3.6.exe`，无需管理员权限，安装在当前用户目录；安装时勾选会创建开始菜单与桌面快捷方式
- 使用：打开后点「开启服务」，界面给出 `http://127.0.0.1:6080/`、局域网 IP、计算机名三个入口与当前账号密码
- 配置：`%LOCALAPPDATA%\ScreenListenConsole\config.json`，首次启动自动生成 12 位随机密码，可在应用内修改
- 访问记录：同目录 `logs\clients.json`
- 端口与画质参数与 macOS 版一致，均支持 `RV_PORT` 环境变量覆盖
- 抓屏链路：`Pillow.ImageGrab`（多显示器合并抓取）→ 缩至 1600px 宽、JPEG 质量 55 → 内存保留最新一帧，对外暴露同一套 `/`、`/frame.jpg`、`/status` 接口

Windows 上无需屏幕录制授权，安装后即可使用。服务监听 `0.0.0.0:6080`，首次启动防火墙会弹窗，选择「允许专用网络」。

安装包未做代码签名，首次运行可能出现 SmartScreen 提示：点「更多信息」→「仍要运行」。这与 macOS 的 Gatekeeper 提示性质相同。

### 自行构建（Windows）

```bat
pip install pillow pyinstaller
python -m PyInstaller --noconfirm --onefile --windowed --name ScreenListenConsole ^
  --icon windows\assets\AppIcon.ico --add-data "windows/assets/AppIcon.ico;assets" ^
  --distpath windows\dist --workpath windows\build windows\app.py
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" windows\installer.iss
```

## 自动构建

`.github/workflows/build.yml` 在每次 push / PR 时并行执行两个 runner：macOS 编译应用并生成 DMG；Windows 用 PyInstaller 打包 `.exe` 并通过 Inno Setup 生成安装包。Windows 任务先运行自检（配置生成、401/200 认证、出帧、热加载、页面内容、exe 产物），全部通过后才产出安装包。推送 `v*` 标签时自动创建 Release，同时附带 DMG 与 Windows 安装包。

## 自定义

| 目标 | 修改位置 |
| --- | --- |
| 账号密码 | 控制台内修改，或编辑 macOS `~/.remote-view/config.json` / Windows `%LOCALAPPDATA%\ScreenListenConsole\config.json` |
| 端口 | `server.py` / `windows/server.py` 的 `PORT`，支持 `RV_PORT` 环境变量；macOS 还需同步 `Console.swift` |
| 画质与宽度 | 对应平台的 `TARGET_WIDTH`、`INTERVAL` |
| 数据目录 | macOS 默认 `~/.remote-view`，Windows 默认 `%LOCALAPPDATA%\ScreenListenConsole`，均可通过 `RV_DATA_DIR` 覆盖 |

## 已知限制

- macOS 的系统「屏幕共享」无法接入 noVNC：仅提供 Apple 私有认证（`RFB 003.889`，安全类型 30/33/36/35），缺少经典 VNC 的密码类型 2，第三方客户端在握手阶段即被拒绝。这是本项目改用截图加网页的原因。
- 不能用 launchd 常驻或开机自启：`launchd`（gui 域）启动的进程拿不到「屏幕录制」权限，抓屏必然失败，且无法在设置中单独授权。使用方式是手动打开应用再点开启。
- 仅限局域网，未实现内网穿透或反向代理。需要公网访问时自行配置 VPN / Tailscale / 反向代理，并更换密码。
- 只读，不提供键鼠控制，不传输剪贴板。

## 安全提示

- HTTP Basic 认证在局域网内为明文传输，不要在公共 Wi-Fi 使用
- 服务监听 `0.0.0.0:6080`，同网段任何能连接该端口的设备都会看到登录框，密码泄露等同于屏幕泄露
- 密码在界面与配置文件中明文显示，截图或分享界面时注意遮蔽
- 访问日志包含客户端 IP，属隐私数据，已通过 `.gitignore` 排除

## 目录结构

```
server.py                 macOS 截图服务（Python 标准库，零依赖）
Console.swift             macOS 控制台（AppKit 手写布局，swiftc 编译）
make-app.sh               编译并组装 .app
make-dmg.sh               打包 DMG
assets/AppIcon.icns       图标
docs/                     使用说明与界面截图
windows/server.py         Windows 截图服务（Pillow ImageGrab）
windows/console.py        Windows 控制台（Tkinter）
windows/app.py            Windows 入口（含 --selftest）
windows/selftest.py       源码级自检
windows/installer.iss     Inno Setup 安装脚本
windows/assets/AppIcon.ico
.github/workflows/        自动构建与发布
```

## License

MIT
