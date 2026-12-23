# Sub2API 画布兼容版

本仓库发布基于 [Sub2API](https://github.com/Wei-Shaw/sub2api) 的非官方 Linux 兼容安装包和 SHA-256 校验文件。兼容版支持无限画布的共享身份、免登、钱包集成及旧版全局订阅。服务端密钥和站点配置需要独立配置。

## 下载与校验

在 [Releases](https://github.com/Zhao041215/sub2api-canvas-releases/releases) 中按版本选择 `canvas-vX.Y.Z`，下载适合当前平台的 `sub2api-canvas_X.Y.Z_linux_amd64.tar.gz` 和同一版本的 `checksums.txt`。将两个文件放在同一目录，运行 `sha256sum -c --ignore-missing checksums.txt`，确认下载的文件显示 OK。

已有兼容版的管理员可以在站内版本菜单检查更新。安装前备份程序、数据和配置，并验证升级所需的数据库迁移。GitHub 自动生成的 Source code 归档仅包含本仓库的说明和许可文件。

上游项目的许可文本见 [LICENSE](LICENSE)。
