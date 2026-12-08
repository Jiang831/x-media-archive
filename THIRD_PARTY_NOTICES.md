# 第三方组件及对应源码

适用于 X Media Archive 独立版 v2.0.0-preview.1 的 linux/amd64 和 linux/arm64 镜像。

| 组件 | 发行材料 |
| --- | --- |
| Debian 12 和系统包 | 版权及许可证位于容器的 /usr/share/doc 和 /usr/share/common-licenses。源码包含两架构的软件包清单，以及每个版本的 Debian 源码、补丁和构建规则。 |
| FFmpeg 5.1.9-0+deb12u1 | Debian 构建启用了 GPL 模块。FFmpeg 的许可证和版权位于 /usr/share/doc/ffmpeg/copyright。完整的对应源码及 Debian 构建材料在下方源码包的 debian/source-debian-ffmpeg.tar.gz。 |
| CPython 3.12.16 和 pip 25.0.1 | Python 许可证位于 /usr/local/lib/python3.12/LICENSE.txt。pip 许可证随发行元数据提供。对应源码在下方源码包的 python 目录。 |
| Waitress 3.0.2 | 适用 ZPL-2.1，版权及许可证位于 /opt/xma/packages/waitress-3.0.2.dist-info。对应源码在下方源码包的 python 目录。 |

首次运行时，Worker 从 PyPI 下载并验证 gallery-dl、yt-dlp 及其依赖。引擎由各自上游发行，适用各自的许可证。[gallery-dl](https://pypi.org/project/gallery-dl/) · [yt-dlp](https://pypi.org/project/yt-dlp/)

免费获取两种架构镜像的对应源码，并核对 [校验清单](https://github.com/Jiang831/x-media-archive-public/releases/download/source-v2.0.0-preview.1/SHA256SUMS.txt)。[下载对应源码](https://github.com/Jiang831/x-media-archive-public/releases/download/source-v2.0.0-preview.1/corresponding-source.zip)
