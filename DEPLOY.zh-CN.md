# MusicBot PowerfulTS 整合版：用 Docker Compose 部署

此版本保留 PowerfulTS，合入 upstream v1.16.2 的网易云修复，并包含机器人绑定、扫码和歌单的网页修复。不包含测试服务器的账户、Cookie 或任何部署数据。

## 启动

在新主机的一个空目录里保存本仓库同版本的 `compose.yaml`。安装 Docker Engine 和 Compose 插件后运行：

```sh
docker compose pull
docker compose up -d
docker compose ps
```

在本机打开 `http://127.0.0.1:3000`，创建第一个管理员。要在局域网其他设备上打开，在 Compose 同目录创建 `.env`，将 `MUSICBOT_BIND_IP` 设置为新主机的**实际局域网 IP**，再运行 `docker compose up -d`。端口冲突时也可设置 `MUSICBOT_PORT`。不要把尚未创建管理员的 WebUI 直接暴露到公网。

如 GHCR 包为私有，先在部署主机运行 `docker login ghcr.io`，用有读取该包权限的 GitHub 账号和具有 `read:packages` 的 classic PAT 登录；不要把令牌放进 Compose 文件。公开的 GHCR 镜像不需要登录。

## 连接 TeamSpeak 与网易云

- TeamSpeak 是独立服务。到 MusicBot 的「机器人管理」创建实例，填机器人容器可访问的 TeamSpeak 地址和语音端口（默认 `9987/UDP`），再启动。不要填写 `127.0.0.1`，除非服务确实在同一个容器内。
- 若 TeamSpeak 和 MusicBot 分开部署，同步歌曲封面需要机器人与 TeamSpeak 客户端能访问 TeamSpeak 文件传输端口（默认 `30033/TCP`）。不必公开 ServerQuery。
- 「音乐账号」选择对应的机器人，扫码绑定用来点歌的网易云账号。网页个人网易云绑定只用于相应的个人功能。

新实例使用独立命名卷，第一次启动是全新的账号与配置。升级前备份数据卷；不要用 `docker compose down -v`，它会删除数据。在已有部署上切换镜像时，保留原有数据卷的挂载，并移除旧的 `/app/web/dist` 源码覆盖，让整合版自带的前端生效。
