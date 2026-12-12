# X Media Archive

独立的 X 媒体归档工具，支持 Docker 和群晖 Container Manager。X 名称仅用于说明支持的平台。

支持自动跳过封禁账号、手动停用与恢复、可恢复的回收站、连续滚动浏览记录和可视化定时计划。

## 下载和安装

从同一版发行下载 compose.yaml 和 env.example。将 env.example 改名为 .env，填写管理员密码和素材目录，和 compose.yaml 一起放进群晖项目目录。公开 GHCR 镜像支持匿名拉取，适用于 AMD64 和 ARM64。[下载 v2.0.3](https://github.com/Jiang831/x-media-archive/releases/tag/v2.0.3) · [全部版本](https://github.com/Jiang831/x-media-archive/releases) · [群晖安装、升级与回退](群晖部署.md)

从原私有版升级时，保留已有的 .env 和绑定目录，并保存旧版 compose.yaml 供回退。新装设备需要给容器运行用户分配目录读写权限。启动后，Worker 从官方 PyPI 获取归档引擎。

## 许可与源码

[独立应用使用许可](LICENSE) · [第三方声明和对应源码](THIRD_PARTY_NOTICES.md)
