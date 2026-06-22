> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [高级主题（章节索引）](https://innovault.wiki/cn/advanced/)
- [Cinematics 过场动画](https://innovault.wiki/cn/advanced/cinematics/)
- [Storages 存储抽象](https://innovault.wiki/cn/advanced/storages/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-Models3D-System)

# Models3D 三维模型系统

> OBJ / glTF 加载与分层 3D 绘制，挂载在 `RenderHandle` 管线上；含蒙皮动画。

**客户端 / GPU 专用：** 服务端 `Main.dedServ` 下加载返回 `Vault3DModel.Empty`，不会创建 GPU 资源。

---

## 这是什么？何时使用？

**Models3D** 把 `.obj` / `.gltf` 资产导入为 `Vault3DModel`，再通过 `Model3DRenderer`（一个 `RenderHandle`）按层绘制到游戏画面。适合 Boss 装饰、载具、武器模型、环境 3D 物件等**客户端视觉**。

**适合：**

- 用 glTF 蒙皮动画的角色 / Boss 模型
- 贴地或悬浮的 3D 装饰（NPC / 弹幕 `PostDraw`）
- 需要与物块 / 玩家排序的 3D 内容（`Model3DLayer`）

**不适合：**

- 服务端逻辑或碰撞判定 → 用 NPC / Projectile / [Actor 实体系统](https://github.com/hocha113/InnoVault/wiki/Actor实体系统)
- 纯 2D 精灵特效 → [基础 PRT 粒子系统](https://github.com/hocha113/InnoVault/wiki/基础PRT粒子系统)
- 复杂后处理全屏管线 → 自定义 `RenderHandle`（见 [RenderHandle 渲染管线](https://github.com/hocha113/InnoVault/wiki/RenderHandle渲染管线)）

### 临时绘制 vs 常驻实例

| | **临时（`Draw` / `Submit`）** | **常驻（`RegisterPersistent`）** |
|---|------------------------------|-----------------------------------|
| 生命周期 | 仅当前帧 | 直到 `UnregisterPersistent` |
| 典型场景 | 弹幕尾迹、一次性特效 | NPC 身上持续存在的模型 |
| 更新方式 | 每帧传参或构造新实例 | 修改 `Model3DInstance` 字段 |
| 性能 | 适合低频、短生命周期 | 适合长期存在、每帧改变换 |

---

## 五分钟快速上手

```csharp
using InnoVault;
using InnoVault.Models3D.Runtime;
using Microsoft.Xna.Framework;

// 1) 自动加载模型
public static class MyAssets {
    [VaultLoaden("Assets/Models/MyModel")]
    public static Vault3DModel MyModel;
}

// 2) 每帧绘制（弹幕 PostDraw 等）
public class MyProjectile : ModProjectile {
    public override void PostDraw(Color lightColor) {
        if (!MyAssets.MyModel.IsValid) return;
        Model3DRenderer.Draw(
            MyAssets.MyModel,
            Projectile.Center,
            new Vector3(0, Projectile.rotation, 0),
            Vector3.One * 0.5f,
            Model3DLayer.AfterPlayers,
            Color.White);
    }
}
```

路径可省略扩展名，按 `.obj` → `.gltf` 顺序探测。详见 [基础自动加载标签](https://github.com/hocha113/InnoVault/wiki/基础自动加载标签)。

---

## 架构一览

```mermaid
flowchart LR
    VL[VaultLoaden / 手动 Load] --> Model[Vault3DModel]
    Model --> Inst[Model3DInstance]
    Inst -->|Submit 临时| Renderer[Model3DRenderer]
    Inst -->|RegisterPersistent| Renderer
    Renderer -->|extends| RH[RenderHandle]
    RH -->|Weight=5| Pipeline[PRT 之后的绘制管线]
    Pipeline --> Screen[合成到游戏画面]
```

| 组件 | 说明 |
|------|------|
| `Vault3DModel` | 静态模型资源（网格分组、材质、骨架、动画 Clip） |
| `Model3DInstance` | 单次绘制描述（位置、旋转、缩放、层级、Effect 等） |
| `Model3DRenderer` | 渲染器（`RenderHandle`），按 `Model3DLayer` 分层绘制 |
| `Model3DLoadenHandle` | VaultLoaden 加载器 |
| `AnimationPlayer` | 实例级动画播放头（蒙皮 / cross-fade） |
| `ObjModelLoader` / `GltfModelLoader` | 手动加载入口 |

---

## Level 1 — Hello World

`[VaultLoaden]` + `Model3DRenderer.Draw(...)`（见五分钟示例）。要点：

- 绘制前检查 `model.IsValid`
- `Position` 使用世界像素坐标（框架自动减 `screenPosition`）
- OBJ 模型常设 `CullBackface = false`

---

## Level 2 — 常见模式

### 常驻实例（NPC / 世界物件）

```csharp
private Model3DInstance _instance;

public override void OnSpawn() {
    _instance = new Model3DInstance(MyAssets.MyModel) {
        Layer = Model3DLayer.AfterTiles,
        Scale = Vector3.One * 2f,
    };
    Model3DRenderer.RegisterPersistent(_instance);
}

public override void AI() {
    _instance.Position = NPC.Center;
    _instance.Rotation = new Vector3(0, NPC.rotation, 0);
}

public override void OnKill() {
    Model3DRenderer.UnregisterPersistent(_instance);
}
```

### 蒙皮动画

```csharp
var anim = new AnimationPlayer(model);
anim.Play("idle", fadeIn: 0.3f);
anim.Loop = true;

_instance = new Model3DInstance(model) {
    Animation = anim,
    Layer = Model3DLayer.BeforePlayers,
};
Model3DRenderer.RegisterPersistent(_instance);
```

每个实例需独立 `AnimationPlayer`；渲染器默认自动 `Update` 动画时间。

### 手动加载

```csharp
Vault3DModel model = Model3DLoadenHandle.Load(Mod, "Assets/Models/Boss");
// GltfModelLoader.Load(Mod, path, gltfOptions);
// ObjModelLoader.Load(Mod, path, objOptions);
```

导入问题写入 `model.Diagnostic`；可用 `GltfImportOptions` / `ObjImportOptions` 调轴向与缩放。

### Model3DLayer 选择

| 枚举值 | 说明 |
|--------|------|
| `BeforeTiles` | 物块之前 — 背景远景 |
| `AfterTiles` | 物块之后 — 贴地物件 |
| `BeforePlayers` | 玩家之前 — 被玩家遮挡 |
| `AfterPlayers` | 玩家之后 — 载具 / 武器 |
| `BeforeInfernoRings` | 默认通用世界 FX 层 |

---

## Level 3 — 进阶

### 自定义 Effect 与光照

```csharp
_instance = new Model3DInstance(model) {
    EffectProvider = ctx => myCustomEffect,
    ConfigureEffect = (ctx, effect) => {
        // 非 BasicEffect 时需自行写 tint / texture / 光照参数
    },
    LightingEnabled = true,
    LightingOverride = new Model3DLightingConfig { /* ... */ },
};
```

**Effect 优先级：** 显式 override > 实例 `Effect` > 实例 `EffectProvider` > 材质 `Effect` > 材质 `EffectProvider` > 默认 `BasicEffect`。

全局光照：`Model3DRenderer.GlobalLighting`；每实例解析事件：`Model3DRenderer.ResolveLighting`。

### 全局绘制钩子

| 事件 | 说明 |
|------|------|
| `ResolveLighting` | 每实例绘制前解析光照 |
| `PreDrawInstance` / `PostDrawInstance` | 实例绘制前 / 后 |
| `PreDrawGroup` / `PostDrawGroup` | mesh group 绘制前 / 后 |
| `OnLayerRendered` | 一层 RT 写入完成（后处理） |
| `CompositeOverride` | 替换默认 RT 合成 |

### RenderHandle 管线说明

`Model3DRenderer` 继承 `RenderHandle`，由框架在多个 Terraria 绘制阶段挂载。`Weight = 5`，排在 PRT（`Weight` 更低）之后，避免覆盖粒子画布状态。

| 概念 | 说明 |
|------|------|
| `RenderHandle` | 抽象基类，管理 RT / 分层钩子；PRT、Models3D 等均为此体系 |
| `Model3DRenderer.Instance` | 当前活跃单例 |
| 原子 API | `DrawInstance` / `DrawMeshGroup` / `BuildWorldMatrix` 等，可在**自定义 `RenderHandle`** 中复用加载与矩阵基础设施 |
| 与 PRT 关系 | 同属 RenderHandle 管线；见 [RenderHandle 渲染管线](https://github.com/hocha113/InnoVault/wiki/RenderHandle渲染管线) |

> 全屏后处理、自定义捕获阶段、`Weight` 排序与 SpriteBatch 契约详见 **[RenderHandle 渲染管线](https://github.com/hocha113/InnoVault/wiki/RenderHandle渲染管线)**。

### 完整示例（带动画 Boss 装饰）

```csharp
public class BossDecor : ModNPC
{
    private Model3DInstance _model;
    private AnimationPlayer _anim;

    [VaultLoaden("Assets/Models/Boss")]
    private static Vault3DModel BossModel;

    public override void OnSpawn() {
        if (!BossModel.IsValid) return;
        _anim = new AnimationPlayer(BossModel);
        _anim.Play("spawn");
        _model = new Model3DInstance(BossModel) {
            Layer = Model3DLayer.BeforePlayers,
            Scale = Vector3.One * 3f,
            LightingEnabled = true,
            Animation = _anim,
        };
        Model3DRenderer.RegisterPersistent(_model);
    }

    public override void AI() {
        if (_model != null) {
            _model.Position = NPC.Center;
            _model.Rotation = new Vector3(0, NPC.rotation, 0);
        }
    }

    public override void OnKill() {
        Model3DRenderer.UnregisterPersistent(_model);
    }
}
```

---

## API 速查

### Vault3DModel

| 成员 | 说明 |
|------|------|
| `Empty` | 空占位（加载失败 / 服务端） |
| `Name` / `SourcePath` | 模型名与源路径 |
| `Groups` / `Materials` | 网格分组与材质表 |
| `Skeletons` / `Clips` | 骨架与动画 Clip |
| `Diagnostic` | 导入诊断 |
| `Bounds` / `Pivot` / `RootTransform` | 包围盒、轴心、根变换 |
| `IsValid` / `IsSkinned` | 可绘制 / 含骨架 |
| `TryGetClip(name, out clip)` | 按名查找 Clip |

### Model3DInstance（核心属性）

| 属性 | 说明 |
|------|------|
| `Model` | 关联 `Vault3DModel` |
| `Position` / `Depth` | 世界位置与 Z 偏移 |
| `Rotation` / `Scale` | 欧拉旋转（弧度 X/Y/Z）、三轴缩放 |
| `Tint` / `Opacity` | 颜色与不透明度 |
| `Layer` / `SortKey` / `Visible` | 层级、同层排序、是否绘制 |
| `LightingEnabled` / `LightingOverride` | 光照开关与覆盖 |
| `DepthEnabled` / `CullBackface` / `ForceTransparent` | 深度、背面剔除、透明桶 |
| `Animation` | `AnimationPlayer` |
| `Effect` / `EffectProvider` / `ConfigureEffect` | 自定义 shader |
| `RenderStateOverride` | Blend / Depth / Rasterizer 覆盖 |

### Model3DRenderer（便捷 API）

| 方法 | 说明 |
|------|------|
| `Submit(instance)` | 提交到当前帧临时队列 |
| `Draw(model, pos, rot, scale, layer, tint)` | 一次性绘制 |
| `RegisterPersistent` / `UnregisterPersistent` | 注册 / 注销常驻实例 |
| `ClearPersistent()` | 清空全部常驻 |
| `Instance` | 渲染器单例 |
| `GlobalLighting` | 全局默认光照 |

### AnimationPlayer

| 成员 | 说明 |
|------|------|
| `Play(clipName, fadeIn, restart)` | 按名播放，支持 cross-fade |
| `Stop()` | 停止并退回 bind pose |
| `Update(delta)` / `Tick(delta)` | 推进时间 |
| `Time` / `Speed` / `Loop` / `Paused` | 播放控制 |
| `Current` / `IsFading` | 当前 Clip / cross-fade 状态 |

### 导入格式

| 格式 | 加载器 | 说明 |
|------|--------|------|
| `.obj` + `.mtl` | `ObjModelLoader` | Wavefront OBJ |
| `.gltf` | `GltfModelLoader` | glTF 2.0（含骨架与动画） |

---

## 常见错误与 FAQ

| 问题 | 原因 / 解法 |
|------|-------------|
| 模型不显示 | `IsValid` 为 false；检查路径、日志、`Diagnostic` |
| 专用服务器崩溃 / 空模型 | 预期行为；服务端返回 `Empty`，客户端才加载 GPU |
| 忘记 `UnregisterPersistent` | 实体销毁后模型仍绘制；在 `Kill` / `OnKill` 注销 |
| OBJ 模型缺面 | 设 `CullBackface = false` |
| 动画不动 | 未设 `Animation`；或 Clip 名不匹配 `TryGetClip` |
| 自定义 shader 全黑 | 非 `BasicEffect` 需在 `ConfigureEffect` 自行传参 |
| 与 PRT 绘制顺序错乱 | Models3D `Weight=5` 在 PRT 之后；勿在 PRT 回调里改全局 RenderState 而不恢复 |
| `CastShadow` 无效 | 前向兼容预留，**当前管线尚未实现阴影** |

---

## 相关模块

- [基础自动加载标签](https://github.com/hocha113/InnoVault/wiki/基础自动加载标签) — `[VaultLoaden]` 加载模型
- [RenderHandle 渲染管线](https://github.com/hocha113/InnoVault/wiki/RenderHandle渲染管线) — 共享渲染基类与后处理
- [基础 PRT 粒子系统](https://github.com/hocha113/InnoVault/wiki/基础PRT粒子系统) — `PRTRender` 实现
- [Actor 实体系统](https://github.com/hocha113/InnoVault/wiki/Actor实体系统) — 世界实体 + 3D 装饰配合

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [Narrative叙事系统](https://github.com/hocha113/InnoVault/wiki/Narrative叙事系统) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) |
