# 滚动更新与内核回退

[项目首页](../README.md) · [English](updates.en.md)

## 日常更新

从 `main` 构建的镜像已配置 Void 官方软件源和 Void Sheng 设备软件源。联网后一起更新。

```sh
sudo xbps-install -Su
```

设备源通过 GitHub Pages 发布，公钥指纹是 `b6:0e:3b:d8:fa:8c:c2:23:24:a1:af:b8:97:32:23:14`。板级包包括 `linux-sheng`、`sheng-firmware`，以及主分支构建发布的 Noctalia 套件。 [软件源索引](https://murkiness4095.github.io/void-sheng/xbps/aarch64-repodata)

## 更新失败与内核回退

XBPS 配置新内核时，先部署同版本的 Image、DTB、模块和 initramfs，再切换 extlinux 配置。更新失败时可重试。

```sh
sudo xbps-reconfigure -f linux-sheng
```

如果新内核无法启动，在 U-Boot 平板按键菜单选择带 `fallback` 的旧内核入口。进入系统后，用 `uname -r` 核对实际启动的版本。回退入口恢复旧内核和对应模块，已安装的用户态和固件仍保持 XBPS 的版本。

## 测试开发包

Actions 的 `xbps-repository` 产物可解压到设备本地目录，用于测试。主分支 push 构建签名后发布，手动和 PR 构建的产物供本地测试。

```sh
sudo xbps-install -R /absolute/path/to/repository -Su
```

更新启动部署脚本或内核时，递增 [内核版本或修订号](../scripts/kernel-sources)。外部桌面包版本维护在 [desktop-sources](../scripts/desktop-sources)。
