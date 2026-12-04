# Z8 Fenestra 游戏与 USB 远控技术交接

## 目标和现状

在 Nikon Z8 的 Fenestra 环境开发横版跳跃游戏，使用电脑键盘远程控制。现有 Relay Keys 原型已通过 USB 实机确认按键，连接代码目前需要手动输入。自动发现连接代码、连续按键、游戏运行及画面刷新仍需开发和真机验证。

## 工作环境和源码

- 原厂基线 Z8 C3.11，集成版本 V71.7-r17 的内部显示版本为 04.06.p0。
- 上游仓库 <https://github.com/YCX81/fenestra-z8>，分支 `z8-c311`。本机上游检出为 `~/.local/share/z8-fenestra/projects/fenestra-z8-upstream`，提交 `fe56c7e55abd7ed984de2c0b06b97d91ec2465e4`。
- 本次独立工作树为 `~/.local/share/z8-fenestra/projects/fenestra-z8-keyboard-game`，包含未提交修改，请保留。游戏原型在 `modules/relay_breach/`，电脑端在 `host/relay_keys.py`。
- 用户提供的浏览器游戏源码包位于 `~/Downloads/super-Mario-Clone-main.zip`。它使用 JavaScript、HTML Canvas、Web Audio 和固定时间步游戏循环，迁往 AArch64 C 与 Fenestra 场景接口需要实现对应运行逻辑。
- 可执行交付在 `~/Downloads/z8-fenestra/WLM-relay-keys/`。其中 `FENESTRA/relay_keys.wlm` 为已编译插件，`relay-keys` 是电脑端启动器，`host/` 包含 PTP 客户端。Python 环境位于 `~/.local/share/z8-fenestra/keyboard-game-venv`。
- 先阅读 `docs/module-development.md`、`docs/debugging.md`、`include/fenestra_scene_sdk.h` 和 `modules/demo/sdk.c`。插件通过服务请求和回复的状态机创建页面、接收事件、提交绘图，前台状态和异步生命周期需要处理。

## 现有 USB 控制

相机选 MTP/PTP，启动 Fenestra 并开启 USB Debug。电脑端用 PyUSB/libusb 打开 Nikon PTP，`host/ptp_usb.py` 实现设备发现和会话，`host/ptp_client.py` 实现 FXP2 的 HELLO、SUBMIT、FETCH，`host/ptp_rtos.py` 实现 RTOS 地址转换与内存访问。USB 调试传输使用 vendor op `0x95e0` 至 `0x95e3`。计算机必须对 USB 设备有访问权限，其他 PTP 程序也可能占用接口。

Relay Keys 页面选择 Enable USB keys 后显示 10 位十六进制地址和 8 位会话代码。该地址与会话代码依运行状态变化，不能固化。插件中的 `usb_input` 由 14 字节组成，按小端排列

| 偏移 | 字节 | 含义 |
| --- | --- | --- |
| 0 | 8 | 固定签名 `ZKY1WLM8` |
| 8 | 4 | 会话代码 |
| 12 | 1 | armed 标志 |
| 13 | 1 | 单条动作，0 表示空闲 |

电脑端先确认机型和 FXP2 身份，再检查地址范围、读写地址转换、物理地址和内存属性，读取并匹配签名、会话代码和 armed。每次只写入一个动作字节，等待插件消费并清零后再发送下一条。焦点丢失后插件关闭 armed。不要把仅适用于本次会话的地址或代码写死到新程序中。

当前动作 1 前进，2 左转，3 右转，4 射击，5 重开。适合横版游戏的新协议应设计按下和松开状态、断连后松键与跳跃时长，原来的单次动作协议没有连续按键语义。手动启动例子如下

```bash
~/Downloads/z8-fenestra/WLM-relay-keys/relay-keys --probe
~/Downloads/z8-fenestra/WLM-relay-keys/relay-keys --code '<相机显示的地址-代码>'
```

`RtosDebug.translate()` 返回的 `physical` 是十六进制字符串，比较数值前须转换为整数。之前失败由电脑端类型比较错误引起，插件地址经真机读取确认有效。原型实机收到前进指令并确认，记录的耗时约 62–66 ms，未测连续输入和游戏帧率。

## 自动读取连接信息

当前公开接口未确认提供游戏插件地址的发现机制，尚未实现自动读取。优先研究明确的插件注册与查询机制或专用有界 PTP 请求，让插件公布当前会话，并处理关闭、失焦、重启、过期和多个实例。不要扫描未知内存，也不要假设已显示的旧地址仍有效。此功能若需要修改 Fenestra 核心或重新刷机，需明确区分代码构建、模拟验证和用户授权的真机操作。

## 构建和验证

单个 WLM 文件最大 1 MiB，加载映像最大 4 MiB。现有插件为 11,004 字节，SHA-256 为 `4ee2dda6c3c10bdf21aa9a721e8f02fc0fa1a74f480bba4482362b2d6c996c40`。

在独立工作树中从项目根目录运行，输出目录必须不存在

```bash
cd ~/.local/share/z8-fenestra/projects/fenestra-z8-keyboard-game
z8_tools="$HOME/.local/share/z8-fenestra/toolchains"
export PATH="$z8_tools/21/usr/lib/llvm-21/bin:$PATH"
export LD_LIBRARY_PATH="$z8_tools/compat:$z8_tools/18/usr/lib/x86_64-linux-gnu:$z8_tools/21/usr/lib/x86_64-linux-gnu"
python host/build_sdk_module.py modules/relay_breach/module.c \
  --source modules/relay_breach/game.c \
  --source modules/relay_breach/view.c \
  --id relay_keys --target z8-c311 --optimize s \
  --native-stack-bytes 65536 --user-stack-bytes 16384 \
  --output-dir build/relay-keys-new
```

新插件放入卡的 `FENESTRA/` 并在相机中启用。现有 USB 接口尚未确认支持通过相机写入插件文件，上次通过读卡器安装。保留卡上已有文件与用户配置。

原型通过 AArch64 用户态模拟和 SDK 假服务测试，整机 QEMU 尚未验证到游戏页面。真实相机只验证过一次按键确认，尚无持续操作、延迟分布、断连恢复或新游戏真机验收。调试实机内存写入时应严格约束到已确认的插件输入槽，并在不确定结果时停止重发。
