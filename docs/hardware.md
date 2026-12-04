# Sheng 设备功能

[项目首页](../README.md) · [English](hardware.en.md)

以 [debian-sheng 默认构建](https://github.com/ianchb/debian-sheng/blob/master/.github/workflows/rootfs.yml) 为设备功能基线。下表记录镜像接入情况。需要真机测试后，才能确认与 Debian 的实际体验一致。

| 功能 | Void 镜像实现 | 验收 |
| --- | --- | --- |
| 扬声器、耳机和麦克风 | `sheng-audio` 安装 Debian 的 ALSA UCM。桌面会话启动 PipeWire、WirePlumber 和 PulseAudio 兼容层 | 逐项播放、录音和插拔耳机，检查 `wpctl status` |
| 自动旋转 | FastRPC、SSC 和带 Sheng 补丁的 IIO Sensor Proxy。GNOME/KDE 使用桌面传感器接口，Niri/Umbriel 有会话内旋转脚本 | 用 `monitor-sensor` 核对四个方向，再检查画面和触摸坐标 |
| 触屏和手写笔 | `xiaomi-sheng-thp` 处理触摸和笔数据，图形镜像预装笔状态工具及蓝牙服务 | 触摸、多点、笔压、配对和电量 |
| 原装键盘 | QTEE 认证和折叠角后台服务，桌面启动麦克风灯助手 | 插拔、折叠禁用、背光和静音指示灯 |
| 指纹 | FPC1553 后端、QTEE 监听和 fprintd D-Bus 服务 | 用 `fprintd-enroll`、`fprintd-verify` 验收。登录界面指纹策略需实测 |
| 充电 | MiPPS udev 触发与 runit 后台服务，充电模式参数存在时启动充电画面 | 记录协商结果，检查关机插电、拔线及开机键 |
| Wi‑Fi 原厂 MAC | 只读挂载 `persist`，按 Debian 的路径读取 `kiwi_v2/wlan_mac.bin` | 比对原厂 MAC，连接并重连 Wi‑Fi |
| A/B 槽位 | 安装 `qbootctl`，用于查看或管理 Qualcomm 槽位 | 用 `sudo qbootctl` 核对当前槽与启动状态 |

验收时注明镜像布局、桌面、Actions 运行链接与 `uname -r`。自动旋转脚本只改变内置显示输出。扬声器、麦克风、传感器和以上外设交互都需要真机验收。

设备包构建脚本为 [build-device-packages](../scripts/build-device-packages)，镜像服务和桌面集成分别在 [hardware](../hardware) 与 [build-image](../scripts/build-image)。

## 内屏与手写笔

新镜像请求内置 `DSI-1` 使用 `3048x2032@120`。Niri 和 Umbriel 的默认会话配置也选择 120 Hz。KDE 和 GNOME 可以用显示设置核对实际模式。焦点笔压测试需要先完成蓝牙配对。

## 键盘排查

原装键盘认证默认启动。翻盖禁用需要手动启用，方便在角度传感器异常时继续输入。新版可用下面的命令查看认证状态与日志。

```sh
sudo sv status sheng-qtee sheng-devauth
ls -l /dev/tee0 /dev/nanosic_auth
sudo tail -n 60 /var/log/sheng-qtee/current /var/log/sheng-devauth/current
```

如需启用翻盖禁用，创建 `/etc/sheng/enable-keyboard-fold-disable`，后台服务会检测该文件。

## 快充通知

MiPPS 的充电协商和桌面通知分别处理。桌面会话提供通知脚本使用的总线入口，Noctalia 的通知投递已在实机验证。拔线、重插快充充电器并自动弹出通知的完整流程仍需复测。键盘启动时需要的 MCU 固件已加入 initramfs。
