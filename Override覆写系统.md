> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [Override 覆写系统（完整索引）](https://innovault.wiki/cn/overrides/)
- [ItemOverride](https://innovault.wiki/cn/overrides/item/)
- [NPCOverride](https://innovault.wiki/cn/overrides/npc/)
- [PlayerOverride](https://innovault.wiki/cn/overrides/player/)
- [ProjOverride](https://innovault.wiki/cn/overrides/projectile/)
- [ItemUseAnimation](https://innovault.wiki/cn/overrides/item-use-animation/)
- [MenuOverride](https://innovault.wiki/cn/overrides/menu/)
- [TileOverride](https://innovault.wiki/cn/overrides/tile/)
- [SceneOverride](https://innovault.wiki/cn/overrides/scene/)
- [GlobalDustOverride](https://innovault.wiki/cn/overrides/global-dust/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-Override-System)

# Override 覆写系统

> 三类 Override 基类（Item / Player / NPC）：按 `TargetID` 单实例覆写行为，无需改原版代码。

---

## 概述

Override 基于 `VaultType<T>`，通过 `TargetID` 绑定游戏对象。相对 tModLoader 的 `GlobalItem` / `GlobalNPC`：

- **ID 精确匹配**：通过 `TargetID` 绑定到特定物品/NPC
- **通用覆写**：`TargetID = -1` 可以对所有对象生效
- **双层钩子**：大多数行为有标准钩子与 `On_` 前缀钩子；后者可**阻断**后续执行链
- **查询系统**：`TryFetchByID` / `GetOverride<T>()` 快速获取实例

| 组件 | 基类 | 用途 |
|------|------|------|
| `ItemOverride` | `VaultType<ItemOverride>` | 覆写物品行为（SetDefaults、Shoot、ModifyTooltips…） |
| `PlayerOverride` | `VaultType<PlayerOverride>` | 覆写玩家行为（伤害修改、受击、死亡…） |
| `NPCOverride` | `VaultType<NPCOverride>` | 覆写 NPC 行为（AI、绘制、死亡、掉落…） |

---

## ItemOverride — 物品覆写

### 快速开始

```csharp
using InnoVault.GameSystem;
using Terraria;
using Terraria.ID;

public class WoodenSwordOverride : ItemOverride
{
    // 绑定到木剑
    public override int TargetID => ItemID.WoodenSword;

    // 修改物品默认属性
    public override void SetDefaults(Item item) {
        item.damage = 50;
        item.useTime = 10;
    }

    // 修改物品提示框
    public override void ModifyTooltips(Item item, List<TooltipLine> tooltips) {
        tooltips.Add(new TooltipLine(Mod, "CustomLine", "已被 Override 改造！"));
    }
}
```

### TargetID 与通用覆写

| `TargetID` 值 | 行为 |
|----------------|------|
| `> 0` | 只对该物品 ID 生效，注册到 `ByID` 字典中 |
| `= -1` | 对**所有物品**生效，注册到 `UniversalInstances` |
| `= 0` (ItemID.None) | 不注册，不生效 |

### 前缀控制字典

可在 `SetStaticDefaults` 中修改以下静态字典来控制前缀：

```csharp
// 允许/禁止 所有前缀
ItemOverride.ItemAllowPrefixDic[ItemID.WoodenSword] = true;

// 允许/禁止 近战前缀
ItemOverride.ItemMeleePrefixDic[ItemID.WoodenSword] = false;

// 允许/禁止 远程前缀
ItemOverride.ItemRangedPrefixDic[ItemID.WoodenSword] = null; // null = 默认逻辑
```

### On_ 双层钩子机制

大多数 ItemOverride 钩子同时提供两个版本：

| 标准钩子 | On_ 钩子 | 区别 |
|----------|----------|------|
| `ModifyHitNPC(...)` | `On_ModifyHitNPC(...)` | On_ 版可返回 `bool?` 控制执行链 |
| `ModifyTooltips(...)` | `On_ModifyTooltips(...)` | On_ 版可返回 `bool?` 控制执行链 |
| `Shoot(...)` | `On_Shoot(...)` | On_ 版可返回 `bool?` 控制执行链 |
| `CanUseItem(...)` | `On_CanUseItem(...)` | On_ 版可返回 `bool?` 控制执行链 |

**On_ 钩子返回值规则**：
- `null` — 继续执行后续所有方法（原 ModItem + GlobalItem）
- `true` — 仅执行原 ModItem 方法，阻止 GlobalItem 的额外逻辑
- `false` — 阻止**所有**后续逻辑

### 常用钩子一览

| 钩子 | 说明 |
|------|------|
| `SetDefaults(Item)` | 物品创建时设置属性 |
| `ModifyName(Item, ref string)` | 修改物品逻辑名（影响搜索） |
| `ModifyAffixName(Item, ref string)` | 修改物品显示名（影响 UI） |
| `CanUseItem(Item, Player)` | 控制物品是否可用 |
| `Shoot(Item, Player, source, pos, vel, type, dmg, kb)` | 射击钩子 |
| `ModifyShootStats(Item, Player, ref pos, ref vel, ref type, ref dmg, ref kb)` | 修改射击参数 |
| `ModifyHitNPC(Item, Player, NPC, ref modifiers)` | 修改击中伤害 |
| `OnHitNPC(Item, Player, NPC, hit, damageDone)` | 击中后回调 |
| `ModifyTooltips(Item, List<TooltipLine>)` | 修改物品描述 |
| `ModifyWeaponDamage(Item, Player, ref StatModifier)` | 修改武器伤害 |
| `ModifyWeaponCrit(Item, Player, ref float)` | 修改武器暴击 |
| `UpdateAccessory(Item, Player, bool)` | 饰品装备更新 |
| `UpdateEquip(Item, Player)` | 装备效果更新 |
| `UpdateArmorByHead(Player, Item body, Item legs)` | 套装效果 |
| `PreDrawInInventory(...)` / `PostDrawInInventory(...)` | 背包中绘制 |
| `PreShimmering(Item)` / `PostShimmering(Item)` | 微光转化前/后 |
| `SaveData(Item, TagCompound)` / `LoadData(Item, TagCompound)` | 物品数据持久化 |
| `HoldItem(Item, Player)` | 手持行为 |
| `RightClick(Item, Player)` | 右键事件 |
| `AddRecipe(Item)` / `ModifyRecipe(...)` | 配方系统 |

### 查询实例

```csharp
// 通过 ID 查找所有覆写器
if (ItemOverride.TryFetchByID(ItemID.WoodenSword, out var overrides)) {
    foreach (var ov in overrides.Values) { /* ... */ }
}

// 通过 ID 查找单个覆写器
if (ItemOverride.TryFetchByID(ItemID.WoodenSword, out ItemOverride singleOv)) {
    // 使用 singleOv
}

// 泛型获取
var myOverride = ItemOverride.GetOverride<WoodenSwordOverride>();
```

---

## PlayerOverride — 玩家覆写

### 快速开始

```csharp
using InnoVault.GameSystem;
using Terraria;

public class MyPlayerOverride : PlayerOverride
{
    // 设置默认属性
    public override void SetDefaults() {
        // 初始化
    }

    // 每帧更新
    public override void PostUpdate() {
        Player.statDefense += 10;
    }

    // 重置效果
    public override void ResetEffects() {
        // 重置每帧数据
    }
}
```

### 特性

- **per-Player 实例**：每个玩家拥有独立的 `PlayerOverride` 克隆实例
- `Player` 属性自动指向所属玩家
- `TargetItemID`：如果设置为非 `ItemID.None`，则相关物品钩子仅对该物品生效

### 钩子一览

| 钩子 | 说明 |
|------|------|
| `SetDefaults()` | 载入时初始化 |
| `ResetEffects()` | 每帧重置 |
| `PostUpdate()` | 每帧更新（最后运行） |
| `On_ModifyHitNPCWithItem(Item, NPC, ref modifiers)` | 物品击中修改 |
| `On_ModifyHitNPCWithProj(Proj, NPC, ref modifiers)` | 弹幕击中修改 |
| `On_OnHitNPC(NPC, hit, damageDone)` | 击中后回调 |
| `On_Hurt(ref HurtState)` | 受击处理 |
| `On_PreKill(damage, hitDir, pvp, ...)` | 死亡前拦截，返回 `false` 阻止死亡 |
| `CanSwitchWeapon()` | 是否允许切换物品 |
| `CanUseItem(Item)` | 是否可以使用物品 |
| `ItemShoot(Item, source, pos, vel, type, dmg, kb)` | 物品射击覆写 |
| `On_CanBeHitByProjectile(Projectile)` | 是否被弹幕击中 |
| `On_PreEmitUseVisuals(Item, ref Rectangle)` | 使用物品视觉效果前 |
| `PreDrawPlayers(ref Camera, ref players)` | 玩家绘制前 |
| `PreIsSceneEffectActive(ModSceneEffect)` | 场景效果覆写 |

### 查询实例

```csharp
// 从玩家获取
if (PlayerOverride.TryFetchByPlayer(player, out var overrides)) {
    foreach (var ov in overrides.Values) { /* ... */ }
}

// 泛型获取（原型实例，非 per-player）
var prototype = PlayerOverride.GetOverride<MyPlayerOverride>();

// 获取指定玩家的实例
var myOv = player.GetOverride<MyPlayerOverride>();
```

---

## NPCOverride — NPC 覆写

### 快速开始

```csharp
using InnoVault.GameSystem;
using Terraria;
using Terraria.ID;

public class ZombieOverride : NPCOverride
{
    public override int TargetID => NPCID.Zombie;

    // 初始化实例数据
    public override void SetProperty() {
        ai[0] = 100f; // 自定义 AI 数据
    }

    // 覆写 AI
    public override bool AI() {
        // 自定义行为...
        ai[0] -= 1;
        if (ai[0] <= 0) {
            npc.life = 0;
        }
        return false; // 阻断原版 AI
    }

    // 后 AI 处理
    public override void PostAI() {
        // AI 运行后的处理
    }
}
```

### 特性

- **per-NPC 实例**：每个 NPC 拥有独立的克隆实例
- 内置 12 槽 `ai[]` 和 `localAI[]` 数组
- `OverrideID`：全局唯一编号，用于网络同步标识
- `npc` 属性自动指向关联的 NPC

### AI 与生命周期钩子

| 钩子 | 返回值 | 说明 |
|------|--------|------|
| `SetProperty()` | `void` | NPC 创建时初始化 |
| `AI()` | `bool` | `false` 阻断后续 AI |
| `PostAI()` | `void` | AI 运行后 |
| `On_PreKill()` | `bool?` | 非 null 阻断死亡逻辑 |
| `CheckDead()` | `bool?` | 非 null 阻断死亡检测 |
| `SpecialOnKill()` | `bool?` | 非 null 阻断击杀事件 |
| `CheckActive()` | `bool` | 活跃检测 |

### 战斗钩子

| 钩子 | 说明 |
|------|------|
| `On_ModifyIncomingHit(NPC, ref modifiers)` | 覆盖受击伤害公式 |
| `On_OnHitByProjectile(NPC, Projectile, hit, dmg)` | 被弹幕击中 |
| `On_OnHitByItem(Player, Item, hit, dmg)` | 被物品击中 |
| `ModifyHitByItem(Player, Item, ref modifiers)` | 修改物品受击伤害 |
| `ModifyHitByProjectile(Projectile, ref modifiers)` | 修改弹幕受击伤害 |
| `CanBeHitByItem/NPC/Projectile(...)` | 是否可被击中 |

### 绘制与 UI 钩子

| 钩子 | 说明 |
|------|------|
| `Draw(SpriteBatch, screenPos, drawColor)` | 覆盖绘制 |
| `PostDraw(SpriteBatch, screenPos, drawColor)` | 后绘制 |
| `FindFrame(frameHeight)` | 帧动画更新 |
| `BossHeadSlot(ref index)` | 地图 Boss 图标 |
| `DrawHealthBar(hbPos, ref scale, ref pos)` | 血条绘制 |
| `ModifyDrawNPCHeadBoss(...)` | Boss 头像数据 |

### NPC 交互钩子

| 钩子 | 说明 |
|------|------|
| `GetChat(ref string)` | 修改聊天内容 |
| `SetChatButtons(ref btn1, ref btn2)` | 聊天按钮名称 |
| `PreChatButtonClicked(firstButton)` | 按钮点击前拦截 |
| `OnChatButtonClicked(firstButton)` | 按钮点击回调 |
| `ModifyActiveShop(shopName, items)` | 修改商店货架 |
| `ModifyNPCLoot(NPC, NPCLoot)` | 修改掉落表 |

### 数据持久化

```csharp
public override bool NeedSaving() => true; // 启用保存

public override void SaveData(TagCompound tag) {
    tag["customHP"] = ai[0];
}

public override void LoadData(TagCompound tag) {
    ai[0] = tag.GetFloat("customHP");
}
```

### 网络同步

NPCOverride 提供多种网络同步机制：

```csharp
// 1. ai[] 自动同步：设置 npc.netUpdate = true 即可
npc.netUpdate = true;

// 2. 额外数据同步：设置 NetOtherWorkSend（仅服务端有效）
NetOtherWorkSend = true;

// 3. 重载自定义网络数据
public override void OtherNetWorkSend(ModPacket netMessage) {
    netMessage.Write(localAI[0]);
}

public override void OtherNetWorkReceive(BinaryReader reader) {
    localAI[0] = reader.ReadSingle();
}

// 4. 客户端主动发送（双向同步）
SendNetworkData();
```

`ai[]` 使用**位掩码优化**，仅发送非零槽位，减少带宽消耗。

---

## CanOverride 验证机制

所有 Override 类型都支持 `CanOverride()` 方法，用于在运行时动态启用/禁用覆写：

```csharp
public override bool CanOverride() {
    // 仅在某条件下生效
    return SomeCondition;
}
```

`TryFetchByID` 在查询时会自动过滤掉 `CanOverride()` 返回 `false` 的实例。

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [SaveContent保存系统](https://github.com/hocha113/InnoVault/wiki/SaveContent保存系统) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [SyncVar网络同步](https://github.com/hocha113/InnoVault/wiki/SyncVar网络同步) |
