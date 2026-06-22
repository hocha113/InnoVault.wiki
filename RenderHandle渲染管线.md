> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [内容与渲染（章节索引）](https://innovault.wiki/cn/content/)
- [Trails 拖尾](https://innovault.wiki/cn/content/trails/)
- [BaseHeldProj 持握弹幕](https://innovault.wiki/cn/content/base-held-proj/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-RenderHandle-Pipeline)

# RenderHandle 渲染管线

> 客户端渲染管线抽象：把 Terraria 原生绘制阶段映射为可重写的虚方法，并管理 `RenderTarget2D` 与实例排序。

**客户端 / GPU 专用：** 服务端 `Main.dedServ` 下不会创建 `ScreenTargets`，`UpdateBySystem` 与所有绘制钩子均不运行。

---

## 这是什么？何时使用？

**RenderHandle** 是 InnoVault 渲染管线的抽象基类（`VaultType<RenderHandle>`）。框架通过 `RenderHandleLoader` 把 Terraria 的 `On_Main.*`、`On_FilterManager.EndCapture` 等钩子映射到一组分层虚方法；每个 `RenderHandle` 实例按 `Weight` 升序依次调用。

**适合：**

- 全屏后处理、色调映射、屏幕扭曲（`EndCaptureDraw` / `PostEndCaptureDraw`）
- 在物块 / 玩家 / 实体之间插入自定义绘制（`DrawBeforeTiles` … `DrawAfterEntities`）
- 复用 InnoVault 内置子系统：`PRTRender`（粒子）、`Model3DRenderer`（3D）、`ActorRender`（Actor 分层绘制）

**不适合：**

- 服务端逻辑或网络同步 → `ModSystem` / [SyncVar 网络同步](https://github.com/hocha113/InnoVault/wiki/SyncVar网络同步)
- 常规 HUD / 面板 → [基础 UI 系统](https://github.com/hocha113/InnoVault/wiki/基础UI系统) 的 `UIHandle`（独立管线，不走 RenderHandle）
- 单个弹幕 / NPC 的 `PostDraw` 精灵绘制 → 直接用 `Main.spriteBatch` 即可，无需注册 RenderHandle

### 与 PRT、Models3D、UI 的关系

| 模块 | 与 RenderHandle 的关系 |
|------|------------------------|
| [基础 PRT 粒子系统](https://github.com/hocha113/InnoVault/wiki/基础PRT粒子系统) | `PRTRender : RenderHandle`，`Weight = 1`；`PRTRenderLayer` 对齐各绘制阶段 |
| [Models3D 三维模型系统](https://github.com/hocha113/InnoVault/wiki/Models3D三维模型系统) | `Model3DRenderer : RenderHandle`，`Weight = 5`；`Model3DLayer` 对齐各绘制阶段 |
| [Actor 实体系统](https://github.com/hocha113/InnoVault/wiki/Actor实体系统) | 内部 `ActorRender : RenderHandle`，按 `ActorDrawLayer` 分层 |
| [基础 UI 系统](https://github.com/hocha113/InnoVault/wiki/基础UI系统) | **无直接关系**；`UIHandle` 使用独立层栈与 `LogicUpdate`，不挂载 RenderHandle 钩子 |

---

## 五分钟快速上手

```csharp
using InnoVault.RenderHandles;
using Microsoft.Xna.Framework.Graphics;
using Terraria;
using Terraria.ModLoader;

// 自动加载：继承 RenderHandle 的 ModType 子类会被 tModLoader 注册
public class MyScreenTint : RenderHandle
{
    public override bool CanLoad() => !Main.dedServ;

    // Weight 越大越靠后；内置 PRT=1，Models3D=5
    public override float Weight => 10f;

    public override void EndCaptureDraw(
        SpriteBatch spriteBatch,
        GraphicsDevice graphicsDevice,
        RenderTarget2D screenSwap)
    {
        // EndCapture 阶段可访问 filterManager / finalTexture / screenTarget1/2
        // SpriteBatch 状态由实现者完全自行管理
        spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend);
        // ... 对 Main.screenTarget 或 finalTexture 做后处理 ...
        spriteBatch.End();
    }
}
```

要点：

- 重写 `CanLoad()` 在专用服务器上跳过注册（推荐）
- 每个钩子对 `SpriteBatch` 的 **进入 / 退出活跃状态** 有约定 — 见下文 API 速查
- 修改画面内容时用 `Main.screenTarget`，`screenSwap` 仅作中间缓冲

---

## 方案对比

| | **RenderHandle** | **直接 `Main.spriteBatch`** | **ModSystem 绘制钩子** |
|---|------------------|------------------------------|------------------------|
| 挂载时机 | 框架已映射 10+ 标准阶段 | 自行找 `PostDraw` / IL 钩子 | `PostDrawTiles` 等，阶段有限 |
| 多 mod 协作 | `Instances` 按 `Weight` 排序依次调用 | 易互相覆盖 RenderState | 无统一排序 |
| RT 管理 | `ScreenSwap` + `ScreenTargets[]` 自动创建 / 释放 | 自行分配 / 释放 | 自行管理 |
| 后处理 | `EndCaptureDraw` 可访问 `FilterManager` RT | 需自己 hook `EndCapture` | 通常做不到 |
| 学习成本 | 需理解各阶段 SpriteBatch 契约 | 低，但易出状态 bug | 中 |
| 典型场景 | 全屏 FX、跨系统分层绘制 | 单个实体 PostDraw | 简单全局 overlay |

---

## 架构一览

### 注册与帧循环

```mermaid
flowchart TB
    subgraph load [加载阶段]
        ModType[ModType 子类 autoload] --> VR[VaultRegister]
        VR --> Inst[RenderHandle.Instances.Add]
        Inst --> Sort[按 Weight 升序排序]
        RHL[RenderHandleLoader IVaultLoader] --> Hooks[挂载 Terraria On_ 钩子]
    end

    subgraph frame [每帧]
        RHS[RenderHandleSystem.PostUpdateEverything] --> Upd[UpdateBySystem 各实例]
        Hooks --> Stage[按阶段 DrawBatch]
        Stage --> H1[实例 Weight 小 → 大]
        H1 --> H2[HandleRenderAction 错误隔离]
    end

    subgraph unload [卸载]
        RHL --> Dispose[DisposeScreenTargets + Instances.Clear]
    end
```

### 绘制阶段顺序（世界内，`Main.gameMenu == false`）

```mermaid
flowchart TD
    A[DrawBeforeTiles] --> B[DrawNPCsOverTiles]
    B --> C[DrawAfterTiles]
    C --> D[DrawBeforePlayers]
    D --> E[玩家绘制 orig]
    E --> F[DrawAfterPlayers]
    F --> G[DrawBeforeInfernoRings]
    G --> H[实体 / 粒子等]
    H --> I[EndEntityDraw / DrawAfterEntities]
    I --> J[EndCaptureDraw]
    J --> K[PostEndCaptureDraw]
    K --> L[FilterManager.orig_EndCapture]
```

> `EndCaptureDraw` 在 `Main.gameMenu == true` 时**跳过**；`PostEndCaptureDraw` 在主菜单仍会调用。

### 内置实例 Weight

| 类型 | Weight | 说明 |
|------|--------|------|
| `PRTRender` | `1` | 粒子分层绘制，最先执行 |
| `ActorRender`（内部） | 默认 `1` | Actor 分层绘制 |
| `Model3DRenderer` | `5` | 3D 模型，排在 PRT 之后避免覆盖粒子画布状态 |
| 自定义 | 建议 `> 5` 或 `< 1` | 按需插入排序 |

---

## Level 1 — Hello World

在 `DrawAfterEntities` 绘制简单 overlay（进入时 SpriteBatch **非活跃**，离开前必须 `End`）：

```csharp
public class DebugOverlay : RenderHandle
{
    public override bool CanLoad() => !Main.dedServ;

    public override void DrawAfterEntities(
        SpriteBatch spriteBatch,
        GraphicsDevice graphicsDevice,
        RenderTarget2D screenSwap)
    {
        spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend,
            Main.DefaultSamplerState, DepthStencilState.None,
            Main.Rasterizer, null, Main.GameViewMatrix.TransformationMatrix);

        // 世界坐标绘制示例
        Utils.DrawBorderString(spriteBatch, "RenderHandle OK",
            Main.LocalPlayer.Center - Main.screenPosition, Color.Lime);

        spriteBatch.End();
    }
}
```

---

## Level 2 — 常见模式

### 全屏后处理（EndCapture）

```csharp
public class VignettePass : RenderHandle
{
    public override bool CanLoad() => !Main.dedServ;
    public override float Weight => 20f;

    public override void EndCaptureDraw(
        SpriteBatch spriteBatch,
        GraphicsDevice graphicsDevice,
        RenderTarget2D screenSwap)
    {
        // 此阶段可读取：
        // filterManager, finalTexture, screenTarget1, screenTarget2
        // 实际修改画面请 targeting Main.screenTarget
        spriteBatch.Begin(/* ... */);
        // 绘制 vignette 纹理到 screenTarget
        spriteBatch.End();
    }
}
```

### 私有 RT（ScreenSlot）

```csharp
public class BlurPass : RenderHandle
{
    public override bool CanLoad() => !Main.dedServ;
    public override int ScreenSlot => 2; // 分配 2 块全屏 RT

    public override void DrawAfterPlayers(
        SpriteBatch spriteBatch,
        GraphicsDevice graphicsDevice,
        RenderTarget2D screenSwap)
    {
        RenderTarget2D temp = ScreenTargets[0];
        graphicsDevice.SetRenderTarget(temp);
        graphicsDevice.Clear(Color.Transparent);
        // ... 渲染到 temp ...
        graphicsDevice.SetRenderTarget(null);
        // 合成回主画面
    }
}
```

> `ScreenSlot` 不要设过大 — 每块 RT 占 `screenWidth × screenHeight` 显存。

### 分辨率变化

```csharp
public override void OnResolutionChanged(Vector2 screenSize) {
    // ScreenTargets 已由框架重建；在此丢弃缓存纹理或重置布局
}
```

---

## Level 3 — 进阶

### 复用 Models3D 原子 API

在自定义 `RenderHandle` 中可调用 `Model3DRenderer.DrawInstance`、`BuildWorldMatrix` 等，复用 OBJ/glTF 加载与矩阵基础设施。详见 [Models3D 三维模型系统](https://github.com/hocha113/InnoVault/wiki/Models3D三维模型系统) Level 3。

### 与 PRT 手动绘制协作

特殊场景可手动调用（注意 SpriteBatch 契约）：

```csharp
// 进入时 Active，退出时仍 Active
PRTRender.DrawAll(spriteBatch);

// 进入时非 Active，退出时仍非 Active
PRTRender.DrawLayer(spriteBatch, PRTRenderLayer.AfterTiles);
```

### 错误隔离

`RenderHandleLoader.HandleRenderAction` 捕获异常后：

- 设置 `ignoreBug = 60`（约 1 秒内跳过该实例）
- 递增 `errorCount` 并写日志 / 屏幕红字

修复 bug 后实例会自动恢复，无需手动重置。

---

## API 速查

### 属性

| 成员 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `Weight` | `float` | `1` | 排序权重，越大越靠后 |
| `ScreenSlot` | `int` | `0` | 实例私有 RT 数量；`> 0` 时自动创建 `ScreenTargets` |
| `ScreenTargets` | `RenderTarget2D[]` | — | 与 `ScreenSlot` 配套 |
| `filterManager` | `FilterManager` | — | 仅 `EndCapture*` 期间有效 |
| `finalTexture` | `RenderTarget2D` | — | 仅 `EndCapture*` 期间有效 |
| `screenTarget1/2` | `RenderTarget2D` | — | 仅 `EndCapture*` 期间有效 |
| `Instances` | `List<RenderHandle>` | — | 所有已注册实例（按 Weight 排序） |

### 生命周期

| 方法 | 时机 |
|------|------|
| `VaultRegister()` | 注册到 `Instances`，可选创建 `ScreenTargets` |
| `VaultSetup()` / `SetStaticDefaults()` | 内容加载 |
| `UpdateBySystem(int index)` | 每帧 `PostUpdateEverything`（非服务端） |
| `OnResolutionChanged(Vector2)` | 窗口分辨率变化 |
| `CreateScreenTargets()` / `DisposeScreenTargets()` | 手动重建 / 释放 RT |

### 绘制阶段与 SpriteBatch 契约

| 方法 | 进入时 SpriteBatch | 离开前要求 |
|------|-------------------|-----------|
| `DrawBeforeTiles` | **Active** | 保持 **Active** |
| `DrawNPCsOverTiles` | 由调用方决定 | 必须 **End** |
| `DrawAfterTiles` | **非 Active** | 必须 **End** |
| `DrawBeforePlayers` | **非 Active** | 必须 **End** |
| `DrawAfterPlayers` | **非 Active** | 必须 **End** |
| `DrawBeforeInfernoRings` | **Active** | 保持 **Active** |
| `DrawAfterEntities` | **非 Active** | 必须 **End** |
| `EndEntityDraw(sb, main)` | **非 Active** | 必须 **End** |
| `EndEntityDraw(sb, main, gd, swap)` | **非 Active** | 必须 **End** |
| `EndCaptureDraw` | 自行管理 | 自行管理 |
| `PostEndCaptureDraw` | 自行管理 | 自行管理 |

> 违反契约会导致后续实例或 Terraria 原生绘制 SpriteBatch 状态错乱 — 参考 `PRTRender` 源码中的 `End` / `Begin` 配对模式。

### 框架类型

| 类型 | 说明 |
|------|------|
| `RenderHandleLoader` | `IVaultLoader`：挂载 Terraria 钩子、维护 `ScreenSwap` |
| `RenderHandleSystem` | `ModSystem`：驱动 `UpdateBySystem` |
| `RenderHandleLoader.ScreenSwap` | 全局中间 RT，类似 `Main.screenTargetSwap` |

---

## 常见错误与 FAQ

| 问题 | 原因 / 解法 |
|------|-------------|
| 绘制后画面全黑 / 错位 | 未按契约 `Begin`/`End`；对照上表与 `PRTRender` 实现 |
| 专用服务器报错 | 重写 `CanLoad() => !Main.dedServ` |
| 与 PRT / 3D 顺序错乱 | 调整 `Weight`；Models3D 默认 `5` 在 PRT 之后 |
| `ScreenTargets` 为 null | `ScreenSlot == 0` 时不分配；或尚未在主线程创建 |
| 主菜单后处理不生效 | `EndCaptureDraw` 在主菜单跳过；用 `PostEndCaptureDraw` |
| 某实例突然停止绘制 | 绘制抛异常触发 `ignoreBug` 冷却；查日志 `[RenderHandleLoader:...]` |
| 能否在 RenderHandle 里改 UI？ | 不推荐；UI 用 `UIHandle`，时序与 RenderHandle 不同 |
| 需要 hook 更多 Terraria 阶段？ | 当前管线固定；可提 issue 或自行 IL hook（不推荐与框架并行） |

---

## 相关模块

- [基础 PRT 粒子系统](https://github.com/hocha113/InnoVault/wiki/基础PRT粒子系统) — `PRTRender` 实现参考
- [Models3D 三维模型系统](https://github.com/hocha113/InnoVault/wiki/Models3D三维模型系统) — `Model3DRenderer` 与 RT 后处理
- [基础 UI 系统](https://github.com/hocha113/InnoVault/wiki/基础UI系统) — HUD / 面板（独立管线）
- [Actor 实体系统](https://github.com/hocha113/InnoVault/wiki/Actor实体系统) — 内部分层绘制

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [基础PRT粒子系统](https://github.com/hocha113/InnoVault/wiki/基础PRT粒子系统) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [基础TP物块实体](https://github.com/hocha113/InnoVault/wiki/基础TP物块实体) |
