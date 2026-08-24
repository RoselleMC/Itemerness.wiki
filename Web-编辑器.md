# Web 编辑器

Itemerness 提供可自托管的初版 Web 编辑器。一个控制面同时提供浏览器界面、JSON API 和 WebSocket；Minecraft 服务器中的 editor agent 主动连接控制面，因此游戏服务器不需要开放入站端口。

浏览器可以编辑项目文档，并实时预览物品名称、Lore、语言、布局、主题和已挂载的资源包资产。预览来源会始终显示：

- **Server verified**：已配对服务器执行生产环境使用的 Kotlin catalog compiler，并返回 `preview.compile` 结果；
- **Mock agent**：没有可用服务器时，由控制面使用浏览器同源的预览组合器生成，结果标记为 `mock`，不会伪装成服务器验证。

浏览器预览便于快速迭代，但不能替代真实 Minecraft 客户端的像素和交互验收。

## 部署控制面

在仓库根目录执行：

```bash
cp editor/deploy/.env.example editor/deploy/.env
```

编辑 `editor/deploy/.env`，至少替换数据库密码和 token pepper。若通过域名访问，将 `PUBLIC_BASE_URL` 设置为实际 HTTPS 地址。然后启动：

```bash
docker compose \
  -f editor/deploy/compose.yaml \
  --env-file editor/deploy/.env \
  up --build -d
```

默认只绑定 `127.0.0.1:8080`。当前版本没有用户登录和 RBAC；需要让其他设备或服务器访问时，必须放在可信的身份认证反向代理之后，并由反向代理提供 HTTPS。不要直接把控制面端口暴露到公网。

## 配对服务器

在控制面所在主机创建 agent token：

```bash
curl -X POST http://127.0.0.1:8080/api/v1/agent/tokens \
  -H 'content-type: application/json' \
  -d '{"serverId":"my-server","name":"My server","environment":"development"}'
```

响应中的明文 token 只返回一次。把控制面的公开地址与 token 写入目标服务器的 `plugins/Itemerness/config.yml`：

```yaml
editor:
  url: "https://items.example.com"
  token: "${ITEMERNESS_EDITOR_TOKEN}"
```

`${ITEMERNESS_EDITOR_TOKEN}` 从服务器环境变量读取，可避免把凭据直接写进配置。非 loopback 地址必须使用 HTTPS；只有明确的 `localhost`、`127.0.0.1` 或 `::1` 允许 HTTP。

`url` 和 `token` 必须同时填写或同时留空。两项留空时插件完全按本地 YAML 工作，不连接编辑器。配对值在运行中不可切换：修改 URL、token、启用或停用配对后，都必须重启 Minecraft 服务器；`/itemerness reload` 不会轮换现有连接。

连接成功后，编辑器的服务器状态会显示已连接目标，预览徽标显示 **Server verified**。控制面找不到已连接目标、连接失败或 agent 超时时，会回退到明确标记的 **Mock agent** 结果。

## 当前能力边界

初版 editor agent 只接受 `preview.compile`。它不会执行控制台命令、调用任意 Bukkit API，也不会把浏览器内容发布到运行中的 catalog。

以下功能尚未实现：

- 发布、激活、回滚、审核和多服务器 rollout；
- deployable artifact 与 last-known-good artifact 的持久化；
- 草稿和 agent token 的持久化；
- 用户登录、RBAC、项目成员和审批策略。

控制面当前把草稿与 agent token 保存在内存中，重启会重置草稿并使已签发 token 失效。部署清单虽然包含 PostgreSQL，但当前版本尚未用它持久化这些数据。

预览与校验不会写入可部署 artifact，也不会修改服务器本地 catalog。正式内容仍通过服务器上的 YAML、`/itemerness validate` 和 `/itemerness reload` 管理。

资源包 ZIP 或客户端 JAR 默认在浏览器中解析，不会上传。控制面也可以按固定 `26.1.2` 清单代理经 SHA-1 校验的官方资源子集；隔离环境可关闭此功能。插件本体已支持其它 Minecraft 版本，但编辑器的 builtin font selector、原版资源清单与 tooltip profile 尚未随目标服务器版本切换，因此这些版本暂不应把浏览器或 server-verified 结果视为精确预览。
