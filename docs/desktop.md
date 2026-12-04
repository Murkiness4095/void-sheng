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

Firefox 预装简体中文语言包并优先使用简体中文。图形镜像安装 UPower、power-profiles-daemon 和 Freedesktop 音效主题，供桌面显示电量、选择电源档位及播放通知音。档位由后端按硬件支持提供，Sheng 实机当前显示 placeholder，省电档的实际功耗收益尚待验证。

Niri 和 Umbriel 会建立供 MiPPS 查找的桌面会话总线入口。快充通知通道已在实机测试，插入快充充电器后的完整通知流程仍待复测。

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

## 电量、电源档位与通知音

图形镜像通过 UPower 读取电池信息，通过 power-profiles-daemon 提供档位。当前 Sheng 实机提供省电和均衡，CPU 驱动为 `qcom-cpufreq-hw`，调频策略为 `schedutil`。服务报告 `placeholder` 后端，选择省电后的实际节能效果仍需测量。

```sh
upower -e
powerprofilesctl list
powerprofilesctl get
cat /sys/devices/system/cpu/cpufreq/policy*/scaling_governor
```

Noctalia 通知音使用 `sound-theme-freedesktop`。可以在桌面终端发送测试通知，再检查扬声器输出和静音状态。

```sh
noctalia msg notification-show "通知测试" "检查提示音"
wpctl status
```

Noctalia 的界面语言默认跟随会话。需要简体中文时，在用户的 `~/.config/noctalia/config.toml` 中设置以下字段，再运行 `noctalia msg config-reload`。

```toml
[shell]
lang = "zh-Hans"
```

编辑已有文件时，将 `lang` 加到现有的 `[shell]` 节中。镜像中的字体和 Firefox 语言包独立安装。个人的 Kitty、Fuzzel 和 Noctalia 外观配置由用户自行管理。
