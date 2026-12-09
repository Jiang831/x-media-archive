# 第三方声明

随镜像分发的第三方组件适用各自的许可证。本次镜像使用的软件包版本以对应源码发行所附的双架构清单为准。

- Python 官方容器镜像包含 CPython、pip 和 Debian 基础包。CPython 的许可位于 `/usr/local/lib/python3.12/LICENSE.txt`。pip 及其打包依赖的版权与许可随 Python 的发行元数据和 pip 厂商目录交付。
- Waitress 为 Web 运行依赖，适用 ZPL-2.1。版权与许可文本位于 `/opt/xma/packages/` 下的 Waitress 发行元数据目录。
- FFmpeg 使用 Debian 二进制包。实际分发版本的版权和许可位于 `/usr/share/doc/ffmpeg/copyright`。其他 Debian 包的版权和许可位于 `/usr/share/doc` 及 `/usr/share/common-licenses`。
- gallery-dl 和 yt-dlp 是独立进程。镜像首次运行后从官方 PyPI 下载引擎和依赖，装入持久化目录中的独立虚拟环境。

[第三方对应源码及校验清单](https://github.com/Jiang831/x-media-archive/releases/tag/source-v2.0.0-preview.2)
