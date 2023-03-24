# 基类
## SandboxNode
### 描述
沙盒结构场景树基础节点

### 属性
<html><body>

[string](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#String(数据类型))  ClassType
--
节点的ClassType名称，不可写。

</body></html>
<html><body>

[string](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#String(数据类型))  Name
--
节点名字。

</body></html>
<html><body>

SandboxNode  Parent
--
父节点，同 `AutoRef<SandboxNode> parent` ，小写仅脚本可调用。

</body></html>
<html><body>

vector<SandboxNode>  Children
--
全部子节点，仅脚本可调用。

</body></html>
<html><body>

[bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Bool(数据类型))  Enabled
--
节点是否被禁用。被禁用后节点内逻辑、事件和通知等不生效。

</body></html>
<html><body>

AttributeContainer  Attibutes
--
获取属性容器，仅脚本可调用。

</body></html>
<html><body>

[int](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Int(数据类型))  flag
--
同步标识符，仅同步可用。`unsigned int`

</body></html>
<html><body>

[bool](https://github.com/GothsRome/MiniStudio-WIKI/wiki/API接口#Bool(数据类型))  Syncable
--
是否可同步

</body></html>

### 函数


### 事件


### 示例代码


# 类


# 枚举


# 数据类型