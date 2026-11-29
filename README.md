# motion.tools (Antragsgrün) for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://motion.tools/
- Docker 镜像：`tobiashoessl/antragsgruen:4.18.1-full`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

官方 Compose 依赖 MariaDB、Redis、Web、后台任务和清理任务；Web 容器 80 端口映射到 TOS 端口 10054。`motion_config` 持久化 `/var/www/html/config`（包含安装密钥和站点配置），`motion_mysql_data` 持久化数据库。

生产部署前请替换 Compose 中的数据库密码和随机种子；本仓库不包含真实凭据。

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。

