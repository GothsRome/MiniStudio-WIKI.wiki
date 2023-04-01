# 基类
## SandboxNode
### 描述
沙盒结构场景树基础节点

### 属性
- [string](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#string数据类型) ClassType
<br/>节点的ClassType名称，不可写。
- [string](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#string数据类型) Name
<br/>节点名字。
- SandboxNode Parent
<br/>父节点，同 `AutoRef<SandboxNode> parent` ，小写仅脚本可调用。
- vector<SandboxNode> Children
<br/>全部子节点，仅脚本可调用。
- [bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#bool数据类型) Enabled
<br/>节点是否被禁用。被禁用后节点内逻辑、事件和通知等不生效。
- AttributeContainer Attibutes
<br/>获取属性容器，仅脚本可调用。
- [int](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#int数据类型) flag
<br/>同步标识符，仅同步可用。`unsigned int`
- [bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#bool数据类型) Syncable
<br/>是否可同步。

### 函数
<html><body>

SBXSignal<SandboxNode>&nbsp;Clone() |  
-- | --
节点克隆，克隆反射属性，自定义属性，以及包含的子对象； |  
返回类型 | 概要
SandboxNode | 克隆的节点

</body></html>
<html><body>

SandboxNode&nbsp;FindFirstChild(string name) |   |   |  
-- | -- | -- | --
通过节点名找到节点对象； |   |   |  
参数名称 | 类别 | 默认 | 描述
name | string |   | 节点名
返回类型 |   |   | 概要
SandboxNode |   |   | 节点对象

</body></html>

- [void](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#void) Destroy
<br/>销毁节点

<html><body>

[void](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#void)&nbsp;SetParent(SandboxNode parent) |   |   |  
-- | -- | -- | --
锁定时间 |   |   |  
参数名称 | 类别 | 默认 | 描述
parent | SandboxNode |   | 父节点

</body></html>
<html><body>

[int](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#int数据类型)&nbsp;GetNodeid() |  
-- | --
获取节点id |  
返回类型 | 概要
[int](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#int数据类型) | 节点id ，`SandboxNodeID`

</body></html>
<html><body>

ReflexVariant&nbsp;GetAttribute(string attr) |   |   |  
-- | -- | -- | --
获取 `key` 为 `attr` 的反射属性 |   |   |  
参数名称 | 类别 | 默认 | 描述
attr | string |   | 属性key字符串 | 属性 `key` 字符串
返回类型 |   |   | 概要
ReflexVariant |   |   | 反射属性

</body></html>
<html><body>

[bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#bool数据类型)&nbsp;SetAttribute(string attr, ReflexVariant value) |   |   |  
-- | -- | -- | --
设置反射的属性值 |   |   |  
参数名称 | 类别 | 默认 | 描述
attr | string |   | 属性 `key` 字符串
value | ReflexVariant |   | 反射属性
返回类型 |   |   | 概要
bool |   |   | 返回 `true` ，`key` 为 `attr` ，对应 `value` 为 `ReflexVariant` 的反射属性值设置成功。

</body></html>
<html><body>

[bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#bool数据类型)&nbsp;AddAttribute(string attr, TYPE type) |   |   |  
-- | -- | -- | --
添加反射属性 |   |   |  
参数名称 | 类别 | 默认 | 描述
attr | string |   | 属性 `key` 字符串
type | TYPE |   | 属性 `key` 对应的属性值类型,参见枚举 `Attribute::TYPE`
返回类型 |   |   | 概要
bool |   |   | 返回 `true` ，新增一条值类型为 `type` 的反射属性成功

</body></html>
<html><body>

[void](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#void)&nbsp;DeleteAttribute (string attr) |   |   |  
-- | -- | -- | --
删除一条反射属性 |   |   |  
参数名称 | 类别 | 默认 | 描述
attr | string |   | 反射属性 `key` 字符串

</body></html>
<html><body>

[bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#bool数据类型)&nbsp;IsA([string](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#string) value) |   |   |  
-- | -- | -- | --
判断节点的 `ClassType` 是不是属于 `value` 代表的 `ClassType` |   |   |  
参数名称 | 类别 | 默认 | 描述
value | string |   | `ClassType` 字符串
返回类型 |   |   | 概要
bool |   |   | 返回 `true` ，表示节点 `ClassType` 属于 `value` 代表的 `ClassType`

</body></html>

### 事件
<html><body>

SBXSignal<SandboxNode>&nbsp;NotifyAncestryChanged() |   |   |  
-- | -- | -- | --
祖先节点变化，父级或任一祖先节点变化 |   |   |  
返回类型 |   |   | 概要
SBXSignal |   |   | 祖先节点变化时触发，事件参数为 `SandboxNode node`
SBXSignal参数名称 | 类别 | 默认 | 描述
node | SandboxNode |   | 发生祖先节点变化的节点

</body></html>
<html><body>

SBXSignal<SandboxNode>&nbsp;NotifyParentChanged() |   |   |  
-- | -- | -- | --
父节点变化，父级节点变化 |   |   |  
返回类型 |   |   | 概要
SBXSignal |   |   | 父节点变化时触发，事件参数为 `SandboxNode node`
SBXSignal参数名称 | 类别 | 默认 | 描述
node | SandboxNode |   | 变化后的父级节点

</body></html>
<html><body>

SBXSignal<SandboxNode>&nbsp;NotifyChildAdded() |   |   |  
-- | -- | -- | --
新增子节点触发该事件 |   |   |  
返回类型 |   |   | 概要
SBXSignal |   |   | 新增子节点时触发，事件参数为 `SandboxNode node`
SBXSignal参数名称 | 类别 | 默认 | 描述
node | SandboxNode |   | 新增加的字节点

</body></html>
<html><body>

SBXSignal<SandboxNode>&nbsp;NotifyChildRemoved() |   |   |  
-- | -- | -- | --
移除子节点触发该事件 |   |   |  
返回类型 |   |   | 概要
SBXSignal |   |   | 移除子节点时触发，事件参数为 `SandboxNode node`
SBXSignal参数名称 | 类别 | 默认 | 描述
node | SandboxNode |   | 移除的子节点

</body></html>
<html><body>

SBXSignal<SandboxNode>&nbsp;NotifyAttributeChanged() |   |   |  
-- | -- | -- | --
属性发生变化后触发该事件 |   |   |  
返回类型 |   |   | 概要
SBXSignal |   |   | 属性发生变化时触发，事件参数为 `string attr`
SBXSignal参数名称 | 类别 | 默认 | 描述
attrName | string |   | 发生变化的属性名称

</body></html>
<html><body>

SBXSignal<SandboxNode>&nbsp;NotifyCustomAttrChanged() |   |   |  
-- | -- | -- | --
自定义属性发生变化 |   |   |  
返回类型 |   |   | 概要
SBXSignal |   |   | 自定义属性发生变化时触发，事件参数为 `string cusAttrName`
SBXSignal参数名称 | 类别 | 默认 | 描述
cusAttrName | string |   | 发生变化的自定义属性名称

</body></html>


### 示例代码
```lua
--SandboxNode node 有一个自定义属性 bool类型 名字是test_k
local v = node:GetAttribute("test_k")
```

## Joint
- 描述
    - 连接两个物理模型的节点，继承自 [`SandboxNode`](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#sandboxnode) 。
- 属性
    - SandboxNode attachment0
<br/>连接第一个物理模型
    - SandboxNode attachment1
<br/>连接第二个物理模型

## ScriptNode
- 描述
    - 用于脚本的节点，继承自 [`SandboxNode`](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#sandboxnode) 。
- 属性
    - string luafile
<br/>加载模式是 `LoadMode::LUAFILE` 时会执行设置的 `luafile` 的 `string` 内容
    - string code
<br/>加载模式是 `LoadMode::LUACODE` 时会执行设置 `code` 的字符串内容
- 示例代码
```lua
--创建实例
local newScript = SandboxNode.new('ScriptNode')
--设置名字
newScript .Name = "my_script"
--设置脚本节点对应的文件
newScript.luafile = "res/jsonFiles/demo/SandboxNodeDemo.lua"
--设置脚本节点对应的  `string`
newScript.code = "print('hello script')"
```

## Transform
- 描述
    - 位移和旋转等操作的基类节点，继承自 [`SandboxNode`](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#sandboxnode) 。
- 属性
    - [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型) Position
<br/>全局坐标 `Rainbow::Vector3f`
    - [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型) LocalPosition
<br/>局部坐标 `Rainbow::Vector3f`
    - [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型) Euler
<br/>全局欧拉角 `Rainbow::Vector3f`
    - [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型) LocalEuler
<br/>局部欧拉角 `Rainbow::Vector3f`
    - [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型) LocalScale
<br/>局部大小 `Rainbow::Vector3f`
    - [Quaternion](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#quaternion) Rotation
<br/>全局旋转 `Rainbow::Quaternionf`
    - [Quaternion](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#quaternion) LocalRotation
<br/>局部旋转 `Rainbow::Quaternionf`
    - [bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#bool数据类型) CubeBorderEnable
<br/>立方体边框是否被禁止
    - [ColorQuad](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#colorquad) CubeBorderColor
<br/>立方体边框颜色 `Rainbow::ColorQuad`

- 示例代码
```lua
local trans = SandboxNode.new('Transform')
local workSpace = game.WorkSpace
trans:SetParent(workSpace)
--设置全局位置
trans.Position = Vector3.new(100, 100, 100)
--设置局部大小
trans.LocalScale = Vector3.new(20, 1, 1)
```

# 类
## 脚本
### CustomFunction


### CustomNotify


### LocalScript


### ModuleScript


### ModuleScript


### RemoteEvent


### RemoteFunction


### RunService


### Script


### Timer


## 界面
### Decal


### UIBase


### UIBillboard


### UIButton


### UIComponent


### UIDropDownBox


### UIImage


### UIList


### UIModelView


### UIMovieClip


### UIRoot


### UITextInput


### UITextLabel


### UIVideoImage


### WorkSpace


## 建造
### Block


### BlockMaterial


### BluePrint


### CubeBlockMaterial


### GeoSolid


### Light


### Material


### SolidBlockMaterial


### Terrain


### UIModelFolder


## 角色
### Actor


### AIBase


### AITaskEntry


### ClientActor


### ClientMob


### Model


## 输入
### ClickDetector


### ContextActionService


### InputObject


### InputObjectSignal


## 声音
### DefaultSound(类)


### Sound


### SoundGroup


### SoundService


## 特效
### DefaultEffect(类)


### EffectObject


### Exposion


### Fire


### Particle


### ParticleSmoke


### PostEffectService


## 动画
### Animation
- 描述<br/>
继承自[AnimatorBase
](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口/animatorbase)
- 函数
    - bool IsValid
<br/>检测是否已经失效了 (底层数据已经失效了)
    - void Clear
<br/>清空持有的 `Asset` 和清空加载
    - bool IsPlaying (string clipName)
<br/>是否正在播放某个切片
    - void Stop (string clipName)
<br/>停止某个动画切片播放
    - void SetSpeed (string clipName, float speed)
<br/>设置某个动画切片播放速度
    - void Rewind (string clipName)
<br/>设置某个动画从头开始播放
    - void SetWrapMode (string clipName, AnimationWrapMode mode)
<br/>设置某个动画切片 `wrap` 模式（动画边缘处理）
    - vector<AnimationAsset>  GetClips ()
<br/>获取当前 `animation` 持有的所有动画切片资源
    - void SetClips (vector<AnimationAsset>)
<br/>设置当前animation持有的动画切片资源
    - void SetDefaultClip (AnimationAsset asset)
<br/>设置默认的动画切片 (如果没有持有则会新增持有)
    - void Play (string clipName, AnimationPlayMode mode)
<br/>播放切片
    - void Blend (string clipName, float targetWeight, float time)
<br/>设置切片动画混合权重
    - void CrossFade (string clipName, float targetWeight, AnimationPlayMode mode)
<br/>设置切片动画渐变 (fade)
    - void AddClip (AnimationAsset asset, string name, int firstFrame, int lastFrame, bool loop)
<br/>添加一个切片动画
    - void RemoveClip (string clipName)
<br/>移除一个切片动画
    - bool GetAutoPlay ()
<br/>获取是否自动播放
    - void SetAutoPlay (bool autoPlay)
<br/>设置是否自动播放

### Animator


### AnimatorBase


### AnimatorController


### AnimatorLayer


### AnimatorLayerData


### AnimatorStateData


### AnimatorStateMachineData


### AttributeAnimation


### Sequence


### TweenService


### UITween


### UserInputService


## 物理
### Attachment


### BindAttachment


### FixedJoint


### HingeJoint


### PhysXService


### SpringJoint


### StickJoint


### Weld


## 玩法
### Area


### Camera


### Chat


### CoreUI


### Environment


### GameSetting


### LocalPlayer


### SpawnLocation


### SpawnService


### Team


### Teams


### TeleportService


### Tool


### Voxel


### WorldService


## 服务
### AssetServiceHost


### AssetServiceRemote


### CloudService


### CollectionService


### ContentService


### FriendsService


### GameNode


### LocalFirst


### MainStorage


### MaterialService


### MouseService


### NetService


### Service


## 值
### Bool(类)


### Int(类)


### String(类)
- **SceneStringObject**

### Vector3(类)
- **SceneVector3Object**

# 枚举
## 动画
### AnimationAssetType


### AnimationPlayMode


### AnimationWrapMode


### StateMachineMessage


## 特效
### BlendModeType


### DefaultEffect(枚举)


### EEmitterType


### EmissionDIr


### EmitterShape


### ExplosionType


### PParticleDirType


## 玩法
### GameStartMode


### GameBackGroundMusic


### ShadowDesc


### SkyPlanet
枚举所属类：[`Environment`](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口/environment)
<br/>设置天空盒的星球类型
<html><body>

SkyPlanet |   |  
-- | -- | --
名称 | 值 | 描述
EARTH | 0 | 地球(迷拉星)
TWINKLE | 1 | 萌眼星
FLAME | 2 | 烈焰星
VOLCANO | 3 | 火山
PLANET_CUNSTOM | 4 | 自定义

</body></html>

### TimerRunState


### Weather


### WaterReflectedDesc


## 界面
### AutoSizeType


### BlockPlaceType


### DepthFunc


### DownEffect


### EasingDirection


### EasingStyle


### FillMethod


### FillOrigin


### GeoSolidFace


### GeoSolidShape


### InputMode


### LayoutHRelation


### LayoutVRelation


### LayoutSizeRelation


### ListLayoutType


### MouseBehavior


### OverflowType


### RenderPriority


### RotateType


### TextHAlignment


### TextVAlignment


### TweenStatus


## 输入
### Action


### ContextActionType


### ContextActionResult


### ContextActionPriority


### KeyCode


### ModifierKey


### UserInputState


### UserInputType


## 声音
### DefaultSound(枚举)


### ListenerType


### RollOffMode


# 数据类型
## Void
无类型，常用于无函数返回值的函数属性。

## Bool(数据类型)
- 布尔型逻辑变量，用于判断条件是否成立。
- 相当于一位二进制数，只有两个值：`false` 和 `true` ，false = 否 = 0 ，true = 是 = 1 。

## Double
- 双精度浮点型变量，用于存储浮点数。
- 与 <code>[float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Float)</code> 相似，但精确度更高。
- 编译时所占的内存空间依不同的编译器而有所不同，通常情况占8字节 (64位) ，是 <code>[float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Float)</code> 的双倍。
- 其取值范围为 -1.79E-308 ~ +1.79E+308 。

## Float
- 单精度浮点型变量，用于存储浮点数。
- 与 <code>[double](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Double)</code> 相似，但精确度更低。
- 编译时所占的内存空间依不同的编译器而有所不同，通常情况占4字节 (32位) ，是 <code>[double](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Double)</code> 的一半。
- 其取值范围为 -3.40E-38 ~ +3.40E+38 。

## Int(数据类型)
- 整型变量，用于存储其精度范围内的整数或小数。
- 其取值范围依赖于计算机系统的位数，编译时所占的内存空间依不同的编译器而有所不同。
- 与单个字符变量 `char` 同构，即用同一种数据类型表示。

## String(数据类型)
字符串是一个特殊的对象，相当于引用一个 `char` 数列地址的类型。

## Vector2
- 描述
描述二维空间中的一个 `[vector]` (矢量) ，注意：构造后只读，修改实例中的 x/y 无意义。

- 属性
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) x
<br/>x坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) y
<br/>y坐标

- 函数/示例代码
    - 构造函数
<br/>new( [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) x ,[float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) y )
```lua
local v1 = Vector2.new( 100 , 100 )
local v2 = Vector2.new( 50 , 50 )
```
<ul><ul><li>矢量运算<br/>
一元运算-取负运算：- v1 = ( - v1.x , - v1.y )<br/>
二元运算：v1 ▽ v2 = ( v1.x ▽ v2.x , v1.y ▽ v2.y ) ，其中 ▽ ∈ { + , - , * , / } ，即运算符可以是加减乘除这四则运算。</li></ul></ul>

```lua
local v3 = v1 + v2
local v4 = v1 - v2
local v5 = v1 * v2
local v6 = v1 / v2
local v7 = - v1

print("v1 x:"..tostring(v1.x).." y:"..tostring(v1.y))
print("v2 x:"..tostring(v2.x).." y:"..tostring(v2.y))
print("v3 x:"..tostring(v3.x).." y:"..tostring(v3.y))
print("v4 x:"..tostring(v4.x).." y:"..tostring(v4.y))
print("v5 x:"..tostring(v5.x).." y:"..tostring(v5.y))
print("v6 x:"..tostring(v6.x).." y:"..tostring(v6.y))
print("v7 x:"..tostring(v7.x).." y:"..tostring(v7.y))

--v1 x:100 y:100
--v2 x:50 y:50
--v3 x:150 y:150
--v4 x:50 y:50
--v5 x:5000 y:5000
--v6 x:2 y:2
--v7 x:-100 y:-100
```
<ul><ul><li>单位化函数</li></ul></ul>

Vector2.Normalize(v1)  ⇔  v1:Normalize()  ⇔  $v1 = \bigg( \frac{x}{\sqrt{x^2+y^2}} , \frac{y}{\sqrt{x^2+y^2}} \bigg)$
```lua
Vector2.Normalize(v1)
print("v1 x:"..tostring(v1.x).." y:"..tostring(v1.y))
--v1 x:0.70710682868958 y:0.70710682868958
v2:Normalize()
print("v2 x:"..tostring(v2.x).." y:"..tostring(v2.y))
--v2 x:0.70710682868958 y:0.70710682868958
```

## Vector3(数据类型)
- 描述
<br/>描述三维空间中的一个 `[vector]` (矢量) ，注意：构造后只读，修改实例中的 x/y/z 无意义。

- 属性
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) x
<br/>x坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) y
<br/>y坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) z
<br/>z坐标

- 函数/示例代码
    - 构造函数
<br/>new( [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) x ,[float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) y ,[float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) z )
```lua
local v1 = Vector2.new( 100 , 100 , 100 )
local v2 = Vector2.new( 50 , 50 , 50 )
```
<ul><ul><li>矢量运算<br/>
一元运算-取负运算：- v1 = ( - v1.x , - v1.y , - v1.z )<br/>
二元运算：v1 ▽ v2 = ( v1.x ▽ v2.x , v1.y ▽ v2.y , v1.z ▽ v2.z ) ，其中 ▽ ∈ { + , - , * , / } ，即运算符可以是加减乘除这四则运算。</li></ul></ul>

```lua
local v3 = v1 + v2
local v4 = v1 - v2
local v5 = v1 * v2
local v6 = v1 / v2
local v7 = - v1

print("v1 x:"..tostring(v1.x).." y:"..tostring(v1.y).." z:"..tostring(v1.z))
print("v2 x:"..tostring(v2.x).." y:"..tostring(v2.y).." z:"..tostring(v2.z))
print("v3 x:"..tostring(v3.x).." y:"..tostring(v3.y).." z:"..tostring(v3.z))
print("v4 x:"..tostring(v4.x).." y:"..tostring(v4.y).." z:"..tostring(v4.z))
print("v5 x:"..tostring(v5.x).." y:"..tostring(v5.y).." z:"..tostring(v5.z))
print("v6 x:"..tostring(v6.x).." y:"..tostring(v6.y).." z:"..tostring(v6.z))
print("v7 x:"..tostring(v7.x).." y:"..tostring(v7.y).." z:"..tostring(v7.z))

--v1 x:100 y:100 z:100
--v2 x:50 y:50 z:100
--v3 x:150 y:150 z:150
--v4 x:50 y:50 z:50
--v5 x:5000 y:5000 z:5000
--v6 v6 x:2 y:2 z:2
--v7 x:-100 y:-100 z:-100
```
<ul><ul><li>单位化函数</li></ul></ul>

Vector3.Normalize(v1)  ⇔  v1:Normalize()  ⇔  $v1 = \bigg( \frac{x}{\sqrt{x^2+y^2+z^2}} , \frac{y}{\sqrt{x^2+y^2+z^2}} , \frac{z}{\sqrt{x^2+y^2+z^2}} \bigg)$
```lua
Vector3.Normalize(v1)
print("v1 x:"..tostring(v1.x).." y:"..tostring(v1.y).." z:"..tostring(v1.z))
--v1 x:0.57735025882721 y:0.57735025882721 z:0.57735025882721
v2:Normalize()
print("v2 x:"..tostring(v2.x).." y:"..tostring(v2.y).." z:"..tostring(v2.z))
--v2 x:0.57735025882721 y:0.57735025882721 z:0.57735025882721
```

## Vector4
- 描述
<br/>描述四维空间中的一个 `[vector]` (矢量) ，注意：构造后只读，修改实例中的 x/y/z/w 无意义。

- 属性
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) x
<br/>x坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) y
<br/>y坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) z
<br/>z坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) w
<br/>w坐标

- 函数/示例代码
    - 构造函数
<br/>new( [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) x ,[float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) y ,[float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) z ,[float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) w )
```lua
local v1 = Vector2.new( 100 , 100 , 100 , 1 )
local v2 = Vector2.new( 50 , 50 , 50 , 1 )
```
<ul><ul><li>矢量运算<br/>
一元运算-取负运算：- v1 = ( - v1.x , - v1.y , - v1.z , - v1.w )<br/>
二元运算：v1 ▽ v2 = ( v1.x ▽ v2.x , v1.y ▽ v2.y , v1.z ▽ v2.z , v1.w ▽ v2.w ) ，其中 ▽ ∈ { + , - , * , / } ，即运算符可以是加减乘除这四则运算。</li></ul></ul>

```lua
local v3 = v1 + v2
local v4 = v1 - v2
local v5 = v1 * v2
local v6 = v1 / v2
local v7 = - v1

print("v1 x:"..tostring(v1.x).." y:"..tostring(v1.y).." z:"..tostring(v1.z).." w:"..tostring(v1.w))
print("v2 x:"..tostring(v2.x).." y:"..tostring(v2.y).." z:"..tostring(v2.z).." w:"..tostring(v2.w))
print("v3 x:"..tostring(v3.x).." y:"..tostring(v3.y).." z:"..tostring(v3.z).." w:"..tostring(v3.w))
print("v4 x:"..tostring(v4.x).." y:"..tostring(v4.y).." z:"..tostring(v4.z).." w:"..tostring(v4.w))
print("v5 x:"..tostring(v5.x).." y:"..tostring(v5.y).." z:"..tostring(v5.z).." w:"..tostring(v5.w))
print("v6 x:"..tostring(v6.x).." y:"..tostring(v6.y).." z:"..tostring(v6.z).." w:"..tostring(v6.w))
print("v7 x:"..tostring(v7.x).." y:"..tostring(v7.y).." z:"..tostring(v7.z).." w:"..tostring(v7.w))

--v1 x:100 y:100 z:100 w:1
--v2 x:50 y:50 z:50 w:1
--v3 x:150 y:150 z:150 w:2
--v4 x:50 y:50 z:50 w:0
--v5 x:5000 y:5000 z:5000 w:1
--v6 x:2 y:2 z:2 w:1
--v7 x:-100 y:-100 z:-100 w:-1
```
<ul><ul><li>单位化函数</li></ul></ul>

Vector4.Normalize(v1)  ⇔  v1:Normalize()  ⇔  $v1 = \bigg( \frac{x}{\sqrt{x^2+y^2+z^2+w^2}} , \frac{y}{\sqrt{x^2+y^2+z^2+w^2}} , \frac{z}{\sqrt{x^2+y^2+z^2+w^2}} , \frac{w}{\sqrt{x^2+y^2+z^2+w^2}} \bigg)$
```lua
Vector4.Normalize(v1)
print("v1 x:"..tostring(v1.x).." y:"..tostring(v1.y).." z:"..tostring(v1.z).." w:"..tostring(v1.w))
--v1 x:0.5773406624794 y:0.5773406624794 z:0.5773406624794 w:0.0057734064757824
v2:Normalize()
print("v2 x:"..tostring(v2.x).." y:"..tostring(v2.y).." z:"..tostring(v2.z).." w:"..tostring(v2.w))
--v2 x:0.57731175422668 y:0.57731175422668 z:0.57731175422668 w:0.011546235531569
```

## Ray
- 描述
<br/>射线，构造后只读。

- 属性
    - [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型) Origin
<br/>射线起点
    - [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型) Direction
<br/>射线方向
    - Ray Unit
<br/>单位射线

- 函数
    - [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型)&nbsp;ClosestPoint
 (Ray ray, [Vector3](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型) point)
<br/>射线某个方向投影的<br>point = origin + cos(theta) * unit <br/>，也表示点到射线的最先距离。
<html><body>

参数名称 | 类别
-- | --
ray | Ray
point | Vector3
返回类型 |  
Vector3 |  

</body></html>
<ul><ul><li><a href="https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#int数据类型">int</a>
 ClosestPoint (Ray ray, <a href="https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#vector3数据类型">Vector3</a> point)
<br/>射线到某个位置的距离</li></ul></ul>
<html><body>

参数名称 | 类别 | 默认 | 描述
-- | -- | -- | --
  |   |   |  
ray | Ray |   |  
point | Vector3 |   |  
返回类型 |   |   | 概要
int |   |   | 距离

</body></html>

- 示例代码
```lua
local origin = Vector3.new(0,0,0)
local direct = Vector3.new(0,1,0)
local ray = Ray.new(origin, direct)
local unitRay = ray.Unit
local pos = Vector3.new(50,10,10)
local d = ray:Distance(pos)
local v3 = ray:ClosestPoint(pos)
print("Unit Ray:"..tostring(unitRay))
--Unit Ray:userdata: 42B65808
print("Ray Origin x:"..tostring(ray.Origin.x).." y:"..tostring(ray.Origin.y).." z:"..tostring(ray.Origin.z))
--Ray Origin x:0 y:0 z:0
print("Ray Direction x:"..tostring(ray.Direction.x).." y:"..tostring(ray.Direction.y).." z:"..tostring(ray.Direction.z))
--Ray Direction x:0 y:1 z:0
print("d:"..tostring(d))
--d:50.990196228027
print("v3:x:"..tostring(v3.x).." y:"..tostring(v3.y).." z:"..tostring(v3.z))
--v3:x:0 y:10 z:0
```

## Rect
- 描述
<br/>矩形，构造后只读。

- 属性
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) Left
<br/>左边界的x坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) Right
<br/>右边界的x坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) Top
<br/>上边界的y坐标
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) Bottom
<br/>下边界的y坐标

- 示例代码
```lua
local rect = Rect.new(0,1,2,3)
print("Left:"..tostring(rect.Left).." Right:"..tostring(rect.Right).." Top:"..tostring(rect.Top).." Bottom:"..tostring(rect.Bottom))
--Left:0 Right:2 Top:1 Bottom:3
```

## ColorQuad
- 描述
<br/>存储颜色值的变量，注意：构造后只读，修改实例中的 R/G/B/A 无意义。
- 属性
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) R
<br/>Red表示红色度
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) G
<br/>Green表示绿色度
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) B
<br/>Blue表示蓝色度
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) A
<br/>Alpah表示透明度

- 示例代码
```lua
--同ColorValue的区别是 取值区间是0-255
local color = ColorQuad.new(100,100,100,255)

print("color R:"..tostring(color.R).." G:"..tostring(color.G).." B:"..tostring(color.B).." A:"..tostring(color.A))
--color R:100 G:100 B:100 A:255
```

## ColorValue
- 描述
<br/>存储颜色值的变量，注意：构造后只读，修改实例中的 R/G/B/A 无意义。
- 属性
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) R
<br/>Red表示红色度
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) G
<br/>Green表示绿色度
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) B
<br/>Blue表示蓝色度
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) A
<br/>Alpah表示透明度

- 示例代码
```lua
--同ColorQuad的区别是 取值区间是0-1.0f
local color = ColorValue.new(0,0,0,0.0f)

print("color R:"..tostring(color.R).." G:"..tostring(color.G).." B:"..tostring(color.B).." A:"..tostring(color.A))
--color R:0 G:0 B:0 A:0.0f
```

## Quaternion
- 描述：四元数
- 属性
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) x
<br/>x值
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) y
<br/>y值
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) z
<br/>z值
    - [float](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#float) w
<br/>w值

- 函数/示例代码
```lua
local q1 = Quaternion.new(0,0,2,1)
local q2 = Quaternion.new(0,0,5,1)
local alpha = 0.8
--两个四元数间的线性插值
local q3 = q1:Lerp(q2, alpha)

print("q3:"..tostring(q3))
--q3:userdata: 41E1E338
local angle = 20
local dir = Vector3.new(0,0,1)
--通过传入的朝向和角度来旋转
q1:RotateAxisAngle(dir, angle)

local lookDirV3 = q1:LookDir()
print("lookDirV3 x:"..tostring(lookDirV3.x).." y:"..tostring(lookDirV3.y).." z:"..tostring(lookDirV3.z))
--lookDirV3 x:0 y:0 z:1

--传入一个方向做旋转
local v3 = q1:RotateToDir(dir)
print("v3 x:"..tostring(v3.x).." y:"..tostring(v3.y).." z:"..tostring(v3.z))
--v3 x:0 y:0 z:1

local va = Vector3.new(0,0,1)
local vb = Vector3.new(0,0,2)
--生成第一个四元数到第二个四元数的朝向，用第三个四元数表示
local q4 = Quaternion.LookAt(va, vb)
print("q4:"..tostring(q4))
--q4:userdata: 41E25D98
--传入三个角度得到该方向的单位四元数
local q5 = Quaternion.FromEuler(1.0,2.0,3.0)
print("q5:"..tostring(q5))
--q5:userdata: 41E26688
local q6 = Quaternion.FromAxisAngle(Vector3.new(0,0,1), angle);
print("q6:"..tostring(q6))
--q6:userdata: 41E2D068
```