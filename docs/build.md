# 构建与发布

[项目首页](../README.md) · [English](build.en.md)

## Actions 里选哪一项

| 工作流 | 什么时候用 |
| --- | --- |
| [Build Void Sheng (single boot)](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-single.yml) | 构建单系统，根分区为 `userdata` |
| [Build Void Sheng (dual boot)](https://github.com/Murkiness4095/void-sheng/actions/workflows/build-dual.yml) | 构建 Android / Void 双系统，根分区为 `linux` |
| Build Void Sheng image (reusable) | 上面两个入口共同调用。它负责缓存、U-Boot、XBPS 包与镜像打包，只接收工作流调用 |

选择前两项之一，点击 **Run workflow**，分支选 `main`。完成后在同一轮运行的 **Artifacts** 下载对应的 `void-sheng-<分区>-<profile>`。包内含 U-Boot、Android sparse 根镜像和 `SHA256SUMS`。 [安装指南](install.md)

## 手动构建参数

| 参数 | 默认 | 用途 |
| --- | --- | --- |
| `profile` | `tty` | 可选 `tty`、`kde`、`gnome`、`niri`、`umbriel` |
| `username` | `sheng` | 镜像登录账号 |
| `password` | `sheng` | 镜像登录密码。直接填写的值会进入运行元数据 |
| `use_custom_password` | 关闭 | 勾选后使用仓库 Actions secret `SHENG_IMAGE_PASSWORD`，覆盖表单的 `password` |

用 Secret 时，先在仓库 **Settings → Secrets and variables → Actions** 创建 `SHENG_IMAGE_PASSWORD`。勾选后必须配置该 Secret。首登方式见[安装指南](install.md#首次启动与验收)。

## 触发与发布

- PR 自动构建双系统 TTY，用于检查改动。
- 推送到 `main` 自动构建双系统 TTY，并在构建成功后把签名的 XBPS 设备仓库部署到 GitHub Pages。
- 手动构建可选两个布局和五种配置。安装镜像通过 Actions artifacts 分发。

## 缓存

两种布局和五种配置复用内核产物及 ccache。U-Boot 按目标分区和固定上游提交单独缓存。Noctalia、Noctalia Greeter、Umbriel 和 Luciole 从锁定源码编译成 aarch64 XBPS 包，构建成品可以在 Niri 和 Umbriel 镜像间复用。镜像的 Void 用户态每次从官方源更新。

同一仓库内，分支可以读取自己和默认分支的缓存。PR 还可以读取目标分支缓存，PR 创建的缓存仅能由同一个 PR 的重跑恢复。 [GitHub Actions 缓存范围](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#restrictions-for-accessing-a-cache)

U-Boot 的临时传递产物在镜像任务下载后删除。刷机所需文件统一放在完整镜像包中。运行尚未结束时可能短暂看到 `internal-uboot-…` 产物。
