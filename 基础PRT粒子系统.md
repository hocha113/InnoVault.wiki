[English version](https://github.com/hocha113/InnoVault/wiki/en-Basic-PRT-System)

# 什么是PRT?

**PRT**是粒子'**particle**'的一种缩写，用于区分其他的**particle**系统。

相对于原版的**Dust**系统，**InnoVault**所提供的**PRT**系统拥有更高的自定义空间，允许开发者更加快捷的实现更为复杂的粒子效果。

## BasePRT

`BasePRT`是PRT实体的基类，继承它以实现各种特殊粒子效果。

**PRT**实体的实现和开发过程和弹幕类似。

每一个**PRT**实体都是独立的实例，它们互相拥有独立的字段空间，互不干扰。

下面展示一个简单的粒子示范，它来自于 **[InnoVaultExample](https://github.com/hocha113/InnoVaultExample/blob/main/Content/ExamplePRTs/ExamplePRT.cs)**

```csharp
//我们的第一个PRT粒子，很酷不是吗，它在VaultSword里面被生成，去拿上这把剑来看看效果
internal class ExamplePRT : BasePRT
{
    //Texture属性可以不用重写，BasePRT拥有自动加载机制，自动加载同路径下的同名.png，这一点和ModProjectile类似
    //所以，让我们准备一张叫"ExamplePRT"的png文件，也就是一张文件名和类名相同的图片
    //public override string Texture => base.Texture;

    //重写这个函数，它会在粒子被生成的时候调用一次，PRT实体都是独立的实例
    //因此这个函数的设置也可以独立作用到每个实例上，在作用上和ModProjectile.SetDefaults类似
    public override void SetProperty() {
        //PRTDrawMode决定了这个实例会被合批到那个绘制模式中，这个决定了粒子的绘制颜色模式
        //在这里我们将其设置为加法混合模式，这个字段所带来的更新效果是实时的，每次绘制都会重写对所有PRT实例进行合批
        PRTDrawMode = PRTDrawModeEnum.AdditiveBlend;
        SetLifetime = true;//将这个值设置为true，粒子将受到寿命限制
        Lifetime = Main.rand.Next(220, 360);//220到360tick的寿命
    }

    public override void AI() {
        //一个简单的随机变化方向的AI
        if (--ai[0] <= 0) {
            Velocity = Velocity.RotatedByRandom(0.3f);
            ai[0] = Main.rand.Next(10);
        }
        //随移动方向进行角度选择
        Rotation += Velocity.X * 0.02f;

        ////相对坐标变化
        //Position += Main.LocalPlayer.velocity;

        //进行一个有趣的亮度变换
        Color.A = (byte)(1 - LifetimeCompletion * 255f);
        //在生命末期，进行淡化处理
        if (LifetimeCompletion > 0.8f) {
            Color *= 0.9f;
        }
    }

    //重写这个绘制函数，如果你希望自定义绘制，让这个函数返回false，默认的绘制就不会出现
    public override bool PreDraw(SpriteBatch spriteBatch) => true;
}
```

接下来，我们逐句讲解这个类的实现

* SetProperty

这个函数在PRT实体被生成时调用一次，此时，粒子的ID已经被分配好了，即将装入实体集合进行更新，使用这个函数可以初始化设置这个实例的一些数据，就像 `ModProjectile.SetDefaults`函数。

* PRTDrawMode

在第13行代码 `PRTDrawMode = PRTDrawModeEnum.AdditiveBlend;`这个是设置粒子的绘制模式，它将决定粒子以何种混合模式进行绘制。

`PRTDrawMode `会影响该粒子的实例被分配到那个集合中，这个分配是每帧进行的，也就是说，您可以随时更改实例的 `PRTDrawMode `值，并观察它的实时变化。

* AI

这个函数用于进行逻辑更新，在这里编写代码以控制粒子的具体行为。

* PreDraw

这个绘制函数更新在默认绘制之前，如果您返回 `true`，粒子进行默认的绘制行为，这在大多数时候很有用。

但您也可以选择返回 `false`，这会禁用后续的默认绘制行为，以供您在该函数中编写代码来实现更高程度的自定义绘制。

* PostDraw

这个绘制函数更新在默认绘制之后，无论 `PreDraw`返回什么都会运行，在多数情况下我们不会使用这个函数。

## PRTLoader

该类负责PRT系统的绝大部分逻辑更新，是PRT系统的核心。

* NewParticle

我们通常使用这个函数来生成粒子，类似于 `ModProjectile.NewProjectile`，配合 `PRTLoader.GetParticleID<T>`来获取目标粒子的内部ID值。

这是一个使用例子，来自于**InnoVaultExample**

```csharp
PRTLoader.NewParticle(
	PRTLoader.GetParticleID<ExamplePRT>()//获取我们的粒子ID，用于生成
	, player.Center//在玩家位置上生成
	, Main.rand.NextFloat(MathHelper.TwoPi).ToRotationVector2() * 6//一个随机的方向
	, Color.White, Main.rand.NextFloat(1, 2));
```
