# Void Sheng

小米平板 6S Pro（sheng）的 Void Linux aarch64 glibc + U-Boot 移植，使用 runit 和 XBPS，提供 TTY、KDE、GNOME、Niri 和 Umbriel 镜像。

## GitHub Actions

- [双系统](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-dual.yml)使用专用 `linux` 分区。主分支 push 和 PR 自动构建 TTY，手动可以选五种镜像。
- [单系统](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-single.yml)使用 `userdata`，手动可以选五种镜像。

两个入口都在 GitHub ARM64 runner 上生成 ext4 Android sparse rootfs 与匹配的 U-Boot。下载 `void-sheng-<分区>-<配置>`，校验包内 `SHA256SUMS`。

首版尚待真机验收。双系统先核对 Android A 槽和专用 `linux` 分区，备份数据及启动槽。刷写步骤参考 [arch-sheng 安装说明](https://github.com/Murkiness4095/arch-sheng/blob/main/docs/install.md)，使用本次 CI 生成的对应布局产物。单系统镜像写入 `userdata` 会清除 Android 数据。

用户名和初始密码均为 `sheng`。登录后运行 `passwd` 修改初始密码。手动运行 CI 时可以填写 `username` 和 `password`，默认都是 `sheng`。直接填写的密码会显示在运行元数据中。也可以在仓库 Actions secrets 配置 `SHENG_IMAGE_PASSWORD` 并勾选 `use_custom_password`，以 Secret 覆盖表单密码。TTY 可用 `nmtui` 连接 Wi‑Fi，图形镜像可通过登录界面登录。镜像默认启动 NetworkManager，SSH 默认关闭。需要远程登录时，先改密，再运行 `sudo ln -s /etc/sv/sshd /var/service/` 启动 SSH。

## 桌面与快捷键

所有镜像都安装 Fastfetch、Firefox、Fcitx5 和 Rime。TTY 启动到控制台。KDE 通过 SDDM 登录，GNOME 使用 GDM。Niri 和 Umbriel 用 Noctalia Greeter 登录，Noctalia 提供状态栏，Luciole 管理文件，Fuzzel 启动应用，Kitty 提供终端。

| 快捷键 | Niri | Umbriel |
| --- | --- | --- |
| Super+D / E / Enter | Fuzzel / Luciole / Kitty | Fuzzel / Luciole / Kitty |
| Super+Space / S | Noctalia 启动器 / 控制中心 | Noctalia 启动器 / 控制中心 |
| Super+方向键 | 切换焦点 | 切换焦点 |
| Super+Shift+方向键 | 移动窗口或列 | 移动窗口或列 |
| Super+Page Up / Down | 上一个 / 下一个工作区 | 上一个 / 下一个工作区 |
| Super+Q | 关闭窗口 | 关闭窗口 |
| Super+Shift+E / Escape | Super+Shift+E 退出会话 | Super+Shift+Escape 退出会话 |

## 首启扩容与重启

首启时，runit 会核对实际挂载的 ext4 根分区，再把文件系统扩容到该分区边界。双系统使用 `linux`，单系统使用 `userdata`。

`sudo reboot bootloader` 返回 ABL fastboot，`sudo reboot recovery` 请求进入 recovery。命令先核对板级重启驱动，再让 runit 正常关机并传递目标。Recovery 需要设备上已有可启动的恢复环境。

## 更新

主分支的双系统 push 构建会把签名的 `linux-sheng` 和 `sheng-firmware` 发布到 [Void Sheng XBPS 仓库](https://murkiness4095.github.io/void-sheng/xbps/aarch64-repodata)。从主分支构建的所有布局和桌面镜像都预置仓库地址和公钥。用 `sudo xbps-install -Su` 同时更新 Void 官方软件和设备包。XBPS 公钥指纹为 `b6:0e:3b:d8:fa:8c:c2:23:24:a1:af:b8:97:32:23:14`。

PR 和手动构建生成独立的开发镜像及未签名的 `xbps-repository` artifact。将开发源解压到设备后，可通过 `sudo xbps-install -R /绝对路径/repository -Su` 测试。

更新配置阶段生成同版本的 Image、DTB、initramfs 和模块，再切换 extlinux 配置。已有可用条目会保留在 U-Boot 菜单中。部署失败后可运行 `sudo xbps-reconfigure -f linux-sheng` 重试。改动内核或部署脚本时需递增 `scripts/kernel-sources` 中的版本或修订号。

## CI 缓存

U-Boot 按固定的上游提交和 GPT 布局缓存，命中后跳过 Nix 安装及编译。设备内核按源码、配置和构建脚本缓存，命中后直接用 Image、DTB 和模块打包。内核有变更时，ccache 会尝试复用同一 ARM64 runner 系列的编译结果，并在日志输出命中统计。Void 用户态每次都从官方软件源更新。Noctalia、Greeter、Umbriel 和 Luciole 从锁定的源代码构建为 aarch64 XBPS 包，成品缓存供两种 Wayland 镜像复用。主分支发布这些包供滚动更新。

单双系统和五种镜像配置共享内核及 ccache 键。普通分支可恢复本分支和默认分支缓存，PR 还可以恢复目标分支缓存。PR 写入的缓存属于该 PR 的合并引用，仅供同一个 PR 重跑读取。
