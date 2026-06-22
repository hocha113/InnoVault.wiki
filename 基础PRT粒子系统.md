> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [内容与渲染（章节索引）](https://innovault.wiki/cn/content/)
- [Trails 拖尾](https://innovault.wiki/cn/content/trails/)
- [BaseHeldProj 持握弹幕](https://innovault.wiki/cn/content/base-held-proj/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-Basic-PRT-System)

# 什么是 PRT？

**PRT**（**P**article **R**ender **T**ype）是 InnoVault 的粒子系统，与原版 **Dust** 区分命名。

相对 Dust，PRT 支持自定义混合模式、着色器、分层绘制与对象池；开发流程类似弹幕类。

主要特性：
- **多种绘制混合模式**（Alpha混合、加法混合、非预乘混合）
- **着色器支持**（可附加 `ArmorShaderData`）
- **历史位置/旋转缓存**（用于拖尾效果）
- **寿命管理**（自动生命周期追踪）
- **全局钩子**（通过 `GlobalPRT` 修改所有粒子行为）
- **本地粒子集合**（通过 `PRTGroup` 在非全局上下文中管理粒子）
- **分层渲染**（通过 `PRTRenderLayer` 控制粒子在游戏画面中的绘制顺序）
- **对象池复用**（通过 `CanPool` 和 `Reset()` 减少高频粒子的GC压力）

---

## BasePRT

`BasePRT` 是 PRT 基类。每个实例独立字段，互不干扰；实现方式与弹幕类相近。

### 关键属性一览

| 属性/字段 | 类型 | 默认值 | 说明 |
|-----------|------|--------|------|
| `Texture` | `string` | `""` | 纹理路径，支持自动加载同路径同名.png |
| `TexValue` | `Texture2D` | — | 获取已加载的纹理（只读） |
| `ID` | `int` | — | 全局唯一ID |
| `active` | `bool` | `false` | 是否活跃，为`false`时下帧被移除 |
| `Time` | `int` | `0` | 已存活帧数（自动递增） |
| `Lifetime` | `int` | `-1` | 最大存活帧数，-1或负值表示不启用寿命计时 |
| `LifetimeCompletion` | `float` | — | 存活时间比例 0~1（只读） |
| `Position` | `Vector2` | — | 世界坐标 |
| `Velocity` | `Vector2` | — | 移动速度 |
| `Origin` | `Vector2` | — | 绘制原点 |
| `Color` | `Color` | — | 通用颜色 |
| `Rotation` | `float` | `0` | 旋转角（弧度） |
| `Scale` | `float` | `1` | 缩放比例 |
| `Opacity` | `float` | `0` | 渐变值，多用于插值计算 |
| `ai` | `float[3]` | `[0,0,0]` | AI数据，用于自定义行为 |
| `Frame` | `Rectangle` | `default` | 通用帧索引矩形 |
| `PRTDrawMode` | `PRTDrawModeEnum` | `AlphaBlend` | 绘制混合模式 |
| `PRTLayersMode` | `PRTLayersModeEnum` | `InWorld` | 更新与绘制层 |
| `RenderLayer` | `PRTRenderLayer` | `BeforeInfernoRings` | 渲染时机层级（与DrawMode正交，独立控制绘制顺序） |
| `shader` | `ArmorShaderData` | `null` | 附加着色器 |
| `ShouldKillWhenOffScreen` | `bool` | `true` | 离开屏幕后自动销毁 |
| `InGame_World_MaxCount` | `int` | `4000` | 该类型粒子在世界的最大存在数 |
| `oldPositions` | `Vector2[]` | `null` | 历史位置缓存（需手动初始化） |
| `oldRotations` | `float[]` | `null` | 历史旋转缓存（需手动初始化） |
| `CanPool` | `bool` | `false` | 是否启用对象池复用（详见对象池章节） |

### 快速示例

下面展示一个简单的粒子示范，它来自于 **[InnoVaultExample](https://github.com/hocha113/InnoVaultExample/blob/main/Content/ExamplePRTs/ExamplePRT.cs)**

```csharp
internal class ExamplePRT : BasePRT
{
    //Texture属性可以不用重写，BasePRT拥有自动加载机制，会自动加载同路径下的同名.png
    //准备一张叫ExamplePRT.png的图片文件即可

    public override void SetProperty() {
        PRTDrawMode = PRTDrawModeEnum.AdditiveBlend; //加法混合，实现发光效果
        Lifetime = Main.rand.Next(220, 360);
    }

    public override void AI() {
        if (--ai[0] <= 0) {
    }

    public override bool PreDraw(SpriteBatch spriteBatch) => true;
}
```

### 生命周期回调

| 方法 | 调用时机 | 说明 |
|------|----------|------|
| `SetProperty()` | 粒子生成时调用一次 | 初始化实例数据，类似 `ModProjectile.SetDefaults` |
| `AI()` | 每帧更新 | 逻辑更新，控制粒子行为。此时位置已自动按Velocity更新 |
| `ShouldUpdatePosition()` | 每帧AI前 | 返回 `false` 可禁止自动位置更新 |
| `PreDraw(SpriteBatch)` | 绘制前 | 返回 `true` 使用默认绘制，返回 `false` 完全自定义绘制 |
| `PostDraw(SpriteBatch)` | 默认绘制后 | 无论 `PreDraw` 返回什么都会执行 |
| `DrawInUI(SpriteBatch)` | 手动调用 | 不会自动调用，用于UI场景手动绘制 |
| `Kill()` | 手动调用 | 将 `active` 设为 `false`，下次更新时移除 |
| `Reset()` | 对象被池回收前 | 清零所有字段，启用池化时子类必须重写以清零自定义字段 |

### 绘制混合模式（PRTDrawModeEnum）

| 模式 | 说明 |
|------|------|
| `AlphaBlend` | 透明混合（默认），用于普通粒子 |
| `NonPremultiplied` | 非预乘混合 |
| `AdditiveBlend` | 加法混合，用于发光效果 |

每帧系统根据 `PRTDrawMode` 将粒子分配到对应的渲染批次，因此**可以在运行时动态更改**。

若粒子设置了 `shader`，它会被额外分配到着色器批次，着色器批次内部按 `(shader, drawMode)` 两级分组以减少GPU状态切换次数。

### 更新与绘制层（PRTLayersModeEnum）

| 模式 | 说明 |
|------|------|
| `InWorld` | 在世界中更新和绘制（默认） |
| `NoDraw` | 仅更新逻辑，不进行绘制 |
| `None` | 不自动更新也不绘制，仅装载到列表中 |

### 渲染时机层级（PRTRenderLayer）

`RenderLayer` 控制粒子**在屏幕上绘制的先后顺序**，与 `PRTDrawMode` 正交，二者可独立配置。

| 层级 | 说明 | 典型用途 |
|------|------|----------|
| `BeforeTiles` | 物块绘制之前（墙壁与黑色背景之后） | 背景型粒子，如远景尘埃、地下云雾 |
| `AfterTiles` | 物块绘制完成之后 | 漂浮于物块上方、需要被实体遮挡的粒子 |
| `BeforePlayers` | 玩家绘制之前 | 需要被玩家遮挡的特效粒子 |
| `AfterPlayers` | 玩家绘制之后 | 覆盖在玩家身上的火焰、轨迹等 |
| `BeforeInfernoRings` | `DrawInfernoRings` 之前（**默认层**） | 不指定层级时的默认渲染时机，与历史行为一致 |

> **注意**：`RenderLayer` 的修改在 `AI()` 或之后的钩子中不会立即生效，需要等到**下一帧**。
> 原因是渲染桶在帧末统一标脏，下一次渲染钩子触发时才重建。建议在 `SetProperty()` 中一次性配置，避免出现视觉断层。

### 历史缓存（拖尾效果）

用于实现粒子拖尾等效果，需要在 `SetProperty()` 中初始化：

```csharp
public override void SetProperty() {
    InitializeCaches(15); //同时初始化15个位置和旋转缓存点
}

public override void AI() {
    UpdatePositionCache(oldPositions.Length);
    UpdateRotationCache(oldRotations.Length);
}
```

可用方法：
- `InitializePositionCache(int length)` — 初始化位置缓存数组，并将所有元素填充为当前位置
- `InitializeRotationCache(int length)` — 初始化旋转缓存数组，并将所有元素填充为当前旋转角
- `InitializeCaches(int length)` — 同时初始化位置和旋转缓存
- `UpdatePositionCache(int length)` — 更新位置缓存（前移一位，末尾记录当前位置）
- `UpdateRotationCache(int length)` — 更新旋转缓存

---

## 对象池（Object Pool）

PRT系统内置了对象池机制，可以有效减少高频粒子对GC的压力。默认情况下池化是**关闭的**，需要子类显式开启。

### 开启池化

重写 `CanPool` 返回 `true`，并确保重写 `Reset()` 以清零所有自定义字段：

```csharp
internal class BulletSpark : BasePRT
{
    private float _customValue;

    public override bool CanPool => true;

    public override void SetProperty() {
        //缓存数组必须在这里初始化，不能放在构造函数中
        //被池回收过的实例不会再次走构造函数
        InitializeCaches(8);
        PRTDrawMode = PRTDrawModeEnum.AdditiveBlend;
        Lifetime = Main.rand.Next(15, 30);
        _customValue = Main.rand.NextFloat();
    }

    public override void Reset() {
        base.Reset(); //先清零基类字段
        _customValue = 0f; //再清零子类自定义字段
    }
}
```

### 池化的约束

启用 `CanPool` 的子类需要遵守两点规则，违反会导致脏数据或功能异常：

1. **缓存数组初始化必须放 `SetProperty()`，不能放构造函数**。`Reset()` 会将 `oldPositions`/`oldRotations` 置为 `null`，被池回收的实例不会再次走构造函数，因此依赖缓存数组的拖尾逻辑必须在 `SetProperty()` 中重新调用 `InitializeCaches`。

2. **子类新增的字段必须在重写 `Reset()` 时一并清零**。基类 `Reset()` 只覆盖 `BasePRT` 自身的字段，子类字段需自行复位。

### 池化的内存上界

池容量上限为 `PRTLoader.MaxPoolPerType`（默认4096）。超过容量的死亡实例直接交给GC。

总体内存上界约为：启用池化的类型数 × 4096 × 单实例字节，请根据实际情况评估是否合适开启。

---

## PRTLoader

该类是PRT系统的核心，负责粒子的注册、加载、更新和生命周期管理。

### 全局限制

- 全局粒子总上限：`InGame_World_MaxPRTCount = 32767`（`short.MaxValue`）
- 每种粒子类型可通过重写 `InGame_World_MaxCount` 设置独立上限（默认4000）
- 每种类型的池容量上限：`MaxPoolPerType = 4096`

### 生成粒子

使用 `PRTLoader.NewParticle` 静态方法来生成粒子：

```csharp
//泛型方式（推荐）
PRTLoader.NewParticle<ExamplePRT>(
    player.Center,
    Main.rand.NextFloat(MathHelper.TwoPi).ToRotationVector2() * 6,
    Color.White,
    Main.rand.NextFloat(1, 2)
);

//通过ID方式
PRTLoader.NewParticle(
    PRTLoader.GetParticleID<ExamplePRT>(),
    player.Center,
    velocity,
    Color.White,
    1f
);

//携带ai初始值的方式，省去SetProperty中手动赋值
PRTLoader.NewParticle(
    PRTLoader.GetParticleID<ExamplePRT>(),
    player.Center,
    velocity,
    Color.White,
    1f,
    ai0: 10, ai1: 5, ai2: 0
);
```

也可以先手动配置实例，再用 `AddParticle` 提交：

```csharp
ExamplePRT prt = PRTLoader.GetPRTInstance<ExamplePRT>();
prt.Position = player.Center;
prt.Velocity = velocity;
prt.Color = Color.Red;
PRTLoader.AddParticle(prt);
```

> **注意**：用 `new` 直接构造并通过 `AddParticle` 提交的实例不会被池系统回收，即使该类型声明了 `CanPool`。只有通过 `NewParticle` 内部路径创建的实例才参与池化。

### 常用静态方法

| 方法 | 说明 |
|------|------|
| `NewParticle<T>(pos, vel, color, scale)` | 泛型方式生成粒子 |
| `NewParticle(id, pos, vel, color, scale, ai0, ai1, ai2)` | 通过ID生成粒子，可附带ai初始值 |
| `NewParticle(entity, pos, vel, color, scale, ai0, ai1, ai2)` | 传入已有实例并初始化 |
| `AddParticle(BasePRT)` | 直接提交粒子实例到全局系统 |
| `AddParticle(BasePRT, bool setProperty)` | 提交粒子，可选是否调用 `SetProperty` |
| `GetParticleID<T>()` | 获取粒子类型的内部ID |
| `GetPRTInstance<T>()` | 获取指定类型粒子的新实例克隆 |
| `GetPRTInstance(int id)` | 通过ID获取粒子新实例克隆 |
| `CreateAndInitializePRT<T>(pos, vel, color, scale)` | 克隆并完整初始化粒子实例（不提交到全局系统） |
| `NumberUsablePRT()` | 返回当前可用的粒子槽数量 |

> PRT系统是纯客户端系统，在服务器（`Main.dedServ`）上 `NewParticle` 会直接返回 `null`，不会生成任何粒子。

---

## PRTRender

`PRTRender` 是PRT系统的渲染器，继承自 `RenderHandle`，通过 `RenderHandleLoader` 的多个钩子在不同渲染阶段自动触发，无需手动注册。管线细节见 **[RenderHandle 渲染管线](https://github.com/hocha113/InnoVault/wiki/RenderHandle渲染管线)**。

开发者一般不需要直接调用 `PRTRender`，但理解其工作方式有助于正确使用 `RenderLayer`。

### 渲染桶（Bucket）机制

`PRTRender` 内部维护了一张按 `(层级, 混合模式)` 索引的二维扁平桶数组。每帧末尾 `PRTLoader.PostUpdateEverything` 会将桶标为脏，下一次渲染钩子触发时才重建桶内容。这意味着：

- 对 `RenderLayer` 的修改会在**下一帧**生效
- 空层在进入渲染钩子时会**提前跳过**，不执行无意义的 `SpriteBatch` 状态切换

### 手动绘制所有层

如果有特殊需求，可以一次性绘制所有层：

```csharp
//进入时SpriteBatch必须处于活跃状态，退出时仍为活跃状态
PRTRender.DrawAll(spriteBatch);
```

### 绘制指定层

```csharp
//进入时SpriteBatch必须处于非活跃状态，退出时仍为非活跃状态
PRTRender.DrawLayer(spriteBatch, PRTRenderLayer.AfterTiles);
```

---

## PRTGroup（本地粒子集合）

`PRTGroup` 用于管理一组**本地粒子**，独立于全局粒子系统，适用于需要单独控制一批粒子的场景，例如特定NPC或弹幕的附属粒子效果。

```csharp
public class MyProjectile : ModProjectile
{
    private PRTGroup _particles = new();

    public override void AI() {
        _particles.NewParticle<ExamplePRT>(
            Projectile.Center,
            Vector2.UnitY * -2f,
            Color.Cyan
        );
        _particles.Update();
    }

    public override bool PreDraw(ref Color lightColor) {
        _particles.Draw(Main.spriteBatch);
        return true;
    }
}
```

### PRTGroup API

| 方法 | 说明 |
|------|------|
| `NewParticle<T>(center, velocity, color, scale)` | 创建并添加泛型粒子 |
| `NewParticle(center, velocity, type, color, scale)` | 通过ID创建并添加粒子 |
| `Add(BasePRT particle)` | 直接添加粒子实例 |
| `Update()` | 更新集合中的所有粒子 |
| `Draw(SpriteBatch)` | 在世界中绘制所有粒子 |
| `DrawInUI(SpriteBatch)` | 在UI中绘制所有粒子 |
| `Clear()` | 清空所有粒子 |
| `Any()` / `Any(int id)` | 是否存在粒子/是否存在指定ID的粒子 |

`PRTGroup` 实现了 `IEnumerable<BasePRT>`，可直接用 `foreach` 遍历。

---

## GlobalPRT（全局粒子钩子）

继承 `GlobalPRT` 可以修改**所有粒子**的行为，类似于 tModLoader 中的 `GlobalItem`、`GlobalNPC` 等概念。

```csharp
public class MyGlobalPRT : GlobalPRT
{
    //粒子被创建到世界时调用，此时粒子已装载进实例列表
    public override void OnSpawn(BasePRT prt) { }

    //所有粒子更新前调用，返回false会阻止所有粒子的本帧更新
    public override bool PreUpdatePRTAll() => true;

    //所有粒子更新后调用
    public override void PostUpdatePRTAll() { }

    //单个粒子绘制前调用，返回false阻止该粒子的默认绘制
    public override bool PreDrawPRT(SpriteBatch spriteBatch, BasePRT prt) => true;

    //单个粒子绘制后调用
    public override void PostDrawPRT(SpriteBatch spriteBatch, BasePRT prt) { }
}
```

---

## 通过 VaultContent 查找粒子实例

```csharp
BasePRT prt = Mod.FindPRT<ExamplePRT>();
BasePRT prt2 = Mod.FindPRT("ExamplePRT");
```

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [基础自动加载标签](https://github.com/hocha113/InnoVault/wiki/基础自动加载标签) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [RenderHandle渲染管线](https://github.com/hocha113/InnoVault/wiki/RenderHandle渲染管线) |
