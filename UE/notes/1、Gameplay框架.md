## 误解与理解
1、PlayerController与AIController的主要区别在于前者直接接收玩家的输入，后者则通过观察环境获取输入
同时Character表达的是类人可控制角色，Pawn表示可控制角色。Character不一定对应玩家。


## 1、Gameplay框架
一个Game由一个GameMode和一个GameState构成。加入游戏的人类玩家与PlayerController关联。 这些PlayerController允许玩家持有游戏中的Pawn，以便在关卡中有物理表示。 PlayerController还为玩家提供了输入功能按钮、平视显示器（简称HUD）和用于处理摄像机视图的PlayerCameraManager。
![[Pasted image 20240320161217.png]]

### a、组件

**`UActorComponent` **是**所有组件的基类**。由于组件是渲染网格体和图像、实现碰撞和播放音频的唯一方法，因此玩家游戏期间在场景中看到或进行交互的一切其实都是某一类组件的成果。

#### 组件类型

##### **Actor组件**

（类 `UActorComponent`）最适用于**抽象行为**，例如移动、物品栏或属性管理，以及其他非物理概念。**Actor组件没有变换**，即它们在场景中不存在任何物理位置或旋转。

##### **场景组件**

（类 `USceneComponent`、`UActorComponent` 的子项）**支持基于位置的行为**，这类行为**不需要几何表示**。这包括弹簧臂、摄像机、物理力和约束（但不包括物理对象），甚至音频。

**场景组件可以形成层级关系**，一般选择一个场景组件（或其子类）做为rootComponent，保存整个Actor的变换信息（FTransform）。

​		将A附加到B可以通过**A->SetUpAttachment(B)。**一般用在构造函数中、以及处理尚未注册的组件上；

​		也可以通过**AttachToComponent**，其会立即将场景组件附加到另一个组件，在游戏进行中十分实用。

**该附加系统还允许将Actor彼此之间进行附加**，方法是将一个Actor的根组件附加到属于另一个Actor的组件。

##### **Primitive组件**

（类 `UPrimitiveComponent`、`USceneComponent` 的子项）是**拥有几何表示的场景组件**，**通常用于渲染视觉元素或与物理对象发生碰撞或重叠。这包括静态或骨架网格体、Sprite或公告板、粒子系统以及盒体、胶囊体和球体碰撞体积。

基元组件的 **场景代理**（类 `FPrimitiveSceneProxy`）封装场景数据，引擎使用这些数据来与游戏线程并行渲染组件。每种类型的基元都有自身的场景代理子类，用来保存所需的特定渲染数据。

#### 注册与注销组件

在注册组件的过程中，引擎会将组件与场景关联起来，让其可用于逐帧更新，并运行以下 `UActorComponent` 函数：

| OnRegister             | 在注册组件时，可以覆写此函数来添加代码。 |
| :--------------------- | ---------------------------------------- |
| `CreateRenderState`    | 初始化组件的**渲染状态（见更新）**。     |
| `OnCreatePhysicsState` | 初始化组件的**物理状态（见更新）**。     |

（**`RegisterComponent` 函数允许与Actor关联的组件在游戏运行时注册**）

在组件取消注册时，将运行下面的 `UActorComponent` 函数。

| `OnUnregister`          | 在取消注册组件时，可以覆写此函数来添加代码。 |
| ----------------------- | -------------------------------------------- |
| `DestroyRenderState`    | 取消初始化组件的**渲染状态（见更新）**。     |
| `OnDestroyPhysicsState` | 取消初始化组件的**物理状态（见更新）**。     |

#### 更新组件

##### 逐帧更新

Actor组件能够以类似于Actor的方法逐帧更新。**`TickComponent` 函数允许组件逐帧运行代码**（同Actor的Tick）。

**默认情况下，Actor组件不更新（性能better）。**-》为了让Actor组件逐帧更新，必须在构造函数 `PrimaryComponentTick.bCanEverTick` = `true` 来启用tick。之后，在构造函数中或其他位置处，必须调用 `PrimaryComponentTick.SetTickFunctionEnable(true)` 以开启更新。之后可调用 `PrimaryComponentTick.SetTickFunctionEnable(false)` 停用tick。

##### **渲染状态更新**

为进行渲染，Actor组件必须创建渲染状态。此渲染状态还会告诉引擎，需要更新渲染数据的组件已发生变更。当发生此类变更时，渲染状态会被标记为"dirty"。如果编译您自己的组件，可以使用 `MarkRenderStateDirty` 函数将渲染数据标记为dirty。在一帧结束时，所有dirty组件的渲染数据都会在引擎中更新。场景组件（包括Primitive组件）默认会创建渲染状态，而Actor组件则不会。

##### **物理状态更新**

要与引擎的物理模拟系统交互，Actor组件需要物理状态。物理状态会在发生变化时立即更新，防止出现"帧落后"瑕疵等问题，也不需要"dirty"标记。默认情况下，Actor组件和场景组件没有物理状态，但基元组件有。覆盖 `ShouldCreatePhysicsState` 函数以确定组件类实例是否需要物理状态。

#### 视觉化组件

**某些Actor和组件没有视觉表示，使它们难以选择，或有一些重要属性不可见。**在编辑器中工作时，开发者可以添加额外的组件来显示信息，但在编辑器中运行时或运行打包版本时不需要这些额外组件。为解决这个问题，编辑器支持 **视觉化组件** 的概念，这是**只在编辑器中工作时存在的普通组件。**

要创建视觉化组件，需创建常规组件并在其上方调用 **SetIsVisualizationComponent**。由于组件无需存在于编辑器之外，所有对它的引用都应当处在对 `WITH_EDITORONLY_DATA` 或 `WITH_EDITOR` 的预处理器检查之中。这将确保打包版本不受这些组件的影响，并保证不会在代码中的任何位置引用它们。

**案例：**（在编辑器中显示相机的视见体（在实际运行中应不可见））

```
 #if WITH_EDITORONLY_DATA
        // 用于显示摄像机视野所在位置的视锥组件
        class UDrawFrustumComponent* DrawFrustum;
        // ...
    #endif
```

```
void UCameraComponent::OnRegister()
    {
    #if WITH_EDITORONLY_DATA
        if (AActor* MyOwner = GetOwner())
        {
            // ...
            if (DrawFrustum == nullptr)
            {
                DrawFrustum = NewObject<UDrawFrustumComponent>(MyOwner, NAME_None, RF_Transactional | RF_TextExportTransient);
                DrawFrustum->SetupAttachment(this);
                DrawFrustum->SetIsVisualizationComponent(true);
                // ...
            }
        }
        // ...
    #endif
        Super::OnRegister();
        // ...在此处编写其他代码（在所有版本中运行）...
    }
```

#### 移动组件

**移动组件（Movement Components）** 能为所属的 Actor（或角色）提供移动功能。

##### 角色移动组件

**角色移动组件（CharacterMovementComponent）** 允许非物理刚体类的角色移动（走、跑、跳、飞、跌落和游泳）。 该组件专用于 **角色（Characters）**，无法由其他类实现。当你创建一个继承自 **Characters** 的 **蓝图（Blueprints）** 时，CharacterMovementComponent会自动添加，无需你手动添加。

##### 发射物移动组件

**发射物移动组件（ProjectileMovementComponent）** 会在更新（Tick）过程中更新另一个组件的位置，默认情况下更新RootComponent的位置，但也可以通过 **SetUpdatedComponent**选择另一个组件。

##### 旋转移动组件

**RotatingMovementComponent** 允许某个组件以指定的速率执持续旋转。（可选）你可以偏移旋转时参照的枢轴点。注意，在移动过程中，无法进行碰撞检测。

#### 相关接口
##### 关于碰撞组件
1、碰撞组件预设了一个动态委托，用于动态地设定碰撞事件发生时的响应
通过碰撞组件的OnComponentHit成员变量，并调用AddDynamic宏（其允许更加方便地设置（内部调用OnComponentHit的一个成员函数））
```cpp
GetCapsuleComponent()->OnComponentHit.AddDynamic(this, &AFPSCharacter::OnHit);
```
其调用函数的结构为：
```cpp
UFUNCTION()
void OnHit(
	UPrimitiveComponent* HitComponent, //此Actor的哪个组件发生碰撞
	AActor* OtherActor, //与哪个Actor碰撞
	UPrimitiveComponent* OtherComponent,//与那个Actor的哪个Component碰撞 
	FVector NormalImpulse, //碰撞发生时的法向冲量
	const FHitResult& Hit //见物理-具体应用-碰撞结果
);
```

### b、Camera

#### 管理结构

**PlayerController**控制角色的所有行为（UE默认给出一个具有基本功能的Controller，也可以自己定制）

**PlayerCameraManager**是**PlayerController**的成员，负责管理摄像机，其主要外部职责是要可靠地对各种 `Get()` 函数做出响应，比如 `GetCameraViewPoint`（渲染时通过此接口获取ViewTarget）。 默认情况下，PlayerCameraManager保留一个查看目标（**viewTarget**），为摄像机所关联的主要Actor。它可以向最终查看状态应用各种==后期效果==，比如==摄像机动画、后期处理效果或者特殊效果（比如摄像机镜头上的尘土）。==

**ViewTarget**是PlayerCameraManger的管理目标，指向一个Actor( ==CameraActor或者包含CameraComponent并且 `bFindCameraComponentWhenViewTarget = true`。==)。Manager每帧会执行**CalcCamera函数**根据该Actor的信息来计算得到POV（**Point of View，包含位置（Location）、旋转（Rotation）、 投射模式（Projection Mode）（透视或正交）、视场（FOV）、投影宽度（Orthographic Width）、宽高比（Aspect Ratio） 和 后期处理效果（Post Process Effects）。）**。随后这个POV数据就会被用于绘制镜头到视口。==（若有多个摄像机在同一个actor上则使用唯一激活的一个，若有多个激活的则使用第一个）（ViewTarget指向哪个Actor，这个Actor里的相机组件就是正在使用的相机。）==
​	**初始化时**，ue会自动将ViewTarget指向当前PlayerController所控制的Pawn。（一般为character）
​	**SetViewTarget()接口**，更改Target的指向。（比如切换多个摄像机视角）
​	**没有可用的相机组件**，UE会使用TargetActor自身的位置和朝向。

​	

![[v2-e6018c4ee5cec4ebc95fbabae17108b9_1440w.webp|318]]

#### 控制结构

**1、Attach机制（默认）**

​	摄像机的所有变换完全跟随某一组件变换（通过SetupAttment设置）（如跟随静态mesh模型）

**2、同步于controller**

​	**UsePawnControlRotation**，开启后每tick都会把自己的朝向设为ControlRotation。（相机组件开启UsePawnControlRotation后，再在别处调用CameraComponet->SetRotation就没用了，因为每帧都会覆盖掉你的修改。可通过AController::SetControlRotation()修改controller方向间接修改）（characterRotation也可以跟随Controller）

**3、弹簧臂**

**SpringArmComponent**，可以试**相机不随角色转向而转向或移动，有一种固定的感觉**。用法是把相机挂在弹簧臂上，再把弹簧臂挂在角色上。要注意的是，弹簧臂组件本身需要放在角色身上，通过**TargetArmLength**属性设置镜头到角色的默认距离，才会有固定的效果。弹簧臂同样有**UsePawnControllRotation**选项以和controller同步

![[image-20240314162818490.png]]

#### 自定义

注意到：**PlayerCameraManager**提供了大量自定义接口，用户可以通过自定义**PlayerCameraManager**绕过上述结构（主要通过覆盖其内部的get函数）
#### 摄像机动画
**摄像机动画** 只是一个可以添加到游戏中摄像机的动画。您可以为摄像机的位置和旋转、视野及后期处理设置设置动画。 同时，摄像机动画的位置、旋转和视野变化将应用于游戏摄像机。这些关键帧将"相对于初始值"进行处理，这意味着 在动画中只应用时间为0.0的增量。
##### 创建与编辑
**内容浏览器（Content Browser）** 可以直接创建和编辑 
编辑时，将在场景中放置一个临时摄像机，可以操纵它来创建关键帧并使用它来预览动画。
##### 播放
**PlayerCameraManager** 包含一些函数，允许从C++代码或蓝图脚本控制摄像机动画在游戏摄像机中的应用。当播放摄像机动画时， 将创建一个CameraAnimInst，其中包含该动画的活跃实例播放信息。可以使用该对象来手动停止该动画或修改其播放参数。
==可以同时激活多个CameraAnimInst（目前最多8个），全部混合在一起形成最终的摄像机设置。==
摄像机动画可以在任何空间中播放。最常见的用法是在摄像机空间中播放。

#### 后期处理效果
后期处理效果（Post-processing effect）使美术师和设计师能够对影响颜色、色调映射、光照的属性和功能进行组合选择，从而定义场景的整体外观。要访问这些功能，可以将一种称为 **后期处理体积（PostProcessVolume）** 的特殊类型的体积添加到关卡。可以放置多个体积来定义特定区域的外观，也可以将其设置为影响整个场景。
详细后期处理内容见：[[[后期处理效果 | Epic Developer Community (epicgames.com)](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/post-process-effects-in-unreal-engine)

即使关卡中没有放置后期处理体积，虚幻引擎也会使用一些默认的后期处理设置。可以在 **项目设置（Project Settings）** 的 **渲染（Rendering）> 默认设置（Default Settings）** 分段中找到和配置这些默认的后期处理设置。
在开始定义场景外观之前，配置这些选项有助于进行关卡编辑以稳定自动曝光或泛光。
##### 后期处理体积设置（Post Process Volume Settings） 
是这个已放置的体积的特定设置，以及该体积如何与场景以及可能与之重叠的任何其他后期处理体积进行交互。

| 属性                                   | 描述                                                                       |
| ------------------------------------ | ------------------------------------------------------------------------ |
| 优先级（Priority）                        | 指定此体积的优先级。在体积重叠的情况下，具有最高优先级的体积会覆盖较低优先级的体积。如果两个或多个重叠的体积具有相同的优先级，则顺序是不明确的。 |
| 混合半径（Blend Radius）                   | 设置用于混合的体积周围半径（采用世界单位）。例如，当步入一个体积时，体积内的外观可能与体积外的不同。混合半径会在体积周围创建一个过渡区域。    |
| 混合权重（Blend Weight）                   | 体积属性的影响程度。值为1具有全部效果，而值为0则没有效果。                                           |
| 已启用（Enabled）                         | 此体积是否影响后期处理。如果启用，体积的设置将用于混合。                                             |
| 无限范围（无边界）（Infinite Extent (Unbound)） | 是否考虑体积的边界。如果启用，体积会影响整个场景，而不考虑其体积的边界。未启用时，体积仅在其边界范围内有效。                   |

### c、Actor

所有可以放入关卡的对象都是 **Actor**，比如摄像机、静态网格体、玩家起始位置。Actor支持三维变换，例如平移、旋转和缩放（**变换信息储存在RootComponent中**）。可以通过游戏逻辑代码（C++或蓝图）创建（生成）或销毁Actor。

在C++中，AActor是所有Actor的基类。

#### 生成

##### 基础方法（SpawnActor）：

创建一个新的 **Actor** 示例的过程称为 **生成** 。生成 Actors 的过程是使用 `UWorld::SpawnActor()` 函数完成的。该函数创建指定类的一个新实例 并返回到那个新创建的 *Actor* 的指针。`UWorld::SpawnActor()` 仅用于创建在继承于 AActor 的类的实例。
```c++
AActor* UWorld::SpawnActor
    (
        UClass*         Class,            // 一个 UClass ，指出了要生成的 Actor 的类。
        
        FName           InName,           //（可选）FName，用作为新生成的 Actor 的名称。
                                          //如果没有指定值，那么则将使用[Class]_[Number]
                                          //的形式自动生成所产生的 Actor 的名称。
        
        FVector const*  Location,         //（可选）一个 FVector ，提供了生成的 Actor 的
                                          //初始位置。
        
        FRotator const* Rotation,         //（可选）一个 FVector ，提供了生成的 
                                          //Actor 的初始旋转度。
        
        AActor*         Template,         //（可选）一个 AActor ，用作为生成新 Actor 时使
                                          //用的模板。所生成的 Actor 将使用模板 Actor 
                                          //的属性值进行初始化。如果没有指定模板 Actor ，
                                          //那么将使用类默认对象(CDO)来初始化所生成的
                                          //Actor 。
        
        bool            bNoCollisionFail, //（可选）一个 bool 值，决定生成 Actor 时是否执
                                          //行碰撞测试。如果为 true ，那么无论根组件或模板
                                          // Actor 的碰撞设置为什么，在生成 Actor 时都不执
                                          //行碰撞测试。
        
        bool            bRemoteOwned,     //（可选）联网相关，表示其正在在client上通过复制
                                          //server创建actor
        
        AActor*         Owner,            //（可选）拥有所生成的 Actor 的 AActor 。
        
        APawn*          Instigator,       //（可选）定义谁是此Actor造成的伤害的来源。
        
        bool            bNoFail,          //（可选）一个布尔值，决定了如果某些条件不满足，生
                                          //成Actor是否失败。如果为true，那么生成过程将会
                                          //失败，因为所生成的类是 bStatic=true ，或者因为
                                          //模板Actor 和正在生成的 Actor 的类不一样。
        
        ULevel*         OverrideLevel,    //（可选）在其中生成 Actor 的 ULevel ，也就是
                                          // Actor 的外部容器。如果没有指定关卡，那么则使用
                                          //使用 Owner 的 Outer(外部容器)。如果没有指定 
                                          //Owner，则使用永久性关卡。
        
        bool            bDeferConstruction//（可选）一个布尔值，决定是否运行构建脚本。如果
                                          //为 true ，那么将不会在生成的Actor 上运行构建脚
                                          //本。仅当正在从 蓝图 中生成 Actor 时适用。
    )
    {
    	ULevel* CurrentLevel = PersistentLevel;
    	ULevel* LevelToSpawnIn = SpawnParameters.OverrideLevel;
    	if (LevelToSpawnIn == NULL)
    	{
      	  // 如果没有传入指定的关卡，就会指定CurrentLevel.
        	LevelToSpawnIn = (SpawnParameters.Owner != NULL) ? 
                SpawnParameters.Owner->GetLevel() : CurrentLevel;
   	 	}
        //真正创建actor的地方
   		AActor* const Actor = NewObject<AActor>(
            LevelToSpawnIn, Class, NewActorName, ActorFlags, Template, 
            false/*bCopyTransientsFromClassDefaults*/,
            nullptr/*InInstanceGraph*/, ExternalPackage
        );
     
    //Add到Level的Actors容器中
    LevelToSpawnIn->Actors.Add(Actor);
    return Actor;
}
```

**生成的 Actor 是以 `AActor` 指针的形式呈现。返回值必须类型转换为 `Class` 参数指定的衍生类型。例子**：

```C++
AKAsset* SpawnedActor1 = (AKAsset*) GetWorld()->SpawnActor(AKAsset::StaticClass(), NAME_None, &Location);
```

##### 便捷方法（生成函数的模板）

###### 生成T实例, 返回T指针

```c++
 template< class T >
    T* SpawnActor
    (
        AActor* Owner=NULL,
        APawn* Instigator=NULL,
        bool bNoCollisionFail=false
    )
    {
        return (T*)(GetWorld()->SpawnActor(
            T::StaticClass(), NAME_None, NULL, NULL, NULL, bNoCollisionFail, false, Owner, Instigator
        ));
    }
```

```c++
MyHUD = SpawnActor<AHUD>(this, Instigator);
```

###### 使用变换生成T实例，返回T指针

```c++
template< class T >
    T* SpawnActor
    (
        FVector const& Location, //可以指定位置
        FRotator const& Rotation,//可以指定旋转
        AActor* Owner=NULL,
        APawn* Instigator=NULL,
        bool bNoCollisionFail=false
    )
    {
        return (T*)(GetWorld()->SpawnActor(
        T::StaticClass(), NAME_None, &Location, &Rotation, NULL, bNoCollisionFail, false, Owner, Instigator
        ));
    }
```

```c++
Controller = SpawnActor<AController>(GetLocation(), GetRotation(), NULL, Instigator, true);
```

###### 生成类实例, 返回T 指针

**首先生成一个Class指定的类实例，再将其转换到T类实例（Class为NULL则返回NULL）**

```C++
template< class T >
    T* SpawnActor
    (
        UClass* Class,
        AActor* Owner=NULL,
        APawn* Instigator=NULL,
        bool bNoCollisionFail=false
    )
    {
        return (Class != NULL) ? Cast<T>(GetWorld()->SpawnActor(
        Class, NAME_None, NULL, NULL, NULL, bNoCollisionFail, false, Owner, Instigator
        )) : NULL;
    }
```

```c++
 MyHUD = SpawnActor<AHUD>(NewHUDClass, this, Instigator);
```

###### 使用变换生成类实例，返回T指针

```C++
 template< class T >
    T* SpawnActor
    (
        UClass* Class,
        FVector const& Location,
        FRotator const& Rotation,
        AActor* Owner=NULL,
        APawn* Instigator=NULL,
        bool bNoCollisionFail=false
    )
    {
        return (Class != NULL) ? Cast<T>(GetWorld()->SpawnActor(
        Class, NAME_None, &Location, &Rotation, NULL, bNoCollisionFail, false, Owner, Instigator
        )) : NULL;
    }
```

```C++
APawn* ResultPawn = SpawnActor<APawn>(DefaultPawnClass, StartLocation, StartRotation, NULL, Instigator);
```

##### 参数输入
可以使用`FActorSpawnParameters`辅助参数输入，只需要设置我希望设置的几个参数即可
#### 销毁

调用AActor成员函数：ActorFound->Destroy();即可

这会将其从关卡中移除，并将其标记为"待销毁"，这说明其在下次垃圾回收中被清理之前都将存在。

#### Tick

"Tick"指的是以规则间隔（常为每帧一次）在一个 actor 或组件上运行一段代码或蓝图脚本。Actors 和组件可设为每帧 tick，也可设为以最低时间间隔 tick，或完全不 tick。此外，它们可在引擎每帧更新循环中的不同阶段被合并为组（**Tick组**）；也可接受单独指令，等待特定 tick 完成后再开始（**Tick依赖**）。

##### Tick组

除非已指定最低 tick 间隔，Actors 和组件每帧 tick 一次。Ticking 根据 tick 组发生。Tick 组可在代码或蓝图中指定。

**Actor 或组件的 tick 组用于确定在帧中何时进行 tick（主要关注物理模拟）***

| **Tick 组**           | **引擎活动**                                                 |
| :-------------------- | :----------------------------------------------------------- |
| **TG_PrePhysics**     | 帧的开始。                                                   |
| **TG_DuringPhysics**  | 到达此步骤时，物理模拟已开始。Tick 此组时的任意时候，或所有组成员已 tick 后，模拟完成并更新引擎的物理数据。 |
| **TG_PostPhysics**    | 此步骤开始时物理模拟已完成，引擎正在使用当前帧的数据。       |
| n/a                   | 处理隐藏操作、tick 世界时间管理器、更新摄像机、更新关卡流送体积域和流送操作。 |
| **TG_PostUpdateWork** | n/a                                                          |
| n/a                   | 处理之前在帧中创建的 actor 的延迟生成。完成帧并渲染。        |

###### TG_PrePhysics

- 尚未执行物理模拟
- **此 tick 中的物理模拟数据属于上一帧 — 也就是上一帧渲染到屏幕上的数据。**

###### TG_DuringPhysics

- 因它在物理模拟的同时运行，无法确定此 tick 中的物理数据来自上一帧或当前帧。物理模拟可在此 tick 组中的任意时候完成，且不会显示信息来表达此结果。
- 因为物理模拟数据可能来自当前帧或上一帧，**此 tick 组只推荐用于无视物理数据或允许一帧偏差的逻辑。**常见用途为更新物品栏画面或小地图显示。**此处物理数据完全无关，或显示要求不精确，一帧延迟不会造成问题。**

###### TG_PostPhysics

- 此 tick 组运行时，**此帧的物理模拟结果已完成。**
- 此组可用于武器或运动追踪。**渲染此帧时所有物理对象将位于它们的最终位置。**这尤其适用于射击游戏中的激光瞄准器。在此情况中激光束必须从枪的最终位置发出，即便出现一帧延迟也会十分明显。

###### TG_PostUpdateWork

- TG_PostUpdateWork **在摄像机更新后发生。**如**特效必须知晓摄像机朝向的准确位置，可将控制这些特效的 actor 放置于此。**
- 这也可**用于在帧中绝对最靠后运行的游戏逻辑**，如**解决格斗游戏中两个角色在同一帧中尝试抓住对方的情况。**

##### Tick依赖

**此Tick更新将发生在其依赖的Tick更新完成后**

**AddTickPrerequisiteActor**和 **AddTickPrerequisiteComponent**将设置Actor和Component的Tick依赖

**适用于：**在帧中几乎相同时间发生，但一个 actor/组件将设置另一个 actor/组件所需的数据。不在 tick 组上使用它的原因是：如存在于相同组中，许多 actor 可被并行更新。如 actors 只是个体依赖于一个或两个其他 actors，而无需等待整个组完成后再进行 tick，则没有必要将一组 actors 移动到一个全新的组。

##### ActorTick设置

在 `BeginPlay` 中，actor 将向引擎注册其主 tick 函数和其组件的 tick 函数。Actor 的 tick 函数可通过 `PrimaryActorTick` 成员设为在特定 tick 组中运行，或完全禁用。这通常在构造函数中完成，以确保 `BeginPlay` 调用前数据设置正确。一些常用代码如下：

PrimaryActorTick.bCanEverTick = true;
PrimaryActorTick.bTickEvenWhenPaused = true;
PrimaryActorTick.TickGroup = TG_PrePhysics;

组件的设置和Actor一样，成员变量为：**PrimaryActorTick**

**Actor 在 Actor 的 tick 中 tick 其所有组件**，所以：**将组件指定到 tick 组时应使用指定 actor 到 tick 组的相同标准。** 

Actor 或组件的默认 tick 函数可在游戏中分别通过 `AActor::SetActorTickEnabled` 和 `UActorComponent::SetComponentTickEnabled` 函数启用或禁用。

💥**一个 actor 或组件可拥有多个 tick 函数。**达成方法为：创建一个继承自 `FTickFunction` 的结构体，并覆写 `ExecuteTick` 和 `DiagnosticMessage` 函数。默认 actor 和组件 tick 函数结构是自行构建的好参考，可在 `FActorTickFunction` 和 `FComponentTickFunction` 下的 EngineBaseTypes.h 中找到它们。

​		将自建的 tick 函数结构添加到 actor 或组件后即可将其初始化（通常在拥有类的构造函数中进行）。启用和注册 tick 函数的最常用路		径是覆写 `AActor::RegisterActorTickFunctions` 并添加调用到 tick 函数结构的 `SetTickFunctionEnable`，之后是作为参数的 		`RegisterTickFunction` （含拥有 actor 的等级）。**此过程的最终结果是**：**创建的 actor 或组件可进行多次 tick，包括不同组中		的 tick，以及每个 tick 函数单独的依赖性。**手动设置 tick 依赖性的方法为：在需要依赖于其他函数结构的 tick 函数结构上调用 			`AddPrerequisite`，然后传入用作依赖性的 tick 函数结构。

#### 生命周期

![[ActorLifeCycle1.png]]

##### 生成

**如上图，Actor的生命周期有五条生成路径：**

**1、LoadMap**发生时，由于Actor已经在磁盘中，故直接从磁盘中加载出来：

1. 从磁盘加载包/关卡中的Actor。
2. 序列化的Actor从磁盘加载完成后调用[ **PostLoad** ](https://docs.unrealengine.com/en-US/API/Runtime/CoreUObject/UObject/UObject/PostLoad)。所有自定义版本化和修复操作应在此处执行。PostLoad与[ **AActor::PostActorCreated** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PostActorCreated)互斥。
3. 世界调用[ **UAISystemBase::InitializeActorsForPlay** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/AI/UAISystemBase/InitializeActorsForPlay)，以准备Actor启动Gameplay。
4. 关卡为未初始化的Actor和无缝行程结转调用[ **ULevel::RouteActorInitialize** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Engine/ULevel/RouteActorInitialize)。
   1. 在Actor的组件上调用InitializeComponent之前调用[ **AActor::PreInitializeComponents** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PreInitializeComponents)。
   2. [**UActorComponent::InitializeComponent** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Components/UActorComponent/InitializeComponent)是Actor上定义的每个组件的创建辅助函数。
   3. 在Actor的组件初始化后，调用[ **AActor::PostInitializeComponents** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PostInitializeComponents)。
5. 关卡启动后，调用[ **AActor::BeginPlay** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/BeginPlay)。

**2、AddToWorld**（关卡流送）发生时：同上

**3、在编辑器中运行**：Actor是从编辑器中复制而来，之后相同

**4、生成（UWorld::SpawnActor）**:

1. 调用[ **UWorld::SpawnActor** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Engine/UWorld/SpawnActor)。
2. 在世界中生成Actor后，调用[ **AActor::PostSpawnInitialize** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PostSpawnInitialize)。
3. 已生成Actor创建后为其调用[ **AActor::PostActorCreated** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PostActorCreated)，所有构造函数实现行为应在此发生。PostActorCreated与[PostLoad](https://docs.unrealengine.com/en-US/API/Runtime/CoreUObject/UObject/UObject/PostLoad)互斥。
4. [**AActor::ExecuteConstruction** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/ExecuteConstruction)：
5. [**AActor::OnConstruction** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/OnConstruction)- Actor的构建，蓝图Actor的组件在此处创建，蓝图变量在此处初始化。
6. [**AActor::PostActorConstruction** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PostActorConstruction)：
   1. 在Actor的组件上调用InitializeComponent之前调用[ **AActor::PreInitializeComponents** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PreInitializeComponents)。
   2. [**UActorComponent::InitializeComponent** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Components/UActorComponent/InitializeComponent)是Actor上定义的每个组件的创建辅助函数。
   3. 在Actor的组件初始化后，调用[ **AActor::PostInitializeComponents** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PostInitializeComponents)。
7. [**UWorld::OnActorSpawned** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Engine/UWorld/AddOnActorSpawnedHandler)在UWorld上播放。
8. 调用[ **AActor::BeginPlay** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/BeginPlay)。

**5、延迟生成（将任意属性设为"生成时公开（Expose on Spawn）"即可延迟Actor生成）**

1. [**UWorld::SpawnActorDeferred** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/Engine/UWorld/SpawnActorDeferred)旨在生成流程性Actor，允许在蓝图构建脚本之前进行额外设置。
2. SpawnActor中的所有操作发生，但在[ **AActor::PostActorCreated** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/PostActorCreated)之后发生以下操作：
   1. 通过一个有效但不完整的Actor实例设置并调用多个"初始化函数"。
   2. 调用[ **AActor::FinishSpawning** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/FinishSpawning)以最终确定Actor，在Spawn Actor行中的[ **AActor::ExecuteConstruction** ](https://docs.unrealengine.com/en-US/API/Runtime/Engine/GameFramework/AActor/ExecuteConstruction)选取。

##### 销毁

**同时，只有一条销毁路径（AActor::EndPlay被调用）**

- 调用EndPlay的全部情形：
  - 对Destroy显式调用。
  - "在编辑器中运行（Play in Editor）"终结。
  - 关卡过渡（无缝行程或加载地图）。
  - 包含Actor的流送关卡被卸载。
  - Actor的生命周期已过。
  - 应用程序关闭（全部Actor被销毁）。

**无论这些情形出现的方式如何，Actor都将被标记为 `RF_PendingKill` ，因此在下个垃圾回收周期中，UE会将其从内存中解除分配。此外，可以考虑使用更清洁的 `FWeakObjectPtr<AActor>`（智能指针） 代替手动检查"等待销毁"。**

##### 垃圾回收

过程：

1. [**UObject::BeginDestroy** ](https://docs.unrealengine.com/en-US/API/Runtime/CoreUObject/UObject/UObject/BeginDestroy)- 对象可利用此机会释放内存并处理其他多线程资源（即：图像线程代理对象）。与销毁相关的大多数Gameplay功能理应在EndPlay中更早地处理。
2. [**UObject::IsReadyForFinishDestroy** ](https://docs.unrealengine.com/en-US/API/Runtime/CoreUObject/UObject/UObject/IsReadyForFinishDestroy)- 垃圾回收过程将调用此函数，以确定对象是否可以永久解除分配。返回false，此函数即可延迟对象的实际销毁，直到下一个垃圾回收过程。
3. [**UObject::FinishDestroy** ](https://docs.unrealengine.com/en-US/API/Runtime/CoreUObject/UObject/UObject/FinishDestroy)- 最后，对象将被销毁，这也是释放内部数据结构的机会。这是内存释放前的最后一次调用。

#### 通信

##### 直接通信

这种方法需要你引用目标Actor（target actor），以便当前Actor（working actor）获取目标Actor的信息。采用这类通信时，当前Actor和目标Actor之间是一对一的关系。

**使用时机**：如果你引用了关卡中的某个Actor，并且需要**共享信息或触发该Actor的函数**，则可以使用此通信方法。

**示例**：在Actor上触发事件、从关卡中的Actor中获取信息。

##### 使用蓝图类进行类型转换

类型转换是一种常用的通信方法，方法是获取一个Actor类的蓝图的引用，并尝试将其转换为其他类型。如果转换成功，则可以通过[直接通信](https://docs.unrealengine.com/5.3/zh-CN/actor-communication-in-unreal-engine-cpp#直接通信)来访问其信息和功能。

此方法要求引用关卡中的Actor，以便使用 **Cast** 节点来将它转换成特定的类。采用此通信方法时，当前Actor和目标Actor之间是一对一关系。

**使用时机**：如果已经引用了某个Actor，并且希望在访问其信息之前**检查该Actor是否属于某个类型**，请使用此通信方法。

**示例**：用AVolume覆盖住APawn，然后将Pawn的引用类型转换为子类（例如ACharacter），访问其信息、将一个Actor类的蓝图的引用转换为一个通用的父类，然后访问其信息。

##### 接口
**（细节见编程技巧-接口）**
接口（UInterface）会定义一组常用行为或功能，这些行为或功能可以由不同的Actor类实现。此通信方法简化了在不同Actor类蓝图上实现同类型函数的过程。

此方法要求每个Actor都实现接口，以便访问它们共有的函数。此外，你还需要拥有Actor类蓝图的引用，以便通过引用来调用接口函数。采用这种通信方法时，当前Actor和目标Actor之间是一对一关系。

**使用时机**：当你希望为不同类型的蓝图Actor创建通用功能时，请使用此方法。

**示例**：

- 创建一个交互系统，其中，每个与玩家交互的Actor都会做出不同响应。例如，当玩家与门Actor交互时，门Actor会打开；而当玩家交互光源Actor时，光源Actor会点亮。
- 将破坏应用至关卡中的不同Actor。每个Actor类蓝图都会对发生的破坏做出不同响应。例如，墙Actor在受到破坏时会破裂，而门Actor在受到破坏时将会打开。
##### 委托（事件分发器）

**（细节见编程技巧-委托）**
委托能以一种类型安全的方式在Actor类蓝图中调用函数。委托可以动态绑定，以便某个Actor触发事件后，所有"监听"该事件的其他Actor会响应事件。

**使用时机**：如果想要让单个事件影响多个不同的Actor类蓝图，可以使用此通信类型。

**示例**：
- 在游戏中创建BossDied事件。当有敌人Boss死掉时，此事件将会触发，导致门Actor打开，HUD Actor会显示一条消息，且宝箱Actor打开。
- 创建一个日夜循环，其中的DayStarted事件负责通知NPC开始每天的例行活动。
#### 其他接口
```cpp
InitialLifeSpan = 3.0f;//设置生命周期（3s后自动删除此Actor）
```

### d、控制器
**控制器（Controller）** 是一种可以控制Pawn（或Pawn的派生类，例如角色（Character）），从而控制其动作的非实体Actor。人类玩家使用PlayerController控制Pawn，而AIController则对它们控制的Pawn实加人工智能效果。控制器用Possess函数控制Pawn，用**Unpossess**函数放弃控制Pawn。

控制器会接收其控制的Pawn所发生诸多事件的通知。==因此控制器可借机实现响应此事件的行为==，拦截事件并接替Pawn的默认行为。尤其针对复杂逻辑，输入应由Controller处理，再由Controller向Pawn发布命令（比如"开始蹲伏"、"跳跃"）。同时，==Contoller可以代表玩家/AI本身==，如：玩家所控制的角色死亡再复活时，玩家的状态如果放在Pawn上则会重置，放在Controller上则会继承（因为使用的是同一个Controller）

默认情况下，控制器与Pawn之间存在一对一的关系；也就是说，每个控制器在任何给定的时间只控制一个Pawn。这对于大多数 类型的游戏都是可以接受的，但对于某些类型的游戏可能需要进行调整，因为实时策略可能需要能够同时控制多个实体。
#### AIController
侧重通过场景中的信息来做出响应。观察周遭的世界，相应作出决策，无需人类玩家的控制。
#### PlayerController
是Pawn和控制它的人类玩家间的接口。PlayerController本质上代表了人类玩家的意愿。
#### 常用接口
`AController::GetActorEyesViewPoint`：引用返回被控制组件的视点。请注意，这并不意味着相机，而是演员的“眼睛”。例如，对于 Pawn，这将定义眼睛高度、位置和视图旋转（这与具有零间距分量的 Pawn 旋转不同）。相机第一人称视角通常使用此视角。大多数痕迹（武器、AI）都将从这个角度完成。[AController::GetActorEyesViewPoint | Epic Developer Community (epicgames.com)](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/GameFramework/AController/GetActorEyesViewPoint?application_version=5.3)

```cpp
SetupInputComponent()//设置输入映射
```


### e、GameMode与GameState
两个类都是负责处理进行中游戏的相关信息，其中：
**Game Mode**：表示游戏的基础==规则==
**Game State**：表示游戏运行时的状态信息（==基于规则的事件==在游戏中发生，需要进行追踪并和所有玩家共享时，信息将通过 **Game State** 进行存储和同步。）
==Game mode 只存在于服务器上，而 Game State 存在于服务器上且会被复制到所有客户端，保持所有已连接机器的游戏进程更新。==
如：
战地中的突袭模式、征服模式是GameMode。
而突袭模式中A点的归属权，A的占领进度等是GameState。
但玩家自己的血量属于PlayerState
#### GameMode
##### 基类：
GameMode有两个可用基类：AGameModeBase、AGameMode（老版本使用，是AGameModeBase的子类，额外支持一些关于比赛的功能）
##### 使用：
可针对游戏提供的每个比赛格式、任务类型或特殊区域创建 `AGameModeBase` 的子类。一款游戏可拥有任意数量的 Game Mode。然而，同一时间上只能使用一个 GameMode。每次关卡进行游戏实例化时 GameMode Actor 将通过 `UGameEngine::LoadMap()` 函数进行实例化。

Game Mode 不会复制加入到多人游戏的远程客户端；它只存在于服务器上，因此==本地客户端==可看到之前使用过的留存 GameMode 类（或蓝图）；但==无法访问实际的实例并检查其变量==，确定游戏进程中已发生哪些变化。如玩家确实需要更新与当前 Game Mode 相关的信息，可将信息保存在一个 `AGameStateBase` Actor 上，从而保持同步。`AGameStateBase` Actor 随 GameMode 一起创建，之后被复制到所有远程客户端。

**Game Mode 的蓝图十分实用**，因为它们无需调整代码即可启用变量调整。因此可用于使单一 Game Mode 适用到多个不同关卡，无需使用硬编码资源引用或为每次调整请求工程支持和代码修改。
##### 设置：
设置全局默认GameMode与设置各个Level的Gamemode：[设置游戏模式 | Epic Developer Community (epicgames.com)](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/setting-up-a-game-mode-in-unreal-engine)
#### GameState
##### 基类
AGameStateBase
##### 使用：
`AGameStateBase` 通常在 C++ 或蓝图中延展，包含用于使游戏中玩家知晓当前情况的额外变量和函数。进行的特定修改通常基于 Game State 的配对 Game Mode。Game Mode 自身也可将其默认 Game State 类覆盖为派生自 `AGameStateBase` 的任意 C++ 类或蓝图。
##### 设置
其与GameMode为一对一关系，在设置GameMode时即设置
### f、Pawn
（主要表达可操作对象）
**Pawn** 是可那些由玩家或 AI 控制的所有 Actor 的基类。
决定了玩家或 AI 实体的**外观效果**，还决定了它们如何**与场景进行碰撞以及其他物理交互**。代表着玩家或实体在游戏中的**物理方位、旋转角度**等。

**Character** 是一种特殊的、可以行走的 Pawn。

默认情况下 Controllers 和 Pawn 之间是一对一的关系==(非一对一情况如红警里选择一系列单位进行操作)==。此外，在游戏期间生成的 Pawn 不会被控制器自动控制。
#### 特殊子类
##### DefaultPawn
（一个NPC模板）
DefaultPawn 类包含了原生的 `DefaultPawnMovementComponent`、球形 `CollisionComponent` 组件以及一个 `StaticMeshComponent` 组件。为了控制 `DefaultPawnMovementComponent` 以及摄像机，DefaultPawn 类还包含一个用于添加移动绑定的布尔值，并且被默认设置为 `true`。
	`DefaultPawnMovementComponent` 的==移动风格被设置为无重力并且可飞行==。除了原有的 `MovementComponent`变量外，它还包括"`MaxSpeed`​​"、"`Acceleration`"和"`Deceleration`"等浮点值。这三个变量也可以在 **DefaultPawn 的子类的蓝图中访问**。
##### SpectatorPawn
（一个观众模板）
SpectatorPawn类是 DefaultPawn 的子类。在GameMode中，可以将不同的类指定为默认的 Pawn 和 SpectatorPawn。这个类提供了一个的简单框架，很适合用于实现观看功能。和 DefaultPawn 一样，它包含一个球体碰撞组件，但由于 `.DoNotCreateDefaultSubobject(Super::MeshComponentName)` 的实现，它缺少一个 `静态网格体组件（StaticMeshComponent）。` SpectatorPawn 类的移动在 SpectatorPawnMovementComponent 中处理；它的无重力飞行行为与 `DefaultPawnMovementComponent` 中的相同，并添加了在必要的代码，用于处理或忽略时间膨胀（time dilation）。
#### 相关接口
```cpp
AddMovementInput(director, Value);//往指定方向添加移动（若Pawn有移动组件，则交由移动组件执行（由移动组件定义什么是移动），否则使用内部默认的移动）
```
### g、Character
（主要用于表达一个类人的可操作对象）
添加 `CharacterMovementComponent`、`CapsuleComponent` 和 `SkeletalMeshComponent` 后，`Pawn`类可延展为功能完善的`Character`类。**Character主要用于表达一个类人的可操作对象**，可以在场景中**行走、跑动、跳跃、飞行和游泳**。 此类也包含**基础网络连接和输入模型**的实现。
`CharacterMovementComponent` 能够使`Character`不使用刚体物理即可行走、跑动、飞行、坠落和游泳。 其为角色特定，无法被任何其他类实现。 可在 `CharacterMovementComponent` 中设置的属性包含了摔倒和行走摩擦力的值、在空气、水、土地中行进的速度、浮力、重力标度，以及角色能对物理对象施加的物理力。
### h、HUD与UI
**用户界面**（UI）和 **头显**（HUD）是游戏向玩家提供游戏信息以及在某些情况下允许玩家与游戏互动的方式。

**HUD**：指的是游戏期间在屏幕上覆盖的**状态和信息**。目的在于告知玩家当前游戏状态，即分数、生命值、游戏剩余时间等。 
	HUD通常是不可互动的，意味着玩家不能单击HUD的元素
	
**UI**：指的是**菜单和其他互动元素**。这些元素通常是在屏幕上覆盖绘制的，但在某些情况下，它们会成为游戏世界本身的一部分，在场景中的一个表面上渲染出来。
	如暂停菜单或初始菜单，其也可能成为游戏的一部分（欧陆风云）
#### 绘制方案：
1、游戏中每个由人类控制的玩家 都有自己的 `AHUD` 类实例，这个实例会绘制到个人视口上。（多人分视口则绘制到各人自己的视口）
2、画布是可以在HUD渲染循环中使用的对象，用于在屏幕上绘制各种元素，如文本、纹理和材质图块、任意三角形和简单的Primitive形状。
3、**Slate**是一种自定义、平台无关的用户界面框架，可用于创建各种工具和应用的用户界面
### i、Gameplay定时器
**定时器**安排在经过一定延迟或一段时间结束后要执行的操作，可用于执行延时操作或重复操作。
#### 管理
定时器在**定时器管理器**（`FTimerManager`类型）中管理。定时器管理器存在于 **游戏实例** 对象上以及每个 World 中。
要访问**World的定时器管理器**，可以使用`AActor::GetWorldTimerManager`，它会在`UWorld`中调用`GetTimerManager`函数。
要访问**游戏实例的定时器管理器**，使用`UGameInstance::GetTimerManager`。
*（World和游戏实例的不同之处应该在于前者是静态的，后者表示一个正在运行的游戏，一个游戏可以有多个World但同时只能有一个游戏实例，且此游戏实例同时也只可以呈现一个World）*
如果World因为任何原因而没有自己的定时器管理器，也可以退而求其次，使用全局定时器管理器。**全局管理器可以用于与任何特定场景的存在没有相关性或依赖性的函数调用。**
#### 使用：
注意到：
1、不能在构造函数中设置定时器：Actor 还没有完全 Spawn 出来，最早在`BeginPlay()`中设置
2、必须注意InRate<=0时将直接清除当前定时器，不能乱设置
##### 设置：setTimer
成员函数版：
```cpp
template< class UserClass >
	FORCEINLINE void SetTimer(
	FTimerHandle& InOutHandle, 
	//定时器绑定的句柄，如果该句柄已指向其他定时器，则取消其指向的其他定时器
	UserClass* InObj, 
	//调用执行函数的对象
	typename FTimerDelegate::TMethodPtr< UserClass > InTimerMethod, 
	//定时器所执行的函数
	float InRate, 
	//函数执行的时间间隔，如果<=0，则清除现存定时器，即 InOutHandle 所绑定的定时器
	bool InbLoop = false, 
	//该定时器是否循环，若不循环则只执行一次
	float InFirstDelay = -1.f
	//从设置定时器到执行定时器的时间间隔，若<0，则使用 InRate 代替
)
{
    InternalSetTimer(
	    InOutHandle, 
	    FTimerUnifiedDelegate( FTimerDelegate::CreateUObject(InObj, InTimerMethod) ),
	    InRate, InbLoop, InFirstDelay
    );
}
```
lambda版：
```cpp
FORCEINLINE void SetTimer(
	FTimerHandle& InOutHandle, 
	TFunction<void(void)>&& Callback, //lambda函数
	float InRate, bool InbLoop, float InFirstDelay = -1.f
	)
{
    InternalSetTimer(InOutHandle, FTimerUnifiedDelegate(MoveTemp(Callback)), InRate, InbLoop, InFirstDelay);
}
```
**三步：声明定时器句柄 FTimerHandle、定义执行函数、设置定时器**
1、声明定时器句柄 FTimerHandle
```cpp
FTimerHandle MonitorTimer;
```
2、定义执行函数
```cpp
//成员函数：
UFUNCTION()//必须声明UFUNCTION宏
void MonitorPlayer();

//lambda：
auto MonitorLambda = [this](){...};
```

3、设置定时器：两秒以后每隔1秒就调用一次自己的MonitorPlayer函数
```cpp
//成员函数：
GetWorld()->GetTimerManager().SetTimer(
	MonitorTimer, this, &ACylindricalWall::MonitorPlayer, 1, true, 2
);

//lambda：
GetWorld()->GetTimerManager().SetTimer(MonitorTimer, MonitorLambda, 1, true, 2);
```
##### 清除
注意到`MonitorTimer`是之前申请的句柄
```cpp
GetWorld()->GetTimerManager().ClearTimer(MonitorTimer);
```
##### 暂停与恢复
```cpp
GetWorld()->GetTimerManager().PauseTimer(MonitorTimer);
GetWorld()->GetTimerManager().UnPauseTimer(MonitorTimer);
```
##### 定时器信息
```cpp
//当前定时器是否活跃且未暂停
GetWorld()->GetTimerManager().IsTimerActive(MonitorTimer);

//获取定时器的当前速率（两次激活之间的时间）。
//  定时器速率不能直接更改，但可以使用其定时器句柄调用`SetTimer`来清空定时器并创建新定时器，
//  新定时器除了速率不同，其他保持不变。如果定时器句柄无效，则`GetTimerRate`将返回值`-1`
GetWorld()->GetTimerManager().GetTimerRate(MonitorTimer);

//经过时间
GetWorld()->GetTimerManager().GetTimerElapsed(MonitorTimer);
//剩余时间
GetWorld()->GetTimerManager().GetTimerRemaining(MonitorTimer);
//定时器的经过时间和剩余时间之和应该等于定时器的速率。
```