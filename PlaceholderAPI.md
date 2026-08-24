# PlaceholderAPI

Itemerness 内置 identifier 为 `itemerness` 的 PlaceholderAPI expansion。PlaceholderAPI 是可选 soft dependency：不存在时 Itemerness 正常启用；稍后启用或重载 PlaceholderAPI 时，Itemerness 会重新注册 expansion。

不需要 `placeholders.yml`，identifier 和路由不可改名。

## 固定路由

```text
%itemerness_catalog_revision%
%itemerness_locale%
%itemerness_theme%
%itemerness_asset_profile%
%itemerness_mainhand_present%
%itemerness_mainhand_id%
%itemerness_mainhand_instance_id%
%itemerness_mainhand_name_plain%
%itemerness_mainhand_data_<namespace:key>%
%itemerness_offhand_present%
%itemerness_offhand_id%
%itemerness_offhand_data_<namespace:key>%
```

例如：

```text
%itemerness_mainhand_data_example:quality%
%itemerness_mainhand_data_example:attack-damage%
```

`mainhand_data_` 或 `offhand_data_` 后的全部文本会作为 namespaced data key 解析。

## 返回内容

| 路由 | 内容 |
| --- | --- |
| `catalog_revision` | 当前已发布 catalog revision；没有玩家参数时也可返回 |
| `locale` | 玩家已发布 viewer snapshot 的 locale |
| `theme` | Viewer API 覆盖或全局默认 theme key |
| `asset_profile` | 当前资源包 asset profile |
| `*_present` | 对应手部是否为有效受管物品 |
| `*_id` | 受管 item ID |
| `mainhand_instance_id` | 主手 unique instance ID；无值时为空 |
| `mainhand_name_plain` | 主手当前投影名称的纯文本 |
| `*_data_<key>` | 经 schema 授权和 formatter 处理的标量值 |

未知参数返回 `null`；已知参数但当前没有在线 snapshot、物品或值时返回空字符串。`present` 在已有玩家 snapshot 时返回 `true` 或 `false`。

## Data 暴露条件

通用 data placeholder 必须同时满足：

1. Key 存在于当前 schema；
2. `placeholder-api.exposed: true`；
3. `access.read` 为 `public`；
4. 值是标量；
5. 声明的 formatter 能成功生成当前 locale 的字符串。

有效值解析会包含逐键声明的只读 PDC fallback。List、compound、internal/owner-only data、raw NBT 和未公开 UUID 不会通过通用路由暴露。

## 线程与刷新

PlaceholderAPI callback 不读取在线背包，也不运行 presentation 编译器。Itemerness 在玩家 entity scheduler 中捕获主手、副手、locale、theme 和格式化 data，之后 callback 只按 UUID 读取不可变 snapshot。

Snapshot 会在加入、语言变化、手持变化、背包交互、资源包状态变化、catalog/fact 刷新和有界 heartbeat 中更新。因此结果是线程安全的已发布视图，不保证与同一 tick 内尚未处理的背包变化同步。

Itemerness 自己的 NMS 投影不会调用 PlaceholderAPI。需要影响物品展示的业务状态应通过 viewer fact API 发布。

## 何时使用 API

创建物品、读取 typed value、编辑实例、处理 list/compound、区分 typed denial 或修改实时槽位时，请使用[开发者 API](开发者-API)。PlaceholderAPI 只适合作为菜单、消息和计分板的字符串出口。
