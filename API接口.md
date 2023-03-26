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


# 枚举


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

- 函数示例代码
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
Vector2.Normalize(v1) ⇔ v1 = ( $\frac{x}{\sqrt{x^2+y^2}}$ , $\frac{y}{\sqrt{x^2+y^2}}$ )

## Vector3(数据类型)
- 描述



- 属性
    - 
    - 

- 示例代码
```lua

```

## Vector4
- 描述



- 属性
    - 
    - 

- 示例代码
```lua

```

## Ray
- 描述



- 属性
    - 
    - 

- 函数
    - 
    - 

- 示例代码
```lua

```

## Rect
- 描述



- 属性
    - 
    - 

- 示例代码
```lua

```

## ColorQuad
- 描述



- 属性
    - 
    - 

- 示例代码
```lua

```

## ColorValue
- 描述



- 属性
    - 
    - 

- 示例代码
```lua

```

## Quaternion
- 描述



- 函数
    - 
    - 

- 示例代码
```lua

```[float](https://studio.miniworldgame.com/wiki/Api/DataType/Float.html)  [x](https://studio.miniworldgame.com/wiki/Api/DataType/Vector2.html)
x坐标