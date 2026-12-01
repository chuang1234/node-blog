# Docker 操作指南

本文说明如何使用 Docker Compose 单独启动、停止、重启本项目的前端与后端服务。

以下命令均在项目根目录（`docker-compose.yml` 所在目录）执行。

---

## 1. 服务构成

| 服务名 | 说明 | 对应目录 |
| --- | --- | --- |
| `db` | MySQL 8.0 数据库 | 官方镜像 |
| `server` | 后端服务（Node/Express） | `server/` |
| `web` | 前端静态资源 + nginx 反向代理 | `web/` |

依赖关系：`web` 依赖 `server`，`server` 依赖 `db`（需通过健康检查）。

---

## 2. 后端（server）

```bash
docker compose start server      # 启动
docker compose stop server       # 停止
docker compose restart server    # 重启
```

## 3. 前端（web）

```bash
docker compose start web
docker compose stop web
docker compose restart web
```

## 4. 前后端一起操作

```bash
docker compose start web server
docker compose stop web server
docker compose restart web server
```

---

## 5. 注意事项

### 5.1 `start` 与 `up -d` 的区别

`docker compose start` 只启动已创建好的容器，**不会自动拉起依赖服务**。例如停止 `db` 后单独 `start server`，后端会因连不上数据库而起不来。

若希望按依赖关系自动拉起（compose 已配置 server 需等待 db 健康检查通过），使用 `up -d`：

```bash
docker compose up -d server    # db 未运行时会自动先启动并等待健康
docker compose up -d web       # 会自动确保 server 也在运行
```

### 5.2 修改代码后使改动生效

`restart` 只重启容器，镜像不会更新。前后端代码修改后需重新构建镜像：

```bash
docker compose up -d --build server   # 重新构建并启动后端
docker compose up -d --build web      # 重新构建并启动前端
```

例外：`web/nginx.conf` 为运行时挂载（只读 volume），修改后只需：

```bash
docker compose restart web
```

无需重新 build 镜像。

### 5.3 单独停机的影响

- 停止 `server` 时前端页面仍可访问，但接口请求会失败（nginx 反代返回 502/504）。
- 停止 `db` 时后端接口全部报错，建议按 `web → server → db` 的顺序停止，按 `db → server → web` 的顺序启动（或直接使用 `up -d` 由 compose 自动处理）。

---

## 6. 常用辅助命令

```bash
docker compose ps                          # 查看各服务运行状态
docker compose logs -f server              # 跟踪后端日志
docker compose logs -f web                 # 跟踪前端/nginx 日志
docker compose down                        # 停止并删除所有容器（数据卷保留）
docker compose down -v                     # 停止并删除所有容器和数据卷（数据库数据会丢失，慎用）
```
