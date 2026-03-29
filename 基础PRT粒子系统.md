[English version](https://github.com/hocha113/InnoVault/wiki/en-Basic-PRT-System)

# 什么是PRT?

**PRT**是粒子'**particle**'的一种缩写，用于区分其他的**particle**系统。

相对于原版的**Dust**系统，**InnoVault**所提供的**PRT**系统拥有更高的自定义空间，允许开发者更加快捷的实现更为复杂的粒子效果。

PRT系统支持以下特性：
- **多种绘制混合模式**（Alpha混合、加法混合、非预乘混合）
- **着色器支持**（可附加 `ArmorShaderData`）
- **历史位置/旋转缓存**（用于拖尾效果）
- **寿命管理**（自动生命周期追踪）
- **全局钩子**（通过 `GlobalPRT` 修改所有粒子行为）
- **本地粒子集合**（通过 `PRTGroup` 在非全局上下文中管理粒子）

## BasePRT

`BasePRT`是PRT实体的基类，继承它以实现各种特殊粒子效果。

**PRT**实体的实现和开发过程和弹幕类似。

每一个**PRT**实体都是独立的实例，它们互相拥有独立的字段空间，互不干扰。

### 关键属性一览

| 属性/字段 | 类型 | 默认值 | 说明 |
|-----------|------|--------|------|
| `Texture` | `string` | `""` | 纹理路径，支持自动加载同名.png |
| `TexValue` | `Texture2D` | — | 获取已加载的纹理（只读） |
| `ID` | `int` | — | 全局唯一ID |
| `active` | `bool` | `false` | 是否活跃 |
| `Time` | `int` | `0` | 已存活帧数（自动递增） |
| `Lifetime` | `int` | `-1` | 最大存活帧数，-1表示无限 |
| `LifetimeCompletion` | `float` | — | 存活时间比例 0~1（只读） |
| `Position` | `Vector2` | — | 世界位置 |
| `Velocity` | `Vector2` | — | 移动速度 |
| `Origin` | `Vector2` | — | 绘制原点 |
| `Color` | `Color` | — | 颜色 |
| `Rotation` | `float` | `0` | 旋转角（弧度） |
| `Scale` | `float` | `1` | 缩放比例 |
| `Opacity` | `float` | `0` | 透明度/渐变值 |
| `ai` | `float[3]` | `[0,0,0]` | AI数据，用于自定义行为 |
| `Frame` | `Rectangle` | `default` | 通用帧索引矩形 |
| `PRTDrawMode` | `PRTDrawModeEnum` | `AlphaBlend` | 绘制混合模式 |
| `PRTLayersMode` | `PRTLayersModeEnum` | `InWorld` | 更新与绘制层 |
| `shader` | `ArmorShaderData` | `null` | 附加着色器 |
| `ShouldKillWhenOffScreen` | `bool` | `true` | 离开屏幕后自动销毁 |
| `InGame_World_MaxCount` | `int` | `4000` | 该类型粒子在世界的最大存在数 |
| `oldPositions` | `Vector2[]` | `null` | 历史位置缓存（需手动初始化） |
| `oldRotations` | `float[]` | `null` | 历史旋转缓存（需手动初始化） |

### 快速示例

下面展示一个简单的粒子示范，它来自于 **[InnoVaultExample](https://github.com/hocha113/InnoVaultExample/blob/main/Content/ExamplePRTs/ExamplePRT.cs)**

```csharp
internal class ExamplePRT : BasePRT
{
    //Texture属性可以不用重写，BasePRT拥有自动加载机制，自动加载同路径下的同名.png
    //所以，让我们准备一张叫"ExamplePRT"的png文件

    public override void SetProperty() {
        //设置绘制混合模式为加法混合（发光效果）
        PRTDrawMode = PRTDrawModeEnum.AdditiveBlend;
        Lifetime = Main.rand.Next(220, 360); // 220到360tick的寿命
    }

    public override void AI() {
        //一个简单的随机变化方向的AI
        if (--ai[0] <= 0) {
            Velocity = Velocity.RotatedByRandom(0.3f);
            ai[0] = Main.rand.Next(10);
        }
        Rotation += Velocity.X * 0.02f;

        Color.A = (byte)(1 - LifetimeCompletion * 255f);
        if (LifetimeCompletion > 0.8f) {
            Color *= 0.9f;
        }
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
| `PreDraw(SpriteBatch)` | 绘制前 | 返回 `true` 使用默认绘制，返回 `false` 自定义绘制 |
| `PostDraw(SpriteBatch)` | 默认绘制后 | 无论 PreDraw 返回什么都会运行 |
| `DrawInUI(SpriteBatch)` | 手动调用 | 不会自动调用，用于UI场景手动绘制 |
| `Kill()` | 手动调用 | 将 `active` 设为 `false`，下次更新时移除 |

### 绘制混合模式（PRTDrawModeEnum）

| 模式 | 说明 |
|------|------|
| `AlphaBlend` | 透明混合（默认），用于普通粒子 |
| `NonPremultiplied` | 非预乘混合 |
| `AdditiveBlend` | 加法混合，用于发光效果 |

每帧系统会根据 `PRTDrawMode` 将粒子动态分配到对应的绘制批次中，因此**可以在运行时实时更改**。

如果粒子设置了 `shader`（着色器），它会被额外分配到着色器绘制批次。

### 更新与绘制层（PRTLayersModeEnum）

| 模式 | 说明 |
|------|------|
| `InWorld` | 在世界中更新和绘制（默认） |
| `NoDraw` | 仅更新逻辑，不进行绘制 |
| `None` | 不自动更新也不绘制，仅装载到列表中 |

### 历史缓存（拖尾效果）

用于实现粒子拖尾等效果，需要在 `SetProperty()` 中初始化：

```csharp
public override void SetProperty() {
    // 初始化15个位置和旋转缓存点
    InitializeCaches(15);
}

public override void AI() {
    // 每帧更新缓存
    UpdatePositionCache(oldPositions.Length);
    UpdateRotationCache(oldRotations.Length);
}
```

可用方法：
- `InitializePositionCache(int length)` — 初始化位置缓存
- `InitializeRotationCache(int length)` — 初始化旋转缓存
- `InitializeCaches(int length)` — 同时初始化位置和旋转缓存
- `UpdatePositionCache(int length)` — 更新位置缓存（前移一位，末尾记录当前位置）
- `UpdateRotationCache(int length)` — 更新旋转缓存

---

## PRTLoader

该类负责PRT系统的绝大部分逻辑更新，是PRT系统的核心。

### 全局限制

- 全局粒子总上限：`InGame_World_MaxPRTCount = 20000`
- 每种粒子类型可通过重写 `InGame_World_MaxCount` 设置独立上限（默认4000）

### 生成粒子

使用 `PRTLoader.NewParticle` 静态方法来生成粒子到世界中：

```csharp
// 泛型方式（推荐）
PRTLoader.NewParticle<ExamplePRT>(
    player.Center,                                    // 生成位置
    Main.rand.NextFloat(MathHelper.TwoPi).ToRotationVector2() * 6, // 速度
    Color.White,                                      // 颜色
    Main.rand.NextFloat(1, 2)                         // 缩放
);

// 通过ID方式
PRTLoader.NewParticle(
    PRTLoader.GetParticleID<ExamplePRT>(), // 获取粒子ID
    player.Center,                          // 位置
    velocity,                               // 速度
    Color.White,                            // 颜色
    1f                                      // 缩放
);
```

### 常用静态方法

| 方法 | 说明 |
|------|------|
| `NewParticle<T>(pos, vel, color, scale)` | 泛型方式生成粒子 |
| `NewParticle(id, pos, vel, color, scale)` | 通过ID生成粒子 |
| `GetParticleID<T>()` | 获取粒子类型的内部ID |
| `GetPRTInstance<T>()` | 获取指定类型粒子的新实例 |
| `GetPRTInstance(int id)` | 通过ID获取粒子新实例 |

> **注意**：粒子系统是纯客户端系统，在服务器（`Main.dedServ`）上 `NewParticle` 会直接返回 `null`，不会生成任何粒子。

---

## PRTGroup（本地粒子集合）

`PRTGroup` 用于管理一组**本地粒子**，独立于全局粒子系统。适用于需要单独控制一批粒子的场景（如特定NPC/弹幕的附属粒子效果）。

```csharp
public class MyProjectile : ModProjectile
{
    private PRTGroup _particles = new();

    public override void AI() {
        // 生成粒子到本地集合
        _particles.NewParticle<ExamplePRT>(
            Projectile.Center,
            Vector2.UnitY * -2f,
            Color.Cyan
        );
        // 手动更新
        _particles.Update();
    }

    public override bool PreDraw(ref Color lightColor) {
        // 手动绘制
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
| `Any()` / `Any(int id)` | 是否存在粒子 / 是否存在指定ID的粒子 |

`PRTGroup` 实现了 `IEnumerable<BasePRT>`，可以直接用 `foreach` 遍历。

---

## GlobalPRT（全局粒子钩子）

继承 `GlobalPRT` 可以修改**所有粒子**的行为，类似于 tModLoader 中的 `GlobalItem`、`GlobalNPC` 等概念。

```csharp
public class MyGlobalPRT : GlobalPRT
{
    // 粒子被创建到世界时
    public override void OnSpawn(BasePRT prt) { }

    // 所有粒子更新前，返回false阻止所有粒子更新
    public override bool PreUpdatePRTAll() => true;
    
    // 所有粒子更新后
    public override void PostUpdatePRTAll() { }

    // 单个粒子绘制前，返回false阻止该粒子绘制
    public override bool PreDrawPRT(SpriteBatch spriteBatch, BasePRT prt) => true;

    // 单个粒子绘制后
    public override void PostDrawPRT(SpriteBatch spriteBatch, BasePRT prt) { }
}
```

---

## 通过 VaultContent 查找粒子实例

```csharp
// 从模组中查找已注册的PRT实例
BasePRT prt = Mod.FindPRT<ExamplePRT>();
BasePRT prt2 = Mod.FindPRT("ExamplePRT");
```

---

## 导航

| 上一页 | 下一页 |
|--------|--------|
| [基础自动加载标签](https://github.com/hocha113/InnoVault/wiki/基础自动加载标签) | [基础TP物块实体](https://github.com/hocha113/InnoVault/wiki/基础TP物块实体) |
