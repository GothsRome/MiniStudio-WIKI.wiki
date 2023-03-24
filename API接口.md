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


# 类


# 枚举


# 数据类型