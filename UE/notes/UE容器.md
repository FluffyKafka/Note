# TArray
**（对标std::vector）**
`TArray` 类型由两大属性定义：元素类型和可选分配器。
	**元素类型**是存储在数组中的对象类型。`TArray` 被称为同质容器。换言之，其所有元素均完全为相同类型。==单个 `TArray` 中不能存储不同类型的元素。==
	**分配器**常被省略，默认为最常用的分配器。==其定义对象在内存中的排列方式；以及数组如何进行扩展，以容纳更多的元素。==若默认行为不符合要求，可选取多种不同的分配器，或自行编写。
`TArray` 为数值类型。意味其与其他内置类型（如 `int32` 或 `浮点`）的处理方式相同。
==其设计时未考虑扩展问题，因此建议在实际操作中勿使用 `新建（new）` 和 `删除（delete）` 创建或销毁 `TArray` 实例。==
元素也为数值类型，为容器所拥有。`TArray` 被销毁时其中的元素也将被销毁。若在另一TArray中创建TArray变量，其元素将复制到新变量中，且不会共享状态。
## 创建
（未指定分配器）
```C++
TArray<int32> IntArray;
```
## 填充
### 填充数个重复元素
```C++
IntArray.Init(10, 5); 
// IntArray == [10,10,10,10,10]
```
### 在数组末尾新建对象
Add和Emplce
	`Add`（或 `Push`）将元素类型的实例复制（或移动）到数组中
	`Emplace` 使用给定参数构建元素类型的新实例
	可将 `Add` 用于浅显类型
	将 `Emplace` 用于其他类型。
	`Emplace` 的效率始终高于 `Add`（没有临时变量），但 `Add` 的可读性可能更好。
```C++
TArray<FString> StrArr; 
StrArr.Add (TEXT("Hello")); //`Add` 将用字符串文字创建临时 `FString`，然后将该临时 `FString` 的内容移至容器内的新 `FString` 中
StrArr.Emplace(TEXT("World")); //`Emplace` 将用字符串文字直接新建 `FString`
//Emplace避免了创建临时变量
// StrArr == ["Hello","World"]
```
### 一次性添加其他TArray或C风格Array中的多个元素
```C++
FString Arr[] = { TEXT("of"), TEXT("Tomorrow") }; 
StrArr.Append(Arr, ARRAY_COUNT(Arr)); 
// StrArr == ["Hello","World","of","Tomorrow"]
```
### 唯一性添加
仅在尚不存在等值元素时，`AddUnique` 才会向容器添加新元素。使用`运算符==`检查等值性
```C++
StrArr.AddUnique(TEXT("!")); 
// StrArr == ["Hello","World","of","Tomorrow","!"] 
StrArr.AddUnique(TEXT("!")); 
// StrArr is unchanged as "!" is already an element
```
### 指定位置添加
```C++
StrArr.Insert(TEXT("Brave"), 1); //添加后Brave应在1号位
// StrArr == ["Hello","Brave","World","of","Tomorrow","!"]
```
## 设置TArray大小
`SetNum` 函数可直接设置数组元素的数量。
	==如新数量大于当前数量，则使用元素类型的默认构造函数新建元素==
	如新数量小于当前数量，`SetNum` 将移除元素。
```cpp
StrArr.SetNum(8);
// StrArr == ["Hello","Brave","World","of","Tomorrow","!","",""]
```
## 交换
`Swap` 和 `SwapMemory` 函数均接受两个指数并交换此类指数上的元素值。这两个函数相同，不同点是 `Swap` 会对指数执行额外的错误检查，并断言索引是否超出范围。
## 访问
访问方式同vector，一共三种
	range-base for
	下标迭代（UE中的`[]`也有执行范围检查，超出范围将导致运行时错误）
	迭代器迭代
### 数组长度
```C++
int32 size = StrArr.Num()；
```
### 起始位置迭代器
==注意到：UE的迭代器有进行范围检查，若对指向最后一个元素的迭代器进行++，其将被设置为nullptr==
```C++
auto It = StrArr.CreateConstIterator();//cbegin()
auto It = StrArr.CreateIterator();//begin()
```
```C++
for (auto It = StrArr.CreateConstIterator(); It; ++It) //用迭代器迭代
```
## 排序
可提供自定义比较函数
```C++
//此函数使用`快速排序`实现
StrArr.Sort();
StrArr.Sort([](const FString& A, const FString& B) { return A.Len() < B.Len(); });
//堆排序
StrArr.HeapSort([](const FString& A, const FString& B) { return A.Len() < B.Len(); });
//归并排序（稳定）
StrArr.StableSort([](const FString& A, const FString& B) { return A.Len() < B.Len(); });
```
## 查询
### 数组长度
```C++
int32 Count = StrArr.Num();
```
### 获取底层数组指针
如需直接访问数组内存（如确定C类API的互操作性），可使用 `GetData` 函数将指针返回到数组中的元素。仅在数组存在且未执行更改数组的操作时，此指针方有效。
```cpp
	FString* StrPtr = StrArr.GetData();
	// StrPtr[0] == "!"
	// StrPtr[1] == "of"
	// ...
	// StrPtr[5] == "Tomorrow"
	// StrPtr[6] - undefined behavior
```
### 元素大小
```C++
uint32 ElementSize = StrArr.GetTypeSize(); 
// ElementSize == sizeof(FString)
```
### 检查下标有效性
```C++
bool bValidM1 = StrArr.IsValidIndex(-1);
```
### 元素访问
`[]`返回元素的引用（若为常数组则返回常引用）（有边界检查）
`Last` 函数从数组末端反向索引
`Top` 实现堆行为（不接受索引）
```cpp
	FString ElemEnd  = StrArr.Last();
	FString ElemEnd0 = StrArr.Last(0);
	FString ElemEnd1 = StrArr.Last(1);
	FString ElemTop  = StrArr.Top();
	// ElemEnd  == "Tomorrow"
	// ElemEnd0 == "Tomorrow"
	// ElemEnd1 == "World"
	// ElemTop  == "Tomorrow"
```
### 询问数组是否包含某元素
#### 指定元素
```C++
bool bHello = StrArr.Contains(TEXT("Hello"));
```
#### 指定谓词
```C++
bool bLen5 = StrArr.ContainsByPredicate([](const FString& Str){ return Str.Len() == 5; });
```
### 查询元素
#### 查询首个符合元素
```cpp
int32 Index;
if (StrArr.Find(TEXT("Hello"), Index))//不存在返回False
{
	// Index == 3
}
//或
int32 Index2 = StrArr.Find(TEXT("Hello"));//不存在时返回INDEX_NONE值
```
#### 查询最后一个符合元素
```cpp
int32 IndexLast;
if (StrArr.FindLast(TEXT("Hello"), IndexLast))//不存在返回False
{
	// IndexLast == 3, because there aren't any duplicates
}
//或
int32 IndexLast2 = StrArr.FindLast(TEXT("Hello"));//不存在时返回INDEX_NONE值
```
#### 对任意类型搜索（定义了`运算符==`）
Find族函数将参数转换为自己元素的类型后再进行比较（多产生一个临时对象）
若存在`运算符==(ElementType, KeyType)` 的键类型。`IndexOfByKey` 将返回找到的==首个元素==的索引；如未找到元素，则返回 `INDEX_NONE`
```cpp
int32 Index = StrArr.IndexOfByKey(TEXT("Hello"));
// Index == 3
```
#### 谓词搜索
`IndexOfByPredicate` 函数用于查找与特定谓词匹配的首个元素的索引；如未找到，同样返回特殊 `INDEX_NONE` 值
```cpp
int32 Index = StrArr.IndexOfByPredicate([](const FString& Str){
	return Str.Contains(TEXT("r"));
});
// Index == 2
```
#### 返回指针的搜索
找不到返回nullptr
```cpp
	auto* OfPtr  = StrArr.FindByKey(TEXT("of")));
	auto* ThePtr = StrArr.FindByKey(TEXT("the")));
	// OfPtr  == &StrArr[1]
	// ThePtr == nullptr
```
#### 返回指针的谓词搜索
```cpp
auto* Len5Ptr = StrArr.FindByPredicate([](const FString& Str){
	return Str.Len() == 5;
});
auto* Len6Ptr = StrArr.FindByPredicate([](const FString& Str){
	return Str.Len() == 6;
});
// Len5Ptr == &StrArr[2]
// Len6Ptr == nullptr
```
### 基于谓词的筛选
返回符合条件的元素组成的新数组
```cpp
auto Filter = StrArray.FilterByPredicate([](const FString& Str){
	return !Str.IsEmpty() && Str[0] < TEXT('M');
});
```
## 移除
### 移除所有相等元素
```C++
// ValArr == [10,20,30,5,10,15,20,25,30] 
ValArr.Remove(20); 
// ValArr == [10,30,5,10,15,25,30]
```
### 移除首个匹配元素
```cpp
ValArr.RemoveSingle(30);
// ValArr == [10,5,10,15,25,30]
```
### 按下标移除元素
提供非法下标将导致运行时错误
```cpp
ValArr.RemoveAt(2); // Removes the element at index 2
// ValArr == [10,5,15,25,30]
```
### 谓词移除
```cpp
ValArr.RemoveAll([](int32 Val) {return Val % 3 == 0;});
// ValArr == [10,5,25]
```
### 开销更小的移除
上述四种都将导致在删除某个元素时，后续所有元素前移，开销较大
下列三个函数直接将数组末尾元素交换到删除元素位置，避免了前移，减小了开销，但元素顺序将被改变
```cpp
// ValArr2 == [0,1,2,3,4,0,1,2,3,4]
ValArr2.RemoveSwap(2);
// ValArr2 == [0,1,4,3,4,0,1,3]
ValArr2.RemoveAtSwap(1);
// ValArr2 == [0,3,4,3,4,0,1]
ValArr2.RemoveAllSwap([](int32 Val) {return Val % 3 == 0;});
// ValArr2 == [1,4,4]
```
### 清空数组
```cpp
ValArr2.Empty();
// ValArr2 == []
```
## 数组间操作
### 连接
```cpp
ValArr4 += ValArr3;
```
### 移动语义
移动后，源数组必定为空
```cpp
ValArr3 = MoveTemp(ValArr4);
// ValArr3 == [5,2,3,1,2,3]
// ValArr4 == []
```
### 比较
`运算符==` 和 `运算符!=` 可对数组进行比较。
只有元素的顺序和数量相同时，两个数组才被视为相同。元素通过其自身的 `运算符==` 进行比较：
## 堆操作
==以下所有函数都可以使用二元谓词自定义比较，但需注意所有函数必须使用同一谓词==
### 生成堆
调用 `Heapify` 函数可将现有数组转换为堆。此会重载为是否接受谓词，无谓词的版本将使用元素类型的 `运算符<` 确定排序：
```cpp
	HeapArr.Heapify();
```
### Push
```cpp
HeapArr.HeapPush(4);
```
### Pop
```cpp
int32 TopNode; 
HeapArr.HeapPop(TopNode); //会通过引用参数返回值
// TopNode == 1
HeapArr.HeapPopDiscard();//仅移除
```
### 移除堆中指定下标元素
`HeapRemoveAt` 将删除数组中给定索引处的元素，然后重新排列元素，对堆进行维护：
```cpp
	HeapArr.HeapRemoveAt(1);
```
### 查看堆顶
```cpp
int32 Top = HeapArr.HeapTop();
```
## 调整预留空位（Slack）
调整动态数组的预留位数
Slack表示当前未被使用的空格数
### 获取Slack
```cpp
int32 Slack = SlackArray.GetSlack();
```
### 获取动态数组当前总大小（包括Slack）
```cpp
int32 Max = SlackArray.Max();//Max = Num + Slack
```
### 清空数组但预留Slack
#### 保证Slack值等于要求值（释放内存或申请内存）
```cpp
SlackArray.Empty(); 
// SlackArray.GetSlack() == 0 
// SlackArray.Num() == 0 
// SlackArray.Max() == 0
SlackArray.Empty(3); 
// SlackArray.GetSlack() == 3 
// SlackArray.Num() == 0 
// SlackArray.Max() == 3
```
#### 只保证Slack大于等于要求值（只申请内存）
```cpp
SlackArray.Reset(0);
// SlackArray.GetSlack() == 3
// SlackArray.Num()      == 0
// SlackArray.Max()      == 3
SlackArray.Reset(10);
// SlackArray.GetSlack() == 10
// SlackArray.Num()      == 0
// SlackArray.Max()      == 10
```
### 移除所有Slack
```cpp
	SlackArray.Add(5);
	SlackArray.Add(10);
	SlackArray.Add(15);
	SlackArray.Add(20);
	// SlackArray.GetSlack() == 6
	// SlackArray.Num()      == 4
	// SlackArray.Max()      == 10
	SlackArray.Shrink();
	// SlackArray.GetSlack() == 0
	// SlackArray.Num()      == 4
	// SlackArray.Max()      == 4
```
## TArray内存管理低级接口
本质上，TArray是其所管理的内存的一个包装器。其使得其包装的内存区域显示出特定的行为。有时候，为了性能考虑，我们希望更直接地管理内存。
	==利用以下函数可在较低级别快速访问 `TArray` 及其数据，但若利用不当，可能会导致容器无效和未知行为。在调用此类函数后（但在调用其他常规函数前），可决定是否将容器返回有效状态。==
	==应谨慎使用"Uninitialized"和"Zeroed"函数族。如函数类型包含要构建的成员或未处于有效按位清零状态的成员，可导致数组元素无效和未知行为。此类函数适用于固定的数组类型，例如FMatrix和FVector。==
### 分配未初始化空间
`AddUninitialized` 和 `InsertUninitialized` 函数可将未初始化的空间添加到数组。其行为和`Add`和`Insert`一致，但==不调用构造函数（仅分配空间）==
**用例：**
```cpp
//将数组直接转移到容器中
int32 SrcInts[] = { 2, 3, 5, 7 }; 
TArray<int32> UninitInts; 
UninitInts.AddUninitialized(4); //为数组中地4个对象预留空间
FMemory::Memcpy(UninitInts.GetData(), SrcInts, 4*sizeof(int32));//直接将它们放入容器中

//保留计划自行构建对象所需内存
TArray<FString> UninitStrs;
UninitStrs.Emplace(TEXT("A"));
UninitStrs.Emplace(TEXT("D"));
// UninitStrs == ["A","D"]
UninitStrs.InsertUninitialized(1, 2);
// UninitStrs == ["A",?,?,"D"]
new ((void*)(UninitStrs.GetData() + 1)) FString(TEXT("B"));
new ((void*)(UninitStrs.GetData() + 2)) FString(TEXT("C"));
// UninitStrs == ["A","B","C","D"]
```
### 分配零空间（所有变量值为0）
`AddZeroed` 和 `InsertZeroed` 的工作方式相似，不同点是会将添加/插入的空间字节清零：
```cpp
	struct S
	{
		int32 Int;
		void* Ptr;
		float Flt;
	};
	TArray<S> SArr;
	SArr.AddZeroed();
	// SArr == [{ Int:0, Ptr: nullptr, Flt:0.0f }]
```
### 改变数组大小（未初始化和清零版）
`SetNumUninitialized` 和 `SetNumZeroed` 函数的工作方式与 `SetNum` 类似，不同之处在于新数量大于当前数量时，将保留新元素的空间为未初始化和按位归零。与 `AddUninitialized` 和 `InsertUninitialized` 函数相同，必要时需将新元素正确构建到新空间中：
# TMap
**（对标std::unordered_map）**
`TMap` 与 `TSet` 类似，它们的结构均基于对键进行==散列运算==。但与 `TSet` 不同的是，此容器将数据存储为键值对（`TPair<KeyType, ValueType>`），只将键用于存储和获取。
	==由于进行散列，一旦修改了`TMap` 或 `TSet`，那么之前获取的关于它们的指针就可能失效（重散列），故不应继续使用==

`Map`有两种类型：`TMap` 和 `TMultiMap`。两者之间的不同点是，`TMap` 中的键是唯一的，而`TMultiMap` 可存储多个相同的键。在 `TMap` 中添加新的键值时，若所用的键与原有的对相同，新对将替换原有的对。在 `TMultiMap` 中，容器可以同时存储新对和原有的对。

==`TMap` 是散列容器，这意味着键类型必须支持 `GetTypeHash` 函数，并提供 `运算符==` 来比较各个键是否等值。==

`TMap` 也可使用任选分配器来控制内存分配行为。但不同于 `TArray`，这些是set分配器，而不是 `FHeapAllocator` 和 `TInlineAllocator` 之类的标准UE4分配器。==set分配器（`TSetAllocator`类）定义Map应使用的散列桶数量，以及应使用哪个标准UE4分配器来存储散列和元素。==

`KeyFuncs` 是最后一个 `TMap` 模板参数，该参数告知映射如何从元素类型获取键，如何比较两个键是否相等，以及如何对键进行散列计算。这些参数有默认值，它们只会返回对键的引用，使用 `运算符==` 确定相等性，并调用非成员 `GetTypeHash` 函数进行散列计算。如果您的键类型支持这些函数，可使用它作为映射键，不需要提供自定义 `KeyFuncs`。
## 自定义键类型
一般情况下，键类型必须定义`operator ==`和非成员 `GetTypeHash` 重载
亦可自定义`KeyFuncs`，为键类型创建 `KeyFuncs`。
==为此必须定义两个typedef和三个静态函数==
- `KeyInitType` —— 用于传递键的类型。
- `ElementInitType` —— 用于传递元素的类型。
- `KeyInitType GetSetKey(ElementInitType Element)` —— 返回元素的键。
- `bool Matches(KeyInitType A, KeyInitType B)` —— 如果 `A` 和 `B` 等值将返回 `true`，否则返回 `false`。
- `uint32 GetKeyHash(KeyInitType Key)` —— 返回 `Key` 的散列值。
**注意点：**
- ==在自行设置KeyFuncs时，要注意 `TMap` 假设两个项目使用 `Matches` 比较的结果相等，则它们会从 `GetKeyHash` 返回相同的值。==
- ==如果对现有映射元素的键进行的修改将会改变来自这两个函数中任一个的结果，那么系统会将这种修改视作未定义的行为，因为这会使映射的内部散列失效。这些规则也适用于使用默认 `KeyFuncs` 时 `运算符==` 和 `GetKeyHash` 的重载。==
### 定义KeyFuncs
```cpp
struct FMyStruct
{
	// 唯一标识符
	FString UniqueID; 
	// 与身份无关的其他数据
	float SomeFloat; 
	explicit FMyStruct(float InFloat): 
		UniqueID (FGuid::NewGuid().ToString()) , SomeFloat(InFloat) 
	{ } 
};
//`GetTypeHash` 和 `运算符==` 不适用于此
	// 因为 `运算符==` 为实现通用目的不应忽略任何类型的数据，
	// 但同时又需要如此才能与 `GetTypeHash` 的行为保持一致，后者只关注 `UniqueID` 字段。

template <typename ValueType> 
struct TMyStructMapKeyFuncs: 
	BaseKeyFuncs<TPair<FMyStruct, ValueType>, FString>
	//继承BaseKeyFuncs，其帮助定义某些类型，包括 `KeyInitType` 和 `ElementInitType`。
		//第一个模板参数是TMap的元素类型（TPair）
			//将键类型设置为FMyStruct，将值类型设置为模板参数（任何类都可作为值）
		//第二个模板参数是键类型（指作为唯一标识符的类型）
{ 
private: 
	typedef BaseKeyFuncs<TPair<FMyStruct, ValueType>, FString> Super; 
	
public: 

	typedef typename Super::ElementInitType ElementInitType; 
	typedef typename Super::KeyInitType KeyInitType;

	//定义三个必须的静态函数
	//此函数用于返回TMap元素的键（这里直接返回其唯一标识符）
	static KeyInitType GetSetKey(ElementInitType Element) 
	{ 
		return Element.Key.UniqueID; 
	} 
	//此函数用于比较两个键是否相等
	static bool Matches(KeyInitType A, KeyInitType B) 
	{ 
		return A.Compare(B, ESearchCase::CaseSensitive) == 0; 
	} 
	//接受一个键并返回其散列值
	static uint32 GetKeyHash(KeyInitType Key) 
	{ 
		return FCrc::StrCrc32(*Key); 
	} 
};
```

### 使用KeyFuncs
```cpp
TMap<
	FMyStruct, //键类型
	int32, //值类型
	FDefaultSetAllocator, //默认分配器（由于FMyStruct为最后一个参数，所以必须声明）
	TMyStructMapKeyFuncs<int32> //使用FMyStruct
> MyMapToInt32;
```
## 创建
```cpp
TMap<int32, FString> FruitMap;
```
## 填充
```cpp
FruitMap.Add(5, TEXT("Banana"));
FruitMap.Emplace(3, TEXT("Orange"));//防止临时变量
//与 `TArray` 不同的是，TMap的Emplace只能通过“单一参数构造函数”将元素安放到映射中。
```
## 合并
```cpp
FruitMap.Append(FruitMap2);//将导致FruitMap2被清空，其中所有键值对转移至FruitMap
```
## 访问
由于在内存中并非连续排列（散列），不能使用下标访问
但依然可以通过迭代器访问（使用方法同TArray[[#访问]]）或Range-Base For访问（注意到元素类型是TPair）
（TPair的两个成员变量为`Key`和`Value`）
```cpp
for (auto& Elem :FruitMap) 
{ 
	FPlatformMisc::LocalPrint( 
		*FString::Printf( TEXT("(%d, \"%s\")\n"), Elem.Key, *Elem.Value ) 
	); 
}
```
## 查询
### 元素数量
```cpp
int32 Count = FruitMap.Num();
```
### 是否包含特定键
```cpp
bool bHas7 = FruitMap.Contains(7);
```
### 直接通过键访问值
```cpp
FString Val7 = FruitMap[7];//注意到如果键不存在，将触发断言，因此应先检查键是否存在
```
### 通过键访问值，若键不存在返回nullptr
```cpp
FString* Ptr7 = FruitMap.Find(7);
```
### 通过键访问值，若键不存在则添加键值对
```cpp
// FruitMap == [ 
// { Key:5, Value:"Mango" }
// ]
FString& Ref8 = FruitMap.FindOrAdd(8); 
// Ref8 == "" 
// FruitMap == [ 
// { Key:5, Value:"Mango" },
// { Key:8, Value:"" } 
// ]
```
### 通过键访问值，若键不存在则返回默认状态
默认状态 = 仅调用默认构造函数创建的对象
```cpp
// FruitMap == [ 
// { Key:5, Value:"Mango" }
// ]
FString& Ref8 = FruitMap.FindRef(8); 
// Ref8 == "" 
// FruitMap == [ 
// { Key:5, Value:"Mango" },
// ]
```
### 按值查找
按值查找比按键查找慢（线性时间）。这是因为映射是根据键而不是值进行哈希。
此外，如果映射有多个具有相同值的键，==`FindKey` 可返回其中任一键==。
```cpp
const int32* KeyMangoPtr = FruitMap.FindKey(TEXT("Mango"));//查找失败将返回nullptr
```
### 生成键/值数组
```cpp
TArray<int32> FruitKeys; 
TArray<FString> FruitValues;
FruitMap.GenerateKeyArray(FruitKeys);//执行前会先将FruitKeys清空
FruitMap.GenerateValueArray(FruitValues);//执行前会先将FruitValues清空
//产生的元素数量始终等于Map中的元素数量
```
## 移除
移除元素将在数据结构（在Visual Studio的观察窗口中可视化映射时可看到）中留下空位
### 按键移除
```cpp
int32 RemoveNum = FruitMap.Remove(8);//删除所有键为8的键值对，返回删除的键值对个数（若不存在此键，可以返回0）
```
### 按键删除并返回值（断言版）
```cpp
FString Removed7 = FruitMap.FindAndRemoveChecked(7);//若键不存在将触发断言
```
### 按键删除并复制
```Cpp
FString Removed; 
bool bFound2 = FruitMap.RemoveAndCopyValue(2, Removed);
//若键存在则返回true，将对应的值复制到Removed中
//若键不存在则返回false，Removed不做修改
```
### 清空
```cpp
FruitMapCopy.Empty();//`Empty` 可采用参数指示TMap中保留的slack量
FruitMapCopy.Reset();//`Reset` 尽可能多地留出slack量
```
## 排序
`TMap` 可以进行排序。排序后，迭代映射会以排序的顺序显示元素，但下次修改TMap时，排序可能会发生变化。排序是不稳定的，因此等值元素在MultiMap中可能以任何顺序出现。
```cpp
//基于键排序
FruitMap.KeySort([](int32 A, int32 B) {return A > B;});
//基于值排序
FruitMap.ValueSort([](const FString& A, const FString& B) { return A.Len() < B.Len();});
```
## TMap间操作
### 复制
```cpp
TMap<int32, FString> NewMap = FruitMap;
```
### 移动语义
```cpp
FruitMap = MoveTemp(NewMap);//NewMap将被清空
```
## Slack相关
Slack是不包含元素的已分配内存。
### 预分配内存
```cpp
FruitMap.Reserve(10);
```
### 移除元素但不注销空间
通过非零slack参数调用 `Reset` 或 `Empty` 可移除元素，无需将其使用的内存取消分配。
### 清除Slack
```cpp
// FruitMap == [ 
// { Key: 7, Value: "Fruit7" }, 
// <invalid>, 
// { Key: 5, Value: "Fruit5" }, 
// <invalid>
// ]
FruitMap.Shrink();//仅从结尾开始消除空位（中间的空位将不会被清除）
// FruitMap == [ 
// { Key: 7, Value: "Fruit7" }, 
// <invalid>, 
// { Key: 5, Value: "Fruit5" }
// ]
```
若要清除所有空位，则应调用Compact，其将将所有空位转移至尾端
```cpp
// FruitMap == [ 
// { Key: 7, Value: "Fruit7" }, 
// <invalid>, 
// { Key: 5, Value: "Fruit5" }, 
// <invalid>
// ]
FruitMap.Compact();
// FruitMap == [ 
// { Key: 7, Value: "Fruit7" }, 
// { Key: 5, Value: "Fruit5" }, 
// <invalid>, 
// <invalid>
// ]
FruitMap.Shrink();
// FruitMap == [ 
// { Key: 7, Value: "Fruit7" }, 
// { Key: 5, Value: "Fruit5" }
// ]
```

# TSet
对标std::unordered_set
与TMap基本相同，但元素为单个键
默认情况下，`TSet` 不支持重复的键，但使用模板参数可激活此行为。

**由于其成员函数与TMap基本相同，这里只列出其特有或不同的**
## 查询
使用 `FSetElementId` 结构体可查找集合中某个键的索引。然后，就可使用该索引与 `运算符[]` 查找元素。在非常量集合上调用 `operator[]` 将返回非常量引用，而在常量集合上调用将返回常量引用
```cpp
FSetElementId BananaIndex = FruitSet.Index(TEXT("Banana"));
// BananaIndex is a value between 0 and (FruitSet.Num() - 1)
FruitSet[BananaIndex];// 若Banana元素不存在则将导致断言，否则返回引用
```
## 转换为TArray
```cpp
TArray<FString> FruitArray = FruitSet.Array();//FruitArray在执行前将被清空
```
## Slack相关
TSet比TMap多一个`CompactStable`，可以在保持原有顺序的基础上，将空位都放到尾部