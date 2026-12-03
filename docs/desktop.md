# 桌面配置

[项目首页](../README.md) · [English](desktop.en.md)

单双系统都提供以下配置。用 Actions 的 `profile` 选项选择。

| 配置 | 会话 | 登录 |
| --- | --- | --- |
| `tty` | 文本控制台 | 控制台登录 |
| `kde` | KDE Plasma，Dolphin 和 Konsole | SDDM |
| `gnome` | GNOME | GDM |
| `niri` | Niri + Noctalia | greetd + Noctalia Greeter |
| `umbriel` | Umbriel + Noctalia | greetd + Noctalia Greeter |

五种镜像都安装 Fastfetch、Firefox、Fcitx5 和 Rime。图形镜像通过登录界面进入会话。TTY 预装图形软件包，图形应用仍需要图形会话。

## 输入法

镜像预置 Rime 输入法和 GTK / Qt 输入模块。进入图形会话后，用 Ctrl+Space 切换输入法。KDE 通过 KWin 的 Wayland 输入法配置启动 Fcitx5，GNOME 走桌面自启动，Niri 和 Umbriel 在会话配置中启动。Fcitx5 的图形配置工具可调整快捷键和输入法顺序。

## Niri 与 Umbriel

两种镜像都用 Noctalia 提供状态栏、Luciole 打开文件、Fuzzel 启动应用、Kitty 打开终端。Noctalia Greeter 在登录界面启动对应会话。键位写入新用户的配置目录，可自行编辑。

Niri 镜像预装 `xwayland-satellite` 来运行 X11 应用。Umbriel 镜像预装 `xorg-server-xwayland`，由合成器按需启动。

| 操作 | Niri | Umbriel |
| --- | --- | --- |
| Fuzzel / Luciole / Kitty | Super+D / E / Enter | Super+D / E / Enter |
| 打开终端 | Super+T | Super+Enter |
| Noctalia 启动器 / 控制中心 | Super+Space / S | 单按 Super / Super+S |
| 移动焦点 | Super+方向键 | Super+方向键 |
| 移动窗口或列 | Super+Ctrl+方向键 | Super+Shift+方向键 |
| 上一个 / 下一个工作区 | Super+Page Up / Page Down | Super+Page Up / Page Down |
| 关闭窗口 | Super+Q | Super+Q |
| 区域 / 全屏 / 窗口截图 | Print / Ctrl+Print 或 Ctrl+F4 / Alt+Print | Print / Ctrl+Print 或 Ctrl+F4 / Alt+Print |
| 退出会话 | Super+Shift+E | Super+Escape |

配置文件为 [Niri config.kdl](../profiles/niri/config.kdl) 和 [Umbriel config.toml](../profiles/umbriel/config.toml)。如需报告问题，请注明桌面、镜像运行链接，以及触摸、旋转、屏幕键盘、输入法或显示输出中的具体一项。
