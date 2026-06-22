> **Documentation moved:** This page is archived. See the up-to-date guide at [innovault.wiki](https://innovault.wiki).

## innovault.wiki 扩展内容

- [内容与渲染（章节索引）](https://innovault.wiki/cn/content/)
- [实用 API：UI 与文本](https://innovault.wiki/cn/utilities/ui-text/)
- [Override 菜单覆写](https://innovault.wiki/cn/overrides/menu/)

[English version](https://github.com/hocha113/InnoVault/wiki/en-Basic-UI)

# 什么是UIHandle？

`UIHandle` 是 InnoVault 的 UI 基类。继承后自动接入 UI 管线，无需手动注册 `InterfaceLayers`。

相比 tModLoader 原生的 `UIState`/`UIElement` 体系，`UIHandle` 在以下方面有所不同：

- **自动注册**：继承即可，加载器通过反射完成注册和层插入
- **多渲染层**：支持10种渲染层，覆盖从游戏内HUD到主菜单的不同位置
- **双线程更新**：绘制线程的 `Update()` 与逻辑线程的 `LogicUpdate()` 分离
- **帧率无关动画**：`AnimatedFloat` + `CurrentFrameDelta` 保证在任意帧率下动画速度一致
- **内置开关生命周期**：`Open()`/`Close()` 系统配合 `OpenProgress` 可以直接驱动淡入淡出
- **内置拖拽支持**：开启 `CanDrag` 即可获得带互斥锁的拖拽能力
- **三键状态追踪**：左/右/中键均支持 `Pressed`/`Held`/`Released` 状态，并区分绘制/逻辑线程
- **持久化存储**：`SaveUIData`/`LoadUIData` 接入 SaveContent 存档系统

---

## 数据属性一览

### 基础字段与属性

| 属性/字段 | 类型 | 说明 |
|-----------|------|------|
| `Active` | `bool` | UI是否活跃。默认实现：`IsOpen` 为真，或 `OpenProgress` 正在淡出（`IsClosing`）时返回真；不使用生命周期体系时可自行重写 |
| `Texture` | `Texture2D` | UI主纹理，默认为占位纹理，可重写 |
| `LayersMode` | `LayersModeEnum` | 渲染层，决定UI插入到原版哪个界面层（仅在加载时生效，运行时修改无效） |
| `RenderPriority` | `float` | 同层渲染排序值，值越大绘制越靠上（仅加载时排序一次） |
| `DrawPosition` | `Vector2` | 绘制起点，通常取UI矩形左上角 |
| `Size` | `Vector2` | UI矩形大小，配合 `AutoUpdateHitBox` 可自动维护碰撞箱 |
| `UIHitBox` | `Rectangle` | UI碰撞矩形 |
| `MousePosition` | `Vector2` | 鼠标屏幕坐标（已做屏幕因子矫正，绘制函数内直接用 `Main.MouseScreen` 即可） |
| `MouseHitBox` | `Rectangle` | 1×1 的鼠标碰撞矩形 |
| `MousePoint` | `Point` | 鼠标整数坐标，等价于 `MousePosition.ToPoint()` |
| `hoverInMainPage` | `bool` | 鼠标悬停状态，供子类读写；`AutoUpdateHitBox` 开启时由基类自动维护 |
| `player` | `Player` | `Main.LocalPlayer` 的快捷访问（静态） |
| `ID` | `int` | 内部ID（只读） |
| `Mod` | `Mod` | 所属模组 |
| `FullName` | `string` | 内部填充名 |

### 按键状态

| 属性 | 说明 |
|------|------|
| `keyLeftPressState` | 左键状态，自动根据当前线程返回绘制/逻辑线程对应的值 |
| `keyRightPressState` | 右键状态，同上 |
| `keyMiddlePressState` | 中键（滚轮按下）状态，同上（静态属性） |
| `MouseScrollDelta` | 鼠标滚轮增量，向上为正，等价于 `PlayerInput.ScrollWheelDeltaForUI`（静态） |
| `ShiftHeld` | 任意 Shift 键是否按住（静态） |
| `CtrlHeld` | 任意 Ctrl 键是否按住（静态） |
| `AltHeld` | 任意 Alt 键是否按住（静态） |

### 动画进度

| 属性 | 类型 | 说明 |
|------|------|------|
| `OpenProgress` | `AnimatedFloat` | 打开进度 [0,1]，跟随 `IsOpen` 自动平滑过渡；可直接用作透明度/缩放系数 |
| `HoverProgress` | `AnimatedFloat` | 悬停进度 [0,1]，跟随 `hoverInMainPage` 平滑过渡；适合按钮高亮淡入淡出 |
| `GlobalTimer` | `float` | 全局时间（秒），与帧率无关，仅在 `Active` 时累加；适合驱动周期性动画 |
| `IsLogicUpdate` | `bool` | 静态属性，当前是否处于逻辑线程更新（静态） |

---

## 生命周期体系（Open/Close）

UIHandle 内置 `Open()` / `Close()` 生命周期与 `OpenProgress` 动画，比手写布尔开关更不易漏状态。

### 状态属性

| 属性 | 说明 |
|------|------|
| `IsOpen` | UI是否处于打开状态 |
| `IsOpening` | 已调用 `Open()`，但 `OpenProgress` 尚未到达 1（过渡中） |
| `IsClosing` | 已调用 `Close()`，但 `OpenProgress` 尚未归零（淡出中），此时 `Draw()` 仍会被调用 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `Open()` | 打开UI，若已打开则不重复触发；依次执行 `OnOpening` → `OnOpen()` → `OpenSound` → `OnOpened` |
| `Close()` | 关闭UI，若已关闭则不重复触发；依次执行 `OnClosing` → `OnClose()` → `CloseSound` → `OnClosed`；同时强制结束拖拽 |
| `Toggle()` | 切换开关状态 |
| `SnapOpenProgress()` | 立即跳到目标值（跳过过渡动画），通常用于场景切换后避免"突然滑入" |

### 可重写的钩子

| 钩子 | 说明 |
|------|------|
| `OnOpen()` | 打开时调用一次（在 `OnOpened` 事件之前），适合放初始化逻辑 |
| `OnClose()` | 关闭时调用一次（在 `OnClosed` 事件之前），适合放清理逻辑 |
| `OpenSound` | 打开时播放的音效，默认 `null` 不播放 |
| `CloseSound` | 关闭时播放的音效，默认 `null` 不播放 |
| `CloseOnEscape` | 是否在按下 ESC 时自动调用 `Close()`，默认 `false` |

### 事件

```csharp
myUI.OnOpening += ui => { /* 开始打开流程前 */ };
myUI.OnOpened  += ui => { /* 完成打开流程后 */ };
myUI.OnClosing += ui => { /* 开始关闭流程前 */ };
myUI.OnClosed  += ui => { /* 完成关闭流程后 */ };
```

> 在 `OnOpen`/`OnClose` 及其对应事件的调用链内部，再次调用 `Open()`/`Close()` 会被静默忽略，以防止状态错乱。

---

## 渲染层（LayersModeEnum）

| 层 | 说明 |
|----|------|
| `Vanilla_Mouse_Text` | 鼠标文本层（默认），最顶层 |
| `Vanilla_Interface_Logic_1` | 鼠标持物交互逻辑层 |
| `Vanilla_MP_Player_Names` | 多人玩家名称/头像层 |
| `Vanilla_Hide_UI_Toggle` | UI显示/隐藏切换层 |
| `Vanilla_Resource_Bars` | 血量/魔力/状态层 |
| `Vanilla_Ingame_Options` | 游戏内选项菜单层 |
| `Vanilla_Diagnose_Net` | 网络诊断信息层 |
| `Mod_MenuLoad` | 主菜单层，`MenuLogicUpdate()` 仅在此层有效 |
| `Mod_UIModItem` | 模组图标界面层 |
| `None` | 不参与自动更新，需手动调用 `UIHanderElementUpdate` |

> `LayersMode` 只在加载阶段读取一次，运行时更改不会重新插入到对应层。

---

## 按键状态（KeyPressState）

| 状态 | 说明 |
|------|------|
| `None` | 未按下 |
| `Pressed` | 本帧刚按下（单帧触发） |
| `Held` | 持续按住 |
| `Released` | 本帧刚松开（单帧触发） |

`keyLeftPressState`/`keyRightPressState`/`keyMiddlePressState` 这三个属性会根据 `IsLogicUpdate` 的值，自动返回绘制线程或逻辑线程各自维护的状态副本，不会互相干扰。

当 `LayersMode` 为 `None` 时，全局按键状态不会被更新。此时需要调用实例方法 `CheckLeftKeyState()` / `CheckRightKeyState()` 自行维护（每次更新只能调用一次）。也可以使用 `GetKeyState(MouseButtonType)` 通过枚举值动态查询任一按键的当前状态。

---

## AnimatedFloat（动画浮点数）

`AnimatedFloat` 是专为UI动画设计的轻量级缓动工具，每帧通过 Lerp 平滑逼近目标值，并针对不同帧率做了指数补偿，保证在60FPS和144FPS下视觉上的运动速度相同。

```csharp
public AnimatedFloat(float initial, float speed = 0.12f, float snapEpsilon = 0.001f)
```

| 字段/属性 | 说明 |
|-----------|------|
| `Current` | 当前值，由 `Update()` 每帧推进 |
| `Target` | 目标值，修改后 `Current` 开始向其过渡 |
| `Speed` | Lerp系数（60FPS下每帧的靠近比例），越大过渡越快 |
| `SnapEpsilon` | 当差值小于此阈值时直接吸附到目标值，避免长尾抖动 |
| `IsSettled` | `Current == Target`，已完成过渡 |

```csharp
af.TweenTo(1f);    //设置目标值，开始过渡
af.Snap(0f);       //立即跳到指定值，跳过动画
af.Update(frames); //推进一帧，frames 由 UIHandleLoader 传入
```

`AnimatedFloat` 支持隐式转换为 `float`，可以直接写：

```csharp
spriteBatch.Draw(Texture, DrawPosition, null, Color.White * OpenProgress, ...);
```

`OpenProgress` 和 `HoverProgress` 都是 `AnimatedFloat`，由基类自动在每帧调用 `Update()`，子类无需手动推进。

---

## 自动碰撞箱与鼠标阻挡

| 属性 | 默认 | 说明 |
|------|------|------|
| `AutoUpdateHitBox` | `false` | 开启后，基类在每帧 `Update()` 之前自动用 `DrawPosition + Size` 更新 `UIHitBox` 和 `hoverInMainPage` |
| `BlockMouseWhenHovered` | `false` | 开启后，`hoverInMainPage` 为真时自动设 `player.mouseInterface = true`，阻止游戏内鼠标交互 |

两个属性均默认关闭，以避免影响已有的手动维护逻辑。

---

## 拖拽系统

基类内置了拖拽支持，同一时刻全局只有一个UI可处于拖拽状态（由 `UIHandleLoader.CurrentDragOwner` 管理）。

| 属性/方法 | 默认 | 说明 |
|-----------|------|------|
| `CanDrag` | `false` | 是否启用拖拽 |
| `DragMouseButton` | `Right` | 触发拖拽的鼠标按键（`MouseButtonType` 枚举） |
| `DragHandleRect` | `null` | 限制拖拽触发区域（如标题栏），`null` 表示整个 `UIHitBox` |
| `IsDragging` | — | 当前是否正在被拖拽（只读） |
| `OnDragStart()` | — | 拖拽开始时调用 |
| `OnDragEnd()` | — | 拖拽结束时调用 |

开启拖拽的最简写法：

```csharp
public override bool CanDrag => true;
public override bool AutoUpdateHitBox => true;  //需要 UIHitBox 已维护
```

调用 `Close()` 时会强制结束拖拽，避免窗口关闭后出现"幽灵拖拽"。

---

## 泛型变体 UIHandle\<TSelf\>

如果不想每次都写 `UIHandleLoader.GetUIHandleOfType<T>()`，可以改为继承泛型版本：

```csharp
internal class MyUI : UIHandle<MyUI>
{
    //直接通过 MyUI.Instance 访问实例，无需额外声明
}
```

`UIHandle<TSelf>` 提供三种访问方式：

| 属性 | 说明 |
|------|------|
| `TSelf.Instance` | 直接获取实例，若未注册则抛出异常 |
| `TSelf.InstanceOrNull` | 未注册时返回 `null`，不抛出 |
| `TSelf.TryGetInstance(out TSelf)` | 标准 try 模式 |

---

## 回调方法汇总

### 更新钩子

| 方法 | 调用时机 | 说明 |
|------|----------|------|
| `Update()` | 每帧，绘制线程 | 在 `BuiltinPreUpdate` 之后、`Draw()` 之前调用 |
| `LogicUpdate()` | 每帧，逻辑线程，主菜单中不调用 | 用于处理逻辑数据，帧率无关（60tick/s） |
| `MenuLogicUpdate()` | 主菜单，固定60tick/s | 通过时间累积器在绘制线程内模拟，仅限 `Mod_MenuLoad` 层 |
| `Draw(SpriteBatch)` | 每帧，绘制线程 | 渲染UI |

每帧调用顺序（绘制线程）：

```
BuiltinPreUpdate()   //基类：自动碰撞箱、拖拽、ESC关闭、OpenProgress推进
  ↓
Update()             //子类自定义逻辑
  ↓
BuiltinPostUpdate()  //基类：HoverProgress推进
  ↓
Draw()               //子类绘制
```

### 其他回调

| 方法 | 调用时机 | 说明 |
|------|----------|------|
| `OnEnterWorld()` | 进入世界时 | 仅对非 `None`/`Mod_MenuLoad`/`Mod_UIModItem` 层有效 |
| `UnLoad()` | 游戏卸载时 | 清理资源 |
| `SaveUIData(TagCompound)` | 存档时 | 以 `FullName` 为键写入数据 |
| `LoadUIData(TagCompound)` | 加载时 | 若 `SaveUIData` 未写入任何数据则不调用 |

---

## 代码示例

下面是用新版生命周期体系改写的示例。打开/关闭面板不再需要手动维护 `_active` 布尔值：

```csharp
internal class ExampleUI : UIHandle<ExampleUI>
{
    public override Texture2D Texture => Mod.Assets.Request<Texture2D>("Asset/ExampleUIPanel").Value;

    //启用自动碰撞箱维护
    public override bool AutoUpdateHitBox => true;
    //悬停时阻止游戏鼠标交互
    public override bool BlockMouseWhenHovered => true;
    //按 ESC 自动关闭
    public override bool CloseOnEscape => true;

    public override void Update() {
        //Size 需要在 Update 中赋值，AutoUpdateHitBox 才能正确工作
        Size = Texture.Size() * 2f * OpenProgress;
        DrawPosition = new Vector2(Main.screenWidth, Main.screenHeight) / 2f - Size / 2f;
    }

    public override void Draw(SpriteBatch spriteBatch) {
        //OpenProgress 可直接作为 float 使用
        spriteBatch.Draw(Texture, DrawPosition, null, Color.White * OpenProgress,
            0f, Vector2.Zero, 2f * OpenProgress, SpriteEffects.None, 0f);
    }
}

//在按钮UI中触发开关
internal class ExampleButtonUI : UIHandle<ExampleButtonUI>
{
    public override void Update() {
        if (keyLeftPressState == KeyPressState.Pressed && hoverInMainPage) {
            ExampleUI.Instance.Toggle();
        }
    }
}
```

---

## 全局按键事件

`UIHandleLoader` 提供左/右/中键的全局事件，可在任意位置订阅：

```csharp
UIHandleLoader.LeftPressedEvent  += () => { };
UIHandleLoader.LeftHeldEvent     += () => { };
UIHandleLoader.LeftReleasedEvent += () => { };
UIHandleLoader.RightPressedEvent  += () => { };
UIHandleLoader.RightHeldEvent     += () => { };
UIHandleLoader.RightReleasedEvent += () => { };
UIHandleLoader.MiddlePressedEvent  += () => { };
UIHandleLoader.MiddleHeldEvent     += () => { };
UIHandleLoader.MiddleReleasedEvent += () => { };
```

---

## GlobalUIHandle（全局UI钩子）

继承 `GlobalUIHandle` 可以统一修改所有 UI 元素的行为：

```csharp
public class MyGlobalUI : GlobalUIHandle
{
    //按键状态完成更新后调用
    public override void UpdateKeyState() { }
    
    //单个UI元素更新前调用，返回 false 阻止该元素本次更新
    public override bool PreUIHanderElementUpdate(UIHandle handle) => true;
    
    //单个UI元素更新后调用
    public override void PostUIHanderElementUpdate(UIHandle handle) { }
    
    //当前帧所有UI更新完成后调用
    public override void PostUpdataInUIEverything() { }
}
```

---

## UIHandleLoader 常用成员

| 成员 | 说明 |
|------|------|
| `GetUIHandleInstance<T>()` | 获取指定类型的UI实例（基类类型） |
| `GetUIHandleOfType<T>()` | 获取类型安全的UI实例 |
| `GetUIHandleInstance(string name)` | 通过内部填充名获取实例 |
| `GetUIHandleID<T>()` | 获取UI内部ID |
| `UIHandles` | 所有已注册的UI实例列表 |
| `CurrentDragOwner` | 当前持有拖拽的UI实例（全局互斥锁），外部手动实现拖拽时也应维护此字段 |
| `CurrentFrameDelta` | 当前帧相对60FPS的倍数（30FPS≈2，144FPS≈0.42），钳制在 [0.05, 5] 防止极端跳变 |

---

## 错误保护

`UIHanderElementUpdate` 内部会捕获子类抛出的异常，出错后对应UI实例会进入 600 帧的冷却（`ignoreBug`），期间跳过更新，防止单个UI的崩溃影响整个UI系统。错误信息会写入 `Logger.Error`，可在日志中排查。

---

## 导航

| 上一页 | 首页 | 下一页 |
|--------|------|--------|
| [基础TP物块实体](https://github.com/hocha113/InnoVault/wiki/基础TP物块实体) | [首页](https://github.com/hocha113/InnoVault/wiki/Home) | [SaveContent保存系统](https://github.com/hocha113/InnoVault/wiki/SaveContent保存系统) |
