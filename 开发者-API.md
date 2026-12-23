# 开发者 API

Itemerness 向 Bukkit Services Manager 注册的是 `BukkitItemernessApi`。下游插件必须先用自己的真实 `Plugin` 实例绑定，再取得 `BoundBukkitItemernessApi`；不要直接加载未绑定的 `ItemernessApi`。

当前项目尚未发布稳定 Maven 坐标。集成开发时应把同一构建的 Itemerness JAR/API 作为 `compileOnly` 依赖，并在运行时依赖 Itemerness；不要把 API 类 shade 进下游插件，否则 Bukkit service 类型会来自不同 class loader。

```yaml
depend:
  - Itemerness
```

## 取得绑定 API

Itemerness 会在调用方的 `PluginEnableEvent` 到达后激活该插件的 API 身份。因此不要在调用方自己的 `onEnable()` 内同步执行 `forPlugin(this)`；可以将绑定延后到下一个 global-region task：

```kotlin
import com.iroselle.itemerness.api.ApiCallResult
import com.iroselle.itemerness.api.ItemKey
import com.iroselle.itemerness.bukkit.api.BoundBukkitItemernessApi
import com.iroselle.itemerness.bukkit.api.BukkitItemernessApi
import org.bukkit.plugin.java.JavaPlugin

class ExamplePlugin : JavaPlugin() {
    lateinit var itemerness: BoundBukkitItemernessApi
        private set

    override fun onEnable() {
        server.globalRegionScheduler.run(this) {
            bindItemerness()
        }
    }

    private fun bindItemerness() {
        val service = server.servicesManager.load(BukkitItemernessApi::class.java)
            ?: error("Itemerness service is unavailable")

        itemerness = when (val result = service.forPlugin(this)) {
            is ApiCallResult.Success -> result.value
            is ApiCallResult.Denied -> error(
                "Itemerness binding denied: ${result.reason}: ${result.detail}",
            )
        }

        // Start features that use itemerness only after this point.
    }
}
```

调用插件应在 `plugin.yml` 中把 Itemerness 声明为依赖。只有在延后绑定成功后才能启动依赖 `itemerness` 的功能；插件尚未激活时调用会返回 `CALLER_NOT_ACTIVE`。绑定同时校验 Bukkit 对象身份、启用状态、生命周期 generation 和直接调用 class loader；插件停用后旧 facade、domain handle 和 viewer-fact lease 都会失效。

## Typed result

需要授权或平台边界的操作返回：

```kotlin
sealed interface ApiCallResult<out T> {
    data class Success<T>(val value: T) : ApiCallResult<T>
    data class Denied(
        val reason: ApiDenialReason,
        val detail: String,
    ) : ApiCallResult<Nothing>
}
```

`Denied` 是正常、可处理的结果，不应只靠捕获异常判断权限、schema、catalog 或槽位冲突。

```kotlin
val created = itemerness.createItem(ItemKey.parse("example:travel-token"))
when (created) {
    is ApiCallResult.Success -> logger.info("created ${created.value.type}")
    is ApiCallResult.Denied -> logger.warning(
        "create denied: ${created.reason}: ${created.detail}",
    )
}
```

`createItem` 只返回由调用方拥有的独立副本。之后若要写入玩家背包，调用方仍必须进入玩家 owning context；若要让 Itemerness 负责实时槽位编辑事务，请使用 `editPlayerSlot`。

## 可用能力

平台中立 facade：

- `findItem`、`items`
- `createDomainInstance`
- `readData`、`editDomainInstance`
- `requestRefresh`
- `itemDisplayName(key, locale)`（见 [物品名称](#物品名称)）
- `registerPreviewDataProvider`（见 [预览数据提供者](#预览数据提供者)）

Bukkit facade 额外提供：

- `createItem`
- `identifyItem`
- `readItemData`
- `editItem`
- `editPlayerSlot`
- `itemDisplayName(stack, locale)`
- `publishViewerFact`、`clearViewerFact`
- `reportResourcePackStatus`

`identifyItem` 对普通物品返回 `Success(null)`；保留 Itemerness 标记但内容损坏的物品返回 typed denial。

`editItem` 从输入创建并返回独立副本，不修改传入 `ItemStack`，也不会自动替换任何背包槽位。`editPlayerSlot` 则返回 `CompletionStage<ApiCallResult<BukkitSlotEditReceipt>>`，并在目标玩家 entity scheduler 中重新读取、校验和 compare-and-replace 六种受支持槽位：主手、副手和四件护甲。

Domain instance handle 是 caller-bound 的不透明内存句柄，适合一次集成流程，不是可持久化的物品替代品，也不能跨插件 facade 使用。

## 物品名称

`itemDisplayName` 返回指定语言的物品名称，纯文本，包含名称前后的片段，可用于聊天、排行榜或日志：

```kotlin
when (val name = itemerness.itemDisplayName(ItemKey.parse("example:sword"), "zh_cn")) {
    is ApiCallResult.Success -> player.sendMessage(Component.text(name.value))
    is ApiCallResult.Denied -> logger.warning("${name.reason}: ${name.detail}")
}
```

- 传入 `ItemKey` 时，片段读取定义数据和实例默认值；传入 `ItemStack` 时读取该物品自己的数据；
- 不含字形和主题样式；
- 找不到的语言按 catalog 的 fallback 链解析；
- 访问权限与 `identifyItem` 相同（`identify`）。

## Data 编辑示例

```kotlin
import com.iroselle.itemerness.api.DataKey
import com.iroselle.itemerness.api.IntegerDataValue
import com.iroselle.itemerness.api.ItemDataMutation
import com.iroselle.itemerness.bukkit.api.BukkitPlayerSlot

itemerness.editPlayerSlot(
    player,
    BukkitPlayerSlot.MAIN_HAND,
    listOf(
        ItemDataMutation.Set(
            DataKey.parse("example:charges"),
            IntegerDataValue(2),
        ),
    ),
).thenAccept { result ->
    when (result) {
        is ApiCallResult.Success -> logger.info(
            "edited revision ${result.value.identity.instanceRevision}",
        )
        is ApiCallResult.Denied -> logger.warning(
            "edit denied: ${result.reason}: ${result.detail}",
        )
    }
}
```

Completion 是异步边界。不要假定 callback 可直接访问其他 Bukkit entity、world 或 inventory；需要继续操作时仍应进入相应 owning context。

## Viewer fact

```kotlin
itemerness.publishViewerFact(
    player.uniqueId,
    ItemKey.parse("example:level"),
    IntegerDataValue(12),
)
```

Fact 必须在 `viewer-facts/*.yml` 声明 `api` provider，并通过 `write-viewer-fact` grant。多个插件对同一 viewer/key 发布时，最近一次有效贡献生效；清除该插件自己的贡献后，会显露前一个有效贡献。语义变化会安排该玩家刷新。

如果 fact 来源于 Bukkit 状态，读取该状态必须由调用方先在玩家 owning context 完成。API 和 Netty handler都不会替你在错误线程查询其他插件或玩家对象。

## 资源包状态上报

资源包由代理端下发时，后端服务器收不到客户端的资源包状态事件，玩家会一直停留在原版 profile。代理桥接插件可以把代理观测到的状态转交给 Itemerness：

```kotlin
import org.bukkit.event.player.PlayerResourcePackStatusEvent

val result = itemerness.reportResourcePackStatus(
    viewerId = player.uniqueId,
    packId = packIdSentByProxy,
    sha1 = sha1SentByProxy,
    status = PlayerResourcePackStatusEvent.Status.SUCCESSFULLY_LOADED,
)
```

- `(packId, sha1)` 必须精确匹配一个已启用且填写了 `pack-id`/`sha1` 的 binding，否则返回 `RESOURCE_PACK_BINDING_NOT_FOUND`。上报不能凭空创造 asset profile；成功回执会给出命中的 binding 与 asset profile。
- 需要 `report-resource-pack` grant，默认拒绝，并按命中 binding 的 namespace 授权：

```yaml
api:
  grants:
    - plugin: ExampleProxyBridge
      actions: [report-resource-pack]
      resource-pack-namespaces: [example]
```

- 上报与本服状态事件写入同一份会话状态：`SUCCESSFULLY_LOADED` 激活 profile，其他状态回到原版 profile。

信任与生命周期：

- 匹配 binding 只是一致性检查，不是认证。任何能调用 API 的插件都能写出配置中的 id 与 hash；信任来自 grant，获授权的插件就成为“该客户端已加载资源包”的权威来源；
- 只接受来自代理的状态。客户端可以自己向后端发送 plugin message；若桥接经 plugin messaging 转发，必须只接受代理侧通道，拒绝客户端可注入的消息；
- 状态按后端会话保存。代理切服后，新后端从原版 profile 开始，需在每次连接到后端时重新上报，而不只是登录时上报一次；
- 只在代理确实观测到 `SUCCESSFULLY_LOADED` 后上报，“已接受”或“已下载”不等于“已加载”。

如果资源包是强制的、玩家不加载就无法进服，可以不写桥接插件，改用 binding 的 `delivery: assumed`，见 [布局与主题](布局与主题#资源包状态)。

## 预览数据提供者

插件在运行时会为物品计算数据（模板词条、强化、镶嵌、技能数值等），编辑器预览默认看不到这些值。注册预览数据提供者后，编辑器可以按“场景”请插件为正在编辑的草稿计算这些值：

```kotlin
class RpgPreviewProvider(private val rules: () -> RuleSnapshot) : PreviewDataProvider {
    override val revision: String get() = rules().revision   // 配置重载后必须变化

    override fun scenarios(item: PreviewItem): List<PreviewScenario> = listOf(
        PreviewScenario("base", "基础模板"),
        PreviewScenario("build", "构筑", listOf(
            PreviewParameter("enhancement", "强化等级", PreviewParameterType.IntegerType, true, emptyList(), 0.0, 30.0, null),
            PreviewParameter("affixes", "词条", PreviewParameterType.ListOf(PreviewParameterType.TextType), true, listOf("fire/1", "ice/2"), null, null, null),
        )),
    )

    override fun provide(request: PreviewDataRequest): PreviewDataResult {
        val template = request.item.readData(DataKey.parse("example:template"))   // 草稿的定义级数据
        val values = rules().compute(template, request.scenario, request.parameters)
            .filterKeys(request.item::declares)   // 只返回草稿声明的 key
        return PreviewDataResult(values)   // Map<DataKey, ItemDataValue>，只返回有值的 key
    }
}

val registration = (itemerness.registerPreviewDataProvider(RpgPreviewProvider(rules)) as ApiCallResult.Success).value
```

规则：

- **线程与纯度**：在编辑器 API 的异步线程上调用，不在任何区域线程上。只能读取请求参数和插件自己的不可变配置快照；不要访问世界、实体、玩家、背包或 `ItemStack`，不要把工作排到区域线程再等待结果，并且要能并发调用；
- **输入**：`request.item` 是草稿中的定义（含未保存修改）。`readData` 只返回定义级数据（含 schema 默认值），并按与 `readData` 相同的规则授权。请按草稿计算，不要用 key 去查已部署的定义，否则预览会悄悄显示旧定义；
- **输出**：返回带类型的值，不是格式化好的文字，排版、格式、主题与测量仍由 Itemerness 负责。每个 key 的 `access.write` 必须包含该插件的 `plugin:<Name>`，且 `access.yml` 授予 `edit-data`，与 `editDomainInstance` 的规则相同；最多 256 个值。草稿物品没有声明的 key（`request.item.declares(key)` 为 false）会被单独丢弃并附一条说明，其余值照常生效；
- **构造函数**：`PreviewScenario`、`PreviewParameter`、`ListOf`、`PreviewDataResult` 的公开构造函数不带默认参数，只提供几个常用的重载（例如 `PreviewParameter(id, label, type)`），其他情况请写出全部参数。原因是带默认参数的构造函数在字节码里引用 Kotlin 标准库的 `DefaultConstructorMarker`，而自带未重定位 Kotlin 标准库的插件会因为两个类加载器各有一份该类而报加载器约束冲突；
- **限制**：单次调用 250 ms，在独立的有界线程池中执行。超时、异常、参数不符合声明、越权 key 或类型不符时，预览给出诊断并显示不含这些值的物品，不会写入任何东西；
- **参数**：编辑器按声明的类型与范围校验后才调用 `provide`，可选参数缺省时不出现在 `parameters` 中，由插件自行采用默认值；`defaultValue` 只是编辑器中的建议值。参数在请求中以与 data 值相同的带类型形式传输，long 不会丢精度；
- **生命周期**：每个插件一个提供者，再次注册会替换；插件停用时自动注销，`registration.unregister()` 可以提前注销；
- **缓存**：`revision` 进入预览缓存键。配置重载后改变它，旧的预览就会失效，而不是继续显示为当前结果。

## `access.yml`

```yaml
api:
  grants:
    - plugin: ExampleConsumer
      actions: [identify, create, read-data, edit-data, request-refresh]
      item-namespaces: [example]
      data-namespaces: [example]
```

Viewer fact 写入还需要 `write-viewer-fact` 和 `viewer-fact-namespaces`；资源包状态上报需要 `report-resource-pack` 和 `resource-pack-namespaces`。Grant 只是一层本地治理；data key 自己的读写策略、类型、范围、scope、catalog revision 和槽位冲突检查仍会执行。

## 公共边界

公共 API 不暴露 NMS `ItemStack`、`CompoundTag`、packet、channel 或 raw canonical NBT。Minecraft ABI 适配器升级不应要求下游插件直接依赖 NMS。
