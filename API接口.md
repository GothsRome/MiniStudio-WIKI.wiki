# 基类
## SandboxNode
### 描述
沙盒结构场景树基础节点

### 属性
- [string](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#String(数据类型)) ClassType
<br/>节点的ClassType名称，不可写。
- [string](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#String(数据类型)) Name
<br/>节点名字。
- SandboxNode Parent
<br/>父节点，同 `AutoRef<SandboxNode> parent` ，小写仅脚本可调用。
- vector<SandboxNode> Children
<br/>全部子节点，仅脚本可调用。
- [bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Bool(数据类型)) Enabled
<br/>节点是否被禁用。被禁用后节点内逻辑、事件和通知等不生效。
- AttributeContainer Attibutes
<br/>获取属性容器，仅脚本可调用。
- [int](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Int(数据类型)) flag
<br/>同步标识符，仅同步可用。`unsigned int`
- [bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Bool(数据类型)) Syncable
<br/>是否可同步。

### 函数


### 事件


### 示例代码


## Joint


## ScriptNode


## Transform


# 类


# 枚举


# 数据类型
## Bool(数据类型)
- 布尔型逻辑变量，用于判断条件是否成立。
- 相当于一位二进制数，只有两个值：`false` 和 `true` ，false = 否 =0 ，true = 是 = 1 。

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
### 描述


### 属性


### 示例代码


## Vector3(数据类型)
### 描述


### 属性


### 示例代码


## Vector4
### 描述


### 属性


### 示例代码


## Ray
### 描述


### 属性


### 函数


### 示例代码


## Rect
### 描述


### 属性


### 示例代码


## ColorQuad
### 描述


### 属性


### 示例代码


## ColorValue
### 描述


### 属性


### 示例代码


## Quaternion
### 描述


### 函数


### 示例代码

