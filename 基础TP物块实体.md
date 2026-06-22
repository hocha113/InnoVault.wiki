> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [内容与渲染（章节索引）](https://innovault.wiki/cn/content/)
- [Override 物块覆写](https://innovault.wiki/cn/overrides/tile/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-Basic-TP-Entity)

# 什么是 TileProcessor？

`TileProcessor` 是附着在物块上的独立实体，逻辑与绘制与 `TileEntity` 类似，用于物块级高级效果。

与 `TileEntity` 的区别：
- **更独立**：独立实体系统，Tile 代码无需特殊逻辑
- **自动挂载**：指定 `TargetTileID` 后，匹配物块自动创建 TP 实体
- **内置网络同步**：多人字段同步
- **持久化**：`SaveData` / `LoadData` 写入世界存档
- **多层绘制**：`PreTileDraw`、`BackDraw`、`Draw`、`FrontDraw`
- **空闲裁剪**：`IdleDistance` 停止远处实体更新

## 关键属性一览

### 标识与配置

| 属性/字段 | 类型 | 默认值 | 说明 |
|-----------|------|--------|------|
| `TargetTileID` | `int` | `-1` | 目标物块类型ID，`-1`表示不自动挂载 |
| `ID` | `int` | — | 全局唯一类型ID（只读，加载时分配） |
| `WhoAmI` | `int` | — | 本地索引（各端可能不同） |
| `Mod` | `Mod` | — | 所属模组实例 |
| `FullName` | `string` | — | 内部完整名称 |

### 状态

| 属性/字段 | 类型 | 默认值 | 说明 |
|-----------|------|--------|------|
| `Active` | `bool` | — | 是否活跃，`false` 后将不再更新和绘制 |
| `Spwan` | `bool` | — | `Initialize()` 是否已调用 |
| `HoverTP` | `bool` | — | 鼠标是否悬停在实体上 |
| `InScreen` | `bool` | — | 是否在屏幕内（绘制时实时更新） |
| `Tile` | `Tile` | `default` | 跟随的物块（仅加载/放置时更新一次） |
| `TrackItem` | `Item` | `null` | 放置时使用的物品，世界初始化生成时为 `null` |

### 位置与尺寸

| 属性 | 类型 | 说明 |
|------|------|------|
| `Position` | `Point16` | 物块坐标（图格坐标） |
| `PosInWorld` | `Vector2` | 世界像素坐标（只读） |
| `CenterInWorld` | `Vector2` | 世界中心像素坐标（只读） |
| `Size` | `Vector2` | 尺寸（像素，只读） |
| `HitBox` | `Rectangle` | 碰撞矩形（只读） |
| `Width` | `int` | `16` | 宽度（像素，自动从TileObjectData获取） |
| `Height` | `int` | `16` | 高度（像素，自动从TileObjectData获取） |

### 渲染与性能

| 属性/字段 | 类型 | 默认值 | 说明 |
|-----------|------|--------|------|
| `DrawExtendMode` | `int` | `160` | 绘制扩张范围（超出屏幕多少像素仍绘制） |
| `IdleDistance` | `int` | `-1` | 空闲距离（像素），超出后暂停更新，`-1`禁用 |

### 网络

| 属性/字段 | 类型 | 默认值 | 说明 |
|-----------|------|--------|------|
| `LoadenWorldSendData` | `bool` | `true` | 进入世界时是否请求网络数据 |
| `PlaceNet` | `bool` | `false` | 放置时是否广播网络数据 |
| `SendCooldownTicks` | `int` | `0` | 发包冷却（>0时禁止发送） |
| `SendpacketCount` | `int` | `0` | 当前秒内发包次数（每60tick重置） |
| `SendpacketPeak` | `int` | `10` | 每秒发包上限 |

---

## TileProcessor的继承与使用

理解一个类的功能的最好方法是直接阅读示例代码，这里给出一个 `TileProcessor`实体的使用例，它来自于 [InnoVaultExample](https://github.com/hocha113/InnoVaultExample/blob/main/Content/ExampleTileProcessors/ExampleWorkbenchTP.cs)

```csharp
//我们建议任何TileProcessor的子类都加上TP后缀
//这个TP实体将与原版的木制工作台关联
//不同于TileEntity，我们无需去Tile哪里编写任何代码，因为TileProcessor是相当独立的
internal class ExampleWorkbenchTP : TileProcessor
{
    //重写这个属性，让它指向TileID.WorkBenches，即原版工作台的物块ID
    //这将让游戏在玩家放置工作台时自动生成这个TP实体并进行挂载
    //世界中的所有工作台也都会自动被这个类型的TP实体挂载上去
    public override int TargetTileID => TileID.WorkBenches;

    private Vector2 Center => PosInWorld + new Vector2(16, 8);
    private Color tpColor = Color.White;
    private float light;

    public override void SetProperty() {
        tpColor = new Color(Main.rand.NextFloat(), Main.rand.NextFloat(), Main.rand.NextFloat());
        light = 1 + Main.rand.NextFloat();
    }

    //这个更新函数会在所有客户端与服务器上运行，每帧调用
    public override void Update() {
        Lighting.AddLight(Center, tpColor.ToVector3() * light);
    }

    //这个绘制函数将运行你在物块上画一些有趣的东西
    public override void Draw(SpriteBatch spriteBatch) {
        int itemType = (Main.mouseItem.IsAir ? Main.LocalPlayer.inventory[Main.LocalPlayer.selectedItem] : Main.mouseItem).type;
        Vector2 orig = default;
        if (itemType > ItemID.None) {
            Main.instance.LoadItem(itemType);
            Texture2D texture = TextureAssets.Item[itemType].Value;
            Rectangle? rectangle = Main.itemAnimations[itemType] != null 
                ? Main.itemAnimations[itemType].GetFrame(texture) : texture.Frame(1, 1, 0, 0);
            orig = texture.Size() / 2;
            if (rectangle.HasValue) {
                orig = rectangle.Value.Size() / 2;
            }
            float gfkY = -16 - rectangle.Value.Height / 2 + MathF.Sin(Main.GameUpdateCount * 0.1f) * 4;
            Vector2 drawPos = Center + new Vector2(0, gfkY);
            drawPos -= Main.screenPosition;
            spriteBatch.Draw(texture, drawPos, rectangle, Color.White, 0, orig, 1, SpriteEffects.None, 0);
        }
    }
}
```

如开头注释所说，推荐将任何 `TileProcessor`实体的类加上 **TP** 后缀，这样有利于辨识相关的功能模块。

```csharp
public override int TargetTileID => TileID.WorkBenches;
```

这个使用例制作了一个依附于 `TileID.WorkBenches` 的 `TileProcessor`实体，这意味着在游戏中，世界里面的所有工作台物块都会被附加上一个专属实体。

> **注意**：`TargetTileID` 不要返回 `0`，因为 `0` 是泥土的图格ID，同时也是 `ModContent.TileType<T>()` 失败时的返回值。

---

## 完整生命周期

### 初始化阶段

| 方法 | 调用时机 | 运行环境 | 说明 |
|------|----------|----------|------|
| `LoadenTile()` | 实体生成时 | 所有端 | 加载物块数据，自动设置 Width/Height |
| `SetProperty()` | 实体生成时 | 所有端 | 初始化实例数据 |
| `Initialize()` | 添加进世界时（一次） | 所有端 | 初始化次要数据，此时基本数据已设置好 |

### 每帧更新

| 方法 | 调用时机 | 运行环境 | 说明 |
|------|----------|----------|------|
| `Update()` | 每帧 | 所有客户端和服务器 | 主逻辑更新 |
| `SingleInstanceUpdate()` | 每更新周期一次 | 所有端 | 同类型只调用一次（需世界中存在实例） |
| `IsDaed()` | 每帧 | 仅服务器/单人 | 返回 `true` 时实体被标记死亡 |

### 交互

| 方法 | 调用时机 | 运行环境 | 说明 |
|------|----------|----------|------|
| `RightClick(i, j, tile, player)` | 右键点击物块时 | 所有端 | 返回 `null` 继续原版事件，否则阻止 |
| `HoverTile()` | 鼠标悬停时 | 仅本地客户端 | 设置光标图标等 |

### 绘制（仅客户端）

| 方法 | 绘制层 | 说明 |
|------|--------|------|
| `PreTileDraw(SpriteBatch)` | 物块绘制之前 | 最底层 |
| `BackDraw(SpriteBatch)` | Draw下方 | 背景层 |
| `Draw(SpriteBatch)` | 主绘制 | 主要绘制层 |
| `FrontDraw(SpriteBatch)` | Draw上方 | 前景层 |

### 世界事件

| 方法 | 调用时机 | 运行环境 | 说明 |
|------|----------|----------|------|
| `LoadInWorld()` | 世界加载时 | 所有端 | 客户端运行时存档数据未加载 |
| `UnLoadInWorld()` | 世界卸载时 | 仅服务器/单人 | 清理信息 |
| `ClientSaveAndQuit()` | 保存并退出 | 仅客户端 | |

### 死亡

| 方法 | 说明 |
|------|------|
| `Kill()` | 标记死亡并触发 `OnKill()`。**不推荐直接调用**，应通过摧毁物块触发 |
| `CheckDeath()` | 检查并正确处理死亡（推荐使用，带网络适配） |
| `OnKill()` | 死亡事件回调 |
| `KillMultiTileSet(frameX, frameY)` | 多物块被挖掘时的回调 |

---

## 网络同步

TP系统内置了完整的多人模式网络同步方案：

```csharp
internal class MyStorageTP : TileProcessor
{
    public override int TargetTileID => ModContent.TileType<MyStorageTile>();
    
    private int storedValue;
    
    public MyStorageTP() {
        // 进入世界时从服务器请求数据
        LoadenWorldSendData = true;
        // 放置时广播数据给其他客户端
        PlaceNet = true;
    }

    // 发送数据给客户端
    public override void SendData(ModPacket data) {
        data.Write(storedValue);
    }
    
    // 从服务器接收数据
    public override void ReceiveData(BinaryReader reader, int whoAmI) {
        storedValue = reader.ReadInt32();
    }
    
    // 主动触发发送（例如玩家交互后）
    public override bool? RightClick(int i, int j, Tile tile, Player player) {
        storedValue++;
        SendData(); // 调用无参版本触发网络发送
        return true;
    }
}
```

### 网络方法说明

| 方法 | 说明 |
|------|------|
| `SendData()` | 触发网络发送（受冷却和峰值限制） |
| `SendData(ModPacket)` | 写入要发送的数据。新客户端加入时服务器也会调用此方法同步状态 |
| `ReceiveData(BinaryReader, int)` | 接收数据。与 `SendData(ModPacket)` 配套，读写顺序必须一致 |
| `NetCloneSend(ModPacket)` | 网络克隆发送（基础字段如 Active、WhoAmI、Position） |
| `NetCloneRead(BinaryReader)` | 网络克隆接收 |

> **重要**：`SaveData` 仅在服务器端调用。如需客户端获取持久化数据，应通过 `SendData(ModPacket)` 发送。

---

## 持久化存储

```csharp
internal class MyPersistentTP : TileProcessor
{
    public override int TargetTileID => ModContent.TileType<MyTile>();
    
    private int savedCounter;
    
    // 仅服务器端调用
    public override void SaveData(TagCompound tag) {
        tag["counter"] = savedCounter;
    }
    
    // 仅服务器端调用
    public override void LoadData(TagCompound tag) {
        savedCounter = tag.GetInt("counter");
    }
    
    // 通过网络将存档数据同步给客户端
    public override void SendData(ModPacket data) {
        data.Write(savedCounter);
    }
    
    public override void ReceiveData(BinaryReader reader, int whoAmI) {
        savedCounter = reader.ReadInt32();
    }
}
```

---

## SyncVar 自动同步

对于简单的字段同步，可以使用 `[SyncVar]` 特性配合 `SyncVarManager` 简化网络代码：

```csharp
internal class MySyncTP : TileProcessor
{
    [SyncVar] private int health;
    [SyncVar] private float speed;
    [SyncVar] private bool isActive;
    
    public override void SendData(ModPacket data) {
        SyncVarManager.Send(this, data);
    }
    
    public override void ReceiveData(BinaryReader reader, int whoAmI) {
        SyncVarManager.Receive(this, reader);
    }
}
```

`SyncVarManager` 支持的类型：`int`, `float`, `bool`, `string`, `byte`, `short`, `long`, `double`, `Color`, `Vector2`, `Point16`, `Point`, `Item`。

---

## GlobalTileProcessor（全局TP钩子）

继承 `GlobalTileProcessor` 可以修改所有 TP 实体的行为：

```csharp
public class MyGlobalTP : GlobalTileProcessor
{
    // 实体初始化时
    public override void Initialize(TileProcessor tp) { }
    
    // 更新前，返回false阻止该实体更新
    public override bool PreUpdate(TileProcessor tp) => true;
    
    // 更新后
    public override void PostUpdate(TileProcessor tp) { }
    
    // 单实例更新前（每类型每帧一次）
    public override bool PreSingleInstanceUpdate(TileProcessor tp) => true;
    
    // 绘制前/后
    public override bool PreDraw(TileProcessor tp, SpriteBatch sb) => true;
    public override void PostDraw(TileProcessor tp, SpriteBatch sb) { }
    
    // 全局绘制前/后（所有实例）
    public override bool PreDrawEverything(SpriteBatch sb) => true;
    public override void PostDrawEverything(SpriteBatch sb) { }
    
    // 死亡判定覆盖（返回null不影响原判定）
    public override bool? IsDaed(TileProcessor tp) => null;
    
    // 死亡事件
    public override void OnKill(TileProcessor tp) { }
    
    // 自定义多结构物块原点查找
    public override Point16? GetTopLeftPoint(int x, int y) => null;
    public override bool? TryIsTopLeftPoint(int x, int y, out Point16 position) {
        position = default;
        return null;
    }
}
```

---

## TileProcessorLoader 常用方法

| 方法/属性 | 说明 |
|-----------|------|
| `TileProcessorLoader.TP_InWorld` | 世界中所有活跃的TP实例列表 |
| `TileProcessorLoader.ByPositionGetTP(i, j, out tp)` | 通过物块坐标获取TP实例 |
| `TileProcessorLoader.AddInWorld(ID, pos, trackItem)` | 手动添加TP实例到世界 |
| `TileProcessorLoader.MaxTPInWorldCount` | 世界TP最大数量（32767） |
| `TileProcessorLoader.WorldLoadProgress` | 世界加载进度（0-100） |

---

## 通过 VaultContent 查找TP实例

```csharp
TileProcessor tp = Mod.FindTP<ExampleWorkbenchTP>();
TileProcessor tp2 = Mod.FindTP("ExampleWorkbenchTP");
```

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [RenderHandle渲染管线](https://github.com/hocha113/InnoVault/wiki/RenderHandle渲染管线) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [基础UI系统](https://github.com/hocha113/InnoVault/wiki/基础UI系统) |
