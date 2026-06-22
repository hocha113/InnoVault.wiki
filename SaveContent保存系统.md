> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [持久化与网络（章节索引）](https://innovault.wiki/cn/persistence/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-SaveContent-Save-System)

# SaveContent 保存系统

> 基于 NBT（`TagCompound`）的保存框架；模组级与世界级持久化。

---

## 核心概念

保存系统由以下组件构成：

| 组件 | 说明 |
|-----|------|
| `ISaveContent` | 保存接口，定义保存/加载的最小契约 |
| `SaveContent<T>` | 泛型保存基类，提供完整的 NBT 文件读写能力 |
| `SaveMod` | 继承 `SaveContent<SaveMod>`，用于模组全局数据存储 |
| `TagCache` | 路径→`TagCompound` 缓存层，减少重复磁盘 I/O |

### 数据结构

保存文件采用嵌套 `TagCompound` 结构：

```
rootTag
 └─ "mod:YourModName"        (TagCompound)
      └─ "SavePrefix:Name"   (TagCompound)
           └─ 你的数据...
```

---

## 快速开始

### 1. 创建 SaveMod 子类（模组全局数据）

`SaveMod` 用于保存**游戏世界之外**的数据，如设置、统计信息等。其保存路径为 `VaultSave.RootPath/ModDatas/mod_{Mod.Name}.nbt`。

```csharp
using InnoVault.GameSystem;
using Terraria.ModLoader.IO;

public class MyModData : SaveMod
{
    public int TotalKills;
    public string LastPlayer;

    public override void SaveData(TagCompound tag) {
        tag["totalKills"] = TotalKills;
        tag["lastPlayer"] = LastPlayer ?? "";
    }

    public override void LoadData(TagCompound tag) {
        TotalKills = tag.GetInt("totalKills");
        LastPlayer = tag.GetString("lastPlayer");
    }
}
```

**注意**：`SaveMod` 不会自动调用保存/加载逻辑，需要你在合适的时机手动触发：

```csharp
// 保存（仅保存 MyModData 的数据，不影响其他实例）
SaveContent<SaveMod>.DoSave<MyModData>();

// 加载
SaveContent<SaveMod>.DoLoad<MyModData>();
```

### 2. 创建自定义 SaveContent（世界级数据）

如果需要独立的存储路径，可以定义新的泛型基类：

```csharp
public class SaveWorld : SaveContent<SaveWorld>
{
    // 所有继承 SaveWorld 的类共享同一个 .nbt 文件
    public override string SavePath => Path.Combine(VaultSave.RootPath, "WorldDatas", $"world_{Main.worldID}.nbt");
}

public class MyWorldData : SaveWorld
{
    public bool BossDefeated;

    public override void SaveData(TagCompound tag) {
        tag["bossDefeated"] = BossDefeated;
    }

    public override void LoadData(TagCompound tag) {
        BossDefeated = tag.GetBool("bossDefeated");
    }
}
```

---

## API 参考

### ISaveContent 接口

| 成员 | 类型 | 说明 |
|------|------|------|
| `ForceReload` | `bool` | 是否强制重新从磁盘加载（绕过缓存），默认 `false` |
| `LoadenName` | `string` | 在 NBT 文件中的标识键名 |
| `SavePath` | `string` | 存储文件的完整路径 |
| `SaveData(tag)` | `void` | 写入数据到 `TagCompound` |
| `LoadData(tag)` | `void` | 从 `TagCompound` 读取数据 |

### SaveContent&lt;T&gt; 属性与方法

| 成员 | 说明 |
|------|------|
| `SaveContents` | `List<T>` — 所有已注册实例 |
| `TypeToInstance` | `Dictionary<Type, T>` — 类型→实例映射 |
| `ModToSaves` | `Dictionary<Mod, List<T>>` — 模组→实例列表映射 |
| `SavePrefix` | 保存键前缀，默认为基类名（去掉泛型后缀） |
| `LoadenName` | 完整标识：`SavePrefix:Name` |
| `SavePath` | 文件路径，默认 `VaultSave.RootPath/content_{T}.nbt` |
| `HasSave` | 目标文件是否存在 |
| `GenericInstance` | 直接获取 `T` 类型的单实例 |

### 保存/加载方法

```csharp
// Global batch operations
SaveContent<T>.DoSave();              // 保存所有 T 类型实例到同一文件
SaveContent<T>.DoLoad(forceReload);   // 加载所有 T 类型实例

// Single instance operations (preferred)
SaveContent<T>.DoSave<TTarget>();     // 仅保存指定类型，不影响其他数据
SaveContent<T>.DoLoad<TTarget>();     // 仅加载指定类型

// ISaveContent interface operations
SaveContent<T>.DoSave(ISaveContent);  // 通过接口保存
SaveContent<T>.DoLoad(ISaveContent);  // 通过接口加载

// Get instance
SaveContent<T>.GetInstance<TTarget>();
```

### 生命周期钩子

| 钩子 | 参数 | 说明 |
|------|------|------|
| `PreSaveData(tag, style)` | `style`: 0=全局保存, 1=单例保存 | 返回 `false` 跳过本次保存 |
| `SaveData(tag)` | — | 写入自定义数据 |
| `PreLoadData(tag, style)` | `style`: 0=全局加载, 1=单例加载 | 返回 `false` 跳过本次加载 |
| `LoadData(tag)` | — | 读取自定义数据 |

### 文件工具方法

| 方法 | 说明 |
|------|------|
| `TryLoadRootTag(path, out tag, forceReload)` | 从路径加载 NBT，优先使用缓存 |
| `SaveTagToFile(tag, path)` | 将 `TagCompound` 写入 `.nbt` 文件 |
| `SaveTagToZip(tag, zipPath, addTimeStamp)` | 将 `TagCompound` 压缩保存为 `.zip` |
| `PruneBackups(baseZipPath, maxCount)` | 清理旧备份，默认保留最新 7 个 |

---

## TagCache 缓存机制

`TagCache` 是一个基于 `ConcurrentDictionary` 的线程安全缓存层：

- 最大缓存容量：**12** 条
- 淘汰策略：**FIFO**（先进先出）
- 写入保存时自动更新缓存
- 文件不存在会自动失效对应缓存

```csharp
// 手动操作缓存
TagCache.Set(path, tag);                // 写入/更新缓存
TagCache.TryGet(path, out var tag);     // 尝试读取缓存
TagCache.Invalidate(path);              // 使指定路径缓存失效
TagCache.Clear();                       // 清空所有缓存
```

---

## 完整使用示例

```csharp
using InnoVault.GameSystem;
using Terraria.ModLoader;
using Terraria.ModLoader.IO;

// 1. 定义数据类
public class PlayerStats : SaveMod
{
    public int PlayTime;
    public float BestDamage;

    public override void SaveData(TagCompound tag) {
        tag["playTime"] = PlayTime;
        tag["bestDamage"] = BestDamage;
    }

    public override void LoadData(TagCompound tag) {
        PlayTime = tag.GetInt("playTime");
        BestDamage = tag.GetFloat("bestDamage");
    }
}

// 2. 在需要时手动存取
public class MySystem : ModSystem
{
    public override void OnWorldLoad() {
        // 加载模组全局数据
        SaveContent<SaveMod>.DoLoad<PlayerStats>();
    }

    public override void OnWorldUnload() {
        // 保存模组全局数据
        SaveContent<SaveMod>.DoSave<PlayerStats>();
    }
}
```

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [基础UI系统](https://github.com/hocha113/InnoVault/wiki/基础UI系统) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [Override覆写系统](https://github.com/hocha113/InnoVault/wiki/Override覆写系统) |
