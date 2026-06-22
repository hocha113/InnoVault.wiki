> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [叙事（章节索引）](https://innovault.wiki/cn/narrative/)
- [场景编写 (Scenarios)](https://innovault.wiki/cn/narrative/scenarios/)
- [呈现与调度 (Presentation)](https://innovault.wiki/cn/narrative/presentation/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-Narrative-System)

# Narrative 叙事系统

> 声明式叙事框架：用 C# 链式 API 描述剧情图（对话、选项、弹窗、分支），框架负责播放、进度、调度与 UI。

**客户端专用：** 叙事 UI 与 `NarrativeRunner` 仅在客户端运行；服务端 `Main.dedServ` 下自动跳过。

---

## 这是什么？何时使用？

**Narrative** 让你用 C# 链式 API（`NarrativeComposer`）描述剧情图，框架负责播放、排队、进度记录与自动调度。内容作者继承 `NarrativeScenario`，实现 `Build()` 即可。

**适合：**

- 主线 / 支线对话、选项分支
- 剧情弹窗、物品奖励展示
- 按条件自动触发的过场（`NarrativePolicy`）

**不适合：**

- 纯服务端逻辑、无 UI 的玩法判定 → 普通 `ModSystem` / DataModules
- 需要复杂自定义 HUD 且不走对话流 → [基础 UI 系统](https://github.com/hocha113/InnoVault/wiki/基础UI系统) 的 `UIHandle`
- 实时多人共享所有对话状态 → 框架默认本地播放；需自行实现 `INarrativeSyncService`

### 与手动 UI / DataModules 对比

| | **Narrative** | **UIHandle** | **DataModules** |
|---|---------------|--------------|-----------------|
| 核心能力 | 对话图、选项、调度、进度 | 通用 HUD / 面板 | 模块化存档 |
| 作者体验 | 链式 `Build()` | 重写 `Draw` / `LogicUpdate` | 定义字段 + Store |
| 自动触发 | `NarrativeScheduler` + Policy | 自行调用 `Open()` | 不适用 |
| 进度 | `INarrativeProgressStore` | 自行持久化 | 天然持久化 |

---

## 五分钟快速上手

```csharp
using InnoVault.Narrative.Composition;
using InnoVault.Narrative.Core;
using InnoVault.Narrative.Runtime;

// 1) 定义场景（自动加载）
public class IntroScenario : NarrativeScenario
{
    protected override void Build(NarrativeComposer n) {
        n.Say("Guide", "Welcome!")
         .Choice("Guide", "Continue?", c => c
             .Option("yes", "Yes", NarrativeTarget.Continue)
             .Option("no", "No", NarrativeTarget.End))
         .End();
    }
}

// 2) 手动启动（客户端）
IntroScenario.Find<IntroScenario>()?.Begin();
```

---

## 架构一览

```mermaid
flowchart TB
    Scenario[NarrativeScenario] -->|Build| Graph[NarrativeGraph]
    Scheduler[NarrativeScheduler] -->|Tick 评估 Policy| Runner[NarrativeRunner]
    Runner -->|排队 / 推进| Session[NarrativeSession]
    Session --> Views[NarrativeViews]
    Progress[INarrativeProgressStore] <-->|读写进度| Runner
    Services[NarrativeServices] --> Progress
    Services --> Reward[IRewardGrantService]
    Services --> Sync[INarrativeSyncService]
```

| 组件 | 说明 |
|------|------|
| `NarrativeScenario` | 场景基类：Key、样式、内容构建、触发策略 |
| `NarrativeComposer` | 链式构建器，编写剧情的唯一推荐入口 |
| `NarrativeGraph` / `NarrativeNode` | 有序节点 + 标签索引 |
| `NarrativeRunner` | 启动、排队、推进、完成回调 |
| `NarrativeScheduler` | 声明式自动触发 |
| `NarrativeSession` | 单次播放的运行时会话 |
| `NarrativeServices` | 进度、奖励、多人同步注入点 |
| `NarrativeViews` | UI 视图注册表 |
| `PortraitRegistry` / `StyleRegistry` | 立绘与对话框皮肤 |

---

## Level 1 — Hello World

最小场景 + 手动 `Begin()`（见五分钟示例）。要点：

- 场景由 tModLoader **自动加载**；`Key` 默认为 `ModName/TypeName`
- 若当前已有会话，新场景会**自动入队**
- 本地化由消费者负责；`Say` 传入已翻译的最终字符串

### 注入宿主服务（`Mod.Load`）

```csharp
using InnoVault.Narrative.Services;

public override void Load() {
    NarrativeServices.UseHost(new MyNarrativeHost());  // 进度 + 奖励
    // 或分别设置：
    // NarrativeServices.Progress = myProgressStore;
    // NarrativeServices.RewardGrant = myRewardService;
}
```

默认进度为内存实现；奖励默认**只展示不发放**。

---

## Level 2 — 常见模式

### 带 Policy 的自动触发

```csharp
protected override NarrativePolicy ConfigurePolicy() => new() {
    Priority = 10,
    CanTrigger = (_, player) => player.statLifeMax > 100,
    Repeatable = false,
};

// 全局阻塞（Boss 战、死亡等）
NarrativeScheduler.RegisterBlocker(() => Main.LocalPlayer.dead);
```

`ConfigurePolicy()` 只在加载期执行一次；`CanTrigger` 等委托必须**实时读取**游戏状态，不可在创建时缓存。

### 选项、分支与跳转

```csharp
protected override void Build(NarrativeComposer n) {
    n.Say("Guide", "Welcome to my mod!")
     .Choice("Guide", "Ready?", c => c
         .Option("yes", "Yes", NarrativeTarget.Goto("next"))
         .Option("no", "Not yet", NarrativeTarget.End))
     .Label("next")
     .Say("Guide", "Let's begin.")
     .Branch(() => NarrativeServices.Progress.GetFlag(
         new NarrativeProgressKey("MyMod", Key, "metNpc")),
         NarrativeTarget.Goto("greet"), NarrativeTarget.End)
     .End();
}
```

`NarrativeTarget`：`Continue`、`End`、`Goto(label)`、`Scenario(key)` / `Scenario<T>()`。

### 进度存储与持久化

```csharp
var key = new NarrativeProgressKey("MyMod", "MyMod/IntroScenario", "metNpc");
NarrativeServices.Progress.SetFlag(key, true);
```

`ScenarioProgress` 两阶段完成：`Triggered`（调度器已触发）→ `Completed`（真正播完），避免"刚入队就永久跳过"。

**持久化：** 在 `OnEnterWorld` 将 `NarrativeServices.Progress` 指向 `NarrativeProgressDataModule`（见 [DataModules 数据模块](https://github.com/hocha113/InnoVault/wiki/DataModules数据模块)）。

### 奖励弹窗

```csharp
n.Reward(ItemID.Gel, 5, "Quest reward")
 .SayReward("Guide", "Here's your payment.", ItemID.Gel, 5);
```

需设置 `IRewardGrantService` 才会在领取时真正发放物品。

---

## Level 3 — 进阶

### 自定义 UI 视图

在默认 UI `VaultSetup` **之前**关闭默认视图并注册自定义实现：

```csharp
NarrativeViews.UseDefaultDialogueView = false;
NarrativeViews.UseDefaultChoiceView = false;
NarrativeViews.UseDefaultPopupView = false;
NarrativeViews.Register(myCustomView);
```

| 基类 | 用途 |
|------|------|
| `NarrativeDialogueViewBase<TSelf>` | 自定义对话框 |
| `NarrativeChoiceViewBase<TSelf>` | 自定义选择框 |
| `NarrativePopupViewBase<TSelf>` | 自定义弹窗 |

视图实现 `INarrativeView.Sync(NarrativeSession)`。自定义叙事 UI 可参考 [基础 UI 系统](https://github.com/hocha113/InnoVault/wiki/基础UI系统) 的 `UIHandle` 模式。

### 立绘与样式

```csharp
PortraitRegistry.Register("MyMod", "Guide")
    .Named("Guide")
    .Portrait("default", myTexture);

StyleRegistry.RegisterDialogue("MyMod", "dark", new MyDialogueSkin());
```

推荐使用 `Speaker("Guide")` / `Style("dark")` 构造本模组作用域 id。

### VN 式跳过

```csharp
session.RequestSkipToNextStop();
```

快速揭示普通对话，在选项、弹窗、命令、分支、等待、限时节点处停止。

### 多人同步（`INarrativeSyncService`）

框架默认**仅本地**播放与记录进度。若多人需要共享剧情完成状态：

```csharp
public class MyNarrativeSync : INarrativeSyncService
{
    public void SyncProgress(string scenarioKey, ScenarioProgress progress) {
        // 发送网络包，由服务端写入权威进度（如 ModPlayer + DataModules）
    }
}

// Mod.Load
NarrativeServices.Sync = new MyNarrativeSync();
```

**源码行为：** 框架仅在场景**完整播放完毕**时调用 `Sync?.SyncProgress(key, ScenarioProgress.Completed)`（见 `NarrativeRunner.FinalizeCompleted`）。`Triggered`、选项与 Flag 不会自动同步；需在 `INarrativeProgressStore` 或 `Command` 节点中自行发包。

**推荐多人模式：**

- 剧情 UI：仅本地玩家客户端播放
- 进度权威：服务端 `ModPlayer` + DataModules 或 SyncVar
- `INarrativeSyncService`：在 `Completed` 时通知服务端更新共享状态

---

## API 速查

### NarrativeComposer

| 方法 | 说明 |
|------|------|
| `Label(string)` | 为下一个节点附加跳转标签 |
| `Say(speaker, text)` / `Say(speaker, expression, text)` | 对话 |
| `SayTimed(...)` | 限时对话 |
| `Choice(speaker, prompt, build)` | 带选项的对话 |
| `Popup(payload, blocking)` | 功能弹窗 |
| `Reward` / `SayReward` | 物品奖励弹窗 |
| `Command(Action)` | 执行宿主命令 |
| `Wait(ticks)` / `WaitSeconds(float)` | 等待 |
| `Branch(predicate, ifTrue, ifFalse)` | 运行期条件跳转 |
| `Goto(label)` | 无条件跳转 |
| `End()` | 结束场景 |
| `When(condition, then, otherwise)` | 构建期条件（每次 `Build` 求值） |

### 节点类型（NodeKind）

| 类型 | 类 | 说明 |
|------|-----|------|
| `Say` | `SayNode` | 对话，可选 `TimedSettings` |
| `Choice` | `ChoiceNode` | 选项对话 |
| `Popup` | `PopupNode` | 弹窗，`blocking` 控制是否阻塞 |
| `Command` | `CommandNode` | 执行 `Action` |
| `Branch` | `BranchNode` | 条件 / 无条件跳转 |
| `Wait` | `WaitNode` | 等待固定 tick |

### NarrativeScenario / NarrativeRunner

| 成员 | 说明 |
|------|------|
| `Key` | 场景唯一标识，默认 `ModName/TypeName` |
| `Build(composer)` | **abstract** — 构建内容 |
| `ConfigurePolicy()` | 返回 `NarrativePolicy` 或 `null`（仅手动） |
| `Begin()` / `Find<T>()` | 启动 / 查找场景 |
| `NarrativeRunner.IsBusy` | 是否有会话运行或排队 |
| `NarrativeRunner.Reset()` | 中止并清空队列（世界切换时自动） |

### NarrativePolicy

| 属性 | 说明 |
|------|------|
| `CanTrigger(store, player)` | 触发条件（实时求值） |
| `IsCompleted(store)` | 完成判定；`null` 时读 `ScenarioProgress.Completed` |
| `Priority` | 优先级，越大越优先 |
| `Repeatable` | 是否可重复触发 |
| `Blocked` | 额外阻塞条件 |
| `OnTriggered` / `OnCompleted` | 触发 / 播完回调 |

### 宿主服务

| 接口 | 说明 |
|------|------|
| `INarrativeHostService` | 聚合 `ProgressStore` + `RewardGrant` |
| `INarrativeProgressStore` | 进度读写 |
| `IRewardGrantService` | `Grant(RewardPayload, Player)` |
| `INarrativeSyncService` | `SyncProgress(scenarioKey, progress)` — 可选多人同步 |

### 弹窗（PopupPayload）

| 成员 | 说明 |
|------|------|
| `Title` | 标题 |
| `RequireClaim` | 是否必须点击领取 |
| `AutoHoldSeconds` | 自动保持秒数（`< 0` 一直等待） |
| `OnClaimed` / `OnDismissed` | 领取 / 关闭回调 |

工厂：`Popups.Reward(...)`、`Popups.Message(...)`。

---

## 内置演示

`NarrativeDemoScenario` 无自动 Policy。游戏中 `/narrativedemo` 手动启动，验证对话、选项、标签跳转与弹窗。

---

## 常见错误与 FAQ

| 问题 | 原因 / 解法 |
|------|-------------|
| 场景从不自动触发 | `ConfigurePolicy()` 返回 null；或 `CanTrigger` 恒 false；或 `NarrativeRunner.IsBusy` / 全局 Blocker 阻塞 |
| 触发一次后永不再现 | `Repeatable = false` 且进度已为 `Completed`；检查 `IsCompleted` 重写 |
| Policy 用了过期的玩家数据 | 在 `ConfigurePolicy()` 内缓存了状态；应写入委托实时读取 |
| 奖励弹窗点了没给物品 | 未设置 `IRewardGrantService` |
| 读档后剧情进度丢失 | `NarrativeServices.Progress` 仍为默认内存 Store |
| 多人队友看不到对话 | 预期行为：UI 仅本地；用 Sync 同步**结果**，不同步 UI |
| `When(...)` 不随世界变化 | 每次 `Begin` 会重新 `Build`；确认条件在 `When` 内而非 Policy 创建时采样 |

---

## 相关模块

- [DataModules 数据模块](https://github.com/hocha113/InnoVault/wiki/DataModules数据模块) — `NarrativeProgressDataModule` 持久化
- [基础 UI 系统](https://github.com/hocha113/InnoVault/wiki/基础UI系统) — 自定义叙事 UI
- [SaveContent 保存系统](https://github.com/hocha113/InnoVault/wiki/SaveContent保存系统) — 也可实现 `INarrativeProgressStore`

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [DataModules数据模块](https://github.com/hocha113/InnoVault/wiki/DataModules数据模块) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [Models3D三维模型系统](https://github.com/hocha113/InnoVault/wiki/Models3D三维模型系统) |
