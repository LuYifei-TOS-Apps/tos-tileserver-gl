# TileServer GL for TOS

TileServer GL serves tile archives and configured maps from the NAS.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine. From the NAS, use `http://127.0.0.1:19185/`.
2. Open the bundled tile data named **example**. The starter archive contains one synthetic raster tile and works offline. The tile URL is `/data/example/0/0/0.png`.
3. Use Docker Manager or a NAS terminal to copy your MBTiles or PMTiles archives into the container's mounted `/data` directory. Update `/data/config.json` to register the archives and any local styles, then restart the container. The `node` user needs read access to the added files.
4. Back up the Docker volume mounted at `/data` and verify TOS data options before uninstalling. For other devices, configure a TLS proxy and set `TILESERVER_GL_ALLOWED_HOSTS` to the hostnames used by the proxy and NAS health check. Configure access controls before sharing private map data.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机使用 `http://127.0.0.1:19185/`。内置 `example` 包含一个离线示例瓦片，地址为 `/data/example/0/0/0.png`。

将 MBTiles 或 PMTiles 文件拷贝到容器挂载的 `/data` 目录，编辑 `/data/config.json` 注册归档和地图样式后重启。确保 `node` 用户可读取这些文件，并备份 `/data` 对应的 Docker 卷。通过 HTTPS 代理向其他设备提供服务时，请在 `TILESERVER_GL_ALLOWED_HOSTS` 保留本机检查所需的地址并添加代理使用的域名。

[Upstream / 上游项目](https://github.com/maptiler/tileserver-gl) · [Config file / 配置文件](https://tileserver.readthedocs.io/en/latest/config.html) · [License / 许可证](https://github.com/maptiler/tileserver-gl/blob/v5.7.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
