> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [持久化与网络（章节索引）](https://innovault.wiki/cn/persistence/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-SyncVar-Network-Sync)

# SyncVar 网络同步

> `[SyncVar]` 标记字段后，`SyncVarManager` 在多人游戏中自动序列化/反序列化。

---

## 核心组件

| 组件 | 说明 |
|------|------|
| `[SyncVar]` | 特性标签，标记需要同步的字段或属性 |
| `SyncVarManager` | 静态管理器，通过反射自动发现并序列化 `[SyncVar]` 标记的成员 |

---

## 快速开始

### 1. 标记字段

在任意类的字段或属性上添加 `[SyncVar]` 特性：

```csharp
using InnoVault;

public class MyNPCOverride : NPCOverride
{
    [SyncVar]
    public int CustomHealth;

    [SyncVar]
    public float SpeedMultiplier;

    [SyncVar]
    public bool IsEnraged;

    [SyncVar]
    public Vector2 TargetPosition;

    // 没有 [SyncVar] 的字段不会被同步
    public int LocalOnlyData;
}
```

### 2. 发送与接收

`SyncVarManager` 的 `Send` / `Receive` 方法会自动处理所有标记字段：

```csharp
// 发送：将所有 [SyncVar] 字段写入 BinaryWriter
SyncVarManager.Send(myInstance, writer);

// 接收：从 BinaryReader 读取并设置所有 [SyncVar] 字段
SyncVarManager.Receive(myInstance, reader);
```

> 在 `NPCOverride` 和 `Actor` 系统中，SyncVar 已自动集成到网络同步流程中，通常**无需手动调用**。

---

## 支持的数据类型

`SyncVarManager` 开箱即支持以下类型：

| 类型 | 写入方法 | 读取方法 |
|------|----------|----------|
| `int` | `Write(int)` | `ReadInt32()` |
| `float` | `Write(float)` | `ReadSingle()` |
| `bool` | `Write(bool)` | `ReadBoolean()` |
| `string` | `Write(string)` | `ReadString()` |
| `byte` | `Write(byte)` | `ReadByte()` |
| `short` | `Write(short)` | `ReadInt16()` |
| `long` | `Write(long)` | `ReadInt64()` |
| `double` | `Write(double)` | `ReadDouble()` |
| `Color` | `Write(PackedValue)` | `new Color { PackedValue }` |
| `Vector2` | `WriteVector2()` | `ReadVector2()` |
| `Point16` | `WritePoint16()` | `ReadPoint16()` |
| `Point` | `WritePoint()` | `ReadPoint()` |
| `Item` | `ItemIO.Send()` | `ItemIO.Receive()` |

### 注册自定义类型

如果需要同步内置类型之外的数据：

```csharp
// 在 Mod.Load() 中注册
SyncVarManager.RegisterSyncType<MyStruct>(
    (writer, value) => {
        writer.Write(value.X);
        writer.Write(value.Y);
        writer.Write(value.Name);
    },
    reader => new MyStruct {
        X = reader.ReadInt32(),
        Y = reader.ReadInt32(),
        Name = reader.ReadString()
    }
);
```

---

## 序列化顺序

`SyncVarManager` 保证**确定性**序列化顺序：

1. **继承链从基类到子类**：基类字段先序列化
2. **同层级内按名称排序**：使用 `StringComparison.Ordinal` 字典序
3. **字段和属性均支持**：属性需同时具有 `get` 和 `set`

```csharp
public class Base {
    [SyncVar] public int Alpha;    // 序列化顺序 1
    [SyncVar] public int Beta;     // 序列化顺序 2
}

public class Child : Base {
    [SyncVar] public int Charlie;  // 序列化顺序 3
    [SyncVar] public int Delta;    // 序列化顺序 4
}
```

---

## 与现有系统的集成

### NPCOverride

NPCOverride 的 `OtherNetWorkSendHander` 会在写入自定义数据后自动调用 `SyncVarManager.Send`，接收端同理调用 `SyncVarManager.Receive`：

```csharp
public class BossOverride : NPCOverride
{
    public override int TargetID => NPCID.KingSlime;

    [SyncVar]
    public int Phase;

    [SyncVar]
    public float Rage;

    public override bool AI() {
        if (VaultUtils.isServer && Phase != GetCurrentPhase()) {
            Phase = GetCurrentPhase();
            NetOtherWorkSend = true; // 触发同步，[SyncVar] 字段自动包含
        }
        return true;
    }
}
```

### Actor

Actor 基类内置了 `[SyncVar]` 标记的常用字段（`Active`、`Width`、`Height`、`Rotation`、`Scale`、`Position`、`Velocity`），并通过 `SendSyncData` / `ReceiveSyncData` 自动同步：

```csharp
public class MyActor : Actor
{
    [SyncVar]
    public int CustomState;

    public override void AI() {
        if (CustomState != newState) {
            CustomState = newState;
            NetUpdate = true; // 标记需要同步
        }
    }
}
```

### TileProcessor

TileProcessor 的 `SendData` / `ReceiveData` 同样集成了 SyncVar：

```csharp
public class MyTP : TileProcessor
{
    [SyncVar]
    public int StoredEnergy;

    // SendData/ReceiveData 中 SyncVar 字段自动同步
}
```

---

## API 参考

### SyncVarAttribute

```csharp
[AttributeUsage(AttributeTargets.Field | AttributeTargets.Property)]
public class SyncVarAttribute : Attribute { }
```

### SyncVarManager

| 方法 | 说明 |
|------|------|
| `RegisterSyncType<T>(writer, reader)` | 注册自定义类型的序列化方法 |
| `GetSyncVars(Type)` | 获取指定类型所有 `[SyncVar]` 成员列表（有缓存） |
| `Send(object, BinaryWriter)` | 将对象所有 `[SyncVar]` 字段写入流 |
| `Receive(object, BinaryReader)` | 从流读取并设置对象所有 `[SyncVar]` 字段 |

---

## 注意事项

1. **属性必须可读可写**：标记 `[SyncVar]` 的属性需要同时有 `get` 和 `set`
2. **仅支持已注册类型**：未注册类型的字段会被静默跳过
3. **反射缓存**：首次访问某类型会通过反射收集成员信息，后续调用使用缓存
4. **不支持集合类型**：`List`、`Dictionary` 等需要通过 `RegisterSyncType` 自定义处理
5. **不影响本地数据**：未标记 `[SyncVar]` 的字段不参与网络序列化

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [Override覆写系统](https://github.com/hocha113/InnoVault/wiki/Override覆写系统) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [Actor实体系统](https://github.com/hocha113/InnoVault/wiki/Actor实体系统) |
