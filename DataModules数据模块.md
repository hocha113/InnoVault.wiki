> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [持久化与网络（章节索引）](https://innovault.wiki/cn/persistence/)
- [叙事场景编写](https://innovault.wiki/cn/narrative/scenarios/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-DataModules-System)

# DataModules 数据模块

> `DataModuleStore` 聚合并持久化多个带版本号的 `DataModule` 子类；每个模块是一组可序列化字段。

---

## 这是什么？何时使用？

**DataModules** 把玩法数据拆成多个独立、可版本化的 `DataModule` 子类，由 `DataModuleStore` 统一写入/读出一块 `TagCompound`。标签挂在 `ModPlayer`、`ModSystem` 或嵌进 `SaveContent`，由你决定。

**适合：**

- 玩家任务进度、好感、解锁列表
- 叙事标记（通过 `NarrativeProgressDataModule`）
- 世界事件、科技树等需要**分模块、带版本、可迁移**的存档字段

**不适合：**

- 需要独立 `.nbt` 文件路径的模组全局配置 → 用 [SaveContent 保存系统](https://github.com/hocha113/InnoVault/wiki/SaveContent保存系统)
- 仅多人联机、不需落盘的运行时状态 → 用 [SyncVar 网络同步](https://github.com/hocha113/InnoVault/wiki/SyncVar网络同步)

### 与 SaveContent / SyncVar 对比

| | **DataModules** | **SaveContent** | **SyncVar** |
|---|-----------------|-----------------|-------------|
| 持久化 | 是（由消费者写入 Terraria 存档钩子里的 `TagCompound`） | 是（独立 `.nbt` 文件） | 否 |
| 数据形态 | 多模块聚合，每模块独立 Key / 版本 | 单文件多实例，键为 `SavePrefix:Name` | 标注字段自动网络同步 |
| 典型挂载 | `ModPlayer` / `ModSystem` | `SaveMod`、自定义 `SaveWorld` | `ModPlayer` / `NPC` 等 |
| 最佳场景 | 任务、好感、叙事进度等**结构化玩法数据** | 跨世界模组设置、独立存档文件 | Boss 阶段、实时联机状态 |

---

## 五分钟快速上手

复制以下三段即可在玩家存档里持久化一个计数器：

```csharp
// 1) 模块
using InnoVault.DataModules;
public sealed class MyQuestData : DataModule { public int QuestStage; }

// 2) ModPlayer 挂载 Store
using Terraria.ModLoader.IO;
public class MyPlayer : ModPlayer {
    public DataModuleStore Modules { get; private set; } = new();
    public MyQuestData Quest => Modules.Get<MyQuestData>();
    public override void SaveData(TagCompound tag) => Modules.SaveData(tag);
    public override void LoadData(TagCompound tag) => Modules.LoadData(tag);
}

// 3) 业务读写
// Main.LocalPlayer.GetModPlayer<MyPlayer>().Quest.QuestStage++;
```

---

## 架构一览

```mermaid
flowchart LR
    MP[ModPlayer / ModSystem] --> Store[DataModuleStore]
    Store --> M1[MyQuestData]
    Store --> M2[NarrativeProgressDataModule]
    Store -->|SaveData / LoadData| Tag[TagCompound]
    Tag -->|Terraria 存档钩子| Save[世界 / 玩家存档]
    Registry[DataModuleRegistry] -.->|读档按 Key 补齐| Store
```

| 组件 | 说明 |
|------|------|
| `DataModule` | 模块基类，继承 `VaultType<DataModule>`，由 tModLoader 自动加载并注册 |
| `DataModuleStore` | 按作用域持有模块实例，提供 `SaveData` / `LoadData` |
| `DataModuleRegistry` | 全局 SaveKey → 类型映射，读档时按 Key 自动补齐模块 |
| `DataModuleReflector` | 默认反射序列化（内部使用） |
| `NarrativeProgressDataModule` | 内置桥接：同时实现 `INarrativeProgressStore` |

### Store 作用域

| 作用域 | 挂载位置 | 示例 |
|--------|----------|------|
| 每玩家 | `ModPlayer` + `SaveData` / `LoadData` | 任务、好感、个人解锁 |
| 每世界 | `ModSystem` 世界存档钩子 | 世界 Boss 旗标、全局事件 |
| 模组全局 | 嵌进 `SaveMod` 的 `TagCompound`，或专用 `ModSystem` | 跨角色统计（少见） |

---

## Level 1 — Hello World

最小模块 + `ModPlayer` 存档（见上方五分钟示例）。要点：

- 模块需**公共无参构造函数**
- `SaveKey` 默认为 `ModName/TypeName`，跨模组不可使用短类名
- `DataModuleStore` **不绑定持久化位置**；存到哪里由你的 `SaveData` / `LoadData` 钩子决定

---

## Level 2 — 常见模式

### 字段特性与忽略运行时缓存

```csharp
public sealed class MyQuestData : DataModule
{
    public bool FirstMet;
    public int QuestStage;

    [DataModuleName("state", "OldState")]  // 自定义键名 + 旧键别名（字段改名迁移）
    public int State;

    [DataModuleIgnore]  // 不参与默认反射保存
    public int RuntimeCache;
}
```

### 多人：`CopyClientState`

```csharp
public override void CopyClientState(ModPlayer targetCopy)
    => ((MyPlayer)targetCopy).Modules = Modules.Clone();
```

### 世界级 Store（`ModSystem`）

```csharp
public class WorldStorySystem : ModSystem
{
    public DataModuleStore Modules { get; private set; } = new();

    public override void SaveWorldData(TagCompound tag) => Modules.SaveData(tag);
    public override void LoadWorldData(TagCompound tag) => Modules.LoadData(tag);
}
```

### 与 Narrative 进度桥接

```csharp
using InnoVault.DataModules.Integrations;
using InnoVault.Narrative.Services;

public override void OnEnterWorld() {
    NarrativeServices.Progress = Player.GetModPlayer<MyPlayer>().Modules.Get<NarrativeProgressDataModule>();
}
```

### 业务侧读写示例

```csharp
public sealed class FavorData : DataModule
{
    public int GuideFavor;
    public List<int> UnlockedNpcIds = [];
}

// NPC 对话按钮
var favor = Main.LocalPlayer.GetModPlayer<StoryPlayer>().Modules.Get<FavorData>();
favor.GuideFavor += 10;
```

---

## Level 3 — 进阶

### 自定义序列化与版本迁移

重写 `SaveData` / `LoadData` 且**不调用 base**，即可完全接管格式。`LoadData(tag, loadedVersion)` 的 `loadedVersion` 来自存档中的 `__v`，可与 `Version` 属性对比做迁移：

```csharp
public override int Version => 2;

public override void LoadData(TagCompound tag, int loadedVersion) {
    if (loadedVersion < 2) {
        // 从旧字段迁移到新字段
    }
    base.LoadData(tag, loadedVersion);
}
```

### 自定义 `Clone()`

模块含反射无法处理的引用图时，重写 `Clone()` 做深拷贝。

### `DataModuleRegistry`

| 成员 | 说明 |
|------|------|
| `Types` | 所有已发现模块类型 |
| `EnsureBuilt()` | 懒构建映射 |
| `TryCreate(key)` | 按 SaveKey 创建新实例 |

注册在 InnoVault `PostSetupContent` 阶段自动构建；卸载时清理。`Get<T>()` 若类型未注册（`CanLoad()` 为 false 或未 autoload），会警告且**读档时不会自动恢复**。

---

## API 速查

### DataModule

| 成员 | 说明 |
|------|------|
| `SaveKey` | 序列化键，默认 `ModName/TypeName` |
| `Version` | 模块数据版本，默认 `1` |
| `SaveData(tag)` | 写出字段，默认走反射 |
| `LoadData(tag, loadedVersion)` | 读入字段 |
| `Reset()` | 重置为默认值 |
| `Clone()` | 深拷贝模块实例 |

### DataModuleStore

| 方法 | 说明 |
|------|------|
| `Get<T>()` | 获取或懒创建指定类型模块 |
| `TryGet<T>(out T)` | 尝试获取已存在模块（不创建） |
| `GetByKey(string key)` | 按 SaveKey 查找 |
| `Add(DataModule module)` | 显式加入实例；SaveKey 冲突会记录错误 |
| `SaveData(tag)` | 写出全部模块（含 `__dmVersion` 与各模块 `__v`） |
| `LoadData(tag)` | 读入；先 Reset 现有模块，再按 Key 补齐未创建模块 |
| `Clone()` | 深拷贝整个 Store |
| `Reset()` | 重置全部模块字段（保留实例） |
| `Clear()` | 清空全部模块实例 |
| `Modules` | 当前持有的所有模块只读集合 |

### 特性

| 特性 | 作用 |
|------|------|
| `[DataModuleIgnore]` | 标记字段 / 属性不参与默认保存 |
| `[DataModuleName("name", "oldAlias")]` | 自定义持久化键名；读取时依次尝试 `Name` 与 `Aliases` |

### 默认反射序列化支持的类型

| 类型 | 说明 |
|------|------|
| `bool`, `int`, `long`, `float`, `double`, `string` | 标量 |
| 任意 `enum` | 按 int 存储 |
| `Item` | 通过 `ItemIO` |
| `TagCompound` | 嵌套标签 |
| `IList<T>` / `List<T>` | 上述标量 / enum / Item / TagCompound 的列表 |

### 存档结构

```
TagCompound (由消费者写入 ModPlayer 等)
 ├─ "__dmVersion" : 1          // Store 格式版本
 └─ "YourMod/MyQuestData" : TagCompound
      ├─ "__v" : 1              // 模块 Version
      ├─ "FirstMet" : bool
      └─ "state" : int
```

---

## 常见错误与 FAQ

| 问题 | 原因 / 解法 |
|------|-------------|
| 读档后模块字段全是默认值 | 模块类型未 autoload 或 `CanLoad()` 返回 false；检查日志警告 |
| 两个模组数据互相覆盖 | `SaveKey` 用了短类名；应使用默认的 `ModName/TypeName` |
| 多人客户端数据不同步 | DataModules 只负责**存档**；运行时同步请用 SyncVar 或在服务端权威写入后再存档 |
| 复杂嵌套对象保存失败 | 超出反射支持范围；重写 `SaveData` / `LoadData` |
| Narrative 进度重启后丢失 | 未设置 `NarrativeServices.Progress` 为持久化 Store；见 `NarrativeProgressDataModule` |
| `CopyClientState` 后引用共享 | 必须用 `Modules.Clone()`，不要直接赋值引用 |

---

## 相关模块

- [SaveContent 保存系统](https://github.com/hocha113/InnoVault/wiki/SaveContent保存系统) — 独立 NBT 文件持久化
- [Narrative 叙事系统](https://github.com/hocha113/InnoVault/wiki/Narrative叙事系统) — 可通过 `NarrativeProgressDataModule` 接入
- [SyncVar 网络同步](https://github.com/hocha113/InnoVault/wiki/SyncVar网络同步) — 运行时状态同步（与存档互补）
- [Actor 实体系统](https://github.com/hocha113/InnoVault/wiki/Actor实体系统) — 实体状态常与 DataModules 分工：存档 vs 运行时

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [Actor实体系统](https://github.com/hocha113/InnoVault/wiki/Actor实体系统) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [Narrative叙事系统](https://github.com/hocha113/InnoVault/wiki/Narrative叙事系统) |
