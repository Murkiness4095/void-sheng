# 安装指南

[项目首页](../README.md) · [English](install.en.md)

## 选择安装布局

| 布局 | 镜像产物 | 使用的分区 |
| --- | --- | --- |
| Void 单系统 | `void-sheng-userdata-<profile>` | 根分区为 `userdata`，U-Boot 写入两个启动槽 |
| Android / Void 双系统 | `void-sheng-linux-<profile>` | Android 使用 A 槽和 `userdata`，Void 使用 B 槽和专用 `linux` |

从对应的 GitHub Actions 成功运行中下载镜像产物。在同一轮的产物中取 `uboot-<分区>.img` 和 `rootfs-<分区>-<profile>.img`。初次验收可选 `tty`。 [构建与下载](build.md) · [桌面配置](desktop.md)

解包后先校验镜像。

```sh
sha256sum -c SHA256SUMS
```

## 刷写前

使用已解锁 bootloader 的小米平板 6S Pro，电脑安装 Android platform-tools。备份重要数据和要写入的启动槽。进入 bootloader fastboot 后核对设备和当前槽位。如果连接了多台设备，为下面的 `fastboot` 命令加上 `-s SERIAL`。

```sh
fastboot devices
fastboot getvar product
fastboot getvar current-slot
```

确认产品是 `sheng`，目标分区满足 sparse 根镜像展开后的容量。以下命令以 TTY 为例，刷桌面镜像时把 `tty` 换成对应的 profile。

### 单系统

这组命令清除 `userdata`，覆盖两个启动槽，原有 Android 用户数据会丢失。确认允许覆盖后执行。

```sh
fastboot getvar partition-size:userdata
fastboot erase dtbo_a
fastboot flash boot_a uboot-userdata.img
fastboot erase dtbo_b
fastboot flash boot_b uboot-userdata.img
fastboot erase userdata
fastboot flash userdata rootfs-userdata-tty.img
fastboot reboot
```

### 双系统

先确认 Android 可以从 A 槽启动，并已有允许覆盖的专用 `linux` 分区。没有该分区时先看同设备分区指南。下面的命令覆盖 B 槽启动链和 `linux` 上的旧系统。 [sheng 双系统分区指南](https://github.com/Murkiness4095/nixos-sheng/blob/main/docs/dual-boot.md)

```sh
fastboot getvar partition-size:linux
fastboot erase dtbo_b
fastboot flash boot_b uboot-linux.img
fastboot erase linux
fastboot flash linux rootfs-linux-tty.img
fastboot set_active b
fastboot reboot
```

回 Android 时，进入 bootloader fastboot，运行 `fastboot set_active a` 和 `fastboot reboot`。返回 Void 时选择 `b`。在装过 Android OTA 后，重新核对实际槽位。

## 首次启动与验收

1. 在 U-Boot 菜单选择 Void，确认能进入控制台或登录界面。默认用户和密码都是 `sheng`，手动构建可覆盖。登录后用 `passwd` 换掉初始密码。
2. 用 `findmnt /` 和 `df -h /` 检查实际根分区和扩容结果。首启时，镜像仅在实际挂载的 ext4 根设备匹配预期分区时扩容。
3. TTY 用 `nmtui` 联网。SSH 默认关闭。需要远程登录时，先改密，再运行 `sudo ln -s /etc/sv/sshd /var/service/`。
4. 回 fastboot 可尝试 `sudo reboot bootloader`。已装可启动的恢复环境时，可用 `sudo reboot recovery`。验收时记录实际进入的目标，命令会先核对板级重启驱动。

实机验证应记录布局、镜像运行链接、`uname -r`、根分区和失败时的最后一条日志。CI 的镜像检查与实机启动验证各自独立。

## USB 维护控制台

Void 启动后，用数据线连接电脑。Linux 主机上的串口设备通常是 `/dev/ttyACM0`。用串口终端以 115200 波特率打开设备，按 Enter，再用镜像的普通账号登录。服务日志保存在 `/var/log/sheng-usb-console/`。

## 联网排查

镜像用户属于 `network` 组，可以直接运行 `nmtui`。DNS 由 NetworkManager 管理，`/etc/resolv.conf` 链接到 `/run/NetworkManager/resolv.conf`。已连接 Wi-Fi 但浏览器无法打开网页时，检查以下结果。

```sh
nmcli device status
cat /etc/resolv.conf
getent hosts www.mozilla.org
```

USB 串口连接需要电脑侧的串口访问权限。重新插拔后，临时 ACL 可能失效。Linux 主机可为当前用户授权，设备名以实际枚举结果为准。

```sh
sudo setfacl -m u:"$(id -un)":rw /dev/ttyACM0
```
