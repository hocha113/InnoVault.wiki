[English version](https://github.com/hocha113/InnoVault/wiki/en-Basic-UI)

# 什么是UIHandle？

`UIHandle` 是 InnoVault 提供的通用UI系统基类。继承 `UIHandle` 可以让代码自动被UI系统管理，处理逻辑更新和绘制更新。

相比原版 tModLoader 的 `UIState`/`UIElement` 体系，`UIHandle` 更加轻量且灵活：

- **自动注册**：继承即可，无需手动注册到界面层
- **多层渲染**：支持10种渲染层，自动插入到原版UI管线的不同位置
- **双线程更新**：提供绘制线程的 `Update()` 和逻辑线程的 `LogicUpdate()`
- **内置按键状态**：自动追踪鼠标左右键的 `Pressed`/`Held`/`Released` 状态
- **持久化存储**：支持 `SaveUIData`/`LoadUIData` 持久化UI状态
- **渲染优先级**：通过 `RenderPriority` 控制同层UI的绘制顺序
- **全局钩子**：通过 `GlobalUIHandle` 修改所有UI元素的行为

## 关键属性一览

| 属性/字段 | 类型 | 默认值 | 说明 |
|-----------|------|--------|------|
| `Active` | `bool` | `false` | UI是否活跃，需重写实现激活逻辑 |
| `Texture` | `Texture2D` | 占位纹理 | UI主纹理，可重写 |
| `LayersMode` | `LayersModeEnum` | `Vanilla_Mouse_Text` | UI渲染层（加载时分配一次） |
| `RenderPriority` | `float` | `1` | 同层渲染排序值，越大越靠上 |
| `DrawPosition` | `Vector2` | — | 绘制位置（矩形左上角） |
| `Size` | `Vector2` | — | UI矩形大小 |
| `UIHitBox` | `Rectangle` | — | UI碰撞矩形 |
| `MousePosition` | `Vector2` | — | 鼠标屏幕位置 |
| `MouseHitBox` | `Rectangle` | — | 鼠标碰撞矩形（1x1像素） |
| `hoverInMainPage` | `bool` | — | 预留的悬浮判定字段 |
| `keyLeftPressState` | `KeyPressState` | — | 左键状态（自动跟随当前更新线程） |
| `keyRightPressState` | `KeyPressState` | — | 右键状态（自动跟随当前更新线程） |
| `player` | `Player` | — | 本地玩家（`Main.LocalPlayer` 的快捷访问） |
| `ID` | `int` | — | 内部ID（只读） |
| `Mod` | `Mod` | — | 所属模组 |

---

## 渲染层（LayersModeEnum）

| 层 | 说明 |
|----|------|
| `Vanilla_Mouse_Text` | 鼠标文本层（默认），最顶层 |
| `Vanilla_Interface_Logic_1` | 接口逻辑层 |
| `Vanilla_MP_Player_Names` | 多人玩家名字层 |
| `Vanilla_Hide_UI_Toggle` | UI隐藏切换层 |
| `Vanilla_Resource_Bars` | 资源条层（HP/MP条） |
| `Vanilla_Ingame_Options` | 游戏内选项层 |
| `Vanilla_Diagnose_Net` | 网络诊断层 |
| `Mod_MenuLoad` | 模组菜单层（主菜单可用） |
| `Mod_UIModItem` | 模组图标界面层 |
| `None` | 不自动更新，需手动管理 |

> **注意**：`LayersMode` 只在加载时分配一次，运行时更改不会有效果。

---

## 按键状态（KeyPressState）

| 状态 | 说明 |
|------|------|
| `None` | 未按下 |
| `Pressed` | 刚按下（单帧） |
| `Held` | 持续按住 |
| `Released` | 刚释放（单帧） |

按键状态会根据当前更新线程自动切换（绘制线程读绘制状态，逻辑线程读逻辑状态）。

当 `LayersMode` 为 `None` 时，全局按键状态不会更新。此时可使用实例方法 `CheckLeftKeyState()` / `CheckRightKeyState()` 获取实时状态（每个更新周期只能调用一次）。

---

## 快速示例

下面是一个使用例，来自于 [InnoVaultExample](https://github.com/hocha113/InnoVaultExample/blob/main/Content/ExampleUIs/ExampleUI.cs)

```csharp
internal class ExampleUI : UIHandle
{
    //渲染层默认为Vanilla_Mouse_Text，它的返回值决定了UI会在哪个更新集合中运行
    //不要试图在运行中改变这个值，不会有效果
    public override LayersModeEnum LayersMode => base.LayersMode;

    public override Texture2D Texture => Mod.Assets.Request<Texture2D>("Asset/ExampleUIPanel").Value;

    internal bool _active;
    internal float _sengs;

    //Active决定了UI是否会被更新和绘制
    public override bool Active => _active || _sengs > 0;

    public override void Update() {
        //统一一个绘制原点非常重要
        DrawPosition = new Vector2(Main.screenWidth / 2, Main.screenHeight / 2) 
            + new Vector2(0, -600 + 600 * _sengs);
        if (_active) {
            if (_sengs < 1) _sengs += 0.02f;
        }
        else {
            if (_sengs > 0) _sengs -= 0.02f;
        }
    }

    public override void Draw(SpriteBatch spriteBatch) {
        spriteBatch.Draw(Texture, DrawPosition, null, Color.White * _sengs
            , 0, Vector2.Zero, 2 * _sengs, SpriteEffects.None, 0);
    }
}
```

这个使用例子简易配合 [ExampleButtonUI](https://github.com/hocha113/InnoVaultExample/blob/main/Content/ExampleUIs/ExampleButtonUI.cs) 观看，它们展示了不同UI元素之间应该如何进行交互。

---

## 生命周期回调

| 方法 | 调用时机 | 说明 |
|------|----------|------|
| `Update()` | 每帧（绘制线程） | 在 `Draw()` 之前调用，处理UI状态更新 |
| `LogicUpdate()` | 每帧（逻辑线程） | 游戏主循环逻辑更新，主菜单中不调用 |
| `MenuLogicUpdate()` | 主菜单固定60tick | 主菜单逻辑更新，与帧率无关 |
| `Draw(SpriteBatch)` | 每帧（绘制线程） | 渲染UI |
| `OnEnterWorld()` | 进入世界时 | UI初始化 |
| `UnLoad()` | 游戏卸载时 | 清理资源 |
| `SaveUIData(TagCompound)` | 存档时 | 以 `FullName` 为键保存 |
| `LoadUIData(TagCompound)` | 加载时 | 如无保存数据则不调用 |

### 关于双线程更新

`UIHandle` 提供了两个独立的更新钩子：

- **`Update()`**：运行在绘制线程中，帧率依赖。适合处理动画、位置插值等视觉相关逻辑
- **`LogicUpdate()`**：运行在游戏逻辑线程中（60tick/秒），帧率无关。适合处理数据逻辑

可以通过 `UIHandle.IsLogicUpdate` 静态属性判断当前处于哪个线程。

---

## 全局按键事件

`UIHandleLoader` 提供了全局按键事件，可在任何地方订阅：

```csharp
UIHandleLoader.LeftPressedEvent += () => { /* 左键按下 */ };
UIHandleLoader.LeftHeldEvent += () => { /* 左键持续按住 */ };
UIHandleLoader.LeftReleasedEvent += () => { /* 左键释放 */ };
UIHandleLoader.RightPressedEvent += () => { /* 右键按下 */ };
UIHandleLoader.RightHeldEvent += () => { /* 右键持续按住 */ };
UIHandleLoader.RightReleasedEvent += () => { /* 右键释放 */ };
```

---

## GlobalUIHandle（全局UI钩子）

继承 `GlobalUIHandle` 可以修改所有 UI 元素的行为：

```csharp
public class MyGlobalUI : GlobalUIHandle
{
    // 按键状态更新时
    public override void UpdateKeyState() { }
    
    // UI元素更新前，返回false阻止该元素更新
    public override bool PreUIHanderElementUpdate(UIHandle handle) => true;
    
    // UI元素更新后
    public override void PostUIHanderElementUpdate(UIHandle handle) { }
    
    // 所有UI更新完成后
    public override void PostUpdataInUIEverything() { }
}
```

---

## UIHandleLoader 常用方法

| 方法 | 说明 |
|------|------|
| `UIHandleLoader.GetUIHandleInstance<T>()` | 获取指定类型的UI实例 |
| `UIHandleLoader.GetUIHandleInstance(string name)` | 通过名称获取UI实例 |
| `UIHandleLoader.GetUIHandleOfType<T>()` | 返回类型安全的UI实例 |
| `UIHandleLoader.GetUIHandleID<T>()` | 获取UI的内部ID |
| `UIHandleLoader.UIHandles` | 所有已注册的UI实例列表 |

---

## 通过 VaultContent 查找UI实例

```csharp
UIHandle ui = Mod.FindUI<ExampleUI>();
UIHandle ui2 = Mod.FindUI("ExampleUI");
```

---

## 实用技巧

### UI间交互

不同UI元素之间的交互，推荐通过 `UIHandleLoader.GetUIHandleOfType<T>()` 获取引用：

```csharp
internal class ExampleButtonUI : UIHandle
{
    public override void Update() {
        if (keyLeftPressState == KeyPressState.Pressed && hoverInMainPage) {
            // 通过类型获取其他UI实例并修改其状态
            var mainUI = UIHandleLoader.GetUIHandleOfType<ExampleUI>();
            mainUI._active = !mainUI._active;
        }
    }
}
```

### 关于 DrawPosition

建议统一使用 `DrawPosition` 作为绘制原点，这样可以方便地实现UI的整体移动、动画等效果。

---

## 导航

| 上一页 | 下一页 |
|--------|--------|
| [基础TP物块实体](https://github.com/hocha113/InnoVault/wiki/基础TP物块实体) | [SaveContent保存系统](https://github.com/hocha113/InnoVault/wiki/SaveContent保存系统) |
