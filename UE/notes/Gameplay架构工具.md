# 断言
对C++的assert（条件为true或停止运行，不会出现在发布代码中）的拓展
## Check族断言
Check族断言在调试（Debug）、开发（Development）、测试（Test）和发布编辑器（Shipping Editor）版本中运行（以"Slow"结尾的宏除外，其仅在调试（Debug）版本中运行）。

| 宏                       | 参数                                 | 行为                                                    |
| ----------------------- | ---------------------------------- | ----------------------------------------------------- |
| `check` 或 `checkSlow`   | `Expression`                       | 若 `Expression` 为false，停止执行                            |
| `checkf` 或 `checkfSlow` | `Expression`、`FormattedText`、`...` | 若 `Expression` 为false，则停止执行并将 `FormattedText` 输出到日志   |
| `checkCode`             | `Code`                             | 在一个只运行一次的do-while循环结构中执行 `Code`；主要用于准备另一个Check所需的信息   |
| `checkNoEntry`          | （无）                                | 若此行被hit，则停止执行，类似于 `check(false)`，但主要用于应不可到达的代码路径      |
| `checkNoReentry`        | （无）                                | 若此行被hit超过一次，则停止执行                                     |
| `checkNoRecursion`      | （无）                                | 若此行被hit超过一次而未离开作用域，则停止执行                              |
| `unimplemented`         | （无）                                | 若此行被hit，则停止执行，类似于 `check(false)`，但主要用于应被覆盖而不会被调用的虚拟函数 |
### 在发布版中运行
定义 `USE_CHECKS_IN_SHIPPING` 以保留一个true值（通常为 `1`），使Check宏可在所有版本中运行。此法在以下情况中十分实用：怀疑Check宏中的代码正在修改值；发现了仅存在于在发布版本中且难以追踪的bug，但认为现有Check宏能找到这些bug。项目发布时应将 `USE_CHECKS_IN_SHIPPING` 设为默认值 `0`。
## Verify族断言
基本同Check族断言一样，但其保证即使在发布版本中，Verify族断言内包裹的表达式依然会运行（Check族则直接忽略）
	应用场景如：若某个函数执行操作，然后返回 `bool` 来说明该操作是否成功，用Check包裹此函数则此函数不会允许，用Verify包裹则此函数会运行

|宏|参数|行为|
|---|---|---|
|`verify` 或 `verifySlow`|`Expression`|若 `Expression` 为false，停止执行|
|`verify` 或 `verifyfSlow`|`Expression`、`FormattedText`、`...`|若 `Expression` 为false，则停止执行并将 `FormattedText` 输出到日志|
### 在发布版中运行
定义 `USE_CHECKS_IN_SHIPPING` 来保留一个true值（通常为 `1`），从而覆盖此行为。在所有其他情况下，Verify宏将计算其表达式，但不会停止执行或将文本输出到日志。
## Ensure族断言
`Ensure`族系类似于`Verify`族系，但可在出现非致命错误时使用。若`Ensure`宏的表达式计算得出的值为`false`，引擎将通知崩溃报告器，但仍会继续运行。为避免崩溃报告器收到太多通知，==Ensure宏在每次引擎或编辑器会话中仅报告一次==。若实际情况需要Ensure宏在每次表达式计算得值为false时都报告一次，则使用"Always"版本的宏。 

|宏|参数|行为|
|---|---|---|
|`ensure`|`Expression`|`Expression` 首次为false时通知崩溃报告器|
|`ensureMsgf`|`Expression`、`FormattedText`、`...`|`Expression` 首次为false时通知崩溃报告器并将 `FormattedText` 输出到日志|
|`ensureAlways`|`Expression`|`Expression` 为false时通知崩溃报告器|
|`ensureAlwaysMsgf`|`Expression`, `FormattedText`, `...`|`Expression` 为false时通知崩溃报告器并将 `FormattedText` 输出到日志|
# Gameplay模块
正如引擎本身由一组模块构成一样，每个游戏也是由一个或多个Gameplay模块构成的（至少要有一个）。
**模块是一组相关类的容器。**
在游戏最终发布时有些模块是游戏需要的，有些是不需要的。*不同的模块可以在不同的时期进行加载*。因此UE4在Unreal Build Tool中引入了模块机制。
![[Pasted image 20240327135711.png]]
通过配置，我们可以很方便的看到这个模块的用途，是作为编辑器的模块，还是作为游戏、客户端、服务器或者是独立程序的一个模块。
## 关于多个模块
### 优势
使用多个游戏性模块会使得连接时间更短，代码迭代速度更快
### 劣势
使用过多的模块，你需要更加频繁地处理 DLL 文件导出 和/或 接口类。对于引擎和编辑器代码来说，做出这种妥协是正确的选择，但对于游戏性代码来说，就不是很合理了。
### 建议做法
==创建一个主要的游戏模块，然后在创建多个额外的游戏相关的模块。==您可以针对这些新模块创建 `*.Build.cs` 文件，然后把到这些模块的引用添加到您的游戏的 `Target.cs` 文件（OutExtraModuleNames 数组）中。在C++代码中，请确保为您的游戏模块使用适当的宏。至少有一个模块必须使用 `IMPLEMENT_PRIMARY_GAME_MODULE` 宏，而所有其他模块应该使用 `IMPLEMENT_GAME_MODULE` 宏。虚幻编译工具将会自动发现这些模块，并编译额外的游戏DLL文件。

虽然确实支持创建==相互依赖的模块==（包括模块彼此间导入和导出函数及数据 -- 比如 Engine 和 UnrealEd 模块），但是这会==对编译时间造成不利影响==，==且有时候可能导致出现变量静态初始化相关的问题==。没有相互依赖的游戏性模块更难进行设计和维护，但模块的的代码可能会比较整洁。
## 创建模块
游戏模块至少要包含一个头文件 (`.h`)、一个 C++ 文件 (`.cpp`) 和一个编译文件 (`*.Build.cs`)。
### 头文件
`头文件` 必须位于模块目录的 `Public` 文件夹中，也就是 `[GameName] \Source\ [ModuleName]\Public` 目录。该文件包含了编译该模块中的类所需的所有头文件 - 包括模块自动生成的头文件。
*实际上似乎不需要放在Public文件夹，直接放在`[GameName] \Source\ [ModuleName]`目录也行，如下：*
![[Pasted image 20240327132511.png]]

```cpp
	#include "Engine.h"
	#include "EnginePrivate.h"
	#include "<ModuleName>Classes.h"
```
![[Pasted image 20240327132823.png]]
### C++文件
`C++ 文件`必须位于模块目录的 `Private` 文件夹中，也就是 `[GameName]\Source[ModuleName]\Private` 目录，用于注册及实现模块。*（同上，似乎不一定要在Private文件夹）*
	在游戏中，至少要使用 `IMPLEMENT_PRIMARY_GAME_MODULE` 注册一个模块。其他模块可以使用另一个可选的 `IMPLEMENT_GAME_MODULE` 方法进行注册。
```cpp
// 包括游戏的头文件 
#include "<ModuleName>.h" 
// 将模块指定为主模块 
IMPLEMENT_PRIMARY_GAME_MODULE( <ModuleName>, "<GameName>" );
```
![[Pasted image 20240327133001.png]]
### 编译文件
`编译文件`位于游戏性模块的根目录中，也就是目录 `[GameName]\Source[ModuleName]`，它定义了 UnrealBuildTool 编译该模块时要使用的一些信息。 
```cpp
using UnrealBuildTool; 
public class <ModuleName>: ModuleRules
{ 
	public <ModuleName>(TargetInfo Target) 
	{ 
		PublicDependencyModuleNames.AddRange( new string[] { "Core", "Engine" } ); 
		PrivateDependencyModuleNames.AddRange( new string[] { "RenderCore" } ); 
	} 
}
```
![[Pasted image 20240327133330.png]]
### INI 文件设置
由于新的游戏性模块包含 UObject 代码，所以需进行一些必要的配置。
*创建第一个模块时这些文件一般会自动配置好，之后的模块可能需要自己进行配置*
1. 需要在 `DefaultEngine.ini` 文件中的几个地方添加该模块：
    `[UnrealEd.EditorEngine]` 部分的 `EditPackages` 数组:
    ```cpp
         [UnrealEd.EditorEngine]
         +EditPackages=<ModuleName>
    
    ``` 
    `[Launch]` 部分:
    ```cpp
         [Launch]
         Module=<ModuleName>
    
    ```
    `[/Script/Engine.UObjectPackages]` 部分的 `NativePackages` 数组:
    ```cpp
         [/Script/Engine.UObjectPackages]
         +NativePackages=<ModuleName>
    ```
# Gameplay标签
一个完全由用户自定义的标签系统，用于对不同的东西进行不同的==标识、分类==。你可以将Gameplay标签应用于项目中的对象，并对其求值以驱动你的Gameplay实现，类似于检查布尔值或标记。==其本质上是多叉树==。
	比如近距离普攻、远距离普攻、技能，就可以分为 Ability.Melee.Close，Ability.Melee.Far，Ability.Skill，这样从第一层知道这三个都是能力（Ability）；从第二层知道前两个是普通攻击（Melee），第三个是技能（SKill）；从第三层知道前两个一个是近距离普攻（Close），一个是远距离普攻（Far）。可以通过这些标识来在代码和蓝图中进行逻辑判断。
- 优点：
	1. 很方便地起到标识、分类的作用
	2. 有成熟完成的匹配、检查、搜索功能
	3. 可以在编辑器中进行可视化编辑
	4. 由于每个Tag都是唯一的，所以在进行网络同步的时候，可以只同步树形结构索引，减少同步量（比同步很长的字符串效率高不少）
	5. 能表达各种不同的层级概念
- 缺点：完全由用户自定义，需要设计一个好的分类结构，才能发挥作用。
## 添加
你必须将Gameplay标签添加到标签字典，以便虚幻引擎识别它们。你可以使用以下某种方法添加（或删除）标签：
- 直接在 **项目设置（Project Settings）** 中添加或删除
- 从 **数据表（Data Table）** 资产导入
- 使用C++定义
以上所有方法都在 **项目设置（Project Settings）** 的 **Gameplay标签（GameplayTags）** 分段中的 **项目（Project）** 标题下设置。
### 在项目设置中添加标签、
定义新Gameplay标签的最简单方式是，直接在 **项目设置（Project Settings）** 中添加。

要在 **项目设置（Project Settings）** 中添加标签，请执行以下操作：
1. 启用 **从配置导入标签（Import Tags From Config）** 。这会导入 `.ini` 文件中的所有Gameplay标签，包括 `Config/DefaultGameplayTags.ini` 以及 `Config/Tags` 中的所有标签。
2. （可选）点击 **添加新Gameplay标签源（Add new Gameplay Tag source）** 按钮，在 `Config/Tags` 中创建新的源 `.ini` 文件来存储Gameplay标签。为项目的各个方面创建单独的源文件，可能对于大型项目的组织和协作很有用。
3. 点击 **Gameplay标签列表（Gameplay Tag List）** 条目旁边的 **管理Gameplay标签（Manage Gameplay Tags）** 按钮。这会打开 **Gameplay标签管理器（Gameplay Tag Manager）** 窗口。
4. 在 **Gameplay标签管理器（Gameplay Tag Manager）** 窗口中，点击左上角的 **添加（Add (+)）** 按钮。
5. 输入所需的 **名称（Name）** 、 **注释（Comment）** 和 **源（Source）** 。注释显示在标签的提示文本上，源是存储标签的 `.ini` 文件。
6. 点击 **添加新标签（Add New Tag）** 按钮。

你可以重命名、删除、复制标签或向其添加新的子标签，方法是在列表中右键点击它并从快捷菜单中选择相应选项。若标签的来源不是 `.ini` 文件，则不能在 **Gameplay标签管理器（Gameplay Tag Manager）** 窗口中重命名或删除。

你可以使用文本编辑器编辑标签 `.ini` 源文件，但你必须重启编辑器才能加载更改。
![[Pasted image 20240327152055.png]]

### 从数据表资产导入标签

你可以使用行类型 `GameplayTagTableRow` 从数据表资产导入Gameplay标签。使用此方法，你可以：
- 在 **数据表编辑器（Data Table Editor）** 中管理标签。
- 在编辑器运行期间更改数据表。
- 通过将 `.csv` 或 `.json` 文件作为数据表导入来添加标签。

要从数据表导入标签，请在 **项目设置（Project Settings）** 中执行以下操作：
1. 点击 **Gameplay标签表列表（Gameplay Tag Table List）** 旁边的 **添加元素（Add Element (+)）** 按钮。
2. 点击新索引的下拉菜单并选择你的数据表。

### 使用C++定义标签

你可以使用 `NativeGameplayTags.h` 中定义的以下宏，通过C++来定义Gameplay标签：
- `UE_DECLARE_GAMEPLAY_TAG_EXTERN` ：在 `.h` 文件中用于声明 `.cpp` 文件中定义的标签。
- `UE_DEFINE_GAMEPLAY_TAG` ：在 `.cpp` 文件中用于定义 `.h` 文件中声明的标签，不带提示文本注释。
- `UE_DEFINE_GAMEPLAY_TAG_COMMENT` ：在 `.cpp` 文件中用于定义 `.h` 文件中声明的标签，带有提示文本注释。
- `UE_DEFINE_GAMEPLAY_TAG_STATIC` ：在 `.cpp` 文件中用于定义仅对定义文件可用的标签。不同于其他 `DEFINE` 宏，这不应该与 `DECLARE` 宏调用配对。

你必须将 `GameplayTags` 模块添加到你的项目的 `Build.cs` 文件，才能在C++中访问Gameplay标签功能。
```cpp
// 在.h文件中 
UE_DECLARE_GAMEPLAY_TAG_EXTERN(Movement_Mode_Walking); 
// 在.cpp文件中 
UE_DEFINE_GAMEPLAY_TAG_COMMENT(
	Movement_Mode_Walking, "Movement.Mode.Walking", "Default Character movement tag"
);
```






## 使用
### 将标签应用于对象
要将标签应用于对象，请执行以下操作：
-  将 **Gameplay标签容器（Gameplay Tag Container）** ([`FGameplayTagContainer`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer))类型变量添加到对象。此变量存储多个Gameplay标签。
-  使用“添加Gameplay标签”（[`AddTag`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer/AddTag)）函数将指定标签添加到容器。
- 还可以使用“删除Gameplay标签”（[`RemoveTag`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer/RemoveTag)）函数从容器删除标签，并使用“附加Gameplay标签容器”（[`AppendTags`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer/AppendTags)）函数将Gameplay标签容器附加到一起。
- 你可以直接使用Gameplay标签（[`FGameplayTag`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTag)）类型变量，但对象往往有多个标签，因此经常需要Gameplay标签容器。
- ==一般而言，C++中的GameplayTag更希望作为类的成员变量，然后在蓝图的细节面板中配置。使用字符串硬编码的GameplayTag可能随着Tag配置文件的更改变得非法。==
### 使用条件函数对标签求值
你可以基于对象的标签来驱动你的Gameplay实现。要对存储在对象的Gameplay标签容器中的标签求值，你可以使用各种条件函数，例如：
- 有标签（[`HasTag`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer/HasTag)）
- 有任何标签（[`HasAny`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer/HasAny)）
- 有所有标签（[`HasAll`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer/HasAll)）
请参阅[`FGameplayTagContainer`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagContainer)C++ API参考和[GameplayTags](https://docs.unrealengine.com/5.3/zh-CN/BlueprintAPI/GameplayTags/)蓝图API参考，了解更多信息。
	除了 `HasAll` 之类的 `All` 函数之外，使用空的Gameplay标签容器作为输入参数调用条件函数会返回false。这是因为，容器中的所有标签在源集内都没有缺失。
### Gameplay标签查询
**Gameplay标签查询（Gameplay Tag Query）** （[`FGameplayTagQuery`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/GameplayTags/FGameplayTagQuery)）类型变量组合了条件函数，以更直白精简的方式建立复杂逻辑。

Gameplay标签查询支持以下表达式：
- **任何标签匹配（Any Tags Match）** ：测试是否能在容器中发现查询中的至少一个标签。
- **所有标签匹配（All Tags Match）** ：测试查询中的所有标签是否都在容器中。如果查询为空，这会返回true。
- **无标签匹配（No Tags Match）** ：测试查询中的所有标签是否都不在容器中。如果查询为空，这会返回true。

此外，Gameplay标签查询支持基于子表达式求值的以下根表达式：
- **任何表达式匹配（Any Expressions Match）** ：测试是否有任何子表达式返回true。
- **所有表达式匹配（All Expressions Match）** ：测试是否所有子表达式都返回true。如果没有子表达式，这会返回true。
- **无表达式匹配（No Expressions Match）** ：测试是否没有子表达式返回true。如果没有子表达式，这会返回true。

最后，面对用于在多个地方执行相同的复杂测试，可以将该测试封装为一个数据，如下图![[Pasted image 20240524105707.png]]


# 日志记录
日志是一种非常实用的调试工具，可以详细说明代码当前的执行逻辑。你可以检查函数之间传递的数据值，并报告潜在的问题。
- 虚幻引擎中的日志功能提供了多种方法，来有序记录运行时特定时刻的事件、函数调用和变量值。
- 请前往 **窗口（Window）** > **输出日志（Output Log）** 查看虚幻编辑器中的日志。
- 日志保存在项目 `Saved/Logs` 目录的 `.txt` 文件中
## UE_LOG
**UE_LOG** 是一个将格式化消息记录到日志文件中的宏。（使用C的printf）
```cpp
UE_LOG(LogTemp, Warning, TEXT("Hello World"));
```
- 第一个输入参数 `LogTemp` 是提供给 `DEFINE_LOG_CATEGORY` 宏的类别名称。你可以在位于 `CoreGlobals.h` 的引擎中找到这些类别。可以自行创建自定义日志记录类别。  
- 第二个输入参数 `Warning` 是一个日志详细级别，用于将警告打印到控制台和日志文件中。你可以设置不同的日志详细程度，调整日志的换行模式，或者设置日志的文本颜色。   
- 第三个输入参数 `Text` 是C语言库函数printf样式中字符串文字的格式。
### 自定义日志类别
你可以自行定义日志类别，并将其用在C++代码示例中。如果你的示例有多个文件或框架需要进行不同的分类，此功能可能会很有用。 

在相关的头文件中，在include指令下方添加以下内容：
```cpp
DECLARE_LOG_CATEGORY_EXTERN(<LOG_CATEGORY>, <VERBOSITY_LEVEL>, All);
```
其中 `<LOG_CATEGORY>` 是你的自定义日志类别字符串，`<VERBOSITY_LEVEL>`是日志详细程度

在相关的C++文件中，在include指令下方添加以下内容：
```cpp
DEFINE_LOG_CATEGORY(<LOG_CATEGORY>);
```

现在，你可以在C++文件代码中使用此类别，如下所示：
```cpp
UE_LOG(<LOG_CATEGORY>, <VERBOSITY_LEVEL>, TEXT("My log string."));
```
### 日志详细级别
**ELogVerbosity** 是一个定义日志记录系统日志详细级别的枚举。它定义了额外的非日志详细级别，允许给定日志换行或设置日志文本的颜色。

| 枚举                | 说明                                                        |
| ----------------- | --------------------------------------------------------- |
| 致命（Fatal）         | 始终将致命错误打印到控制台和日志文件，即使禁用日志记录，也会出现崩溃。                       |
| 错误（Error）         | 将错误打印到控制台和日志文件。Commandlet和编辑器会收集并报告错误。错误消息导致commandlet故障。 |
| 警告（Warning）       | 将警告打印到控制台和日志文件。Commandlet和编辑器会收集并报告警告。                    |
| 显示（Display）       | 将消息打印到控制台和日志文件。                                           |
| 日志（Log）           | 将消息打印到日志文件，但不打印到控制台。                                      |
| 冗长（Verbose）       | 如果为给定类别启用了冗长日志记录，则将冗长消息打印到日志文件。 这通常用于详细日志记录。              |
| 极其冗长（VeryVerbose） | 将冗长消息打印到日志文件。如果启用了极其冗长日志记录，则这将用于详细日志记录，否则将产生垃圾信息输出。       |

| 日志详细级别            | 打印在控制台中 | 打印在编辑器日志中 | 文本颜色 | 其他信息                 |
| ----------------- | ------- | --------- | ---- | -------------------- |
| 致命（Fatal）         | 是       | 不适用       | 不适用  | 会话崩溃。                |
| 错误（Error）         | 是       | 是         | 红色   | 不适用                  |
| 警告（Warning）       | 是       | 是         | 黄色   | 不适用                  |
| 显示（Display）       | 是       | 是         | 灰色   | 不适用                  |
| 日志（Log）           | 否       | 是         | 灰色   | 不适用                  |
| 冗长（Verbose）       | 否       | 否         | 不适用  | 不适用                  |
| 极其冗长（VeryVerbose） | 否       | 否         | 不适用  | 可使用日志掩码和特殊枚举值设置文本颜色。 |
下面是一些日志掩码和特殊枚举值示例(极其冗长的)：
```cpp
VeryVerbose,
NumVerbosity,
VerbosityMask	= 0xf,
SetColor		= 0x40, // not actually a verbosity, used to set the color of an output device 
BreakOnLog		= 0x80
```
### 日志记录文字格式
#### Fstring
```cpp
UE_LOG(LogTemp, Warning, TEXT("An Actor's name is %s"), *ExampleActor->GetName());
```
#### 布尔
```cpp
UE_LOG(LogTemp, Warning, TEXT("The boolean value is %s"), ( bExampleBool ? TEXT("true"): TEXT("false") ));
```
#### 整型
```cpp
UE_LOG(LogTemp, Warning, TEXT("The integer value is: %d"), ExampleInteger);
```
#### 浮点
```cpp
UE_LOG(LogTemp, Warning, TEXT("The float value is: %f"), ExampleFloat);
```
#### Fvector
```cpp
UE_LOG(LogTemp, Warning, TEXT("The vector value is: %s"), *ExampleVector.ToString());
```
#### 多个说明符
```cpp
UE_LOG(LogTemp, Warning, TEXT("Current values are: vector %s, float %f, and integer %d"), *ExampleVector.ToString(), ExampleFloat, ExampleInteger);
```
## UE_LOGFMT
**UE_LOGFMT** 会记录结构化日志事件，支持 **位置（Positional）** 或 **具名（Named）** 参数，但不能混合使用两种类型。要使用此宏，你需要包含 `Logging/StructeredLog.h` 库声明。（使用C++的format）
### 位置（Positional）
使用位置参数时，字段值必须与格式引用的字段完全匹配。如：
```cpp
UE_LOGFMT(
	LogCore, 
	Warning, 
	"Loading `{Name}` failed with error {Error}", 
	Package->GetName(),  
	ErrorCode
);
```
### 具名（Named）
使用具名参数时，字段值必须包含格式引用的每个字段。顺序无关紧要，而且允许使用额外字段。如：
```cpp
UE_LOGFMT(
	LogCore, 
	Warning, 
	"Loading `{Name}` failed with error {Error}",
	("Name", Package->GetName()), 
	("Error", ErrorCode),
	("Flags", LoadFlags)
);
```
字段名称必须匹配`[A-Za-z0-9_]+`格式，并且在此日志事件中必须唯一。字段值使用SerializeForLog或运算符 `<<(FCbWriter&, FieldType)` 进行序列化。
- **类别名称（CategoryName）** ：DECLARE_LOG_CATEGORY_* 声明的日志类别的名称。
- **冗长度（Verbosity）** ：`ELogVerbosity` 中的日志详细级别的名称。
- **格式（Format）** ：以 `FLogTemplate` 样式格式化字符串。 
- **字段`[0-16]`（Fields`[0-16]`）** ： 0到16字段或字段值。


## 屏幕调试信息
  
```cpp
if (GEngine) 
{ 
	GEngine->AddOnScreenDebugMessage(
		-1, 
		5.f, 
		FColor::White, 
		TEXT("This is an Example on-screen debug message.")
	); 
}
```
- 第一个输入参数 `key` 会获取一个唯一的整型值，用于防止同一消息被多次添加。 
- 第二个输入参数 `TimeToDisplay` 会获取一个浮点值，用于表示消息在显示多少秒后消失。 
- 第三个输入参数 `DisplayColor` 用于指定文本显示的颜色。  
- 第四个输入参数 `DebugMessage` 是要显示的消息。你可以像使用日志那样，在屏幕调试消息中使用格式说明符和变量。
# 类型转换
关于 UE 的 Cast ，我们有以下几点总结：
	针对 UE UObject 类型的转换，我们务必使用内置的 `Cast<T>`，而不是手动使用 `static_cast<T>`
	`Cast<T>` 运行时的消耗最快 O(1)，最慢则是 O(depth(InheritanceTree))
	`Cast<T>` 压根就不会使用 C++ 的 dynamic_cast ，而是先检测类型安全，然后调用 C Style cast
	`Cast<T>` 转换失败返回nullptr