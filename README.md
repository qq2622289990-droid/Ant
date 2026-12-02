# Antigravity 代理启动器使用流程

适用于 Windows x64 和配备 Apple 芯片或 Intel 芯片的 Mac。每台电脑使用自己的 Antigravity 账号和本地代理。

## 1. 准备原版应用和代理

1. 在自己的电脑上安装原版 **Antigravity**。如果它正在运行，先保存工作并完全退出。Windows 用户可以检查右下角托盘，Mac 用户可以在 Antigravity 中按 `⌘ Q` 退出。
2. 打开 Clash Verge 或你平时使用的代理客户端，选好可用节点，确认客户端已开启 **HTTP** 或 **Mixed（混合）** 代理。记下客户端显示的端口号，遇到连接问题时会用到。
3. 在代理客户端中关闭 **TUN / 虚拟网卡** 开关，保持代理客户端运行。在要使用的电脑上解压整个 ZIP 包。

## 2. 从对应系统的入口启动

### Windows x64

1. 把解压后的 `Windows` 文件夹放到准备长期保留的位置，双击其中的 **Antigravity Proxy.exe**。
2. 想固定到桌面，右键点击这个 EXE，选择「发送到」→「桌面快捷方式」。Windows 11 可以先点「显示更多选项」。以后双击这个带 Antigravity 图标的快捷方式即可。

### macOS（Apple 芯片和 Intel）

1. 在访达中打开解压后的 `macOS` 文件夹，把 **Antigravity Proxy.app** 拖入「应用程序」，然后双击它。原版 **Antigravity.app** 也应安装在「应用程序」或个人的 `~/Applications` 目录。
2. 如果首次打开时提示无法验证开发者，确认文件来自你信任的发送者后，前往「系统设置」→「隐私与安全性」，为刚刚打开的 **Antigravity Proxy** 选择「仍要打开」。
3. 想固定到桌面，按住 `⌥ Option` 和 `⌘ Command`，把「应用程序」中的 **Antigravity Proxy** 拖到桌面，即可创建带图标的替身。也可以直接把它拖到程序坞。

## 3. 确认 AI 对话可用

保持 TUN 关闭，在启动器打开的 Antigravity 中，用自己的账号新建一个 AI 对话，发送「请回复数字 123」。看到 AI 的实际回复，即可确认这台电脑在当前代理设置下可以正常对话。

## 遇到问题时

| 看到的情况 | 怎么处理 |
| --- | --- |
| 提示 Antigravity 正在运行 | 保存工作，从原版应用退出，再双击名字里带 **Proxy** 的启动器或它的桌面快捷方式。 |
| 提示没有找到 Antigravity | 确认这台电脑已经安装原版应用。Mac 用户再检查一次原版应用的安装位置。 |
| 提示代理端口不可用 | 打开代理客户端，找到正在监听的 HTTP 或 Mixed 端口，按下方步骤填写。 |
| 界面能打开，但 AI 一直没有回复 | 确认自己的账号已登录、代理节点可用。核对 HTTP 或 Mixed 端口后，完全退出 Antigravity，再从代理启动器打开并发送一条新消息。 |

### 手动指定代理端口

默认情况下，启动器先读取已启用的本机系统代理，再尝试本机端口 `7897` 和 `7890`。如果你的客户端使用其他端口，可以自己指定。

1. 在下面对应的位置创建 `Antigravity Proxy` 文件夹和 `proxy-port.txt` 纯文本文件。可把父目录粘贴到 Windows 文件资源管理器地址栏，或 Mac 访达的「前往文件夹」中。

   | 系统 | 父目录 | 创建后的文件路径 |
   | --- | --- | --- |
   | Windows | `%APPDATA%` | `%APPDATA%\Antigravity Proxy\proxy-port.txt` |
   | macOS | `~/Library/Application Support` | `~/Library/Application Support/Antigravity Proxy/proxy-port.txt` |

2. 文件内容只写代理客户端显示的端口号。例如客户端显示 `127.0.0.1:8118`，文件里就只写 `8118`。
3. 保存文件，完全退出 Antigravity，再从代理启动器打开。以后如果想恢复自动选择端口，删除 `proxy-port.txt` 后重新启动即可。


鸣谢：@mujian0086
