# Itemerness

Itemerness 是一个面向现代 Bukkit 生态的物品平台，同时以 Folia 与 Canvas 兼容为硬约束。服务器保存稳定的物品身份和实例数据；玩家收到的名称、Lore、语言和主题，则在出站时按观察者即时生成。

> 当前状态：阶段 0–3 的插件功能代码已经落地，精确 `26.1.2` direct NMS release gate 已启用。Catalog、Brigadier 命令、Bukkit 绑定 API、PlaceholderAPI、i18n、五类主题路径和即时刷新均已实现；Java 25 下 469 项自动化测试，以及 Paper build 74、Folia build 8、Canvas build 876 的最终 craftr smoke 均已通过。可自托管的 Web 编辑器、控制面和浏览器实时预览已有初版，并可连接目标服务器取得 server-verified preview。人工点击交互和真实客户端像素验收仍待补齐，因此当前版本仍按实验性版本看待；`bitmap-canvas` 仍明确属于实验功能。

## 它解决什么问题

普通物品配置常把最终名称和 Lore 直接写进 `ItemStack`。这样会让已经流通的旧物品难以随翻译或样式更新，也无法让不同语言的玩家同时看到同一实例的不同展示。

Itemerness 把数据和展示分开：

| 层 | 保存什么 | 例子 |
| --- | --- | --- |
| 定义 | 材质、默认值、展示结构 | `itemerness:travel-token` 使用纸作为基础材质 |
| 实例 | 物品 ID、实例变量、已落定随机值 | 区域、次数、品质、唯一实例 ID |
| 玩家 | 语言、主题、资源包状态和业务 fact | `zh_cn`、等级 12、资源包已加载 |
| 投影 | 只发给某位玩家的名称、Lore 和外观 | 中文名称、自动换行、字符框饰 |

真实物品保持 canonical 形态；投影只是客户端临时副本，不写回背包、容器或数据库。

## 一个直观例子

服务器持有的旅行凭证可以只表达：

```text
item id: itemerness:travel-token
region: example:harbor
charges: 3
lore: empty
```

中文和英文玩家可以分别看到：

```text
港口旅行凭证               Harbor Travel Token
区域  港口                 Region  Harbor
次数  3                    Charges  3
```

两名玩家观察的是同一个服务端物品，实例数据不会因语言不同而复制或改变。

## 已实现的核心边界

- 物品身份和实例数据以 `minecraft:custom_data.itemerness` 下的直接 NBT 为权威来源。
- 权威物品不依靠 Lore 识别，也不保存 Itemerness 生成的 Lore。
- PDC 只能由 data key 逐项声明为低优先级、只读 fallback；Itemerness 不向 PDC 写权威数据。
- 玩家专属展示由精确版本 direct NMS adapter 完成，不使用 PacketEvents。
- Catalog 候选先完整编译和校验，再原子发布；失败时保留上一 revision。
- 管理命令通过 Paper Brigadier 生命周期注册。
- 外部插件通过绑定真实 Bukkit `Plugin` 的类型安全 API 集成；PlaceholderAPI 只提供已发布快照中的字符串。
- Plain、零材质字符框、原生 tooltip style、自动分段框和实验性 bitmap canvas 已有编译与投影实现。
- Web 编辑器可独立部署；插件配置 `editor.url` 与 `editor.token` 后会主动连接控制面，并只响应 `preview.compile`。没有连接服务器时，预览会明确标记为 `mock`。

## 默认示例

JAR 会解包五个完整示例，覆盖两种语言和五类主题路径。它们默认均为 `enabled: false`，避免首次安装就向正式 catalog 加入示例物品。需要试用时先启用条目，再执行校验、重载和给予命令。

## 从这里开始

- [快速开始](快速开始)
- [核心概念](核心概念)
- [配置概览](配置概览)
- [物品定义](物品定义)
- [数据与变量](数据与变量)
- [展示与多语言](展示与多语言)
- [布局与主题](布局与主题)
- [命令与权限](命令与权限)
- [PlaceholderAPI](PlaceholderAPI)
- [开发者 API](开发者-API)
- [Web 编辑器](Web-编辑器)
- [兼容性与测试](兼容性与测试)

准备在正式服务器使用前，请先查看[兼容性与测试](兼容性与测试)中尚未完成的运行时与客户端验收项。
