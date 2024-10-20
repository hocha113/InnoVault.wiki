[English version](https://github.com/hocha113/InnoVault/wiki/en-Basic-UI)

# 什么是UIHandle？

这是一个通用的UI系统，继承 `UIHandle`可以让代码自动被UI系统管理，处理逻辑更新和绘制更新

在使用 `UIHandle`过程中，我们最需要关心的是 `Update`和 `Draw`函数，它们分别负责逻辑更新于绘制更新

下面是一个使用例，它来自于 [InnoVaultExample](https://github.com/hocha113/InnoVaultExample/blob/main/Content/ExampleUIs/ExampleUI.cs)

```csharp
internal class ExampleUI : UIHandle
{
    //这个属性默认指向Vanilla_Mouse_Text，也就是鼠标文本层次
    //它的返回值决定了UI会在那个更新集合中运行，不要试图在游戏运行过程改变这个值，
    //不会有效果，UI的更新集合只会在游戏加载时分配一次
    public override LayersModeEnum LayersMode => base.LayersMode;

    public override Texture2D Texture => Mod.Assets.Request<Texture2D>("Asset/ExampleUIPanel").Value;

    internal bool _active;

    internal float _sengs;

    public override bool Active => _active || _sengs > 0;

    public override void Update() {
        //无论如何，我们应该尽量尊重DrawPosition字段，统一一个绘制原点是非常重要的
        DrawPosition = new Vector2(Main.screenWidth / 2, Main.screenHeight / 2) + new Vector2(0, -600 + 600 * _sengs);
        if (_active) {
            if (_sengs < 1) {
                _sengs += 0.02f;
            }
        }
        else {
            if (_sengs > 0) {
                _sengs -= 0.02f;
            }
        }
    }

    public override void Draw(SpriteBatch spriteBatch) {
        spriteBatch.Draw(Texture, DrawPosition, null, Color.White * _sengs
            , 0, Vector2.Zero, 2 * _sengs, SpriteEffects.None, 0);
    }
}
```

这个使用例子简易配合 [ExampleButtonUI](https://github.com/hocha113/InnoVaultExample/blob/main/Content/ExampleUIs/ExampleButtonUI.cs) 观看

它们展示了不同UI元素之间应该如何进行交互
