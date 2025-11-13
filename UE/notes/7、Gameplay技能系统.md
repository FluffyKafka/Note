- GAS是==基于C++==的，配合蓝图设计技能（GameplayAbiltiy）和效果（GameplayEffect）。
- 完善的网络复制，可用于联机游戏。
- 是一个BETA版的插件，在未来可能会有较大的修改。
	- 不过其实堡垒之夜之类的游戏已经开始使用这个系统了
- ==角色的任何行为都可以融入这个系统，甚至是移动：提高移动速度的buff==
- Lyra示例游戏项目内有对其进行较多应用
# 注意点：
- GamplayAbility规定了此能力做什么事情，是一个模板，当需要将技能放入ASC中时，需要根据模板生成一个 GamplayAbilitySpec，再放进去。
# 基本使用流程
- 启用Gameplay Abilities插件![](https://pic1.zhimg.com/80/v2-b6abbed3e62a480c8570ea7cd0203284_720w.webp)
- 在项目的Build.cs文件中添加依赖模块![|850](https://pic2.zhimg.com/80/v2-20cc018bb1530e779d86c39817592085_720w.webp)
	- `,"GameplayAbilities", "GameplayTags", "GameplayTasks"` 
- 为角色添加AbilitySystemComponent组件
	- `#include` "AbilitySystemInterface.h"
	- `#include` "AbilitySystemComponent.h"


- 添加GameplayTags，制作AttributeSet、GameplayAbility、GameplayTask、GameplayEffect等，丰富技能库
# 组成
- ASC管理Actor的所有技能，Actor使用技能时，ASC调用其内部的GA，GA施加GE，GE修改属性集并触发GC。所有调用由GT进行标识
## 技能系统组件（AbilitySystemComponent（ASC））
- ==管理各种技能（GA）和处理技能系统的所有交互。==
- 该组件附加在需要拥有技能的角色上，并可以把技能赋予角色。
- 带有ASC的Actor为OwnerActor，ASC的释放技能的Actor叫做AvatarActor
	- 当Actor可以被销毁和重生时，可能需要将技能系统组件保存在其它地方，例如保存到玩家状态。
- 尽管游戏玩法技能系统支持让多个Actor共享一个技能系统组件，但它目前还==不支持单个Actor拥有多个技能系统组件==，因为这会导致查询模糊、更改Actor的技能系统组件，甚至会从Actor那里获取组件。
- 其可以代表一个装备或一个角色可以做什么事情
### 使用
#### 拓展ASC
- 可通过继承 **UAbilitySystemComponent** 自定义自己的ASC
	- 下为UE官方示例项目ActionRPG中的ASC组件：
```cpp
UCLASS()
class ACTIONRPG_API URPGAbilitySystemComponent : public UAbilitySystemComponent
{
	GENERATED_BODY()

public:
	// Constructors and overrides
	URPGAbilitySystemComponent();

	/** Returns a list of currently active ability instances that match the tags */
	void GetActiveAbilitiesWithTags(const FGameplayTagContainer& GameplayTagContainer, TArray<URPGGameplayAbility*>& ActiveAbilities);

	/** Returns the default level used for ability activations, derived from the character */
	int32 GetDefaultAbilityLevel() const;

	/** Version of function in AbilitySystemGlobals that returns correct type */
	static URPGAbilitySystemComponent* GetAbilitySystemComponentFromActor(const AActor* Actor, bool LookForComponent = false);

};
```


#### 应用ASC
- 带有ASC的Actor需要在C++中实现 **IAbilitySystemInterface** 接口，并重写 `GetAbilitySystemComponent` 函数（此函数必须返回与此Actor相关的技能系统组件。）
	- 一般情况下ASC被声明在Actor内部，此时此函数的实现如下所示
	- 若Actor想要使用其它Actor拥有的技能系统组件，就要编写Actor的`GetAbilitySystemComponent`函数，从而让它返回到你想要使用的技能系统组件。
		- 这种情况一般涉及到玩家分数或者长期存在的技能冷却计时器，因为即便是玩家的Pawn或角色被销毁并重生，或者玩家拥有一个新的Pawn或角色，这些内容也不会重置。
		- 或者Actor将其它Actor绑定到自己身上，作为装备、模块化机械装备或身体部分
		- 这需要游戏技能系统与绑定的Actor的互动可以路由到主Actor的技能系统组件。
			- 实现这种效果的简单办法是，将所绑定Actor的 `GetAbilitySystemComponent` 函数传递给主Actor；如果想加以优化，可以试着在Actor绑定给另一个Actor（或被另一个Actor持有）时，缓存一个指针。
```cpp
//需要实现IAbilitySystemInterface接口
UCLASS()
class ACTIONRPG_API ARPGCharacterBase : public ACharacter, public IAbilitySystemInterface

//此接口必须重写（public）
virtual UAbilitySystemComponent* GetAbilitySystemComponent() const override;

//保存ASC
UPROPERTY(VisibleDefaultsOnly, BlueprintReadOnly, Category = "Abilities")
UAbilitySystemComponent* AbilitySystemComponent;
```
```cpp
//GetAbilitySystemComponent接口的实现示例
 UAbilitySystemComponent* AMyActor::GetAbilitySystemComponent() const
 {
     return AbilitySystemComponent;
 }
```
#### 部分重要接口
- 初始化：
	- InitAbilityActorInfo()：设置或重设 `AbilitySystemComponent` 的 `OwnerActor` 和 `AvatarActor`
		- 注意到其和`IAbilitySystemInterface` 的`GetAbilitySystemComponent()`间的关系，前者告诉ASC谁是其拥有者与其管理的是谁，后者则告诉希望与Actor的ASC交互的实体，ASC在哪里，二者是互补关系
```cpp
class UAbilitySystemComponent
{
public:
//给予角色技能：
    //使用 FGameplayAbilitySpec 指定要添加的技能，并返回 FGameplayAbilitySpecHandle。
    FGameplayAbilitySpecHandle GiveAbility(const FGameplayAbilitySpec& AbilitySpec); 
    //使用 `FGameplayAbilitySpec` 指定要添加的技能，并返回 `FGameplayAbilitySpecHandle`。
    //技能必须实例化，并且必须能够在服务器上运行。
    //尝试在服务器上运行技能后，将返回 `FGameplayAbilitySpecHandle`。
    //如果技能没有满足所需条件，或者无法执行，返回值将无效，并且技能系统组件将不会被授予该技能。
    FGameplayAbilitySpecHandle GiveAbilityAndActivateOnce(
	    const FGameplayAbilitySpec& AbilitySpec
	); 
	
//移除角色技能
	//从技能系统组件中移除指定技能。
    void ClearAbility(const FGameplayAbilitySpecHandle& Handle);
    //当该技能执行完毕时，将该技能从技能系统组件中移除。
    //如果未执行该技能，将立即移除它。如果正在执行该技能，将立即禁止其调用，这样玩家就无法重新激活它或与它互动。
    void SetRemoveAbilityOnEnd(const FGameplayAbilitySpecHandle& Handle);
    //从技能系统组件中移除所有技能。此函数是唯一不需要 `FGameplayAbilitySpecHandle` 的函数。
    void ClearAllAbilities();
    
//激活技能
	//检查此技能是否可以激活，若可以则执行技能相关的游戏代码。
    bool TryActivateAbilitiesByTag(
	    const FGameplayTagContainer& GameplayTagContainer, bool bAllowRemoteActivation = true
    );
    bool TryActivateAbility(
	    FGameplayAbilitySpecHandle AbilityToActivate, bool bAllowRemoteActivation = true
    );
    
//取消技能
	//技能的`CanBeCanceled`函数可以拒绝请求。
    void CancelAbility(UGameplayAbility* Ability);  
    void CancelAbilityHandle(const FGameplayAbilitySpecHandle& AbilityHandle);
    void CancelAbilities(const FGameplayTagContainer* WithTags=nullptr, const FGameplayTagContainer* WithoutTags=nullptr, UGameplayAbility* Ignore=nullptr);
    void CancelAllAbilities(UGameplayAbility* Ignore=nullptr);

//应用Effect
    virtual FActiveGameplayEffectHandle ApplyGameplayEffectSpecToTarget(const FGameplayEffectSpec& GameplayEffect, UAbilitySystemComponent *Target, FPredictionKey PredictionKey=FPredictionKey());
    virtual FActiveGameplayEffectHandle ApplyGameplayEffectSpecToSelf(const FGameplayEffectSpec& GameplayEffect, FPredictionKey PredictionKey = FPredictionKey());
    
//移除Effect
    virtual bool RemoveActiveGameplayEffect(FActiveGameplayEffectHandle Handle, int32 StacksToRemove=-1);

    //获取属性集
    template <class T >
    const T* GetSet() const;
    //添加属性集
    template <class T >
    const T* AddSet();
    ...
}
```

## Gameplay标签（GameplayTag（GT））
- 用于标记、描述Ability和Effect等游戏对象，相当于它们的ID。
- 使用细节可见[[Gameplay架构工具#Gameplay标签]]
## Gameplay技能（GameplayAbility（GA））
- 模拟角色可以使用的能力，比如跳跃、攻击、火球术、次元斩等
- 在GA中可以触发不同的 ==**技能任务（AbilityTask）**==，它们承担了诸如播放动画、角色移动等持续一段时间的功能。
- 具体的GameplayAbility应当使用蓝图制作，因为通常需要配置技能数据和调用AbilityTask。
### 使用
#### 重要接口
##### 与拥有者交互
- 使用 `GetAbilitySystemComponent()` 方法获取 AbilitySystemComponent：
- 使用它的 `GetOwner()` 方法来获取拥有这个组件的 Actor
##### 定义接口
- *Ability中需要主动调用EndAbility，否则这个能力一直处于激活状态。*
- 通常需要在子类中重写该方法实现自己的功能：
```cpp
class UGameplayAbility
{
	//重载以定义此技能什么时候可用
    virtual bool CanActivateAbility(
	    const FGameplayAbilitySpecHandle Handle, 
	    const FGameplayAbilityActorInfo* ActorInfo, 
	    const FGameplayTagContainer* SourceTags = nullptr, 
	    const FGameplayTagContainer* TargetTags = nullptr, 
	    OUT FGameplayTagContainer* OptionalRelevantTags = nullptr
    ) const;
    
    //执行技能相关的游戏代码，但不会检查该技能是否可用。
	CallActivateAbility

	//提交技能的运行：如果从"ActivateAbility"中调用`CommitAbility`函数，它将应用执行技能的消耗
	//例如从玩法属性中减去资源（例如"魔法值"、"体力值"或游戏系统所用的任何其他资源）和应用冷却。
	CommitAbility

	//技能取消时调用，可以拒绝请求
	CanBeCanceled
	
	//技能取消时的行为，之后将按正常技能结束流程运行
	OnGameplayAbilityCancelled

	//重载以定义此技能具体行为（通过GameplayTask）
    virtual void ActivateAbility(
	    const FGameplayAbilitySpecHandle Handle, 
	    const FGameplayAbilityActorInfo* ActorInfo, 
	    const FGameplayAbilityActivationInfo ActivationInfo, 
	    const FGameplayEventData* TriggerEventData
    ) override;

	//在技能执行完毕后将其关闭。
	//如果技能被取消，`UGameplayAbility` 类会将其作为取消流程的一部分自动处理，
	//但其他情况下，开发者都必须调用C++函数或在技能的蓝图图表中添加节点。
	//如果未能正常结束技能，将导致玩法技能系统认为技能仍在运行
    virtual void EndAbility(
	    const FGameplayAbilitySpecHandle Handle, 
	    const FGameplayAbilityActorInfo* ActorInfo, 
	    const FGameplayAbilityActivationInfo ActivationInfo, 
	    bool bReplicateEndAbility, 
	    bool bWasCancelled
	);

    virtual void OnGiveAbility(
	    const FGameplayAbilityActorInfo* ActorInfo, 
	    const FGameplayAbilitySpec& Spec
    ) override;

    virtual void OnRemoveAbility(
	    const FGameplayAbilityActorInfo* ActorInfo, 
	    const FGameplayAbilitySpec& Spec
    ) override;
    ...
}
```
#### GameplayAbilitySpec
- 具体的技能对象
	- GameplayAbility是一个技能模板，给角色技能的时候是创建了一个GameplayAbilitySpec作为具体的技能对象
	- 在其内部会有一个AbilityInstance变量保存从技能模板生成一个技能实例。
	- ==**FGameplayAbilitySpecHandle**==：是FGameplayAbilitySpec的句柄，内部保存一个唯一的int32变量。
- 在将GA注册到ASC时，实质上是将一个GameplayAbilitySpec放入到ASC中（GiveAbility），下为GameplayAbilitySpec的构造函数参数：
	1. **Ability**: `TSubclassOf<UGameplayAbility>`
	   - 这是指向 `UGameplayAbility` 或其任何子类的类型引用。此参数确定将使用哪种能力。
	   - 通过传入特定的能力类，系统知道要实例化和使用的具体能力。
	2. **Level**: `int32`
	   - 表示能力的级别。能力级别可以影响能力的效力，例如伤害输出、持续时间、冷却时间等。
	   - 级别通常用于在角色升级或通过游戏进度解锁更强版本的能力时调整能力表现。
	3. **InputID**: `int32`
	   - 这是一个与特定玩家输入相关联的标识符，用于激活能力。例如，你可以将不同的能力绑定到不同的按键或游戏控制器按钮。
	   - `InputID` 允许同一个 `AbilitySystemComponent` 管理多个能力，并根据玩家的输入触发相应的能力。
	4. **SourceObject**: `UObject*` (可选)
	   - 指向任何类型的 `UObject` 的指针，通常用于表示能力的来源。例如，它可以是赋予角色此能力的装备、技能书、或其他任何游戏对象。
	   - `SourceObject` 可用于追踪能力的来源，对于实现特定的游戏逻辑或条件判断非常有用。
	- 如：
```cpp
FGameplayAbilitySpec AbilitySpec(MyAbility, AbilityLevel, InputID, SourceObject);
```

#### 配置
- 最重要的是配置相关的Tags
	- 自己的Tag，打断别的技能的tag，阻止别的技能的tag，激活时赋予的tag，激活所需要的tag
![|800](https://pic2.zhimg.com/80/v2-f92065eef4f54437462eb1f2e42b71c1_720w.webp)
- 配置冷却和消耗，需要使用**GameplayEffect**
![](https://pic4.zhimg.com/80/v2-f2d13199575866b4ce3835f3ec473697_720w.webp)
- 实例化策略（Instance Policy）：
	- 不实例化（Non Instanced）：直接使用COD对象，慎用。
	- 为每个Actor实例化（Intanced Per Actor）：每个Actor拥有为自己实例化的能力，这个比较通用。
	- 每次执行实例化（Instanced Per Execution）：每次执行都会实例化一个能力，消耗最大。
#### 定义行为：GameplayTask
- GameplayAbility并不是能执行Tick的游戏对象，而替代这些持续性功能则是使用AbilityTask。
	- 可以为GameplayAbility添加Tick能力
- AbilityTask可以作为Ability蓝图中的一些异步节点，跟Delay节点差不多。
	- 使角色移动
	- 播放Montage动画
	- 等待玩家输入
	- 等待属性被修改等
*ActionRPG项目中提供了多个AbilityTask示例*

## Gameplay效果（GameplayEffect（GE））
- 模拟Buff：用于修改各种数值，一般通过改变**自己**或**目标**的属性值和标签(GameplayTag)来实现。
	- 直接修改作用目标的属性值，比如受伤扣血、嗑药回蓝
	- 永久效果，比如角色本身持续回血回蓝、永久光环
	- 一段时间的效果，比如各种限时的Buff/Debuff
	- 另外，GA的冷却和消耗也是通过GE来进行设置
- **Effect的释放者：Source；Effect的作用目标：Target**
### 管理目标：属性集（AttributeSet）
- ==表示Actor各种 **属性值（GameplayAttributes）** 的集合，保存在ASC中，是GE的主要作用目标。==
- *属性和属性集必须以原生代码创建，无法在蓝图中创建。*
- ASC组件可以拥有多个AttributeSet，但必须是不同类的。
	- 开发者应该从UAttributeSet继承用于创建自己的子类。
	- 建议为所有角色创建一个通用的AttributeSet，再为特殊角色创建额外的AttributeSet。
#### 属性值创建
- 数据结构：FGameplayAttributeData（如下）
	- 每个属性集内的属性都是此类对象
```cpp
FGameplayAttributeData
{
    float BaseValue;
    float CurrentValue;
}
```
#### 设置示例
- ActionRPG中角色的AttributeSet定义如下：
```cpp
//把多个宏合为一个，为属性值添加更多方法
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)

/** This holds all of the attributes used by abilities, it instantiates a copy of this on every character */
UCLASS()
class ACTIONRPG_API URPGAttributeSet : public UAttributeSet
{
    GENERATED_BODY()
public:

    // Constructor and overrides
    URPGAttributeSet();
    virtual void PreAttributeChange(const FGameplayAttribute& Attribute, float& NewValue) override;
    virtual void PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data) override;
    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

    /** Current Health, when 0 we expect owner to die. Capped by MaxHealth */
    UPROPERTY(BlueprintReadOnly, Category = "Health", ReplicatedUsing=OnRep_Health)
    FGameplayAttributeData Health;
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, Health)

    /** MaxHealth is its own attribute, since GameplayEffects may modify it */
    UPROPERTY(BlueprintReadOnly, Category = "Health", ReplicatedUsing=OnRep_MaxHealth)
    FGameplayAttributeData MaxHealth;
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, MaxHealth)

    /** Current Mana, used to execute special abilities. Capped by MaxMana */
    UPROPERTY(BlueprintReadOnly, Category = "Mana", ReplicatedUsing=OnRep_Mana)
    FGameplayAttributeData Mana;
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, Mana)

    /** MaxMana is its own attribute, since GameplayEffects may modify it */
    UPROPERTY(BlueprintReadOnly, Category = "Mana", ReplicatedUsing=OnRep_MaxMana)
    FGameplayAttributeData MaxMana;
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, MaxMana)

    /** AttackPower of the attacker is multiplied by the base Damage to reduce health, so 1.0 means no bonus */
    UPROPERTY(BlueprintReadOnly, Category = "Damage", ReplicatedUsing = OnRep_AttackPower)
    FGameplayAttributeData AttackPower;
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, AttackPower)

    /** Base Damage is divided by DefensePower to get actual damage done, so 1.0 means no bonus */
    UPROPERTY(BlueprintReadOnly, Category = "Damage", ReplicatedUsing = OnRep_DefensePower)
    FGameplayAttributeData DefensePower;
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, DefensePower)

    /** MoveSpeed affects how fast characters can move */
    UPROPERTY(BlueprintReadOnly, Category = "MoveSpeed", ReplicatedUsing = OnRep_MoveSpeed)
    FGameplayAttributeData MoveSpeed;
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, MoveSpeed)

    /** Damage is a 'temporary' attribute used by the DamageExecution to calculate final damage, which then turns into -Health */
    UPROPERTY(BlueprintReadOnly, Category = "Damage")
    FGameplayAttributeData Damage;
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, Damage)

protected:
    /** Helper function to proportionally adjust the value of an attribute when it's associated max attribute changes. (i.e. When MaxHealth increases, Health increases by an amount that maintains the same percentage as before) */
    void AdjustAttributeForMaxChange(FGameplayAttributeData& AffectedAttribute, const FGameplayAttributeData& MaxAttribute, float NewMaxValue, const FGameplayAttribute& AffectedAttributeProperty);

    // These OnRep functions exist to make sure that the ability system internal representations are synchronized properly during replication
    UFUNCTION()
    virtual void OnRep_Health(const FGameplayAttributeData& OldValue);

    UFUNCTION()
    virtual void OnRep_MaxHealth(const FGameplayAttributeData& OldValue);

    UFUNCTION()
    virtual void OnRep_Mana(const FGameplayAttributeData& OldValue);

    UFUNCTION()
    virtual void OnRep_MaxMana(const FGameplayAttributeData& OldValue);

    UFUNCTION()
    virtual void OnRep_AttackPower(const FGameplayAttributeData& OldValue);

    UFUNCTION()
    virtual void OnRep_DefensePower(const FGameplayAttributeData& OldValue);

    UFUNCTION()
    virtual void OnRep_MoveSpeed(const FGameplayAttributeData& OldValue);
};
```

#### 使用
- 将AttributeSet添加到能力组件上（在构造期间）：
```cpp
	//创建属性集实例
	AttributeSet = CreateDefaultSubobject<UMyPlayerAttributeSet>("Attributes");
	//将此属性集附加到ASC上
	AbilitySystemComponent->AddAttributeSetSubobject(AttributeSet);
}```
- 访问：
	- 使用 **Get Float Attribute From Ability System Component** 节点在蓝图中获取ASC中属性集中的值
- ATTRIBUTE_ACCESSORS为属性生成了初始化方法，可按如下调用：
```cpp
MyAttributeSet->InitHealth(100.f);
```
- 生成函数与宏的关系如下：

| 宏                                                            | 生成的辅助函数                                 | 功能                                      |
| ------------------------------------------------------------ | --------------------------------------- | --------------------------------------- |
| `GAMEPLAYATTRIBUTE_PROPERTY_GETTER(UMyAttributeSet, Health)` | `static FGameplayAttribute GetHealth()` | 静态函数从虚幻引擎的反射系统中返回`FGameplayAttribute`结构 |
| `GAMEPLAYATTRIBUTE_VALUE_GETTER(Health)`                     | `float GetHealth() const`               | 返回"生命值"游戏玩法属性的当前值                       |
| `GAMEPLAYATTRIBUTE_VALUE_SETTER(Health)`                     | `void SetHealth(float NewVal)`          | 将"生命值"游戏玩法属性的值设置为`NewVal`               |
| `GAMEPLAYATTRIBUTE_VALUE_INITTER(Health)`                    | `void InitHealth(float NewVal)`         | 将"生命值"游戏玩法属性的值初始化为`NewVal`              |
*通过一个特别的GE来初始化AttributeSet可能会更好。*
- 可以重载一些函数以定义对属性的修改行为

|函数名称|用途|
|---|---|
|PreAttributeChange / PreAttributeBaseChange|这些函数在即将修改属性之前调用。函数旨在实施关于属性值的规则，例如，"生命值必须介于0和最大生命值"之间，并且不得对属性更改触发游戏内响应。|
|PreGameplayEffectExecute|在即将修改属性值之前，此函数可以拒绝或更改拟定修改。|
|PostGameplayEffectExecute|在修改属性值后，此函数可立即对更改做出响应。这通常包括限制属性的最终值或触发对新值的游戏内响应，例如当"生命值"属性降至零时死亡。|
### 使用GE
- UGameplayEffect是==纯数据类==，只建议创建UGameplayEffect的蓝图子类用于配置数据。
- ==FGameplayEffectSpec==是GameplayEffect使用的具体信息，与FGameplayAbilitySpec类似，也就是说我们创建的蓝图只是一个数据模板。  
- 在GameplayAbility或者AbilitySystemComponent中提供了方法用于释放和移除GameplayEffect。下图展示在GameplayAbility中触发。![[Pasted image 20240524114935.png|450]]![[Pasted image 20240524114921.png|725]]
- 
### 配置GE
#### 基础属性
- Duration Policy （持续方式）：3种: Instance（瞬时的）、Infinite（永久的）、HasDuration（限时的）
- Modifiers（修改器）：在这里配置对Attributes的修改，默认提供了多种修改方式。
- Executions（自定义的修改器）：如果Modifiers不能满足，可自定义Calculation特殊计算。
- Conditional Gameplay Effects（附带多个Effect）：可在该Effect释放时，附带额外的Effect
#### Gameplay效果组件
- Gameplay效果包含用于确定Gameplay效果如何呈现的 **Gameplay效果组件** （GEComponents）
	- 细节如下

| **Gameplay效果组件**                              | **说明**                                                    |
| --------------------------------------------- | --------------------------------------------------------- |
| UChanceToApplyGameplayEffectComponent         | 应用Gameplay效果的概率。                                          |
| UBlockAbilityTagsGameplayEffectComponent      | 根据所有者Gameplay效果目标Actor的Gameplay标签，进行Gameplay技能激活阻止处理。     |
| UAssetTagsGameplayEffectComponent             | Gameplay效果资产拥有的标签。这些标签 _不会_ 转移到Actor。                     |
| UAdditionalEffectsGameplayEffectComponent     | 添加尝试在特定条件下激活（或任何条件下都不激活）的其他Gameplay效果。                    |
| UTargetTagsGameplayEffectComponent            | 将标签授予Gameplay效果的目标（有时指所有者）。                               |
| UTargetTagRequirementsGameplayEffectComponent | 指定如果此GE须应用或继续执行，目标（Gameplay效果的拥有者）必须具备的标签要求。              |
| URemoveOtherGameplayEffectComponent           | 基于某些条件移除其他Gameplay效果。                                     |
| UCustomCanApplyGameplayEffectComponent        | 处理CustomApplicationRequirement函数的配置，以查看是否应该应用此Gameplay效果。 |
| UImmunityGameplayEffectComponent              | 免疫会阻止其他GameplayEffectSpecs的应用。                            |
#### 周期性（Period）

配置该Effect是否具有周期性，当Effect是Infinite（永久的）、HasDuration（限时的）时可以设置。
- NeverReset：没有周期
- ResetPeriod：按周期执行，循环效果
- ExecuteAndResetPeriod：按周期执行，循环效果，但会在刚开始时执行一次
#### 叠加（Stacking）和溢出（Overflow）
- 堆叠是指将增益或减益（或Gameplay效果）应用于已携带效果的目标的策略。
- 堆叠还涵盖处理溢出，其中新Gameplay效果应用于原始Gameplay效果已经完全饱和的目标（例如，不断累积的毒药计，仅在溢出后产生一定时间内的毒药伤害）。
- 该系统支持各种堆叠行为，如：
	- 累积效果直到突破阈值。
	- 维持"堆叠计数"，该计数随着每个新应用程序增加，直至达到最大限值。
	- 重置或附加限时效果的时间。
	- 使用单独的计时器独立应用效果的多个实例。

## Gameplay提示（GameplayCue（GC））
- 通常用于触发技能的表现效果（外部事件），如播放粒子特效、声音等。
- ==GAS完全通过GameplayTag来触发GameplayCue==（访问外部事件）
	- 每一个GameplayCue都有一个独一无二的GameplayTag。
### 创建
- 虚幻提供了一个专门用于创建GameplayCue的自定义编辑器GameplayCueEditor，在Window中打开。
	- ==**GameplayCue Tag**==：GameplayCue是以GameplayTag作为唯一的标识，并且Tag必须以**GameplayCue开头**。
	- ==**GameplayCue Handler**==：用于处理该GameplayCue的执行逻辑，需要创建 **GameplayCueNotify** 类，该类需要设置一个 **GampelayTag** 用于关联GamplayCue。
		- 虚幻提供了两个GameplayCueNotify类：
			- **GameplayCueNotifyStatic**：不会在每次触发时都实例化，所以不能在该类中保留一些实时变量。提供了5个函数用于重载
			- **GameplayCueNotifyActor**：会在触发时实例化，所以可以用于保存一些实时变量，并能在Tick中添加更多逻辑。
				- 性能开销更大，用于实现一些相对复杂的GamplayCue逻辑。
		- 所创建的GameplayCueNotify类必须在DefaultGame.ini中指定的文件夹下，GameplayCueManager将搜索这个文件夹加载这些类，开发者可以根据需求修改这个路径。（如图：）![[Pasted image 20240524120546.png|475]]
- 每一个GameplayCue都有一个单独的GameplayTag和GameplayCueNotify类。
### 使用
- GameplayEffect中可以配置当该GameEffect被应用时触发的GameplayCue。
	- 所添加的GameplayCue在GameplayEffect被应用时添加并Activate，在GameplayEffect结束时Remove。如图：![[Pasted image 20240524120930.png]]
- 此外，GameplayCue还可以在GameplayAbility中添加、执行和移除。如图：![[Pasted image 20240524120950.png]]。
# 调试
- 在使用GAS的时候，GAS提供了一些调试信息：
	- 角色拥有的技能和技能的激活状态
	- 角色拥有的GameplayTag
	- 角色当前的GameplayEffect
	- 角色的属性值
## 游戏控制台
- 按~打开游戏控制台，输入ShowDebug AbilitySystem，可打开GAS的debug页面。
	- 方框内是当前GAS的Debug目标，按PageUp和PageDown可切换目标。
	- 可以在控制台输入AbilitySystem.Debug.NextCategory 查看下一页，一共有三页，
		- 每页都会显示角色身上拥有的Tag，
		- 再分别显示AttributeSet、GameplayEffect、GameplayAbility的信息。
- 在控制台中以AbilitySystem.开头的命令可显示GAS中的其它信息
## GameplayDebugger
- GameplayDebugger是虚幻内置的调试器，GAS在GameplayDebugger中添加了一个Abilities类别，用于显示目标Actor的GAS信息，不过没有显示角色的属性值。
- 按下单引号（’）可打开GameplayDebugger，按下小键盘的3可切换Abilities的类别。
- 当前的Debug actor可能不是我们想要调试的目标，可按F8切出去选择其它的Actor作为Debug目标。
