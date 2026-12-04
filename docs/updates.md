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

## Fork 镜像如何滚动更新

按当前构建逻辑，fork 仓库从名为 `main` 的分支构建时，也会在镜像中配置本项目的设备源和公钥。软件源地址固定为 `https://murkiness4095.github.io/void-sheng/xbps`。刷入后联网运行以下命令，即可同时更新 Void 官方软件包与本项目发布的设备包。

```sh
sudo xbps-install -Su
```

这种方式适合自行构建镜像后继续跟随本项目更新。fork 中自行修改的同名设备包，后续可能被本项目软件源中的版本覆盖。其他分支及 PR 构建是否带设备源，取决于工作流传给构建脚本的 `SHENG_USE_REPOSITORY`。当前工作流仅在 `refs/heads/main` 设置该值为 true。

### 独立维护设备软件源

独立发布更新需要同步配置以下项目。

1. 为 fork 启用 GitHub Pages，并使用 GitHub Actions 部署。
2. 生成自己的 XBPS RSA 签名密钥，将私钥保存为 Actions Secret `SHENG_XBPS_SIGNING_KEY`。
3. 将公钥导出为 XBPS 信任的 plist 文件，提交到 `keys/`，并修改 `scripts/build-image` 中的 `public_key` 路径。构建脚本会核对私钥与该公钥是否匹配。
4. 将 `scripts/build-image` 写入 `/etc/xbps.d/20-sheng.conf` 的地址改为自己的 Pages 软件源地址。
5. 确认主分支 push 构建成功签名并发布索引和包，再用 fork 镜像验证 `sudo xbps-install -Su`。

fork 不会继承上游仓库的 Actions Secrets。缺少签名密钥时，镜像构建仍可生成本地设备包，但主分支 push 后的软件源发布任务会在签名检查处失败。当前代码不会自动为 fork 生成密钥或切换软件源地址。

已刷入的设备需要另行迁移到新的公钥和软件源。请先通过可信渠道核对新公钥，再安装到 `/var/db/xbps/keys/` 并修改 `/etc/xbps.d/20-sheng.conf`。镜像重新构建不会自动改变现有设备上的软件源配置。

## 内核候选确认与固定回退

启动菜单与 Arch-sheng 的当前实现保持一致，提供新版候选内核和一个 fallback 旧内核。新内核启动并检查正常后，运行：

```sh
sudo sheng-boot confirm
```

从 U-Boot 选择旧内核并正常启动后，可以将旧内核固定为默认项：

```sh
sudo sheng-boot rollback
```

重新安装同版本内核会保留该选择。安装不同版本会选中新候选，并保留旧回退项。需要再次尝试当前候选时运行 `sudo sheng-boot retry`。启动项部署失败时运行 `sudo sheng-boot install`，原来的无参数调用也继续可用。

安装时保留候选、回退和当前运行内核的文件与模块，清理其他 Sheng 内核版本。确认记录用于避免连续更新覆盖尚可使用的回退内核。这套新流程仍需在 Void 实机验证更新、重启、确认和回退。
