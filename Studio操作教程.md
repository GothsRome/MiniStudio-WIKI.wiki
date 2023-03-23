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
<html><body>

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

</body></html>
如果镜头未响应键盘控制键，请在游戏编辑器窗口中单击以将其激活。

## 节点列表窗口
`WorkSpace` (管理器) 窗口可显示场景中每个对象的层次结构列表。可从 `View` (视图) 选项卡切换。
<div><img src=https://user-images.githubusercontent.com/121164547/226935313-c02478cb-0be2-457b-b16d-6a662b5acd65.png></div>

## 转换对象
你可以通过 `Home` (主页) 选项卡访问 `Studio` 转换工具，从而定位对象和调整对象大小。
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
<br/>请选择 文件 ( `File` ) → 上传地图 ( 发布至 `MiniStudio` ) 发布你的作品。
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

### 1.工程管理模块
项目的创建和删除
<div><img src=https://user-images.githubusercontent.com/121164547/226945105-deaeecb0-e259-4872-8ca3-07547f229769.png></div>

### 2.新建工程
基于已提供的地图模板创建相应的地图工程
<div><img src=https://user-images.githubusercontent.com/121164547/226945612-d393d85e-b7c1-4494-aad1-9e7afbf6589d.png></div>

### 3.本地工程
本地已经创建的地图工程
<div><img src=https://user-images.githubusercontent.com/121164547/226947198-166aec54-73c8-4fb5-a1b5-853f3ebb054c.png></div>

### 4.线上工程
当前可加入联机编辑的地图工程，进入后即作为客机加入地图编辑。
<div><img src=https://user-images.githubusercontent.com/121164547/226947301-79c2bef3-b552-4bf8-9d21-eadd286d43f2.png></div>

### 5.资源商城工程
到资源商城里获取其它创作者上传的工程，可作模板。
<div><img src=></div>

## 场景节点
`WorkSpace` (管理器) 窗口可显示场景中每个沙盒节点的层次结构列表，可从 `View` (视图) 选项卡切换。

### 场景窗口
场景节点呈树状层次结构排列，可进行拖拽、双击以及右键菜单栏展开等操作。
<div><img src=https://user-images.githubusercontent.com/121164547/226950790-0e55ecc5-a28d-4d30-a000-a3cf07b4b3de.png></div>

### 节点操作
- 支持拖拽移动节点到其它节点或其子节点位置。
- 左键单击选中节点，右键展开菜单操作栏。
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

## 属性栏
当双击选中场景窗口中节点对象时，属性栏会展示出该节点相关的属性，我们可以对属性进行编辑操作，如位置和颜色等。
- 点击非灰色的属性，可以编辑当前属性。
- 点击分类或属性前方的箭头，可以展开或折叠属性。

### 节点属性的编辑
**节点属性** 包含 **基础属性** 和 **自定义属性**。
<div><img src=https://user-images.githubusercontent.com/121164547/226962677-e208da26-78e8-49f8-b2e1-ef73aecdad58.png></div>

### 基础属性
- 基础属性是系统内置的，不允许删除，但绝大部分展示出来的属性是可以被开发者修改的。
<html><body>

属性类型 | 说明
-- | --
数字 | 可以输入数字
字符串 | 可以输入文字
bool | 可以勾选确认
数组 | 可以在展开后输入多组相同类型值，未展开时编辑暂时无效。
颜色 | 类似数组类型 未展开时编辑暂时无效
资源 | 可以直接输入路径，点击后再次点击后方的三个点，可以选择上传资源或使用本地资源。
选项 | 可以从提供的多个选项中选择一个

</body></html>

### 自定义属性
- 当某个节点对象的属性不能满足开发者的需求的时候，我们提供了扩展属性，这个时候开发者可以通过 **`属性窗口`** 最下方的 `Custom Property` 按钮添加自定义属性。
<div><img src=https://user-images.githubusercontent.com/121164547/226963843-132582c4-78b8-4704-b767-868d2ed85d20.png></div>
<br/><p>支持扩展的自定义属性类型有</p>
<div><img src=https://user-images.githubusercontent.com/121164547/226964068-f5b99ffd-e845-45d2-8f90-87d4b7f67a7b.png></div>
<br/><html><body>

属性类型 | 描述
-- | --
`bool` | `BOOL` 类型 (布尔型逻辑变量)
`color` | `RGB` 颜色
`color array` | `RGB` 颜色列阵 (多个 `RGB` 颜色)
`double` | 数字类型
`string` | 字符串类型
`vector2` | 二维坐标
`vector3` | 三维坐标
`vector4` | 四维坐标

</body></html>

## 沙盒系统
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

## 使用模型云资源
本文概述了从使用 `Autodesk Maya` 或 `Blender` 等工具创建的模型，向 `MiniStudio` 上传资源商城的过程。
<br/>`MiniStudio` 为开发者提供了资源商城，用以存储和共享资源给其它开发者使用。

### 上传云资源商城
最简便的模型导入方法是使用 `View` (视图) 选项卡 → **`资源商城`** 窗口的 **`+`** (导入) 按钮。
<div><img src=https://user-images.githubusercontent.com/121164547/226969137-ad59fda3-2188-4de2-bf9d-9fec6bd01e9f.png></div>
完成上传后，将会在个人资源文件目录中显示该上传的模型。

<br/>如图，上传一个 `spring` (弹簧) 的 `ojb` 模型：
<div><img src=https://user-images.githubusercontent.com/121164547/226969580-1f4e2957-3a14-4cff-83d1-f60c30e49260.png></div>

### 下载使用模型
**一、直接从资源商城拖出放置模型**<br/>
<div>鼠标左键选中 <b><code>资源商城</code></b> 的模型 (不松开) ，拖动至地图区域，松开鼠标左键即自动放置到该位置。</div><br/>
<div><img src=https://user-images.githubusercontent.com/121164547/226969580-1f4e2957-3a14-4cff-83d1-f60c30e49260.png></div>

<br/>**二、创建model，修改属性配置成相应模型**<br/>
1. 打开 `View` 视图选项卡 → **`场景`** 管理窗口，在 `WorkSpace` 中创建一个 `Model`。
<div><img src=https://user-images.githubusercontent.com/121164547/226972086-d7b47e38-cc74-429e-955c-5fc13212ecfd.png></div>

2. 在 **`场景`** 管理窗口中选择新创建的 `Model` 对象。

3. 在 **`属性`** 窗口的 `Model` 属性栏，点击 `modelid` 属性。修改为资源商城获取的资源id。配置完成后，就能看到 `Model` 对象已更新为想要设置的模型 (弹簧) 啦！

可以通过如下两种方式设置 `modelid` ：
<ul><ul><li>手动输入：通过复制资源商城 <code>obj</code> 资源 <code>id</code> ，粘贴到 <code>modelid</code> 属性输入框。</li></ul></ul>
<div><img src=https://user-images.githubusercontent.com/121164547/226972757-64902426-1044-418e-af93-64c8f28a64eb.png></div>
<br/><ul><ul><li>自动设置：点击 <code>modelid</code> 属性右侧输入框，点选 <code>...</code> 按钮，
再下拉框选择设置方式：<b><code>上传资源</code></b> 或者 <b><code>云资源</code></b> 。</li></ul></ul>
<div><img src=https://user-images.githubusercontent.com/121164547/226973091-e53ad99c-e2cd-479f-b846-6a1bd2f79ae9.png></div>

## 物理的使用
### 物理
在新引擎的支持下，迷你世界可以使用物理效果，让游戏世界更加真实。包括但不限于重力、质量和速度等。除了基础的物理外，还可以设置一些物理约束来增加游戏世界的物理效果，例如弹簧和铰链等。

### 物理属性
玩家可以通过选中场景模型，修改对应的物理属性。
<div><img src=https://studio.miniworldgame.com/wiki/Images/tutorials_imgs/BaseUsed/physicsproperty.png></div>

玩家可以通过属性面板设置模型的质量、摩擦力等，也可通过代码在其运行的进行动态的修改。注意如果想要模型响应这些物理属性，`Anchored` 属性必须取消勾选。

### 物理碰撞
除了模型的基础物理，玩家还可以通过设置模型包围盒设置模型的物理碰撞。
<div><img src=https://studio.miniworldgame.com/wiki/Images/tutorials_imgs/BaseUsed/collision.png></div>
在这里可以设置模型是否可以产生碰撞，以及设置碰撞组。

## APPID的使用
当前地图开发者仅能创建单张地图。通过跨地图传送，开发者可以将一系列的地图组合在一起，形成一个更大规模、更具玩法深度的游戏。

- `APPID` 可以将一系列地图组织在一起，实现更大规模的游戏体验。
- 一个应用下的数据是互通的，包含玩家数据、地图数据、键值存储和排行榜等。
- 一个地图仅允许被一个 `APPID` 关联。

### 创建APPID
在 **`文件` -> `设置` ->** `APPID` 下可以多 `APPID` 进行管理。开发者可以创建 `APPID` ，绑定地图至指定 `APPID` ，以及删除 `APPID` 。
<div><img src=https://user-images.githubusercontent.com/121164547/226981759-21cfa167-eeae-469e-a97d-30e4a7f5cbb7.png></div>

同一个 `APPID` 下的地图，使用 [`CloudService`](https://github.com/GothsRome/MiniStudio-WIKI/wiki/类#CloudService) 上传的数据都会共通。意味着开发者可以在甲地图上传数据，在乙地图使用。

# Studio功能进阶
## 自定义方块
`MiniStudio` 为开发者提供了丰富的方块创作功能 <s>(沙盒游戏本体传统艺能)</s> ，开发者可以通过方块操作窗口，创建自定义方块，也可以使用系统的方块，在地图中搭建各式各样的地形地貌，没有做不到，只有想不到。
<div><img src=https://user-images.githubusercontent.com/121164547/226982798-4a297365-6b8c-40c2-a3ae-ec22d0aa5bd3.png></div>

方块操作窗口可以通过菜单栏 `View` 选项卡 **→ `方块操作`** (Block Operation) 打开。
<div><img src=https://user-images.githubusercontent.com/121164547/226984077-26caaadf-a9c2-47b4-bb2c-177c33ccc20a.png></div>

### 新建方块
1. 直接点击“新建方块”按钮，默认会以“草块”为模板创建方块。新建的方块会显示在“创建”栏目录。
<div><img src=https://user-images.githubusercontent.com/121164547/226984560-a0493b20-45da-4d21-aaf6-2bb1abf83e9c.png></div>

2. 点击“方块”以展开“方块栏”，单击鼠标右键，选择以此为模板创建 (Create by this) ；新建的方块会在“创建栏”里出现。
<div><img src=https://user-images.githubusercontent.com/121164547/226985275-139c6fb2-03b4-4e5e-ad1c-47b185a26f10.png></div>

### 修改方块属性
1. 点击“创建”展开“创建栏”，单击选中新建的方块，属性窗口 ( `View` **→ `属性面板`** ）会展示该方块的所有属性。
<div><img src=https://user-images.githubusercontent.com/121164547/226985680-16dfb44e-88e8-4734-8625-f79740b788ba.png></div>

2. 修改该地心基石的方块颜色——选中“方块颜色”右边，弹出颜色选择器，选择一种红色。
<div><img src=https://user-images.githubusercontent.com/121164547/226985858-19a4da82-8c9b-498b-8491-25b66efac07d.png></div>

3. 点击属性窗口最下方的“保存”按钮，保存该方块的属性修改。
<div><img src=https://user-images.githubusercontent.com/121164547/226985937-7e4aed97-c187-406a-949b-f4dc74e83a49.png></div>

### 方块放置
1. 在 **`方块操作`** 窗口选中想要放置的方块，选择操作模式为添加，放置方块。
<div><img src=https://user-images.githubusercontent.com/121164547/226986338-b0c04ab3-e248-4624-bf81-42d8670deb59.png></div>

2. 放置完成后，可以在游戏窗口看到刚刚新建的红色地心基石方块。
<div><img src=https://user-images.githubusercontent.com/121164547/226986417-b4890248-f878-4e86-ba13-7ebb8398d838.png></div>

## 团队创作
- **局域网联机**

### 一、如何创建主机
1. 启动 `Studio` ，在 **`新建工程`** 栏选中一个模板 (如草地模板 `Grassland` ) **-> `新建`** 工程。
<div><img src=https://user-images.githubusercontent.com/121164547/226988274-c559ff0f-8298-4e12-967e-7ef7ea56c90f.png></div><br/>

2. 创建完地图工程后，点击 **`文件` -> `关闭工程`** ，退回工程选择页。
<div><img src=https://user-images.githubusercontent.com/121164547/226988516-c0015cbb-9deb-4055-a6b7-f0071af36423.png></div><br/>

3. 在 **`本地工程`** 栏选中刚刚创建的地图工程Grassland04。启动方式选择 **`联机编辑` -> `启动`**
<div><img src=https://user-images.githubusercontent.com/121164547/226991066-7319199d-fff9-45a5-b0b5-e172e343856e.png></div><br/>

4. 进入编辑器主页后，可以在 **`团队创作`** 窗口看到当前主机账号 (显示为绿色) 。可以通过 **`视图` -> `团队创作`** 打开 **`团队创作`** 窗口。
<div><img src=https://user-images.githubusercontent.com/121164547/226989069-75419441-ae6a-4fe3-a154-dc822701b882.png></div>

### 二、客机如何加入联机编辑
1. 启动 `Studio` 。在 **`在线工程`** 栏中找到将要参与的主机地图工程，如若没有看到，可以使用右下角的刷新试试。
2. 选中要参与的联机地图工程，点击加入键。
<div><img src=https://user-images.githubusercontent.com/121164547/226989445-365f5baa-e9d2-4edf-9d3a-ed082bb8357b.png></div><br/>

3. 进入编辑器主页后，可以在 **`团队创作`** 窗口看到当前创作团队的主客机账号信息 (主机账号为绿色，客机账号为浅蓝色) 。
<div><img src=https://user-images.githubusercontent.com/121164547/226989719-8a0b803d-1932-41f3-871c-5de7d849c83b.png></div>

### 三、联机创作
1. 主机中，打开 **`视图` -> `方块操作`** 窗口，选中 **`添加`** 按钮，选择一个方块 (地心石) ，放置到地图中。
<div><img src=https://user-images.githubusercontent.com/121164547/226990079-68eaf221-e656-4ac2-a7da-77054dba58b0.png></div><br/>

2. 客机视角，可以看到地图中相同坐标位置被放置了一个地心石方块。
<div><img src=https://user-images.githubusercontent.com/121164547/226990176-9146948c-e3b6-4c59-9008-2cd0f70dd9dc.png></div><br/>

3. 客机中，在节点列表中添加一个 `Model` 节点。
<div><img src=https://user-images.githubusercontent.com/121164547/226990304-c9db4d7b-5b0a-4b4d-9aef-5d682fe7f59d.png></div><br/>

4. 客机视角中，可以看到地图中被放置了一个 `Model` 模型对象。
<div><img src=https://user-images.githubusercontent.com/121164547/226990432-c6a62810-a323-4b43-bdb5-eef7e7bfb4e3.png></div><br/>

5. 主机视角中，可以看到地图中相同坐标位置被放置了一个 `Model` 模型对象。
<div><img src=https://user-images.githubusercontent.com/121164547/226990520-addb3482-61a6-439e-a41b-285dcc8bac02.png></div>

# Studio使用规范
*注：所有地图资源建议使用全英文路径和命名。*

> 1、中文路径或命名可能导致解析的编码不匹配从而出现乱码；<br/>
> 2、地图中的中文资源可能会导致 `MiniGame` 下载该游戏地图解压失败。

## 资源背包命名规范
- **资源ID简介**
<html><body>

资源ID协议<br>(前缀) | 资源ID信息 | 描述
-- | -- | --
`sandboxSysId` | `AssetSubCategory::SYS` | (常用) 游戏内置资源目录 ( `res` ) 的资源。(从本地加载)
`RainbowId` | `AssetSubCategory::RAINBOW` | (常用) 引擎云资源 ( `profab` 等引擎工具产生的资源) 。(使用引擎统一接口加载)
`sandboxNetworkId` | `AssetSubCategory::CLOUD` | (常用) 沙盒上传的云资源 (可能是图片、音视频、节点包和蓝图等) 。(沙盒从云服下载资源后加载)
`sandboxId` | `AssetSubCategory::LOCAL` | (预留) 地图存档目录 ( `data/w\*\*\*\*\*\*\*/sandbox/asset` ) 的资源。(主机需要同步给客机)

</body></html>

1. **内置资源**<br/><br/>
前缀是 `sandboxSysId://` ，是游戏内置的原生资源，一般在 `AssetRuntime/EngineResource/Assets/Resources` 文件夹下。
<div><img src=https://user-images.githubusercontent.com/121164547/226994703-7c384d27-aee1-415e-9ffc-923e210c24bb.png></div><br/>

2. **地图目录资源**<br/><br/>
前缀是 `sandboxId://` ，是`w\*\*\*\*\*\*\*/sandbox/assets` 地图目录文件夹下的资源。
<div><img src=https://user-images.githubusercontent.com/121164547/226994749-fd78d820-0efb-4a02-b630-154e62335133.png></div><br/>

3. **云资源**<br/><br/>
上传到云服的沙盒资源，如果是引擎支持的资源，使用引擎的同步加载接口加载 (沙盒层封装了请求下载路径并下载的过程) ，前缀是 `sandboxNetworkId://` 。<br/>
<i>注意: 对于模型的云资源，因为模型分为 " `omod` \ `obj` \ `cm` \ `fcm` " 等不同格式，不同格式的加载方式不同，所以云资源需要指定文件类型，前缀的格式就是 `sandboxNetworkId&filetype=* ://"` 。</i>
> 目前除了模型资源，其他资源不需要指定文件类型。
<html><body>

云资源类型 | id云资源规则前缀 | 描述
-- | -- | --
`omod` | `sandboxNetworkId&filetype=1://` | 游戏配置文件
`obj` | `sandboxNetworkId&filetype=2://` | 3D模型
`cm` | `sandboxNetworkId&filetype=3://` | `Sanny Builder`
`fcm` | `sandboxNetworkId&filetype=4://` | `FCEUX` 类型 `Open Source`
`png` | `sandboxNetworkId&filetype=5://` | 位图
`jpg` | `sandboxNetworkId&filetype=6://` | 压缩图
`jpeg` | `sandboxNetworkId&filetype=7://` | 压缩图
`mp4` | `sandboxNetworkId&filetype=8://` | 视频
`wav` | `sandboxNetworkId&filetype=9://` | 音频
`map3` | `sandboxNetworkId&filetype=10://` | 音频
`ogg` | `sandboxNetworkId&filetype=11://` | 音频
`snp` | `sandboxNetworkId&filetype=12://` | 节点包
`mat` | `sandboxNetworkId&filetype=13://` | 材质
`templatemat` | `sandboxNetworkId&filetype=14://` | 沙盒先不作区分类型细节，等接口接入需要针对修改时，再作处理
`hlsli shader` | `sandboxNetworkId&filetype=15://` | 增类着色器
`skAnim` | `sandboxNetworkId&filetype=16://` | 骨骼动画
`anim` | `sandboxNetworkId&filetype=17://` | 动画
`skeleton` | `sandboxNetworkId&filetype=18://` | 骨骼
`animmask` | `sandboxNetworkId&filetype=19://` | 抛物线动画
`overrideController` | `sandboxNetworkId&filetype=20://` | 重载控制器
`controller` | `sandboxNetworkId&filetype=21://` | 控制器
`prefab` | `sandboxNetworkId&filetype=22://` | 预制体
`meta` | `sandboxNetworkId&filetype=23://` | 资源描述文件 (目前当 `prefab` 使用)
`scene` | `sandboxNetworkId&filetype=24://` | 场景资源 (目前当 `prefab` 使用)
`gsm` | `sandboxNetworkId&filetype=25://` | 实体模型 `mesh`
`bp` | `sandboxNetworkId&filetype=26://` | 蓝图
`hlsli` | `sandboxNetworkId&filetype=27://` | 增加类型
`mesh` | `sandboxNetworkId&filetype=28://` | 先使用模型标记吧

</body></html>

## 骨骼槽位装备规范
- 骨骼模型简图，如下图：
<div><img src=https://user-images.githubusercontent.com/121164547/226999130-e90dbc6f-7087-46a9-9a02-7d115ba9211b.png></div><br/>

- 附加装备：骨骼增加对应隐藏的槽位用于将装备添加至正确位置
<html><body>

槽位名称 | 中文 | 装备方式 | 对应普通人形 | 对应简单人形 | 对应四肢生物
-- | -- | -- | -- | -- | --
`Root` | 根节点 |   | `#12641` (根骨骼) | `#12641` (根骨骼) | `#12641` (根骨骼)
`Hat` | 帽子 | 附加 | `#12644` (头) 上方 | `#12644` (头) 上方 | `#12644` (头)
`Mask` | 面具 | 附加 | `#12644` (头) 正面 | `#12644` (头) 正面 | `#12644` (头)
`Head` | 头 |   | `#12644` (头) | `#12644` (头) | `#12644` (头)
`Handle` | 手持 | 附加 | `#12647` (右手) | `#12645` (右上臂) 末端 |  
`LeftHandle` | 左手持 | 附加 | `#12650` (左手) | `#12648` (左上臂) 末端 |  
`LeftHand` | 左手 |   | `#12650` (左手) |   |  
`RightHand` | 右手 |   | `#12647` (右手) |   |  
`LeftArm` | 左上臂 |   | `#12648` (左上臂) | `#12648` (左上臂) |  
`RightArm` | 右上臂 |   | `#12645` (右上臂) | `#12645` (右上臂) |  
`LeftShouder` | 左肩 | 附加 | `#12643` (胸部) 左上 |   |  
`RightShouder` | 右肩 | 附加 | `#12643` (胸部) 右上 |   |  
`LeftForeArm` | 左前臂 |   | `#12649` (左前臂) |   |  
`RightForeArm` | 右前臂 |   | `#12646` (右前臂) |   |  
`UpperBody` | 上身 |   | `#12642` (上半身) | `#12642` (上半身) |  
`Medal` | 勋章 | 附加 | `#12643` (胸部) 左侧 | `#12642` (上半身) |  
`Backpack` | 背包 | 附加 | `#12643` (胸部) 背面 | `#12642` (上半身) 背面 |  
`LowerBody` | 裤子 |   | `#12651` (下半身) |   |  
`LeftFoot` | 左脚 |   | `#12654` (左脚) 替换 | `#12652` (左大腿) 末端 附加 |  
`RightFoot` | 右脚 |   | `#12657` (右脚) 替换 | `#12655` (右大腿) 末端 附加 |  
`LeftThigh` | 左大腿 |   | `#12652` (左大腿) | `#12652` (左大腿) |  
`RightThigh` | 右大腿 |   | `#12655` (右大腿) | `#12655` (右大腿) |  
`LeftLeg` | 左小腿 |   | `#12653` (左小腿) |   |  
`RightLeg` | 右小腿 |   | `#12656` (右小腿) |   |  
`Chest` | 胸 |   | `#12643` (胸部) |   |  
`Tail` | 尾 |   | `#12651` (下半身) 附加 | `#12651` (下半身) 附加 | `#12662` (尾部) 替换
`LegFL` | 左前腿 | 替换 |   |   | `#12658` (左前腿)
`LegFR` | 右前腿 | 替换 |   |   | `#12659` (右前腿)
`LegBL` | 左后腿 | 替换 |   |   | `#12660` (左后腿)
`LegBR` | 右后腿 | 替换 |   |   | `#12661` (右后腿)

</body></html>

- 骨骼模型层级结构
<div><img src=https://user-images.githubusercontent.com/121164547/227000838-c3608c01-5cd6-4f99-bfd2-f635ca11c03b.png></div>