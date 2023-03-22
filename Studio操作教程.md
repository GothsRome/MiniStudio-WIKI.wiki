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