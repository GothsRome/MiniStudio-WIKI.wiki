# MiniStudio快捷参考
本指南概述了 `MiniStudio` 的基本功能，这是用于在 `MiniStudio` 中制作游戏、编写游戏脚本和测试游戏的多合一工具。

# Studio基本操作
## MiniStudio菜单
### MiniStudio菜单栏
在 `Studio` 窗口的最上方是一个包含以下项目的菜单栏：
- **文件菜单**
![image](https://user-images.githubusercontent.com/121164547/226799657-5f2cd62c-5a52-4fb0-90ac-4110a355d9a6.png)
- **视图选项卡**
![image](https://user-images.githubusercontent.com/121164547/226799680-55ceb06c-3f9b-44fc-9ef8-a6207630be47.png)
- **首页选项卡**
![image](https://user-images.githubusercontent.com/121164547/226799706-e9b26479-376d-4c9d-b7bb-1c034cf6bff4.png)
- **测试选项卡**
![image](https://user-images.githubusercontent.com/121164547/226799848-194476f6-5c37-44a2-9283-0b5ff51f07d1.png)
- **团队创作选项卡**
![image](https://user-images.githubusercontent.com/121164547/226799898-add3c797-e1b8-411f-ae80-c8198edf0258.png)
- **插件选项卡**
![image](https://user-images.githubusercontent.com/121164547/226799981-70029c53-aec7-4345-9316-29f79679bfb5.png)
- **运行调试按钮**
![image](https://user-images.githubusercontent.com/121164547/226800031-caa148eb-f2f2-4efd-86cc-c214f0289402.png)

### 功能区栏
菜单栏下方是功能区栏。当你单击 `Home`（首页）、 `Test`（测试）、 `Team`（团队创作）和 `Plugins`（插件）选项卡时，功能区中所显示的工具也会随之改变。

## 移动镜头
在游戏编辑器窗口中，你可以通过以下控制项来移动镜头：
<html>
<body>

按键/快捷键 | 动作 | 描述
-- | -- | --
`W` | 前进 | 使镜头向前移动
`S` | 后退 | 使镜头向后退
`A` | 左移 | 使镜头向左移动。
`D` | 右移 | 使镜头向右移动。
`Q` | 下移 | 使镜头向下移动。
`E` | 上移 | 使镜头向上移动。
`Shift` | 改变镜头速度 | 结合其他任意移动按键，更改镜头速度（可通过 Studio 设置来自定义镜头速度）
`F` | 聚焦 | 将镜头聚焦到所选部件上
鼠标右键 | 转动镜头 | 按住并拖动可以自由地转动镜头视角
鼠标中键 | 平移镜头 | 按住并拖动可以平移（滑动）镜头
鼠标滚轮 | 缩放 | 缩放镜头

</body>
</html>
如果镜头未响应键盘控制键，请在游戏编辑器窗口中单击以将其激活。

## 节点列表窗口
WorkSpace （管理器）窗口可显示场景中每个对象的层次结构列表。可从 View （视图）选项卡切换。
<div><img src=https://user-images.githubusercontent.com/121164547/226935313-c02478cb-0be2-457b-b16d-6a662b5acd65.png></div>

## 转换对象
你可以通过 `Home`（主页）选项卡访问 `Studio` 转换工具，从而定位对象和调整对象大小。
<html><body>

快捷键 | 动作 | 描述
-- | -- | --
`Shift + F1` | 选择 | 可用于在工作区选择对象
`Shift + F2` | 移动 | 显示三个手柄，可拖动手柄，以沿着相应的 X 轴、Y 轴或 Z 轴移动当前选项
`Shift + F3` | 缩放 | 显示三个手柄，可拖动该手柄，以沿着相应的 X 轴、Y 轴或 Z 轴调整当前选项的大小。请注意，模型 只能整体缩放
`Shift + F4` | 旋转 | 显示三个手柄，可拖动该手柄，以围绕相应的 X 轴、Y 轴或 Z 轴旋转当前选项

</body></html>

## 属性窗口
`Properties`（属性）窗口也可从 `View`（视图）选项卡切换，其中显示了有关对象外观和行为的每个细节。例如，`Part` 具有 `Position` 、`Color` 和 `Size` 等属性，这些属性定义了部件的位置及其外观。
<div><img src=https://user-images.githubusercontent.com/121164547/226936426-75094e6d-f06b-4448-ae1d-45b5e84abf0b.png></div>

你可以选择多个对象以更改这些对象的属性。例如，如果你选择了多个对象，则更改 `Properties`（属性）窗口的 `Color` 值可立即设置这些对象的颜色。

## 保存并发布
保存作品的最佳方式是将其发布至 `MiniStudio` 的在线服务器。这样，你就能从任何可运行 `Studio` 的计算机上对其进行编辑。发布后，其他玩家也可以找到并体验你的作品。
<br/>请选择 文件( `File` )→ 上传地图( 发布至 `MiniStudio` )发布你的作品。
<div><img src=https://user-images.githubusercontent.com/121164547/226937466-751b5c91-c6d3-488f-975b-2a5e57c05fb6.png></div>

## 游戏管理器
### 游戏编辑器窗口
可在游戏编辑器窗口完成大部分游戏设计，包括制作游戏、测试游戏，以及移动虚拟镜头等工作。
<div><img src=https://user-images.githubusercontent.com/121164547/226937466-751b5c91-c6d3-488f-975b-2a5e57c05fb6.png></div>

### 游戏测试
可通过菜单栏 **`调试运行`** 按钮对游戏执行测试，所有选项均可从 **`菜单栏运行按钮`** 和 `Test` (测试) 选项卡访问。

## 游戏设置
可通过菜单栏 **`文件` -> `设置`** 按钮访问游戏设置弹框。
- 更改工程路径
- 设置相机移速
- 账号切换
- 语言选择
- APPID设置

# Studio功能使用
## 工程管理
项目管理的使用

### 1、工程管理模块
项目的创建和删除
<div><img src=https://user-images.githubusercontent.com/121164547/226945105-deaeecb0-e259-4872-8ca3-07547f229769.png></div>

### 2、新建工程
基于已提供的地图模板创建相应的地图工程
<div><img src=https://user-images.githubusercontent.com/121164547/226945612-d393d85e-b7c1-4494-aad1-9e7afbf6589d.png></div>

### 3、本地工程
本地已经创建的地图工程
<div><img src=https://user-images.githubusercontent.com/121164547/226947198-166aec54-73c8-4fb5-a1b5-853f3ebb054c.png></div>

### 4、线上工程
当前可加入联机编辑的地图工程，进入后即作为客机加入地图编辑
<div><img src=https://user-images.githubusercontent.com/121164547/226947301-79c2bef3-b552-4bf8-9d21-eadd286d43f2.png></div>

### 5、资源商城里的工程
到资源商城里获取其它创作者上传的工程，可作模板
<div><img src=></div>

## 场景节点的使用
`WorkSpace` (管理器) 窗口可显示场景中每个沙盒节点的层次结构列表。可从 `View` (视图) 选项卡切换

### 场景窗口
场景节点呈树状层次结构排列，可进行拖拽、双击以及右键菜单栏展开等操作
<div><img src=https://user-images.githubusercontent.com/121164547/226950790-0e55ecc5-a28d-4d30-a000-a3cf07b4b3de.png></div>

### 节点操作
- 支持拖拽移动节点到其它节点或其子节点位置
- 左键单击选中节点，右键展开菜单操作栏
<img src=https://user-images.githubusercontent.com/121164547/226951062-38bb7973-5f1d-462a-a592-474c90400c70.png>
<ul><ul><li>重命名</li>
<li>隐藏</li>
<li>新增节点</li>
<li>删除节点</li>
<li>复制</li>
<li>粘贴</li>
<li>包节点</li>
<li>上传云 (Upload to cloud resource)</li></ul></ul>
<ul><li>左键双击节点，游戏场景窗回镜头会聚焦到该节点对象上。属性窗口会展示该节点的所有属性，可进行编辑。</li></ul>

## 属性栏的使用
当双击选中场景窗口中节点对象时，属性栏会展示出该节点相关的属性，我们可以对属性进行编辑操作，如位置和颜色等。
- 点击非灰色的属性可以编辑当前属性
- 点击分类或属性前方的箭头可以展开或折叠属性。

### 节点属性的编辑
**节点属性** 包含 **基础属性** 和 **自定义属性**
<div><img src=https://user-images.githubusercontent.com/121164547/226962677-e208da26-78e8-49f8-b2e1-ef73aecdad58.png></div>

### 基础属性
- 基础属性是系统内置的，不允许删除，但绝大部分展示出来的属性是可以被开发者修改的。
<html>
<body>

属性类型 | 说明
-- | --
数字 | 可以输入数字
字符串 | 可以输入文字
bool | 可以勾选确认
数组 | 可以在展开后输入多组相同类型值 未展开时编辑暂时无效
颜色 | 类似数组类型 未展开时编辑暂时无效
资源 | 可以直接输入路径 点击后再次点击后方的三个点 可以选择上传资源或使用本地资源
选项 | 可以从提供的多个选项中选择一个

</body>
</html>

### 自定义属性
- 当某个节点对象的属性不能满足开发者的需求的时候，我们提供了扩展属性，这个时候开发者可以通过 属性窗口 最下方的 `Custom Property` 按钮添加自定义属性。
<div><img src=https://user-images.githubusercontent.com/121164547/226963843-132582c4-78b8-4704-b767-868d2ed85d20.png></div>
<br/><p>支持扩展的自定义属性类型有</p>
<div><img src=https://user-images.githubusercontent.com/121164547/226964068-f5b99ffd-e845-45d2-8f90-87d4b7f67a7b.png></div>
<br/><html><body>

属性类型 | 描述
-- | --
bool | BOOL类型 (布尔型逻辑变量)
color | RGB颜色
color array | RGB颜色列阵 (多个RGB颜色)
double | 数字类型
string | 字符串类型
vector2 | 二维坐标
vector3 | 三维坐标
vector4 | 四维坐标

</body></html>

### 沙盒系统的使用
`MiniStudio` 提供了微缩、蓝图和骨骼的编辑功能，用户可以通过 **`沙盒系统`** 入口新建 (点击空白，右键新建) 或编辑已有的模型。可以通过菜单栏 **`View`** (视图) **-> `选项卡` → `沙盒系统`** 打开窗口。
<div><img src=https://user-images.githubusercontent.com/121164547/226965499-adfbb4bd-515a-4f4b-b88e-915eec4f9693.png></div>
<br/><p>沙盒系统包括：</p>

- 微缩
- 蓝图
- 骨骼

### 微缩编辑
![image](https://user-images.githubusercontent.com/121164547/226967951-b8ff2caa-7eb1-4dcb-974e-12990ec3b266.png)

### 蓝图编辑
![image](https://user-images.githubusercontent.com/121164547/226968026-4c5b22bf-e261-421c-8616-ced28dcdc985.png)

### 骨骼编辑
![image](https://user-images.githubusercontent.com/121164547/226968105-28373d06-fae9-416f-8e4f-d43215cec32d.png)

## 模型的使用
本文概述了从使用 `Autodesk Maya` 或 `Blender` 等工具创建的模型，向 `MiniStudio` 上传资源商城的过程。

### 上传资源商城
最简便的模型导入方法是使用 `View` (视图) 选项卡 → `资源商城` 窗口的 `+` (导入) 按钮。
<div><img src=https://user-images.githubusercontent.com/121164547/226969137-ad59fda3-2188-4de2-bf9d-9fec6bd01e9f.png></div>
完成上传后，将会在个人资源文件目录中显示该上传的模型。
<br/>如图，上传一个 `spring` (弹簧) 的 `ojb` 模型：
<div><img src=https://user-images.githubusercontent.com/121164547/226969580-1f4e2957-3a14-4cff-83d1-f60c30e49260.png></div>

### 模型使用
**一、直接从资源商城拖出放置模型**
鼠标左键选中 `资源商城` 的模型 (不松开) ，拖动至地图区域，松开鼠标左键即自动放置到该位置。
<div><img src=https://user-images.githubusercontent.com/121164547/226969580-1f4e2957-3a14-4cff-83d1-f60c30e49260.png></div>
<br/>**二、创建model，修改属性配置成相应模型 (弹簧模型)**
打开 `View` 视图选项卡 → `场景` 管理窗口，在 `WorkSpace` 中创建一个 `Model`。
<div><img src=https://user-images.githubusercontent.com/121164547/226969580-1f4e2957-3a14-4cff-83d1-f60c30e49260.png></div>
<div><img src=https://user-images.githubusercontent.com/121164547/226969580-1f4e2957-3a14-4cff-83d1-f60c30e49260.png></div>
<div><img src=https://user-images.githubusercontent.com/121164547/226969580-1f4e2957-3a14-4cff-83d1-f60c30e49260.png></div>