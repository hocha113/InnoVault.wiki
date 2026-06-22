> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [持久化与网络（章节索引）](https://innovault.wiki/cn/persistence/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-Actor-Entity-System)

# Actor 实体系统

> 独立于 Terraria 原生 NPC/弹幕的自定义实体：生成、AI、多层绘制、网络同步。

---

## 概述

Actor 系统适用于需要在游戏世界中存在但不属于 NPC/Projectile 范畴的自定义实体，例如：

- 自定义陷阱、机关
- 环境装饰物
- 交互式世界对象

| 组件 | 说明 |
|------|------|
| `Actor` | 实体基类，定义位置、速度、碰撞箱、绘制层级等 |
| `ActorLoader` | 全局管理器（`ModSystem`），负责生成、更新、绘制、销毁 |
| `GlobalActor` | 全局钩子类，可以跨模组修改所有 Actor 行为 |
| `ActorDrawLayer` | 绘制层级枚举 |

### 容量限制

- 最大同时存在数量：**32,767**（`short.MaxValue`）
- 全局数组 `ActorLoader.Actors[]` 存储所有活跃实体

---

## 快速开始

### 1. 定义 Actor

```csharp
using InnoVault.Actors;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

public class FloatingOrb : Actor
{
    private int timer;

    public override void OnSpawn(params object[] args) {
        Width = 32;
        Height = 32;
        timer = 300; // 存活 5 秒
    }

    public override void AI() {
        timer--;
        Velocity = new Vector2(0, MathF.Sin(timer * 0.1f) * 2f);
        Rotation += 0.05f;

        if (timer <= 0) {
            Active = false; // 标记销毁
        }
    }

    public override bool PreDraw(SpriteBatch spriteBatch, ref Color drawColor) {
        // 自定义绘制逻辑
        return true; // 返回 true 继续默认绘制
    }
}
```

### 2. 生成 Actor

```csharp
// 泛型生成（推荐）
int whoAmI = ActorLoader.NewActor<FloatingOrb>(spawnPosition, initialVelocity);

// 通过 ID 生成
int id = ActorLoader.GetActorID<FloatingOrb>();
int whoAmI = ActorLoader.NewActor(id, spawnPosition);
```

> 在客户端调用 `NewActor` 时，会自动发送网络请求到服务端创建实体。返回值在客户端为 `-1`，实际槽位由服务端分配。

### 3. 销毁 Actor

```csharp
// 外部销毁
ActorLoader.KillActor(whoAmI);

// 自销毁（在 AI 中）
Active = false;
```

---

## Actor 基类属性

### 物理属性

| 属性 | 类型 | 说明 | SyncVar |
|------|------|------|---------|
| `Active` | `bool` | 是否存活 | ✅ |
| `Width` | `int` | 碰撞箱宽度（像素） | ✅ |
| `Height` | `int` | 碰撞箱高度（像素） | ✅ |
| `Position` | `Vector2` | 世界坐标（左上角） | ✅ |
| `Velocity` | `Vector2` | 速度（每 tick） | ✅ |
| `Rotation` | `float` | 旋转角度（弧度） | ✅ |
| `Scale` | `float` | 缩放比例，默认 1.0 | ✅ |

### 计算属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `Size` | `Vector2` | `(Width, Height) * Scale` |
| `HitBox` | `Rectangle` | 碰撞矩形 |
| `Center` | `Vector2` | 中心坐标 |

### 系统属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `ID` | `int` | Actor 类型 ID（注册时分配） |
| `WhoAmI` | `int` | 世界数组中的槽位索引 |
| `HoverTP` | `bool` | 鼠标是否悬停在实体上 |
| `InScreen` | `bool` | 是否在玩家屏幕内 |
| `DrawExtendMode` | `int` | 屏幕外绘制扩展范围，默认 160 像素 |
| `NetUpdate` | `bool` | 设为 `true` 触发网络同步 |
| `DrawLayer` | `ActorDrawLayer` | 绘制层级 |

---

## 生命周期钩子

| 钩子 | 时机 | 说明 |
|------|------|------|
| `OnSpawn(params object[] args)` | 生成时 | 初始化尺寸、状态 |
| `AI()` | 每帧 | 主逻辑，运行后自动执行 `Position += Velocity` |
| `PreDraw(SpriteBatch, ref Color)` | 绘制前 | 返回 `false` 跳过默认绘制 |
| `PostDraw(SpriteBatch, Color)` | 绘制后 | 附加绘制效果 |

---

## 绘制层级

通过设置 `DrawLayer` 属性控制绘制顺序：

| 枚举值 | 说明 |
|--------|------|
| `ActorDrawLayer.BeforeTiles` | 在物块绘制之前 |
| `ActorDrawLayer.AfterTiles` | 在物块绘制之后（`PostDrawTiles`） |
| `ActorDrawLayer.BeforePlayers` | 在玩家绘制之前 |
| `ActorDrawLayer.AfterPlayers` | 在玩家绘制之后 |
| `ActorDrawLayer.Default` | 默认层（在 `DrawInfernoRings` 钩子处） |

```csharp
public override void OnSpawn(params object[] args) {
    DrawLayer = ActorDrawLayer.BeforePlayers; // 在玩家身后绘制
}
```

---

## 缩放辅助

`SetScaleCentered` 方法以中心为基准缩放，自动补偿 `Position` 防止碰撞箱偏移：

```csharp
SetScaleCentered(2.0f); // 放大到 2 倍，保持中心不变
```

---

## 网络同步

Actor 的所有 `[SyncVar]` 字段通过 `SyncVarManager` 自动同步：

```csharp
public class NetActor : Actor
{
    [SyncVar]
    public int Phase;

    public override void AI() {
        if (Phase != newPhase) {
            Phase = newPhase;
            NetUpdate = true; // 标记同步
        }
    }
}
```

底层调用：
```csharp
// 发送
actor.SendSyncData(writer); // ≡ SyncVarManager.Send(this, writer)

// 接收
actor.ReceiveSyncData(reader); // ≡ SyncVarManager.Receive(this, reader)
```

---

## GlobalActor — 全局钩子

`GlobalActor` 允许跨模组修改所有 Actor 的行为，类似 tModLoader 的 `GlobalNPC`：

```csharp
using InnoVault.Actors;

public class MyGlobalActor : GlobalActor
{
    public override bool PreAI(Actor actor) {
        // 返回 false 跳过该 Actor 的 AI
        return true;
    }

    public override void PostAI(Actor actor) {
        // AI 运行后处理
    }

    public override void OnSpawn(Actor actor) {
        // 任何 Actor 生成时回调
    }

    public override bool PreDraw(SpriteBatch spriteBatch, Actor actor, Color drawColor) {
        // 返回 false 跳过绘制
        return true;
    }

    public override void PostDraw(SpriteBatch spriteBatch, Actor actor, Color drawColor) {
        // 额外绘制
    }
}
```

---

## ActorLoader API

| 方法 | 说明 |
|------|------|
| `NewActor<T>(position, velocity)` | 泛型生成 Actor |
| `NewActor(typeID, position, velocity)` | 通过类型 ID 生成 |
| `AddActor(type, slot, position, velocity)` | 直接添加到指定槽位 |
| `KillActor(whoAmI, network)` | 销毁指定 Actor |
| `FindNextFreeSlot()` | 查找空闲槽位 |
| `GetActorID<T>()` | 获取类型对应的 ID |
| `DrawActors(spriteBatch, layer)` | 绘制指定层级的 Actor |

---

## 完整示例

```csharp
using InnoVault.Actors;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using Terraria;

public class DamageOrb : Actor
{
    [SyncVar]
    public int Damage = 20;

    private int lifetime;

    public override void OnSpawn(params object[] args) {
        Width = 24;
        Height = 24;
        lifetime = 180;
        DrawLayer = ActorDrawLayer.AfterPlayers;
    }

    public override void AI() {
        lifetime--;

        // 追踪最近玩家
        Player target = Main.player[Player.FindClosest(Position, Width, Height)];
        Vector2 dir = (target.Center - Center);
        if (dir.Length() > 0) {
            dir.Normalize();
        }
        Velocity = Vector2.Lerp(Velocity, dir * 5f, 0.02f);

        Rotation += 0.1f;

        // 命中检测
        if (HitBox.Intersects(target.Hitbox)) {
            // 造成伤害...
            Active = false;
        }

        if (lifetime <= 0) {
            Active = false;
        }
    }

    public override bool PreDraw(SpriteBatch spriteBatch, ref Color drawColor) {
        // 自定义绘制
        return false; // 跳过默认绘制
    }
}

// 生成
public class MyItem : ModItem
{
    public override bool? UseItem(Player player) {
        ActorLoader.NewActor<DamageOrb>(player.Center, Vector2.Zero);
        return true;
    }
}
```

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [SyncVar网络同步](https://github.com/hocha113/InnoVault/wiki/SyncVar网络同步) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [DataModules数据模块](https://github.com/hocha113/InnoVault/wiki/DataModules数据模块) |
