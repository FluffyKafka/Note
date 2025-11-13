## 数据表
### 设置数据表
在设计师将CSV文件导入到数据表之前，程序员必须创建==行容器==，告诉引擎如何解释数据。
- 定义行容器：定义一个继承自`FTableRowBase`的`UStruct`
	- 第一个属性标识行（其被命名为“Name”）
	- 后续所有属性解释列
如：
```C++
/** 用于定义数据表的结构体 */
	USTRUCT(BlueprintType)
	struct FLevelUpData : public FTableRowBase
	{
		GENERATED_USTRUCT_BODY()
	public:
		FLevelUpData()
		: XPtoLvl(0)
		, AdditionalHP(0)
		{}
 
		/ ** "Name"一列中的字段表示当前的经验等级 * /
 
		/ ** 升级到下一级所需的经验值 * /
		UPROPERTY(EditAnywhere, BlueprintReadWrite, Category=LevelUp)
		int32 XPtoLvl;
 
		/ ** 升级后获得生命值加成 * /
		UPROPERTY(EditAnywhere, BlueprintReadWrite, Category=LevelUp)
		int32 AdditionalHP;
 
		/ ** 升级成就图标 * /
		UPROPERTY(EditAnywhere, BlueprintReadWrite, Category=LevelUp)
		TSoftObjectPtr<UTexture> AchievementIcon;
	};
```
对应的csv
```C++
Name,XPtoLvl,AdditionalHP,AchievementIcon
1,0,0,"Texture2d'/Game/Textures/AchievementIcon1'"
2,1000,9,"Texture2d'/Game/Textures/AchievementIcon2'"
3,1000,10,"Texture2D'/Game/Textures/AchievementIcon3'"
4,1500,12,"Texture2D'/Game/Textures/AchievementIcon4'"
5,2000,14,"Texture2D'/Game/Textures/AchievementIcon5'"
```
*此处的双引号对于能否正确导入属性很重要。如果不使用双引号，此处导入的内容会变为 `Texture2d` 。*
### 导入数据表
1. 使用 `.csv` 扩展名从Excel或其他电子表格软件保存你的文件。
2. 打开虚幻编辑器，并点击**内容浏览器（Content Browser）** 中的 **导入（Import）** 。 
3. 找到并选择你想导入为DataTable的CSV文件。你可以选择以下 **导入为（Import As）** 选项：
    - **数据表（DataTable）**
    - **曲线表（CurveTable）**
    - **浮点曲线（Float Curve）**
    - **向量曲线（Vector Curve）**
    - **线性颜色曲线（Linear Color Curve）**
    ![](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/734fb65d-dca0-484d-8f8f-a47da4790532/importas.png)
4. 你可以在下拉菜单中选择 **数据表行类型（DataTable Row Type）**。
    ![](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/94981dfb-afa9-498f-8d31-002b76e529c3/datarowtype.png)
5. 有更多 **导入选项（Import Options）** 可供使用：
    ![](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/f89bb08d-661e-49b3-9261-adce8c5b9feb/importoptions.png)

|导入选项|说明|
|---|---|
|**忽略额外字段（Ignore Extra fields）**|设置为true可忽略导入数据中的额外字段，如果设置为false，将对此发出警告|
|**忽略缺失字段（Ignore Missing Fields）**|设置为true可忽略本该出现但实际缺失的字段，如果设置为false，将对此发出警告|
|**导入密钥字段（Import Key Field）**|导入数据中要用作密钥的显式字段。如果为空，将对 `.JSON` 使用Name，并对 `.CSV` 使用找到的字段|

1. 这将在 **内容浏览器（Content Browser）** 的当前目录中创建DataTable对象。
    ![](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/cd9ae647-d400-408f-9228-2c51add8e6c3/datatableobject.png)
1. 你可以 **双击** 对象以在编辑器中查看DataTable的内容。你可以 **右键点击** 对象并从菜单中选择 **重新导入（Reimport）** 来更新该对象。
    [![](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/c22581d9-580b-47e0-b9a8-169577e73035/datatableview.png)](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/c22581d9-580b-47e0-b9a8-169577e73035/datatableview.png)
## 曲线表
- 数据形式：
	- 仅支持浮点类型
	- 第一列名为"名称（Name）"，这一列中的名称可供游戏访问各行。
	- 第一列之后的每个列标题将存储用于绘制曲线的X轴变量。
		- 此标题下的数据是给定行的Y轴值
（不同等级下的伤害数据：）

| |0|1|2|3|
|---|---|---|---|---|
|Melee_Damage|15|20|25|30|
|Melee_KnockBack|1|2|4|8|
|Melee_KnockBackAngle|10|45|60|65|
|Melee_StunTime|0|1|5|7|
- 在UE中创建曲线表：在内容浏览器中找到 **杂项（Miscellaneous）** 分段，创建曲线表
- 向UE导入导入曲线表：与导入数据表的过程基本相同
## 使用数据
要使用这些表格中的数据，必须放置一个Blueprint-exposed变量，
- **FDataTableRowHandle**：数据表
- **FCurveTableRowHandle**：曲线表
这将公开一个具有两个子字段的数据字段：
- **DataTable/CurveTable**：用于保存数据的表格的引用
- **RowName**：第一列中的不同数据行的名称/标题
句柄结构提供了辅助函数 `FindRow()` 和 `GetCurve()` ，可用于检索填充了数据的结构体或曲线。
- `FCurveTableRowHandle` 将返回 `FRichCurve` 指针
- `FDataTableRowHandle`将允许指定模板函数调用中的结构体。该结构可以是最终结构或继承层级中的任意父结构。
*返回的所有结构和曲线在缓存时都不应超出函数的本地范围。若表格通过重新导入而刷新，这可以保证数据更改立即生效，不会访问无效的指针。*
## UE实验功能与Bata功能（仅列举）
- 数据注册表
	- [虚幻引擎数据注册表快速入门 | 虚幻引擎 5.3 文档 | Epic Developer Community (epicgames.com)](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/quick-start-guide-for-unreal-engine-data-registries?application_version=5.3)
