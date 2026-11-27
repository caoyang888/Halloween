# Halloween 美术资产全量索引与复用指南 (`Assets/GUIPack-Halloween`)

> 本文档由 AI 通过低 token 消耗方案（Python 提取全量尺寸元数据 + 生成 19 张带文件名标签的缩略图拼图网格 Contact Sheets 进行逐一视觉核验）全面分析生成。
> 旨在帮助其他项目或 AI 编码助手**免去遍历大量图片的高额消耗，直接通过关键词/目录/分辨率秒级定位并复用本工程下的所有美术资产**。

## 1. 工程资产总览与目录结构

| 顶层目录 | 文件数量 | 格式 | 定位与复用建议 |
| :--- | :---: | :---: | :--- |
| `Assets/GUIPack-Halloween/Demo/Sprites/` | **567** | `.png` | **Unity/游戏引擎即用图集**：包含切分好的按钮、弹窗、进度条、背景、骨骼动画拆件(`Body`/`ArmLeft`/`WingLeft`等)、白图标与彩色道具。 |
| `Assets/GUIPack-Halloween/Sources/PNG/` | **301** | `.png` | **高精独立 PNG 源图**：分辨率更高（300~800px），且包含 `Demo` 中未使用的 **118 张 SweetsIcons 糖果/蛋糕** 与 **7 张高精魔药**，强烈建议三消/合成/休闲项目优先来这里找棋子！ |
| `Assets/GUIPack-Halloween/Sources/SVG/` | **419** | `.svg` | **矢量源文件**：与 `Sources/PNG` 及按钮/角色高度对应，可无限放大导出任意分辨率或用代码直接渲染。 |
| `Assets/GUIPack-Halloween/Sources/PSD/` | **423** | `.psd` | **Photoshop 分层源文件**：支持修改文字、颜色、图层样式与骨骼拆件细节。 |
| `Assets/GUIPack-Halloween/Sources/MockupsPSD/` | **18** | `.psd` | **整屏 UI 排版原型稿**：18 个完整界面/弹窗的 PSD 排版参考（主界面、关卡地图、玩法界面、各类弹窗）。 |

### 快速场景检索（AI 速查表）
- **需要 UI 按钮/滑块/复选框/进度条**：看 `Demo/Sprites/Buttons/`（8色×多尺寸石质按钮）与 `Demo/Sprites/ProgressBar/`。
- **需要 白色单色 UI 图标**：看 `Demo/Sprites/Icons/BasicWhite/`（64个）或高清原图 `Sources/PNG/WhiteIcons/`（60个，含 SVG）。
- **需要 三消/泡泡龙/合成游戏棋子**：看 `Sources/PNG/SweetsIcons/`（118个糖果/棒棒糖/蛋糕/甘草糖）与 `Sources/PNG/Game_BubbleIcons/`（47个主题泡泡球）。
- **需要 万圣节道具/图标（药水/金币/宝箱/墓碑/南瓜/黑猫/幽灵/骷髅）**：看 `Sources/PNG/MixedIcons/`、`Sources/PNG/PotionIcons/`、`Sources/PNG/CoinIcons/` 或 `Demo/Sprites/Icons/Colored/`。
- **需要 角色头像**：看 `Sources/PNG/Avatars/`（13个高精头像）与 `Demo/Sprites/Icons/Avatars/`（含石质相框）。
- **需要 可做骨骼/帧动画的角色**：看 `Demo/Sprites/Scenes/` 与 `Demo/Sprites/Popups/Game/`（女巫、黑猫、死神、蝙蝠、幽灵均已拆好头/身/四肢/翅膀）。
- **需要 背景图与关卡地图**：看 `Demo/Sprites/Scenes/Home/`（横版/竖版夜空墓地）、`Demo/Sprites/Scenes/Level/Map/`（3张大地图）。

## 2. `Demo/Sprites/` 全量资产清单（567 张 PNG）

### `Demo/Sprites/BasicElements/Effects/` (7 张) — 通用光效与发光粒子
> **用途说明**：白色圆形光晕、放射状星芒(RadialShine1/2)、环形光圈(RingShine/RingShineFine)、柔光球(ShineBlur)、四角星闪烁(StarGlitter)，用于按钮高亮、奖励光效与动画点缀。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `CircleGlow.png` | 100×100 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Effects/CircleGlow.png` |
| `RadialShine1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Effects/RadialShine1.png` |
| `RadialShine2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Effects/RadialShine2.png` |
| `RingShine.png` | 419×419 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Effects/RingShine.png` |
| `RingShineFine.png` | 419×419 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Effects/RingShineFine.png` |
| `ShineBlur.png` | 100×100 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Effects/ShineBlur.png` |
| `StarGlitter.png` | 100×100 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Effects/StarGlitter.png` |

### `Demo/Sprites/BasicElements/Shapes/` (5 张) — 基础纯白遮罩与几何图形
> **用途说明**：纯白圆形、渐变方块、八边形、圆角矩形、正方形，用于 Unity UI Mask 遮罩、底色填充与染色。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Circle.png` | 128×128 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Shapes/Circle.png` |
| `Gradient.png` | 32×32 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Shapes/Gradient.png` |
| `Polygon.png` | 128×128 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Shapes/Polygon.png` |
| `Rounded Square.png` | 128×128 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Shapes/Rounded Square.png` |
| `Square.png` | 32×32 | `Assets/GUIPack-Halloween/Demo/Sprites/BasicElements/Shapes/Square.png` |

### `Demo/Sprites/Buttons/Checkbox/` (2 张) — 复选框控件
> **用途说明**：深紫色石质边框复选框底框(`Checkbox`)与灰色立体勾选标记(`Checkmark`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Checkbox.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Checkbox/Checkbox.png` |
| `Checkmark.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Checkbox/Checkmark.png` |

### `Demo/Sprites/Buttons/Play/` (1 张) — 主界面 Play 按钮
> **用途说明**：紫色石质质感长条主按钮(`Play Button`)，带裂纹与高光，用于开始游戏。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Play Button.png` | 762×365 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Play/Play Button.png` |

### `Demo/Sprites/Buttons/Polygon/` (8 张) — 八边形石质按钮（8色）
> **用途说明**：深色描边卡通石块质感八边形按钮，含蓝灰、蓝、纯白边框遮罩(`Border`)、深灰、灰、绿、紫、红，适合关卡/功能图标按钮。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Blue Gray.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Polygon/Blue Gray.png` |
| `Blue.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Polygon/Blue.png` |
| `Border.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Polygon/Border.png` |
| `Gray Dark.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Polygon/Gray Dark.png` |
| `Gray.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Polygon/Gray.png` |
| `Green.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Polygon/Green.png` |
| `Purple.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Polygon/Purple.png` |
| `Red.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Polygon/Red.png` |

### `Demo/Sprites/Buttons/Rectangle/` (24 张) — 长矩形石质按钮（8色×3变体）
> **用途说明**：350×180 石质圆角矩形按钮，含蓝/灰/绿/橙/紫/红/青绿/紫罗兰共8种配色，每种有 1/2/3 三种石纹与高光变体，适合常规文字按钮。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Blue 1.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Blue 1.png` |
| `Blue 2.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Blue 2.png` |
| `Blue 3.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Blue 3.png` |
| `Gray 1.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Gray 1.png` |
| `Gray 2.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Gray 2.png` |
| `Gray 3.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Gray 3.png` |
| `Green 1.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Green 1.png` |
| `Green 2.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Green 2.png` |
| `Green 3.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Green 3.png` |
| `Orange 1.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Orange 1.png` |
| `Orange 2.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Orange 2.png` |
| `Orange 3.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Orange 3.png` |
| `Purple 1.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Purple 1.png` |
| `Purple 2.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Purple 2.png` |
| `Purple 3.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Purple 3.png` |
| `Red 1.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Red 1.png` |
| `Red 2.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Red 2.png` |
| `Red 3.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Red 3.png` |
| `Teal 1.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Teal 1.png` |
| `Teal 2.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Teal 2.png` |
| `Teal 3.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Teal 3.png` |
| `Violet 1.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Violet 1.png` |
| `Violet 2.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Violet 2.png` |
| `Violet 3.png` | 350×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle/Violet 3.png` |

### `Demo/Sprites/Buttons/Rectangle-Short/` (24 张) — 短矩形石质按钮（8色×3变体）
> **用途说明**：300×180 短款石质按钮，配色与纹理同 Rectangle（8色×3变体），适合紧凑弹窗确认/取消按钮。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Blue - Short 1.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Blue - Short 1.png` |
| `Blue - Short 2.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Blue - Short 2.png` |
| `Blue - Short 3.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Blue - Short 3.png` |
| `Gray - Short 1.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Gray - Short 1.png` |
| `Gray - Short 2.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Gray - Short 2.png` |
| `Gray - Short 3.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Gray - Short 3.png` |
| `Green - Short 1.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Green - Short 1.png` |
| `Green - Short 2.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Green - Short 2.png` |
| `Green - Short 3.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Green - Short 3.png` |
| `Orange - Short 1.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Orange - Short 1.png` |
| `Orange - Short 2.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Orange - Short 2.png` |
| `Orange - Short 3.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Orange - Short 3.png` |
| `Purple - Short 1.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Purple - Short 1.png` |
| `Purple - Short 2.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Purple - Short 2.png` |
| `Purple - Short 3.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Purple - Short 3.png` |
| `Red - Short 1.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Red - Short 1.png` |
| `Red - Short 2.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Red - Short 2.png` |
| `Red - Short 3.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Red - Short 3.png` |
| `Teal - Short 1.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Teal - Short 1.png` |
| `Teal - Short 2.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Teal - Short 2.png` |
| `Teal - Short 3.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Teal - Short 3.png` |
| `Violet - Short 1.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Violet - Short 1.png` |
| `Violet - Short 2.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Violet - Short 2.png` |
| `Violet - Short 3.png` | 300×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Rectangle-Short/Violet - Short 3.png` |

### `Demo/Sprites/Buttons/Slider/` (4 张) — 滑动条控件
> **用途说明**：石质长条轨道（激活深紫 `SliderActive` / 未激活深黑 `SliderInactive`）及灰/紫石质方形滑块按钮(`SliderButtonGrey/Purple`)，用于音量/设置滑块。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `SliderActive.png` | 400×108 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Slider/SliderActive.png` |
| `SliderButtonGrey.png` | 146×138 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Slider/SliderButtonGrey.png` |
| `SliderButtonPurple.png` | 146×138 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Slider/SliderButtonPurple.png` |
| `SliderInactive.png` | 400×108 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Slider/SliderInactive.png` |

### `Demo/Sprites/Buttons/Square/` (24 张) — 正方形石质按钮（8色×3变体）
> **用途说明**：256×256 方形石质按钮（8色×3变体），适合放置单个白色或彩色图标。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Blue 1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Blue 1.png` |
| `Blue 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Blue 2.png` |
| `Blue 3.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Blue 3.png` |
| `Gray 1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Gray 1.png` |
| `Gray 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Gray 2.png` |
| `Gray 3.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Gray 3.png` |
| `Green 1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Green 1.png` |
| `Green 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Green 2.png` |
| `Green 3.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Green 3.png` |
| `Orange 1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Orange 1.png` |
| `Orange 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Orange 2.png` |
| `Orange 3.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Orange 3.png` |
| `Purple 1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Purple 1.png` |
| `Purple 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Purple 2.png` |
| `Purple 3.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Purple 3.png` |
| `Red 1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Red 1.png` |
| `Red 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Red 2.png` |
| `Red 3.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Red 3.png` |
| `Teal 1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Teal 1.png` |
| `Teal 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Teal 2.png` |
| `Teal 3.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Teal 3.png` |
| `Violet 1.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Violet 1.png` |
| `Violet 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Violet 2.png` |
| `Violet 3.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square/Violet 3.png` |

### `Demo/Sprites/Buttons/Square-Big/` (6 张) — 大号方形石质按钮（2色×3变体）
> **用途说明**：242×231 灰/紫大号石质按钮（各3种纹理），适合道具栏或技能格底框。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `GreySquareBigButton1.png` | 242×231 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square-Big/GreySquareBigButton1.png` |
| `GreySquareBigButton2.png` | 242×231 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square-Big/GreySquareBigButton2.png` |
| `GreySquareBigButton3.png` | 242×231 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square-Big/GreySquareBigButton3.png` |
| `PurpleSquareBigButton1.png` | 242×231 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square-Big/PurpleSquareBigButton1.png` |
| `PurpleSquareBigButton2.png` | 242×231 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square-Big/PurpleSquareBigButton2.png` |
| `PurpleSquareBigButton3.png` | 242×231 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Square-Big/PurpleSquareBigButton3.png` |

### `Demo/Sprites/Buttons/Toggle/` (1 张) — 开关/选择指示器
> **用途说明**：深色八边形带双蓝点装饰的选中态按钮(`Select`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Select.png` | 128×128 | `Assets/GUIPack-Halloween/Demo/Sprites/Buttons/Toggle/Select.png` |

### `Demo/Sprites/Icons/Avatars/` (17 张) — 万圣节角色头像与相框组件
> **用途说明**：13张方形卡通万圣节角色头像（科学怪人/木乃伊/吸血鬼/缝合怪/死神/僵尸男孩/黑猫/白衣女鬼/双马尾僵尸妹/骷髅发饰蓝发妹/女巫1/蜘蛛女巫/黑猫小女巫）+ 石质相框(`Border`)、发光遮罩(`BorderShadow`)、左右金属钉(`NailLeft/Right`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Border.png` | 349×350 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/Border.png` |
| `BorderShadow.png` | 381×377 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/BorderShadow.png` |
| `BoyAvatar1.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/BoyAvatar1.png` |
| `BoyAvatar2.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/BoyAvatar2.png` |
| `BoyAvatar3.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/BoyAvatar3.png` |
| `BoyAvatar4.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/BoyAvatar4.png` |
| `BoyAvatar5.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/BoyAvatar5.png` |
| `BoyAvatar6.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/BoyAvatar6.png` |
| `CatAvatar.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/CatAvatar.png` |
| `CreepyGirlAvatar.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/CreepyGirlAvatar.png` |
| `GirlAvatar1.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/GirlAvatar1.png` |
| `GirlAvatar2.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/GirlAvatar2.png` |
| `GirlAvatar3.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/GirlAvatar3.png` |
| `GirlAvatar4.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/GirlAvatar4.png` |
| `GirlAvatar5.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/GirlAvatar5.png` |
| `NailLeft.png` | 30×44 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/NailLeft.png` |
| `NailRight.png` | 28×43 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Avatars/NailRight.png` |

### `Demo/Sprites/Icons/BasicWhite/Arrows/` (15 张) — 白色剪影图标 - 箭头与播放控制
> **用途说明**：手绘卡通风纯白方向箭头、快进/快退、上一曲/下一曲、刷新(`Reload`)、重玩(`Replay`)、退出(`Exit`)、播放(`Play`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Arrow Down.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Arrow Down.png` |
| `Arrow Left.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Arrow Left.png` |
| `Arrow Right.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Arrow Right.png` |
| `Arrow Up.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Arrow Up.png` |
| `Arrows Backwards.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Arrows Backwards.png` |
| `Arrows Forwards.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Arrows Forwards.png` |
| `Basic Backwards.png` | 100×100 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Basic Backwards.png` |
| `Basic Left.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Basic Left.png` |
| `Basic Reload.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Basic Reload.png` |
| `Basic Right.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Basic Right.png` |
| `Exit.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Exit.png` |
| `Forwards.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Forwards.png` |
| `Play.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Play.png` |
| `Reload.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Reload.png` |
| `Replay.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Arrows/Replay.png` |

### `Demo/Sprites/Icons/BasicWhite/Basic/` (11 张) — 白色剪影图标 - 通用UI功能
> **用途说明**：聊天气泡、时钟、爱心、问号帮助、信息(`Info`)、锁(`Lock`)、信封(`Mail`)、加号(`Plus`)、设置齿轮(`Settings`)、购物车(`Shop`)、五角星(`Star`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Chat.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Chat.png` |
| `Clock.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Clock.png` |
| `Heart.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Heart.png` |
| `Help.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Help.png` |
| `Info.png` | 100×100 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Info.png` |
| `Lock.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Lock.png` |
| `Mail.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Mail.png` |
| `Plus.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Plus.png` |
| `Settings.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Settings.png` |
| `Shop.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Shop.png` |
| `Star.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Basic/Star.png` |

### `Demo/Sprites/Icons/BasicWhite/Bat/` (2 张) — 白色剪影图标 - 蝙蝠
> **用途说明**：普通蝙蝠(`Bat`)与愤怒蝙蝠(`Bat Angry`)剪影。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Bat Angry.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Bat/Bat Angry.png` |
| `Bat.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Bat/Bat.png` |

### `Demo/Sprites/Icons/BasicWhite/Batch/` (2 张) — 白色剪影图标 - 徽章与排行
> **用途说明**：骷髅徽章(`Batch`)与柱状图排行榜(`Ranking`)剪影。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Batch.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Batch/Batch.png` |
| `Ranking.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Batch/Ranking.png` |

### `Demo/Sprites/Icons/BasicWhite/Book/` (2 张) — 白色剪影图标 - 书籍
> **用途说明**：竖版破损书(`Book Basic`)与横版魔法书(`Book`)剪影。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Book Basic.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Book/Book Basic.png` |
| `Book.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Book/Book.png` |

### `Demo/Sprites/Icons/BasicWhite/Ghost/` (2 张) — 白色剪影图标 - 幽灵
> **用途说明**：长尾幽灵(`Ghost 2`)与呆萌小幽灵(`Ghost`)剪影。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Ghost 2.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Ghost/Ghost 2.png` |
| `Ghost.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Ghost/Ghost.png` |

### `Demo/Sprites/Icons/BasicWhite/Grave/` (3 张) — 白色剪影图标 - 墓碑与棺材
> **用途说明**：十字架棺材(`Coffin`)、十字架墓碑(`Cross`)、RIP墓碑(`Grave RIP`)剪影。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Coffin.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Grave/Coffin.png` |
| `Cross.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Grave/Cross.png` |
| `Grave RIP.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Grave/Grave RIP.png` |

### `Demo/Sprites/Icons/BasicWhite/Media/` (4 张) — 白色剪影图标 - 媒体与通知
> **用途说明**：铃铛提醒(`Alert`)、音符(`Music`)、喇叭音效(`Sound`)、胶片视频(`Video`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Alert.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Media/Alert.png` |
| `Music.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Media/Music.png` |
| `Sound.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Media/Sound.png` |
| `Video.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Media/Video.png` |

### `Demo/Sprites/Icons/BasicWhite/Misc/` (6 张) — 白色剪影图标 - 万圣节杂项
> **用途说明**：包装糖果(`Candy`)、黑猫头(`Cat`)、乌鸦(`Crow`)、弯月(`Moon`)、南瓜灯(`Pumpkin`)、蜘蛛(`Spider`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Candy.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Misc/Candy.png` |
| `Cat.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Misc/Cat.png` |
| `Crow.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Misc/Crow.png` |
| `Moon.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Misc/Moon.png` |
| `Pumpkin.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Misc/Pumpkin.png` |
| `Spider.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Misc/Spider.png` |

### `Demo/Sprites/Icons/BasicWhite/Navigation/` (3 张) — 白色剪影图标 - 导航菜单
> **用途说明**：列表关卡(`Level`)、汉堡菜单(`Menu`)、暂停双竖线(`Pause`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Level.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Navigation/Level.png` |
| `Menu.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Navigation/Menu.png` |
| `Pause.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Navigation/Pause.png` |

### `Demo/Sprites/Icons/BasicWhite/Potion/` (3 张) — 白色剪影图标 - 药水瓶
> **用途说明**：空瓶(`Potion Empty`)、半满(`Potion Half`)、满瓶(`Potion Full`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Potion Empty.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Potion/Potion Empty.png` |
| `Potion Full.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Potion/Potion Full.png` |
| `Potion Half.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Potion/Potion Half.png` |

### `Demo/Sprites/Icons/BasicWhite/Skull/` (2 张) — 白色剪影图标 - 骷髅与骨头
> **用途说明**：交叉骨头(`Bones`)与骷髅头(`Skull`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Bones.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Skull/Bones.png` |
| `Skull.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Skull/Skull.png` |

### `Demo/Sprites/Icons/BasicWhite/Spiral/` (2 张) — 白色剪影图标 - 螺旋
> **用途说明**：双线螺旋糖(`Spiral Candy`)与单线旋涡(`Spiral`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Spiral Candy.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Spiral/Spiral Candy.png` |
| `Spiral.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Spiral/Spiral.png` |

### `Demo/Sprites/Icons/BasicWhite/Tools/` (2 张) — 白色剪影图标 - 工具
> **用途说明**：斧头(`Axe`)与死神镰刀(`Scythe`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Axe.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Tools/Axe.png` |
| `Scythe.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Tools/Scythe.png` |

### `Demo/Sprites/Icons/BasicWhite/User/` (4 张) — 白色剪影图标 - 用户与社交
> **用途说明**：添加好友(`Add Friend`)、单人头像(`Avatar`)、好友群组(`Friends`)、个人资料卡(`Profile`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Add Friend.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/User/Add Friend.png` |
| `Avatar.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/User/Avatar.png` |
| `Friends.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/User/Friends.png` |
| `Profile.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/User/Profile.png` |

### `Demo/Sprites/Icons/BasicWhite/Witch/` (2 张) — 白色剪影图标 - 女巫道具
> **用途说明**：冒泡坩埚(`Cooking Pot`)与女巫帽(`Witch Hat`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Cooking Pot.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Witch/Cooking Pot.png` |
| `Witch Hat.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/BasicWhite/Witch/Witch Hat.png` |

### `Demo/Sprites/Icons/Colored/Coins/` (7 张) — 彩色图标 - 金币与宝箱
> **用途说明**：印有南瓜笑脸的金币：单枚(`Coin`)、3枚叠(`Coins 2`)、多枚堆(`Coins 3`)、金币袋(`Coins Bag`)、带蜘蛛金币袋(`Coins Bag Spider`)、骷髅宝箱(`Coins Chest`)、白色光晕(`Shine`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Coin.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Coins/Coin.png` |
| `Coins 2.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Coins/Coins 2.png` |
| `Coins 3.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Coins/Coins 3.png` |
| `Coins Bag Spider.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Coins/Coins Bag Spider.png` |
| `Coins Bag.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Coins/Coins Bag.png` |
| `Coins Chest.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Coins/Coins Chest.png` |
| `Shine.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Coins/Shine.png` |

### `Demo/Sprites/Icons/Colored/Game Tiles/` (48 张) — 彩色图标 - 消除/泡泡龙游戏棋子(48款)
> **用途说明**：3D圆球/主题棋子：蓝/绿/橙/紫/红/白6色×(幽灵/南瓜/放射条纹/蜘蛛/螺旋/僵尸)共36款，外加黑蝙蝠(普通/描边)、黑猫(泡泡/普通/描边)、彩虹糖(`ColorBubble`)、红恶魔头(`EvilIcon`)、血丝绿眼珠(`EyeBubble`)、熔岩火球(`FireBubble`)、冰霜雪球(`IceBubble`)、大小骷髅(`SkullIcon/2`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BatIcon.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/BatIcon.png` |
| `BatIconBorder.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/BatIconBorder.png` |
| `BlueGhostBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/BlueGhostBubble.png` |
| `BluePumpkinBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/BluePumpkinBubble.png` |
| `BlueRadialBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/BlueRadialBubble.png` |
| `BlueSpiderBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/BlueSpiderBubble.png` |
| `BlueSpiralBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/BlueSpiralBubble.png` |
| `BlueZombieBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/BlueZombieBubble.png` |
| `CatBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/CatBubble.png` |
| `CatIcon.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/CatIcon.png` |
| `CatIconBorder.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/CatIconBorder.png` |
| `ColorBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/ColorBubble.png` |
| `EvilIcon.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/EvilIcon.png` |
| `EyeBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/EyeBubble.png` |
| `FireBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/FireBubble.png` |
| `GreenGhostBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/GreenGhostBubble.png` |
| `GreenPumpkinBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/GreenPumpkinBubble.png` |
| `GreenRadialBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/GreenRadialBubble.png` |
| `GreenSpiderBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/GreenSpiderBubble.png` |
| `GreenSpiralBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/GreenSpiralBubble.png` |
| `GreenZombieBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/GreenZombieBubble.png` |
| `IceBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/IceBubble.png` |
| `OrangeGhostBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/OrangeGhostBubble.png` |
| `OrangePumpkinBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/OrangePumpkinBubble.png` |
| `OrangeRadialBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/OrangeRadialBubble.png` |
| `OrangeSpiderBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/OrangeSpiderBubble.png` |
| `OrangeSpiralBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/OrangeSpiralBubble.png` |
| `OrangeZombieBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/OrangeZombieBubble.png` |
| `PurpleGhostBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/PurpleGhostBubble.png` |
| `PurplePumpkinBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/PurplePumpkinBubble.png` |
| `PurpleRadialBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/PurpleRadialBubble.png` |
| `PurpleSpiderBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/PurpleSpiderBubble.png` |
| `PurpleSpiralBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/PurpleSpiralBubble.png` |
| `PurpleZombieBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/PurpleZombieBubble.png` |
| `RedGhostBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/RedGhostBubble.png` |
| `RedPumpkinBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/RedPumpkinBubble.png` |
| `RedRadialBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/RedRadialBubble.png` |
| `RedSpiderBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/RedSpiderBubble.png` |
| `RedSpiralBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/RedSpiralBubble.png` |
| `RedZombieBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/RedZombieBubble.png` |
| `SkullIcon.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/SkullIcon.png` |
| `SkullIcon2.png` | 126×126 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/SkullIcon2.png` |
| `WhiteGhostBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/WhiteGhostBubble.png` |
| `WhitePumpkinBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/WhitePumpkinBubble.png` |
| `WhiteRadialBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/WhiteRadialBubble.png` |
| `WhiteSpiderBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/WhiteSpiderBubble.png` |
| `WhiteSpiralBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/WhiteSpiralBubble.png` |
| `WhiteZombieBubble.png` | 256×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Game Tiles/WhiteZombieBubble.png` |

### `Demo/Sprites/Icons/Colored/Mixed/` (76 张) — 彩色图标 - 万圣节道具与装饰(76款)
> **用途说明**：完整高精彩色插画图标：沾血斧头、5色气球(黑/幽灵/绿/橙/紫)、蝙蝠、棕/灰蜘蛛魔法书、蜘蛛蛋糕、融化蜡烛、条纹糖、3款黑猫、紫药水坩埚、乌鸦、骷髅奖杯、眼珠(单/双/纸杯蛋糕/大眼3态)、鱼骨、普通/愤怒幽灵、粉/紫眼睛礼盒、5款RIP墓碑、绿螺旋棒棒糖、玉米糖、滴血爱心(红/蜘蛛/灰/生命袋)、带眼信封、猫头鹰、蝙蝠/骷髅药水、黑/橙南瓜灯、南瓜纸杯蛋糕、死神、红苹果糖、红螺旋/星形糖、稻草人(2款+2糖果款)、惊声尖叫面具、齿轮、Q版小骷髅、5款骷髅头、3款蜘蛛、转盘图标、3款女巫帽、橙/紫夹心方块甘草糖。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Axe.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Axe.png` |
| `BalloonBlack.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/BalloonBlack.png` |
| `BalloonGhost.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/BalloonGhost.png` |
| `BalloonGreen.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/BalloonGreen.png` |
| `BalloonOrange.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/BalloonOrange.png` |
| `BalloonPurple.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/BalloonPurple.png` |
| `Bat.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Bat.png` |
| `BookBrown.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/BookBrown.png` |
| `BookGrey.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/BookGrey.png` |
| `CakeSpider.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/CakeSpider.png` |
| `Candle.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Candle.png` |
| `CandyWrap.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/CandyWrap.png` |
| `CatCute.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/CatCute.png` |
| `CatHalloween.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/CatHalloween.png` |
| `CatTop.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/CatTop.png` |
| `Coin.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Coin.png` |
| `CookingPot.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/CookingPot.png` |
| `Crow.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Crow.png` |
| `Cup.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Cup.png` |
| `Eye1.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Eye1.png` |
| `Eye2.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Eye2.png` |
| `EyeCupcake.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/EyeCupcake.png` |
| `Eyes.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Eyes.png` |
| `Eyes1.png` | 205×107 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Eyes1.png` |
| `Eyes2.png` | 205×107 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Eyes2.png` |
| `Eyes3.png` | 205×107 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Eyes3.png` |
| `FishSkeleton.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/FishSkeleton.png` |
| `Ghost.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Ghost.png` |
| `GhostAngry.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GhostAngry.png` |
| `GiftPink.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GiftPink.png` |
| `GiftPurple.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GiftPurple.png` |
| `GraveStone.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GraveStone.png` |
| `GraveStone1.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GraveStone1.png` |
| `GraveStoneCrow.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GraveStoneCrow.png` |
| `GraveStoneGreen.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GraveStoneGreen.png` |
| `GraveStonePurple.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GraveStonePurple.png` |
| `GreenThinSpiralLollipop.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/GreenThinSpiralLollipop.png` |
| `HalloweenCandy.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/HalloweenCandy.png` |
| `HeartLife.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/HeartLife.png` |
| `HeartSpider.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/HeartSpider.png` |
| `Life.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Life.png` |
| `LifeGrey.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/LifeGrey.png` |
| `LivesBag.png` | 450×430 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/LivesBag.png` |
| `Mail.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Mail.png` |
| `Owl.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Owl.png` |
| `PotionBat.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/PotionBat.png` |
| `PotionGreen.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/PotionGreen.png` |
| `Pumpkin.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Pumpkin.png` |
| `PumpkinBlack.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/PumpkinBlack.png` |
| `PumpkinCupcake.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/PumpkinCupcake.png` |
| `PumpkinOrange.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/PumpkinOrange.png` |
| `Reaper.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Reaper.png` |
| `RedApple.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/RedApple.png` |
| `RedSpiralLollipop.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/RedSpiralLollipop.png` |
| `RedStarCandy.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/RedStarCandy.png` |
| `RedThinSpiralLollipop.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/RedThinSpiralLollipop.png` |
| `Scarecrow1.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Scarecrow1.png` |
| `Scarecrow2.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Scarecrow2.png` |
| `ScarecrowCandy1.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/ScarecrowCandy1.png` |
| `ScarecrowCandy2.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/ScarecrowCandy2.png` |
| `ScreamMask.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/ScreamMask.png` |
| `Settings.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Settings.png` |
| `Skeleton.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Skeleton.png` |
| `Skull.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Skull.png` |
| `Skull1.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Skull1.png` |
| `Skull2.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Skull2.png` |
| `Skull3.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Skull3.png` |
| `Skull4.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Skull4.png` |
| `Spider.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/Spider.png` |
| `SpiderTop.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/SpiderTop.png` |
| `SpiderTopLight.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/SpiderTopLight.png` |
| `WhitchHatGlitter.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/WhitchHatGlitter.png` |
| `WhiteOrangeLicorice.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/WhiteOrangeLicorice.png` |
| `WhitePurpleLicorice.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/WhitePurpleLicorice.png` |
| `WitchHat.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/WitchHat.png` |
| `WitchHatBlack.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Colored/Mixed/WitchHatBlack.png` |

### `Demo/Sprites/Icons/Popup Elements/Lives/` (3 张) — 弹窗装饰 - 生命值(体力)组件
> **用途说明**：装满红心的灰色布袋(`Life Bag`)与上下层滴血红心堆(`Lives Top/Bottom`)，用于体力购买/不足弹窗。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Life Bag.png` | 450×390 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Lives/Life Bag.png` |
| `Lives Bottom.png` | 240×185 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Lives/Lives Bottom.png` |
| `Lives Top.png` | 290×245 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Lives/Lives Top.png` |

### `Demo/Sprites/Icons/Popup Elements/Mail/` (5 张) — 弹窗装饰 - 邮箱图标组件
> **用途说明**：可做眨眼动画的幽灵信封(`MailIcon`/`MailIconCut`)、左右独立眼珠(`EyeLeft/Right`)及阴影(`Shadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `EyeLeft.png` | 60×35 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Mail/EyeLeft.png` |
| `EyeRight.png` | 40×22 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Mail/EyeRight.png` |
| `MailIcon.png` | 215×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Mail/MailIcon.png` |
| `MailIconCut.png` | 215×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Mail/MailIconCut.png` |
| `Shadow.png` | 220×143 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Mail/Shadow.png` |

### `Demo/Sprites/Icons/Popup Elements/Quest/` (4 张) — 弹窗装饰 - 任务图标组件
> **用途说明**：魔法书(`BookIcon`)、蜘蛛网(`Net`)、垂吊蜘蛛(`Spider`)及阴影(`Shadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BookIcon.png` | 210×225 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Quest/BookIcon.png` |
| `Net.png` | 163×181 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Quest/Net.png` |
| `Shadow.png` | 205×216 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Quest/Shadow.png` |
| `Spider.png` | 80×165 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Quest/Spider.png` |

### `Demo/Sprites/Icons/Popup Elements/Ranking/` (2 张) — 弹窗装饰 - 排行榜图标组件
> **用途说明**：骷髅金奖杯(`RankingIcon`)与对应阴影(`Shadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `RankingIcon.png` | 160×240 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Ranking/RankingIcon.png` |
| `Shadow.png` | 181×227 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Ranking/Shadow.png` |

### `Demo/Sprites/Icons/Popup Elements/Settings/` (2 张) — 弹窗装饰 - 设置图标组件
> **用途说明**：金属质感齿轮(`SettingsIcon`)与对应阴影(`Shadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `SettingsIcon.png` | 162×170 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Settings/SettingsIcon.png` |
| `Shadow.png` | 166×170 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Settings/Shadow.png` |

### `Demo/Sprites/Icons/Popup Elements/Shop/` (7 张) — 弹窗装饰 - 商店礼盒组件
> **用途说明**：隐藏怪物眼睛的礼盒拆解件：礼盒主体(`Box`)、紫丝带蝴蝶结(`Bow`)、左右眼(`EyesLeft/Right`)、眼影(`ShadowEyes`)、组合态(`ShopIcon`)及阴影(`Shadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Bow.png` | 220×245 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Shop/Bow.png` |
| `Box.png` | 220×245 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Shop/Box.png` |
| `EyesLeft.png` | 62×32 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Shop/EyesLeft.png` |
| `EyesRight.png` | 40×23 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Shop/EyesRight.png` |
| `Shadow.png` | 230×190 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Shop/Shadow.png` |
| `ShadowEyes.png` | 76×31 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Shop/ShadowEyes.png` |
| `ShopIcon.png` | 220×245 | `Assets/GUIPack-Halloween/Demo/Sprites/Icons/Popup Elements/Shop/ShopIcon.png` |

### `Demo/Sprites/Popups/Bat/` (3 张) — 弹窗动画角色 - 蝙蝠拆件
> **用途说明**：黑蝙蝠身体(`Body`)与左右独立翅膀(`WingLeft/Right`)，用于弹窗飞舞动画。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Body.png` | 187×160 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Bat/Body.png` |
| `WingLeft.png` | 204×118 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Bat/WingLeft.png` |
| `WingRight.png` | 204×118 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Bat/WingRight.png` |

### `Demo/Sprites/Popups/Cat/` (5 张) — 弹窗动画角色 - 黑猫拆件
> **用途说明**：黑猫完整半身(`Cat`)与头/双眼/左耳/右耳拆件，用于弹窗探头动画。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Cat.png` | 240×210 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Cat/Cat.png` |
| `EarLeft.png` | 74×109 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Cat/EarLeft.png` |
| `EarRight.png` | 74×108 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Cat/EarRight.png` |
| `Eyes.png` | 130×53 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Cat/Eyes.png` |
| `Head.png` | 234×158 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Cat/Head.png` |

### `Demo/Sprites/Popups/CloseButton/` (2 张) — 弹窗关闭按钮
> **用途说明**：深紫石质圆形带白X关闭按钮(`CloseButton`)与白色底影(`CloseButtonShadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `CloseButton.png` | 140×136 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/CloseButton/CloseButton.png` |
| `CloseButtonShadow.png` | 134×130 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/CloseButton/CloseButtonShadow.png` |

### `Demo/Sprites/Popups/Game/Backgrounds/` (3 张) — 结算/目标弹窗背景
> **用途说明**：蓝紫光晕(`ColorShine`)、深蓝十字架剪影(`Cross`)、紫色横幅目标底框(`GoalBackground`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `ColorShine.png` | 100×100 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Backgrounds/ColorShine.png` |
| `Cross.png` | 220×350 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Backgrounds/Cross.png` |
| `GoalBackground.png` | 909×269 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Backgrounds/GoalBackground.png` |

### `Demo/Sprites/Popups/Game/Cat/` (7 张) — 游戏结算弹窗 - 黑猫拆件
> **用途说明**：开心张嘴黑猫完整图(`CatComplete`)及身体/头/左右耳/嘴/尾巴拆件。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Body.png` | 60×75 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Cat/Body.png` |
| `CatComplete.png` | 193×165 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Cat/CatComplete.png` |
| `EarLeft.png` | 43×61 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Cat/EarLeft.png` |
| `EarRight.png` | 40×61 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Cat/EarRight.png` |
| `Head.png` | 119×86 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Cat/Head.png` |
| `Mouth.png` | 38×18 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Cat/Mouth.png` |
| `Tail.png` | 137×96 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Cat/Tail.png` |

### `Demo/Sprites/Popups/Game/Ghosts/` (2 张) — 游戏结算弹窗 - 幽灵
> **用途说明**：左飞惊恐幽灵(`GhostLeft`)与右飞开心幽灵(`GhostRight`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `GhostLeft.png` | 200×200 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Ghosts/GhostLeft.png` |
| `GhostRight.png` | 400×400 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Ghosts/GhostRight.png` |

### `Demo/Sprites/Popups/Game/Marks/` (2 张) — 对错标记
> **用途说明**：红色手绘叉(`Error`)与绿色手绘勾(`Tick`)，用于关卡目标达成状态。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Error.png` | 54×56 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Marks/Error.png` |
| `Tick.png` | 79×68 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Marks/Tick.png` |

### `Demo/Sprites/Popups/Game/Particles/` (3 张) — 结算粒子贴图
> **用途说明**：血滴粒子(`BloodParticle`)、4色纸屑(`ConfettiParticle`)、雨滴细线(`RainParticle`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BloodParticle.png` | 50×50 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Particles/BloodParticle.png` |
| `ConfettiParticle.png` | 512×512 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Particles/ConfettiParticle.png` |
| `RainParticle.png` | 100×100 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Particles/RainParticle.png` |

### `Demo/Sprites/Popups/Game/Reaper/` (10 张) — 失败弹窗角色 - 死神拆件(10件)
> **用途说明**：手持滴血镰刀的死神完整图(`ReaperComplete`)及头/身/左右袖/镰刀(`Ax`)/蜘蛛/血滴动画拆件(`BloodBottom/Move/TopMove`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `ArmLeft.png` | 163×197 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/ArmLeft.png` |
| `ArmRight.png` | 118×177 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/ArmRight.png` |
| `Ax.png` | 557×594 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/Ax.png` |
| `BloodBottom.png` | 214×87 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/BloodBottom.png` |
| `BloodMove.png` | 31×256 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/BloodMove.png` |
| `BloodTopMove.png` | 34×167 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/BloodTopMove.png` |
| `Body.png` | 262×324 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/Body.png` |
| `Head.png` | 341×317 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/Head.png` |
| `ReaperComplete.png` | 660×731 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/ReaperComplete.png` |
| `Spider.png` | 161×113 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Reaper/Spider.png` |

### `Demo/Sprites/Popups/Game/Stars/` (2 张) — 通关评价星星
> **用途说明**：大号石质质感灰色未获得星(`StarGrey`)与金色获得星(`StarYellow`)，312×296。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `StarGrey.png` | 312×296 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Stars/StarGrey.png` |
| `StarYellow.png` | 312×296 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Stars/StarYellow.png` |

### `Demo/Sprites/Popups/Game/Witch/` (12 张) — 胜利弹窗角色 - 欢呼女巫拆件(12件)
> **用途说明**：张开双臂微笑的女巫完整图(`WitchComplete`)及头/身/颈/领/蝴蝶结/辫子/后发/帽背/左右臂/蜘蛛拆件。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `ArmLeft.png` | 230×139 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/ArmLeft.png` |
| `ArmRight.png` | 230×139 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/ArmRight.png` |
| `Body.png` | 119×284 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/Body.png` |
| `Bow.png` | 97×115 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/Bow.png` |
| `Braid.png` | 218×218 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/Braid.png` |
| `Collar.png` | 60×38 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/Collar.png` |
| `HairBack.png` | 276×213 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/HairBack.png` |
| `HatBack.png` | 359×218 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/HatBack.png` |
| `Head.png` | 446×293 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/Head.png` |
| `Neck.png` | 38×73 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/Neck.png` |
| `Spider.png` | 100×97 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/Spider.png` |
| `WitchComplete.png` | 552×581 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Game/Witch/WitchComplete.png` |

### `Demo/Sprites/Popups/Lists/` (3 张) — 弹窗列表容器
> **用途说明**：深紫石质列表横条(`ListRectangle`)、方形列表框(`ListSquare`)及分隔细线(`Line`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Line.png` | 950×14 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Lists/Line.png` |
| `ListRectangle.png` | 940×250 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Lists/ListRectangle.png` |
| `ListSquare.png` | 410×530 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Lists/ListSquare.png` |

### `Demo/Sprites/Popups/Popup/` (3 张) — 弹窗主底框与标题栏
> **用途说明**：大弹窗底框(`Background` 900×1100+级别)、小弹窗底框(`Background Small`)及石质标题横幅(`Headline`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Background Small.png` | 1100×960 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Popup/Background Small.png` |
| `Background.png` | 1146×1712 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Popup/Background.png` |
| `Headline.png` | 763×299 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Popup/Headline.png` |

### `Demo/Sprites/Popups/Sticker/` (4 张) — 弹窗角标与血渍
> **用途说明**：绿色/红色粘液血渍(`GreenBlood/RedBlood`)、绿松石色八边形贴纸(`Sticker`)与发光阴影(`StickerShadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `GreenBlood.png` | 182×249 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Sticker/GreenBlood.png` |
| `RedBlood.png` | 182×249 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Sticker/RedBlood.png` |
| `Sticker.png` | 160×160 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Sticker/Sticker.png` |
| `StickerShadow.png` | 276×276 | `Assets/GUIPack-Halloween/Demo/Sprites/Popups/Sticker/StickerShadow.png` |

### `Demo/Sprites/ProgressBar/Bar/` (3 张) — 进度条底框与遮罩
> **用途说明**：585×62 细长进度条黑底(`Background`)、白色填充遮罩(`Mask`)与描边阴影(`Shadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Background.png` | 585×62 | `Assets/GUIPack-Halloween/Demo/Sprites/ProgressBar/Bar/Background.png` |
| `Mask.png` | 585×62 | `Assets/GUIPack-Halloween/Demo/Sprites/ProgressBar/Bar/Mask.png` |
| `Shadow.png` | 585×62 | `Assets/GUIPack-Halloween/Demo/Sprites/ProgressBar/Bar/Shadow.png` |

### `Demo/Sprites/ProgressBar/Gradients/` (5 张) — 进度条渐变色贴图
> **用途说明**：32×32 纯色渐变贴图（蓝紫/绿蓝/紫粉/黄绿/黄红），配合进度条 Mask 染色使用。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BluePurple.png` | 32×32 | `Assets/GUIPack-Halloween/Demo/Sprites/ProgressBar/Gradients/BluePurple.png` |
| `GreenBlue.png` | 32×32 | `Assets/GUIPack-Halloween/Demo/Sprites/ProgressBar/Gradients/GreenBlue.png` |
| `PurplePink.png` | 32×32 | `Assets/GUIPack-Halloween/Demo/Sprites/ProgressBar/Gradients/PurplePink.png` |
| `YellowGreen.png` | 32×32 | `Assets/GUIPack-Halloween/Demo/Sprites/ProgressBar/Gradients/YellowGreen.png` |
| `YellowRed.png` | 32×32 | `Assets/GUIPack-Halloween/Demo/Sprites/ProgressBar/Gradients/YellowRed.png` |

### `Demo/Sprites/Scenes/Game/Background/` (2 张) — 游戏主场景背景
> **用途说明**：1440×2280 竖版夜空月晕背景(`Background`)与墓地剪影前景(`Foreground`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Background.png` | 1440×2280 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Background/Background.png` |
| `Foreground.png` | 1440×607 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Background/Foreground.png` |

### `Demo/Sprites/Scenes/Game/Booster/` (6 张) — 游戏内道具(Booster)组件
> **用途说明**：数量小圆圈(`AmountCircle`)、石质道具底框(`BoosterButton`)、蓝色加号按钮(`ButtonMore`)、彩虹糖道具(`ColorCandy`)、银色锁(`Lock`)、骷髅道具(`Skull`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `AmountCircle.png` | 130×130 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Booster/AmountCircle.png` |
| `BoosterButton.png` | 250×270 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Booster/BoosterButton.png` |
| `ButtonMore.png` | 130×130 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Booster/ButtonMore.png` |
| `ColorCandy.png` | 150×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Booster/ColorCandy.png` |
| `Lock.png` | 150×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Booster/Lock.png` |
| `Skull.png` | 150×140 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Booster/Skull.png` |

### `Demo/Sprites/Scenes/Game/Cat/` (6 张) — 游戏主场景 - 黑猫拆件
> **用途说明**：蹲坐黑猫完整图(`Cat`)及身/头/左右耳/尾巴骨骼拆件。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Body.png` | 84×99 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Cat/Body.png` |
| `Cat.png` | 190×230 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Cat/Cat.png` |
| `EarLeft.png` | 65×97 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Cat/EarLeft.png` |
| `EarRight.png` | 65×97 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Cat/EarRight.png` |
| `Head.png` | 164×119 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Cat/Head.png` |
| `Tail.png` | 90×156 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Cat/Tail.png` |

### `Demo/Sprites/Scenes/Game/Item/` (4 张) — 游戏内消除发射/队列UI
> **用途说明**：当前道具白框圆(`ActiveItemCircle`)、虚线连接(`Line`)、步数黑底(`MovesBackground`)、下一个道具虚线圆(`NextItemCircle`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `ActiveItemCircle.png` | 165×165 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Item/ActiveItemCircle.png` |
| `Line.png` | 53×44 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Item/Line.png` |
| `MovesBackground.png` | 140×119 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Item/MovesBackground.png` |
| `NextItemCircle.png` | 320×320 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Item/NextItemCircle.png` |

### `Demo/Sprites/Scenes/Game/TopBar/` (4 张) — 游戏内顶部HUD栏
> **用途说明**：顶部深紫横栏(`TopBarBackground`)、分数黑底(`ScoreBackground`)、小号灰/金星星(`StarGrey/StarYellow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `ScoreBackground.png` | 345×95 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/TopBar/ScoreBackground.png` |
| `StarGrey.png` | 87×84 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/TopBar/StarGrey.png` |
| `StarYellow.png` | 87×84 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/TopBar/StarYellow.png` |
| `TopBarBackground.png` | 1300×400 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/TopBar/TopBarBackground.png` |

### `Demo/Sprites/Scenes/Game/Witch/` (16 张) — 游戏主场景 - 施法女巫拆件(16件)
> **用途说明**：手持魔杖施法女巫完整图(`WitchComplete`)及头/身/颈/领/蝴蝶结/辫子/前发/后发/帽背/左右臂/身体光效/阴影/蜘蛛拆件。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `ArmLeft.png` | 265×226 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/ArmLeft.png` |
| `ArmRight.png` | 216×126 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/ArmRight.png` |
| `Body.png` | 233×387 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/Body.png` |
| `BodyShine.png` | 356×456 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/BodyShine.png` |
| `Bow.png` | 88×112 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/Bow.png` |
| `Braid.png` | 219×174 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/Braid.png` |
| `Collar.png` | 61×38 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/Collar.png` |
| `HairBack.png` | 277×236 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/HairBack.png` |
| `HairFront.png` | 167×62 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/HairFront.png` |
| `HairFrontRight.png` | 100×228 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/HairFrontRight.png` |
| `HatBack.png` | 359×218 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/HatBack.png` |
| `Head.png` | 450×272 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/Head.png` |
| `Neck.png` | 38×73 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/Neck.png` |
| `Shadow.png` | 349×440 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/Shadow.png` |
| `Spider.png` | 100×97 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/Spider.png` |
| `WitchComplete.png` | 560×880 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Game/Witch/WitchComplete.png` |

### `Demo/Sprites/Scenes/Home/BackgroundCreepy/` (8 张) — 主界面背景 - 阴森墓地风格
> **用途说明**：1440×2280 竖版满月夜空(`BackgroundCreepy`)、完整合成图(`BackgroundCreepyComplete`)、枯树墓地前景(`Foreground`)、贞子风白衣女鬼(`GirlCreepy`)、草丛(`Grass1/2`)、绞刑绳(`Rope/RopeNode`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BackgroundCreepy.png` | 1440×2280 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundCreepy/BackgroundCreepy.png` |
| `BackgroundCreepyComplete.png` | 1440×2280 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundCreepy/BackgroundCreepyComplete.png` |
| `Foreground.png` | 1440×2280 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundCreepy/Foreground.png` |
| `GirlCreepy.png` | 600×1200 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundCreepy/GirlCreepy.png` |
| `Grass1.png` | 79×80 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundCreepy/Grass1.png` |
| `Grass2.png` | 65×65 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundCreepy/Grass2.png` |
| `Rope.png` | 63×331 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundCreepy/Rope.png` |
| `RopeNode.png` | 70×94 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundCreepy/RopeNode.png` |

### `Demo/Sprites/Scenes/Home/BackgroundLandscape/` (4 张) — 主界面背景 - 横版宽屏
> **用途说明**：2280×1440 横版满月夜空(`Background`)、墓地前景(`Foreground`)、前景大枯树(`ForegroundTree`)及完整效果预览图(`SCREEN.png`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Background.png` | 2280×1440 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundLandscape/Background.png` |
| `Foreground.png` | 2280×1440 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundLandscape/Foreground.png` |
| `ForegroundTree.png` | 1470×1943 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundLandscape/ForegroundTree.png` |
| `SCREEN.png` | 2280×1440 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundLandscape/SCREEN.png` |

### `Demo/Sprites/Scenes/Home/BackgroundWitch/` (4 张) — 主界面背景 - 女巫风格
> **用途说明**：1440×2280 竖版蓝月夜空(`BackgroundWitch`)、完整合成图(`BackgroundWitchComplete`)、墓地剪影前景(`ForegroundWitch`)、草丛剪影(`Grass`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BackgroundWitch.png` | 1440×2280 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundWitch/BackgroundWitch.png` |
| `BackgroundWitchComplete.png` | 1440×2280 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundWitch/BackgroundWitchComplete.png` |
| `ForegroundWitch.png` | 1440×956 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundWitch/ForegroundWitch.png` |
| `Grass.png` | 170×178 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/BackgroundWitch/Grass.png` |

### `Demo/Sprites/Scenes/Home/Bat/` (7 张) — 主界面动画 - 蝙蝠(多眼神)
> **用途说明**：完整蝙蝠(`BatComplete`)、4种眼神身体(`Body/BodyEyes2~4`)及左右翅膀。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BatComplete.png` | 360×117 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Bat/BatComplete.png` |
| `Body.png` | 106×99 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Bat/Body.png` |
| `BodyEyes2.png` | 106×99 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Bat/BodyEyes2.png` |
| `BodyEyes3.png` | 106×99 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Bat/BodyEyes3.png` |
| `BodyEyes4.png` | 106×99 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Bat/BodyEyes4.png` |
| `WIngRight.png` | 149×95 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Bat/WIngRight.png` |
| `WingLeft.png` | 145×94 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Bat/WingLeft.png` |

### `Demo/Sprites/Scenes/Home/Cat/` (6 张) — 主界面动画 - 黑猫
> **用途说明**：黑猫完整图(`CatComplete`)及身/头/左右耳/尾巴拆件。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Body.png` | 53×69 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Cat/Body.png` |
| `CatComplete.png` | 178×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Cat/CatComplete.png` |
| `EarLeft.png` | 43×53 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Cat/EarLeft.png` |
| `EarRight.png` | 32×53 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Cat/EarRight.png` |
| `Head.png` | 109×80 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Cat/Head.png` |
| `Tail.png` | 126×89 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Cat/Tail.png` |

### `Demo/Sprites/Scenes/Home/Eyes/` (3 张) — 主界面动画 - 闪烁眼睛
> **用途说明**：3款发光白色眼睛剪影(`Eyes1/2/3`)，用于草丛/树洞眨眼动画。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Eyes1.png` | 50×25 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Eyes/Eyes1.png` |
| `Eyes2.png` | 90×40 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Eyes/Eyes2.png` |
| `Eyes3.png` | 70×30 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Eyes/Eyes3.png` |

### `Demo/Sprites/Scenes/Home/Ghosts/` (2 张) — 主界面动画 - 飘荡幽灵
> **用途说明**：大小两款半透明白色幽灵(`GhostBig/GhostSmall`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `GhostBig.png` | 450×400 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Ghosts/GhostBig.png` |
| `GhostSmall.png` | 200×200 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Ghosts/GhostSmall.png` |

### `Demo/Sprites/Scenes/Home/Text/` (1 张) — 主界面游戏 Logo
> **用途说明**：1003×300 白色卡通手绘 `Halloween` 标题 Logo。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `HalloweenLogo.png` | 1003×300 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Text/HalloweenLogo.png` |

### `Demo/Sprites/Scenes/Home/Witch/` (19 张) — 主界面动画 - 骑扫帚女巫(19件)
> **用途说明**：骑扫帚带黑猫的完整女巫(`WitchComplete`)及扫帚、扫帚柄、闭眼(`EyesClosed`)、手指、帽顶/帽檐等19个精细动画拆件。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `ArmLeft.png` | 180×169 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/ArmLeft.png` |
| `ArmRight.png` | 210×120 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/ArmRight.png` |
| `Body.png` | 317×407 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Body.png` |
| `BowDress.png` | 132×122 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/BowDress.png` |
| `Braid.png` | 276×119 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Braid.png` |
| `Broom.png` | 243×160 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Broom.png` |
| `Broomstick.png` | 505×322 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Broomstick.png` |
| `Collar.png` | 63×46 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Collar.png` |
| `Eyes1.png` | 50×25 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Eyes1.png` |
| `EyesClosed.png` | 180×120 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/EyesClosed.png` |
| `FingerRightArm.png` | 43×54 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/FingerRightArm.png` |
| `HairBack.png` | 276×243 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/HairBack.png` |
| `HatBack.png` | 360×220 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/HatBack.png` |
| `HatBackEnd.png` | 30×70 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/HatBackEnd.png` |
| `HatTop.png` | 430×120 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/HatTop.png` |
| `Head.png` | 454×312 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Head.png` |
| `Neck.png` | 47×71 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Neck.png` |
| `Spider.png` | 104×95 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/Spider.png` |
| `WitchComplete.png` | 731×766 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Home/Witch/WitchComplete.png` |

### `Demo/Sprites/Scenes/Level/AnimatedItems/Balloons/` (4 张) — 关卡地图动画 - 漂浮气球
> **用途说明**：黑/幽灵/绿/橙 4款带线气球。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BalloonBlack.png` | 121×305 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Balloons/BalloonBlack.png` |
| `BalloonGhost.png` | 194×507 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Balloons/BalloonGhost.png` |
| `BalloonGreen.png` | 121×305 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Balloons/BalloonGreen.png` |
| `BalloonOrange.png` | 121×340 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Balloons/BalloonOrange.png` |

### `Demo/Sprites/Scenes/Level/AnimatedItems/Bat/` (3 张) — 关卡地图动画 - 蝙蝠
> **用途说明**：紫色小蝙蝠身体与左右翅膀。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Body.png` | 92×82 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Bat/Body.png` |
| `WingLeft.png` | 99×69 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Bat/WingLeft.png` |
| `WingRight.png` | 100×67 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Bat/WingRight.png` |

### `Demo/Sprites/Scenes/Level/AnimatedItems/CandyTree/` (6 张) — 关卡地图动画 - 糖果树
> **用途说明**：挂满蛋糕与蛛网的糖果树(`CandyTree`)、3色糖果(`CandyOrange/Red/White`)、方脸黑猫(`Cat`)、吊线(`Line`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `CandyOrange.png` | 105×47 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/CandyTree/CandyOrange.png` |
| `CandyRed.png` | 155×66 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/CandyTree/CandyRed.png` |
| `CandyTree.png` | 521×686 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/CandyTree/CandyTree.png` |
| `CandyWhite.png` | 129×58 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/CandyTree/CandyWhite.png` |
| `Cat.png` | 76×98 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/CandyTree/Cat.png` |
| `Line.png` | 2×134 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/CandyTree/Line.png` |

### `Demo/Sprites/Scenes/Level/AnimatedItems/Cat_WitchHouse/` (2 张) — 关卡地图动画 - 女巫屋黑猫
> **用途说明**：趴卧黑猫(`CatWitchHouse`)与独立尾巴(`CatTaleWitchHouse`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `CatTaleWitchHouse.png` | 40×80 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Cat_WitchHouse/CatTaleWitchHouse.png` |
| `CatWitchHouse.png` | 160×135 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Cat_WitchHouse/CatWitchHouse.png` |

### `Demo/Sprites/Scenes/Level/AnimatedItems/Ghosts/` (5 张) — 关卡地图动画 - 5款幽灵
> **用途说明**：5种不同表情与姿态的半透明小幽灵(`Ghost1~5`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Ghost1.png` | 300×300 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Ghosts/Ghost1.png` |
| `Ghost2.png` | 250×200 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Ghosts/Ghost2.png` |
| `Ghost3.png` | 300×300 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Ghosts/Ghost3.png` |
| `Ghost4.png` | 200×240 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Ghosts/Ghost4.png` |
| `Ghost5.png` | 280×300 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Ghosts/Ghost5.png` |

### `Demo/Sprites/Scenes/Level/AnimatedItems/Items/` (6 张) — 关卡地图动画 - 场景小物件
> **用途说明**：红眼乌鸦(`Crow`)、吊死鬼骷髅(`Hangman`)、女巫屋发光吊灯(`LampWitchHouse`)、幽灵棒棒糖(`Lollipop`)、糖果稻草人(`Scarecrow`)、垂吊蜘蛛(`SpiderWitchHouse`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Crow.png` | 130×90 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Items/Crow.png` |
| `Hangman.png` | 100×206 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Items/Hangman.png` |
| `LampWitchHouse.png` | 194×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Items/LampWitchHouse.png` |
| `Lollipop.png` | 130×190 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Items/Lollipop.png` |
| `Scarecrow.png` | 470×500 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Items/Scarecrow.png` |
| `SpiderWitchHouse.png` | 60×125 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Items/SpiderWitchHouse.png` |

### `Demo/Sprites/Scenes/Level/AnimatedItems/Tree/` (3 张) — 关卡地图动画 - 大树与树洞猫
> **用途说明**：卡通大树(`Tree`)、树影(`TreeShadow`)、树洞发光眼黑猫(`Cat`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Cat.png` | 50×50 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Tree/Cat.png` |
| `Tree.png` | 212×358 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Tree/Tree.png` |
| `TreeShadow.png` | 290×180 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/AnimatedItems/Tree/TreeShadow.png` |

### `Demo/Sprites/Scenes/Level/Icons/` (3 张) — 关卡地图功能入口图标
> **用途说明**：任务书(`QuestIcon`)、商店礼盒(`ShopIcon`)、幸运转盘(`SpinWheelIcon`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `QuestIcon.png` | 170×170 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Icons/QuestIcon.png` |
| `ShopIcon.png` | 160×160 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Icons/ShopIcon.png` |
| `SpinWheelIcon.png` | 170×170 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Icons/SpinWheelIcon.png` |

### `Demo/Sprites/Scenes/Level/LevelButtons/Buttons/` (3 张) — 关卡节点立体按钮
> **用途说明**：蓝/灰(锁定)/粉 3色立体圆盘关卡按钮。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BlueLevelButton.png` | 155×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/Buttons/BlueLevelButton.png` |
| `GreyLevelButton.png` | 155×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/Buttons/GreyLevelButton.png` |
| `PinkLevelButton.png` | 155×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/Buttons/PinkLevelButton.png` |

### `Demo/Sprites/Scenes/Level/LevelButtons/Lock/` (2 张) — 关卡锁图标
> **用途说明**：银色挂锁(`Lock`)与白色底影(`LockShadow`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Lock.png` | 65×87 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/Lock/Lock.png` |
| `LockShadow.png` | 55×70 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/Lock/LockShadow.png` |

### `Demo/Sprites/Scenes/Level/LevelButtons/Stars/` (2 张) — 关卡节点小星星
> **用途说明**：灰星(`GreyStar`)与金星(`YellowStar`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `GreyStar.png` | 50×50 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/Stars/GreyStar.png` |
| `YellowStar.png` | 50×50 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/Stars/YellowStar.png` |

### `Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/` (8 张) — 关卡节点装饰白图标
> **用途说明**：8款带渐变的白色图标（蝙蝠/猫/乌鸦/幽灵/南瓜/骷髅/蜘蛛/女巫帽）。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BatIcon.png` | 100×51 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/BatIcon.png` |
| `CatIcon.png` | 86×65 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/CatIcon.png` |
| `CrowIcon.png` | 68×79 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/CrowIcon.png` |
| `GhostIcon.png` | 60×76 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/GhostIcon.png` |
| `PumpkinIcon.png` | 78×75 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/PumpkinIcon.png` |
| `SkullIcon.png` | 78×73 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/SkullIcon.png` |
| `SpiderIcon.png` | 76×80 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/SpiderIcon.png` |
| `WitchHatIcon.png` | 86×70 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/LevelButtons/WhiteIcons/WitchHatIcon.png` |

### `Demo/Sprites/Scenes/Level/Map/` (5 张) — 关卡地图长卷背景
> **用途说明**：3张无缝拼接大地图(`LevelMap1/2/3`，1440×3900级别，含糖果屋/鬼屋/墓地路径)、起点水底(`LevelMapStart`)、终点迷雾(`LevelMapEnd`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `LevelMap1.png` | 1440×3500 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Map/LevelMap1.png` |
| `LevelMap2.png` | 1440×3000 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Map/LevelMap2.png` |
| `LevelMap3.png` | 1440×3900 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Map/LevelMap3.png` |
| `LevelMapEnd.png` | 1440×2280 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Map/LevelMapEnd.png` |
| `LevelMapStart.png` | 1440×1000 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Map/LevelMapStart.png` |

### `Demo/Sprites/Scenes/Level/UI/` (4 张) — 关卡界面顶部/底部栏
> **用途说明**：数量框(`Amount`)、底部/顶部深色栏(`Bar Bottom/Top`)、薄荷绿圆形底(`Circle`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Amount.png` | 380×150 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/UI/Amount.png` |
| `Bar Bottom.png` | 1544×370 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/UI/Bar Bottom.png` |
| `Bar Top.png` | 1300×350 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/UI/Bar Top.png` |
| `Circle.png` | 120×120 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/UI/Circle.png` |

### `Demo/Sprites/Scenes/Level/Witch/` (1 张) — 关卡界面女巫头像
> **用途说明**：454×312 女巫半身头像(`Head`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Head.png` | 454×312 | `Assets/GUIPack-Halloween/Demo/Sprites/Scenes/Level/Witch/Head.png` |

### `Demo/Sprites/SpinWheel/` (7 张) — 幸运转盘组件
> **用途说明**：1200×1200 八格彩色石框转盘(`Wheel`)、指针(`Arrow`)、指针横轴(`ArrowBack`)、中心裂纹骷髅(`Skull`)、蜘蛛(`Spider`)及光晕阴影。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Arrow.png` | 231×309 | `Assets/GUIPack-Halloween/Demo/Sprites/SpinWheel/Arrow.png` |
| `ArrowBack.png` | 350×110 | `Assets/GUIPack-Halloween/Demo/Sprites/SpinWheel/ArrowBack.png` |
| `Skull.png` | 367×381 | `Assets/GUIPack-Halloween/Demo/Sprites/SpinWheel/Skull.png` |
| `SkullShadow.png` | 446×481 | `Assets/GUIPack-Halloween/Demo/Sprites/SpinWheel/SkullShadow.png` |
| `Spider.png` | 221×279 | `Assets/GUIPack-Halloween/Demo/Sprites/SpinWheel/Spider.png` |
| `Wheel.png` | 1200×1200 | `Assets/GUIPack-Halloween/Demo/Sprites/SpinWheel/Wheel.png` |
| `WheelShadow.png` | 1723×1723 | `Assets/GUIPack-Halloween/Demo/Sprites/SpinWheel/WheelShadow.png` |

## 3. `Sources/PNG/` 高精源图清单（301 张 PNG）

### `Sources/PNG/Avatars/` (13 张) — 高精角色头像原图(13张)
> **用途说明**：与 Demo/Sprites/Icons/Avatars 对应的无边框高精方形头像原图（注意：此处 `BoyAvatar.png` 对应 Demo 中的 `BoyAvatar6.png`）。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BoyAvatar.png` | 321×344 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/BoyAvatar.png` |
| `BoyAvatar1.png` | 294×348 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/BoyAvatar1.png` |
| `BoyAvatar2.png` | 320×327 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/BoyAvatar2.png` |
| `BoyAvatar3.png` | 295×333 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/BoyAvatar3.png` |
| `BoyAvatar4.png` | 326×348 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/BoyAvatar4.png` |
| `BoyAvatar5.png` | 326×342 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/BoyAvatar5.png` |
| `CatAvatar.png` | 285×325 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/CatAvatar.png` |
| `CreepyGirlAvatar.png` | 372×500 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/CreepyGirlAvatar.png` |
| `GirlAvatar1.png` | 301×359 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/GirlAvatar1.png` |
| `GirlAvatar2.png` | 263×315 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/GirlAvatar2.png` |
| `GirlAvatar3.png` | 369×379 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/GirlAvatar3.png` |
| `GirlAvatar4.png` | 326×327 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/GirlAvatar4.png` |
| `GirlAvatar5.png` | 433×442 | `Assets/GUIPack-Halloween/Sources/PNG/Avatars/GirlAvatar5.png` |

### `Sources/PNG/CoinIcons/` (6 张) — 高精金币与宝箱原图(6张)
> **用途说明**：单枚金币、叠放金币、金币袋、蜘蛛金币袋(`CoinsSack_Spider`)、骷髅宝箱。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Coin.png` | 297×292 | `Assets/GUIPack-Halloween/Sources/PNG/CoinIcons/Coin.png` |
| `Coins2.png` | 285×228 | `Assets/GUIPack-Halloween/Sources/PNG/CoinIcons/Coins2.png` |
| `Coins3.png` | 405×293 | `Assets/GUIPack-Halloween/Sources/PNG/CoinIcons/Coins3.png` |
| `CoinsBag.png` | 400×354 | `Assets/GUIPack-Halloween/Sources/PNG/CoinIcons/CoinsBag.png` |
| `CoinsChest.png` | 513×418 | `Assets/GUIPack-Halloween/Sources/PNG/CoinIcons/CoinsChest.png` |
| `CoinsSack_Spider.png` | 400×380 | `Assets/GUIPack-Halloween/Sources/PNG/CoinIcons/CoinsSack_Spider.png` |

### `Sources/PNG/Game_BubbleIcons/` (47 张) — 高精消除/泡泡龙棋子原图(47张)
> **用途说明**：统一 300×300 分辨率，比 Demo/Sprites 更清晰，含6色×6主题泡泡+特殊棋子。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BatIcon.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/BatIcon.png` |
| `BatIconBorder.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/BatIconBorder.png` |
| `BlueGhostBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/BlueGhostBubble.png` |
| `BluePumpkinBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/BluePumpkinBubble.png` |
| `BlueRadialBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/BlueRadialBubble.png` |
| `BlueSpiderBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/BlueSpiderBubble.png` |
| `BlueSpiralBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/BlueSpiralBubble.png` |
| `BlueZombieBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/BlueZombieBubble.png` |
| `CatBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/CatBubble.png` |
| `CatIcon.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/CatIcon.png` |
| `CatIconBorder.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/CatIconBorder.png` |
| `ColorBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/ColorBubble.png` |
| `EvilIcon.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/EvilIcon.png` |
| `EyeBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/EyeBubble.png` |
| `FireBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/FireBubble.png` |
| `GreenGhostBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/GreenGhostBubble.png` |
| `GreenPumpkinBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/GreenPumpkinBubble.png` |
| `GreenRadialBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/GreenRadialBubble.png` |
| `GreenSpiderBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/GreenSpiderBubble.png` |
| `GreenSpiralBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/GreenSpiralBubble.png` |
| `GreenZombieBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/GreenZombieBubble.png` |
| `IceBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/IceBubble.png` |
| `OrangeGhostBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/OrangeGhostBubble.png` |
| `OrangePumpkinBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/OrangePumpkinBubble.png` |
| `OrangeRadialBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/OrangeRadialBubble.png` |
| `OrangeSpiderBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/OrangeSpiderBubble.png` |
| `OrangeSpiralBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/OrangeSpiralBubble.png` |
| `OrangeZombieBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/OrangeZombieBubble.png` |
| `PurpleGhostBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/PurpleGhostBubble.png` |
| `PurplePumpkinBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/PurplePumpkinBubble.png` |
| `PurpleRadialBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/PurpleRadialBubble.png` |
| `PurpleSpiderBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/PurpleSpiderBubble.png` |
| `PurpleSpiralBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/PurpleSpiralBubble.png` |
| `PurpleZombieBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/PurpleZombieBubble.png` |
| `RedGhostBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/RedGhostBubble.png` |
| `RedPumpkinBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/RedPumpkinBubble.png` |
| `RedRadialBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/RedRadialBubble.png` |
| `RedSpiderBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/RedSpiderBubble.png` |
| `RedSpiralBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/RedSpiralBubble.png` |
| `RedZombieBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/RedZombieBubble.png` |
| `SkullIcon.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/SkullIcon.png` |
| `WhiteGhostBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/WhiteGhostBubble.png` |
| `WhitePumpkinBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/WhitePumpkinBubble.png` |
| `WhiteRadialBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/WhiteRadialBubble.png` |
| `WhiteSpiderBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/WhiteSpiderBubble.png` |
| `WhiteSpiralBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/WhiteSpiralBubble.png` |
| `WhiteZombieBubble.png` | 300×300 | `Assets/GUIPack-Halloween/Sources/PNG/Game_BubbleIcons/WhiteZombieBubble.png` |

### `Sources/PNG/MixedIcons/` (54 张) — 高精万圣节彩色道具原图(54张)
> **用途说明**：约 200~720px 高清独立 PNG，涵盖斧头、气球、魔法书、蜡烛、黑猫、坩埚、乌鸦、奖杯、眼珠、幽灵、礼盒、墓碑、稻草人、骷髅、蜘蛛、女巫帽等。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `Ax.png` | 521×401 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Ax.png` |
| `BalloonBlack.png` | 208×764 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/BalloonBlack.png` |
| `BalloonGhost.png` | 243×779 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/BalloonGhost.png` |
| `BalloonGreen.png` | 208×764 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/BalloonGreen.png` |
| `BalloonOrange.png` | 208×764 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/BalloonOrange.png` |
| `BalloonPurple.png` | 208×764 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/BalloonPurple.png` |
| `Bat.png` | 678×206 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Bat.png` |
| `BookBrown.png` | 582×617 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/BookBrown.png` |
| `BookGrey.png` | 585×625 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/BookGrey.png` |
| `Candle.png` | 363×734 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Candle.png` |
| `CatCute.png` | 657×593 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/CatCute.png` |
| `CatHalloween.png` | 552×705 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/CatHalloween.png` |
| `CatTop.png` | 544×507 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/CatTop.png` |
| `CookingPot.png` | 528×635 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/CookingPot.png` |
| `Crow.png` | 561×364 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Crow.png` |
| `Cup.png` | 387×633 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Cup.png` |
| `Eye1.png` | 265×260 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Eye1.png` |
| `Eye2.png` | 275×270 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Eye2.png` |
| `Eyes.png` | 449×376 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Eyes.png` |
| `FishSkeleton.png` | 496×257 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/FishSkeleton.png` |
| `Ghost.png` | 384×540 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Ghost.png` |
| `GhostAngry.png` | 388×547 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/GhostAngry.png` |
| `GiftPink.png` | 500×558 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/GiftPink.png` |
| `GiftPurple.png` | 500×558 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/GiftPurple.png` |
| `GraveStone.png` | 532×510 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/GraveStone.png` |
| `GraveStone1.png` | 515×572 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/GraveStone1.png` |
| `GraveStoneCrow.png` | 532×681 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/GraveStoneCrow.png` |
| `GraveStoneGreen.png` | 451×603 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/GraveStoneGreen.png` |
| `GraveStonePurple.png` | 451×603 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/GraveStonePurple.png` |
| `HeartLife.png` | 508×497 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/HeartLife.png` |
| `HeartSpider.png` | 500×579 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/HeartSpider.png` |
| `LivesBag.png` | 721×696 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/LivesBag.png` |
| `Mail.png` | 492×342 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Mail.png` |
| `Owl.png` | 412×534 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Owl.png` |
| `PumpkinBlack.png` | 358×382 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/PumpkinBlack.png` |
| `PumpkinOrange.png` | 355×377 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/PumpkinOrange.png` |
| `Reaper.png` | 585×785 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Reaper.png` |
| `Scarecrow1.png` | 460×624 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Scarecrow1.png` |
| `Scarecrow2.png` | 432×632 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Scarecrow2.png` |
| `ScarecrowCandy1.png` | 412×622 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/ScarecrowCandy1.png` |
| `ScarecrowCandy2.png` | 366×598 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/ScarecrowCandy2.png` |
| `ScreamMask.png` | 457×526 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/ScreamMask.png` |
| `Settings.png` | 420×465 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Settings.png` |
| `Skeleton.png` | 393×718 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Skeleton.png` |
| `Skull1.png` | 422×459 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Skull1.png` |
| `Skull2.png` | 416×483 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Skull2.png` |
| `Skull3.png` | 448×486 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Skull3.png` |
| `Skull4.png` | 505×481 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/Skull4.png` |
| `SpiderTop.png` | 521×656 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/SpiderTop.png` |
| `SpiderTopLight.png` | 521×656 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/SpiderTopLight.png` |
| `SpinWheelIcon.png` | 450×450 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/SpinWheelIcon.png` |
| `WhitchHatGlitter.png` | 465×358 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/WhitchHatGlitter.png` |
| `WitchHat.png` | 448×368 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/WitchHat.png` |
| `WitchHatBlack.png` | 448×368 | `Assets/GUIPack-Halloween/Sources/PNG/MixedIcons/WitchHatBlack.png` |

### `Sources/PNG/PotionIcons/` (7 张) — 高精魔药瓶原图(7张)
> **用途说明**：593~800px 超清药水瓶：蓝蝙蝠药水、蓝骷髅药水、绿恶魔药水、橙南瓜药水、紫骷髅药水、红恶魔药水、红撒旦药水（Demo 中仅使用了其中部分）。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BlueBatPotion.png` | 800×674 | `Assets/GUIPack-Halloween/Sources/PNG/PotionIcons/BlueBatPotion.png` |
| `BlueSkullPotion.png` | 595×709 | `Assets/GUIPack-Halloween/Sources/PNG/PotionIcons/BlueSkullPotion.png` |
| `GreenDemonPotion.png` | 596×737 | `Assets/GUIPack-Halloween/Sources/PNG/PotionIcons/GreenDemonPotion.png` |
| `OrangePumpkinPotion.png` | 628×754 | `Assets/GUIPack-Halloween/Sources/PNG/PotionIcons/OrangePumpkinPotion.png` |
| `PurpleSkullPotion.png` | 595×715 | `Assets/GUIPack-Halloween/Sources/PNG/PotionIcons/PurpleSkullPotion.png` |
| `RedDemonPotion.png` | 596×737 | `Assets/GUIPack-Halloween/Sources/PNG/PotionIcons/RedDemonPotion.png` |
| `RedSatanPotion.png` | 593×732 | `Assets/GUIPack-Halloween/Sources/PNG/PotionIcons/RedSatanPotion.png` |

### `Sources/PNG/SweetsIcons/Cakes/` (10 张) — 【独有高精资产】万圣节蛋糕(10张)
> **用途说明**：456~790px 超清蛋糕图标（Demo 中大部分未收录）：蝙蝠蛋糕、大脑眼球蛋糕、恶魔蛋糕、眼球蛋糕、眼球纸杯蛋糕、南瓜蜡烛蛋糕、南瓜奶油蛋糕、南瓜纸杯蛋糕、骷髅蛋糕、蜘蛛蛋糕。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BatCake.png` | 456×697 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/BatCake.png` |
| `BrainEyeCake.png` | 790×605 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/BrainEyeCake.png` |
| `DemonCake.png` | 466×645 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/DemonCake.png` |
| `EyeCake.png` | 456×573 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/EyeCake.png` |
| `EyeCupcake.png` | 474×488 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/EyeCupcake.png` |
| `PumpkinCandleCake.png` | 456×725 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/PumpkinCandleCake.png` |
| `PumpkinCream.png` | 475×489 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/PumpkinCream.png` |
| `PumpkinCupcake.png` | 456×528 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/PumpkinCupcake.png` |
| `SkullCake.png` | 456×770 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/SkullCake.png` |
| `SpiderCake.png` | 532×611 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Cakes/SpiderCake.png` |

### `Sources/PNG/SweetsIcons/Licorice/` (8 张) — 【独有高精资产】甘草糖方块(8张)
> **用途说明**：620×595 立体夹心方块糖：黑底(绿/橙/紫/红条纹)4款 + 白底(绿/橙/紫/红条纹)4款。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BlackGreenLicorice.png` | 620×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Licorice/BlackGreenLicorice.png` |
| `BlackOrangeLicorice.png` | 620×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Licorice/BlackOrangeLicorice.png` |
| `BlackPurpleLicorice.png` | 620×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Licorice/BlackPurpleLicorice.png` |
| `BlackRedLicorice.png` | 620×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Licorice/BlackRedLicorice.png` |
| `WhiteGreenLicorice.png` | 620×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Licorice/WhiteGreenLicorice.png` |
| `WhiteOrangeLicorice.png` | 620×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Licorice/WhiteOrangeLicorice.png` |
| `WhitePurpleLicorice.png` | 620×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Licorice/WhitePurpleLicorice.png` |
| `WhiteRedLicorice.png` | 620×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Licorice/WhiteRedLicorice.png` |

### `Sources/PNG/SweetsIcons/Lillipop_Candies/` (36 张) — 【独有高精资产】棒棒糖糖果头(无棍, 36张)
> **用途说明**：482~675px 超清无棍圆形/主题糖果，适合作为三消/合成游戏棋子：含蝙蝠、黑/绿/橙/紫/红/灰3D螺旋与平面螺旋、南瓜脸、恶魔、眼球、幽灵、怪物、尖叫面具、纯色球、骷髅、蜘蛛糖。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BatLollipopCandy.png` | 654×587 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/BatLollipopCandy.png` |
| `Black3dSpiralLollipopCandy.png` | 522×512 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/Black3dSpiralLollipopCandy.png` |
| `BlackOrangeThinSpiralLollipopCandy.png` | 516×518 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/BlackOrangeThinSpiralLollipopCandy.png` |
| `BlackPumpkinLollipopCandy.png` | 552×511 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/BlackPumpkinLollipopCandy.png` |
| `BlackSpiralLollipopCandy.png` | 524×509 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/BlackSpiralLollipopCandy.png` |
| `BlackThinSpiralLollipopCandy.png` | 516×518 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/BlackThinSpiralLollipopCandy.png` |
| `DemonLollipopCandy.png` | 675×528 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/DemonLollipopCandy.png` |
| `EyeFrontLollipopCandy.png` | 538×542 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/EyeFrontLollipopCandy.png` |
| `EyeUpLollipopCandy.png` | 600×593 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/EyeUpLollipopCandy.png` |
| `Ghost2LollipopCandy.png` | 482×595 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/Ghost2LollipopCandy.png` |
| `GhostLollipopCandy.png` | 558×538 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/GhostLollipopCandy.png` |
| `Green3dSpiralLollipopCandy.png` | 522×512 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/Green3dSpiralLollipopCandy.png` |
| `GreenMonsterLollipopCandy.png` | 650×640 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/GreenMonsterLollipopCandy.png` |
| `GreenPumpkinLollipopCandy.png` | 552×511 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/GreenPumpkinLollipopCandy.png` |
| `GreenThinSpiralLollipopCandy.png` | 516×518 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/GreenThinSpiralLollipopCandy.png` |
| `GreySpiralLollipopCandy.png` | 524×509 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/GreySpiralLollipopCandy.png` |
| `Orange3dSpiralLollipopCandy.png` | 522×512 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/Orange3dSpiralLollipopCandy.png` |
| `OrangePumpkinLollipopCandy.png` | 552×511 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/OrangePumpkinLollipopCandy.png` |
| `OrangeSpiralLollipopCandy.png` | 524×509 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/OrangeSpiralLollipopCandy.png` |
| `OrangeThinSpiralLollipopCandy.png` | 516×518 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/OrangeThinSpiralLollipopCandy.png` |
| `Purple3dSpiralLollipopCandy.png` | 522×511 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/Purple3dSpiralLollipopCandy.png` |
| `PurplePumpkinLollipopCandy.png` | 552×511 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/PurplePumpkinLollipopCandy.png` |
| `PurpleSpiralLollipopCandy.png` | 524×509 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/PurpleSpiralLollipopCandy.png` |
| `PurpleThinSpiralLollipopCandy.png` | 516×518 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/PurpleThinSpiralLollipopCandy.png` |
| `Red3dSpiralLollipopCandy.png` | 522×512 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/Red3dSpiralLollipopCandy.png` |
| `RedPumpkinLollipopCandy.png` | 552×511 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/RedPumpkinLollipopCandy.png` |
| `RedSpiralLollipopCandy.png` | 524×508 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/RedSpiralLollipopCandy.png` |
| `RedThinSpiralLollipopCandy.png` | 516×518 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/RedThinSpiralLollipopCandy.png` |
| `ScreamLollipopCandy.png` | 508×603 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/ScreamLollipopCandy.png` |
| `SimpleBlackLollipop.png` | 548×537 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/SimpleBlackLollipop.png` |
| `SimpleOrangeLollipop.png` | 548×537 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/SimpleOrangeLollipop.png` |
| `SimplePurpleLollipop.png` | 548×537 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/SimplePurpleLollipop.png` |
| `SimpleRedLollipop.png` | 540×519 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/SimpleRedLollipop.png` |
| `Skull2LollipopCandy.png` | 548×689 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/Skull2LollipopCandy.png` |
| `Skull3Lollipop.png` | 536×516 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/Skull3Lollipop.png` |
| `SpiderLollipopCandy.png` | 594×666 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lillipop_Candies/SpiderLollipopCandy.png` |

### `Sources/PNG/SweetsIcons/Lollipops/` (37 张) — 【独有高精资产】带棍棒棒糖(37张)
> **用途说明**：443~646px 超清带棍棒棒糖，对应 Lillipop_Candies 的全套带棍版本（多出 Skull1Lollipop）。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BatLollipop.png` | 600×644 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/BatLollipop.png` |
| `Black3dSpiralLollipop.png` | 480×629 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Black3dSpiralLollipop.png` |
| `BlackPumpkinLollipop.png` | 507×646 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/BlackPumpkinLollipop.png` |
| `BlackSpiralLollipop.png` | 482×631 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/BlackSpiralLollipop.png` |
| `BlackThinSpiralLillipop.png` | 474×630 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/BlackThinSpiralLillipop.png` |
| `BlackThinSpiralLollipop.png` | 474×630 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/BlackThinSpiralLollipop.png` |
| `DemonLollipop.png` | 629×646 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/DemonLollipop.png` |
| `EyeFrontLollipop.png` | 493×659 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/EyeFrontLollipop.png` |
| `EyeUpLollipop.png` | 541×696 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/EyeUpLollipop.png` |
| `Ghost2Lollipop.png` | 443×691 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Ghost2Lollipop.png` |
| `GhostLollipop.png` | 621×732 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/GhostLollipop.png` |
| `Green3dSpiralLollipop.png` | 480×629 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Green3dSpiralLollipop.png` |
| `GreenMonsterLollipop.png` | 597×752 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/GreenMonsterLollipop.png` |
| `GreenPumpkinLollipop.png` | 507×646 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/GreenPumpkinLollipop.png` |
| `GreenThinSpiralLollipop.png` | 474×630 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/GreenThinSpiralLollipop.png` |
| `GreySpiralLollipop.png` | 482×636 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/GreySpiralLollipop.png` |
| `Orange3dSpiralLollipop.png` | 480×629 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Orange3dSpiralLollipop.png` |
| `OrangePumpkinLollipop.png` | 507×646 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/OrangePumpkinLollipop.png` |
| `OrangeSpiralLollipop.png` | 482×631 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/OrangeSpiralLollipop.png` |
| `OrangeThinSpiralLollipop.png` | 474×630 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/OrangeThinSpiralLollipop.png` |
| `Purple3dSpiralLollipop.png` | 480×629 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Purple3dSpiralLollipop.png` |
| `PurplePumpkinLollipop.png` | 507×646 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/PurplePumpkinLollipop.png` |
| `PurpleSpiralLollipop.png` | 482×636 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/PurpleSpiralLollipop.png` |
| `PurpleThinSpiralLollipop.png` | 474×630 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/PurpleThinSpiralLollipop.png` |
| `Red3dSpiralLollipop.png` | 480×629 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Red3dSpiralLollipop.png` |
| `RedPumpkinLollipop.png` | 507×646 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/RedPumpkinLollipop.png` |
| `RedSpiralLollipop.png` | 482×631 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/RedSpiralLollipop.png` |
| `RedThinSpiralLollipop.png` | 474×630 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/RedThinSpiralLollipop.png` |
| `ScreamLollipop.png` | 466×705 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/ScreamLollipop.png` |
| `SimpleBlackLollipop.png` | 503×742 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/SimpleBlackLollipop.png` |
| `SimpleOrangeLollipop.png` | 503×742 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/SimpleOrangeLollipop.png` |
| `SimplePurpleLollipop.png` | 503×742 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/SimplePurpleLollipop.png` |
| `SimpleRedLollipop.png` | 495×733 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/SimpleRedLollipop.png` |
| `Skull1Lollipop.png` | 621×725 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Skull1Lollipop.png` |
| `Skull2Lollipop.png` | 483×782 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Skull2Lollipop.png` |
| `Skull3Lollipop.png` | 491×702 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/Skull3Lollipop.png` |
| `SpiderLollipop.png` | 545×772 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/Lollipops/SpiderLollipop.png` |

### `Sources/PNG/SweetsIcons/MixedCandies/` (4 张) — 【独有高精资产】混合糖果(4张)
> **用途说明**：眼球球糖(`EyeBubble`)、3颗玉米糖(`HalloweenCandies_x3`)、单颗玉米糖(`HalloweenCandy`)、焦糖红苹果(`RedApple`)。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `EyeBubble.png` | 582×567 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/MixedCandies/EyeBubble.png` |
| `HalloweenCandies_x3.png` | 792×512 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/MixedCandies/HalloweenCandies_x3.png` |
| `HalloweenCandy.png` | 370×457 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/MixedCandies/HalloweenCandy.png` |
| `RedApple.png` | 428×621 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/MixedCandies/RedApple.png` |

### `Sources/PNG/SweetsIcons/PumpkinCandies/` (6 张) — 【独有高精资产】南瓜硬糖(6张)
> **用途说明**：600×600 立体浮雕笑脸硬糖：黑/绿/橙/紫/红/白 6色。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BlackPumpkinCandy.png` | 600×600 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/PumpkinCandies/BlackPumpkinCandy.png` |
| `GreenPumpkinCandy.png` | 600×600 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/PumpkinCandies/GreenPumpkinCandy.png` |
| `OrangePumpkinCandy.png` | 600×600 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/PumpkinCandies/OrangePumpkinCandy.png` |
| `PurplePumpkinCandy.png` | 600×600 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/PumpkinCandies/PurplePumpkinCandy.png` |
| `RedPumpkinCandy.png` | 600×600 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/PumpkinCandies/RedPumpkinCandy.png` |
| `WhitePumpkinCandy.png` | 600×600 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/PumpkinCandies/WhitePumpkinCandy.png` |

### `Sources/PNG/SweetsIcons/RadialCandies/` (5 张) — 【独有高精资产】放射纹硬糖(5张)
> **用途说明**：556×519 放射条纹圆形硬糖：绿/橙/紫/红/白 5色。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `GreenRadialCandy.png` | 556×519 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/RadialCandies/GreenRadialCandy.png` |
| `OrangeRadialCandy.png` | 556×519 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/RadialCandies/OrangeRadialCandy.png` |
| `PurpleRadialCandy.png` | 556×519 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/RadialCandies/PurpleRadialCandy.png` |
| `RedRadialCandy.png` | 556×519 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/RadialCandies/RedRadialCandy.png` |
| `WhiteRadialCandy.png` | 556×519 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/RadialCandies/WhiteRadialCandy.png` |

### `Sources/PNG/SweetsIcons/WrappedCandies/` (8 张) — 【独有高精资产】包装糖果(8张)
> **用途说明**：800×401 横向糖纸包装糖果：黑白骷髅、黑条纹、绿僵尸、橙条纹、紫条纹、红恶魔、红骷髅、红条纹。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `BlackWhiteWrappedCandy.png` | 800×401 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/WrappedCandies/BlackWhiteWrappedCandy.png` |
| `BlackWrappedCandy.png` | 800×401 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/WrappedCandies/BlackWrappedCandy.png` |
| `GreenWrappedCandy.png` | 800×401 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/WrappedCandies/GreenWrappedCandy.png` |
| `OrangeWrappedCandy.png` | 800×401 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/WrappedCandies/OrangeWrappedCandy.png` |
| `PurpleWrappedCandy.png` | 800×401 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/WrappedCandies/PurpleWrappedCandy.png` |
| `RedDemonWrappedCandy.png` | 800×401 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/WrappedCandies/RedDemonWrappedCandy.png` |
| `RedSkullWrappedCandy.png` | 800×401 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/WrappedCandies/RedSkullWrappedCandy.png` |
| `RedWrappedCandy.png` | 800×401 | `Assets/GUIPack-Halloween/Sources/PNG/SweetsIcons/WrappedCandies/RedWrappedCandy.png` |

### `Sources/PNG/WhiteIcons/` (60 张) — 高精白色剪影图标原图(60张)
> **用途说明**：全套白色UI剪影图标原图，可直接用于 UI 或染色。

| 文件名 | 尺寸 (W×H) | 完整路径 |
| :--- | :---: | :--- |
| `AddFriendIcon.png` | 280×271 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/AddFriendIcon.png` |
| `AlertIcon.png` | 232×269 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/AlertIcon.png` |
| `ArrowIcon.png` | 280×211 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ArrowIcon.png` |
| `AvatarIcon.png` | 226×307 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/AvatarIcon.png` |
| `Ax1Icon.png` | 260×244 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/Ax1Icon.png` |
| `BarIcon.png` | 292×143 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/BarIcon.png` |
| `BatIconAngry.png` | 302×148 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/BatIconAngry.png` |
| `BonesIcon.png` | 276×235 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/BonesIcon.png` |
| `BookIcon.png` | 224×247 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/BookIcon.png` |
| `BookIcon2.png` | 226×251 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/BookIcon2.png` |
| `CandyWrapIcon.png` | 304×152 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/CandyWrapIcon.png` |
| `CatIcon.png` | 246×189 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/CatIcon.png` |
| `ChatIcon.png` | 270×302 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ChatIcon.png` |
| `ClockIcon.png` | 270×277 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ClockIcon.png` |
| `CoffinIcon.png` | 234×299 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/CoffinIcon.png` |
| `CookingPotIcon.png` | 242×294 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/CookingPotIcon.png` |
| `CrossIcon.png` | 278×290 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/CrossIcon.png` |
| `CrowIcon.png` | 194×225 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/CrowIcon.png` |
| `ExitIcon.png` | 326×323 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ExitIcon.png` |
| `FriendsIcon.png` | 266×293 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/FriendsIcon.png` |
| `GhostIcon.png` | 168×213 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/GhostIcon.png` |
| `GhostIcon2.png` | 268×283 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/GhostIcon2.png` |
| `GraveRIPIcon.png` | 250×300 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/GraveRIPIcon.png` |
| `HeartIcon.png` | 290×247 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/HeartIcon.png` |
| `HelpIcon.png` | 186×301 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/HelpIcon.png` |
| `LevelsIcon.png` | 263×245 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/LevelsIcon.png` |
| `LockIcon.png` | 232×297 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/LockIcon.png` |
| `Mail.png` | 264×194 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/Mail.png` |
| `MenuIcon.png` | 273×236 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/MenuIcon.png` |
| `MoonIcon.png` | 276×293 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/MoonIcon.png` |
| `MoreIcon.png` | 248×265 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/MoreIcon.png` |
| `MusicIcon.png` | 238×255 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/MusicIcon.png` |
| `PauseIcon.png` | 228×255 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PauseIcon.png` |
| `PlayIcon.png` | 226×277 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PlayIcon.png` |
| `PlayIconLeft.png` | 176×222 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PlayIconLeft.png` |
| `PlayIconLeft2.png` | 286×204 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PlayIconLeft2.png` |
| `PlayIconRight.png` | 196×247 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PlayIconRight.png` |
| `PlayIconRight2.png` | 286×204 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PlayIconRight2.png` |
| `PlayOnIcon.png` | 326×235 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PlayOnIcon.png` |
| `PotionEmpty.png` | 226×307 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PotionEmpty.png` |
| `PotionFull.png` | 226×307 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PotionFull.png` |
| `PotionHalfFull.png` | 226×307 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PotionHalfFull.png` |
| `ProfileIcon.png` | 280×176 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ProfileIcon.png` |
| `PumpkinIcon.png` | 224×213 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/PumpkinIcon.png` |
| `RankingIcon.png` | 222×348 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/RankingIcon.png` |
| `RankingIcon1.png` | 262×242 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/RankingIcon1.png` |
| `ReloadIcon.png` | 278×310 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ReloadIcon.png` |
| `ReloadIcon2.png` | 242×282 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ReloadIcon2.png` |
| `ReplayIcon.png` | 240×265 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ReplayIcon.png` |
| `ScytheIcon.png` | 268×248 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ScytheIcon.png` |
| `Settings.png` | 290×270 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/Settings.png` |
| `ShopIcon.png` | 260×229 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/ShopIcon.png` |
| `SkullIcon.png` | 224×208 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/SkullIcon.png` |
| `SoundIcon.png` | 288×225 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/SoundIcon.png` |
| `SpiderIcon.png` | 228×239 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/SpiderIcon.png` |
| `SpiralCandyIcon.png` | 288×288 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/SpiralCandyIcon.png` |
| `SpiralIcon.png` | 288×292 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/SpiralIcon.png` |
| `StarIcon.png` | 286×273 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/StarIcon.png` |
| `VideoIcon.png` | 256×258 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/VideoIcon.png` |
| `WitchHatIcon.png` | 248×202 | `Assets/GUIPack-Halloween/Sources/PNG/WhiteIcons/WitchHatIcon.png` |

## 4. `Sources/MockupsPSD/` 整屏 UI 原型设计稿（18 个 PSD）

| 文件名 | 用途与界面内容 | 完整路径 |
| :--- | :--- | :--- |
| `AltertPopup.psd` | 通用提示/警告弹窗整屏设计稿（含标题、文本、确认按钮布局参考） | `Assets/GUIPack-Halloween/Sources/MockupsPSD/AltertPopup.psd` |
| `CoinsPopup.psd` | 金币商城/金币弹窗整屏设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/CoinsPopup.psd` |
| `GameStartPopup.psd` | 关卡开始前目标与道具选择弹窗设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/GameStartPopup.psd` |
| `Game_Bubbles.psd` | 消除/泡泡龙核心玩法界面完整设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/Game_Bubbles.psd` |
| `HomeLandscape.psd` | 横版主界面完整场景设计稿（对应 Demo `BackgroundLandscape/SCREEN.png`） | `Assets/GUIPack-Halloween/Sources/MockupsPSD/HomeLandscape.psd` |
| `HomeSceneCreepy.psd` | 竖版阴森墓地风格主界面完整设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/HomeSceneCreepy.psd` |
| `HomeSceneWitch.psd` | 竖版女巫风格主界面完整设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/HomeSceneWitch.psd` |
| `LevelScene.psd` | 竖版关卡地图主界面完整设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/LevelScene.psd` |
| `LivesShopPopup.psd` | 体力/生命值购买弹窗设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/LivesShopPopup.psd` |
| `LosePopup.psd` | 关卡失败结算弹窗设计稿（含死神角色与重玩按钮） | `Assets/GUIPack-Halloween/Sources/MockupsPSD/LosePopup.psd` |
| `MailboxPopup.psd` | 邮箱消息列表弹窗设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/MailboxPopup.psd` |
| `PausePopup.psd` | 游戏暂停弹窗设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/PausePopup.psd` |
| `QuestsPopup.psd` | 每日任务/成就列表弹窗设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/QuestsPopup.psd` |
| `RankingPopup.psd` | 好友/全球排行榜弹窗设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/RankingPopup.psd` |
| `SettingsPopup.psd` | 系统设置弹窗设计稿（含滑块与复选框） | `Assets/GUIPack-Halloween/Sources/MockupsPSD/SettingsPopup.psd` |
| `ShopPopup.psd` | 游戏商城弹窗设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/ShopPopup.psd` |
| `SpinWheel.psd` | 幸运大转盘活动界面设计稿 | `Assets/GUIPack-Halloween/Sources/MockupsPSD/SpinWheel.psd` |
| `WinPopup.psd` | 关卡胜利结算弹窗设计稿（含欢呼女巫与三星评价） | `Assets/GUIPack-Halloween/Sources/MockupsPSD/WinPopup.psd` |

## 5. `Sources/SVG/` (419 个) 与 `Sources/PSD/` (423 个) 源文件映射

以下目录存放了对应 PNG 的可编辑矢量（SVG）与分层设计（PSD）源文件，命名与上方 PNG 基本一一对应：

| 源文件目录 | 文件数 | 对应资产说明 |
| :--- | :---: | :--- |
| `Assets/GUIPack-Halloween/Sources/SVG/Avatars/` | 13 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/AvatarsNoBackground/` | 13 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/Checkbox/` | 2 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/LevelSceneButtons/` | 3 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/PlayButton/` | 1 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/Rectangle/` | 24 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/RectangleLonger/` | 24 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/RoundButtons/` | 8 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/Slider/` | 2 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/Square/` | 24 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Buttons/SquareBig/` | 6 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Characters/` | 6 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/CoinIcons/` | 6 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Game_BubbleIcons/` | 47 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/MixedIcons/` | 58 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/Popup/` | 1 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/PotionIcons/` | 7 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/SweetsIcons/Cakes/` | 10 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/SweetsIcons/Licorice/` | 8 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/SweetsIcons/Lillipop_Candies/` | 36 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/SweetsIcons/Lollipops/` | 37 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/SweetsIcons/MixedCandies/` | 4 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/SweetsIcons/PumpkinCandies/` | 6 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/SweetsIcons/RadialCandies/` | 5 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/SweetsIcons/WrappedCandies/` | 8 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/SVG/WhiteIcons/` | 60 | SVG 矢量源（含角色、按钮、弹窗框、全部图标与糖果；另含 `AvatarsNoBackground` 13个无背景头像矢量） |
| `Assets/GUIPack-Halloween/Sources/PSD/Avatars/` | 13 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/AvatarsNoBackground/` | 13 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Backgrounds/` | 2 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Buttons/Checkbox/` | 1 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Buttons/LevelSceneButtons/` | 3 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Buttons/PlayButton/` | 1 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Buttons/Rectangle/` | 24 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Buttons/RectangleLonger/` | 24 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Buttons/RoundButtons/` | 8 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Buttons/Square/` | 24 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Buttons/SquareBig/` | 6 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Caracters/` | 8 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/CoinIcons/` | 6 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/Game_BubbleIcons/` | 47 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/MixedIcons/` | 56 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/PotionIcons/` | 7 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/SweetsIcons/Cakes/` | 10 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/SweetsIcons/Licorice/` | 8 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/SweetsIcons/Lillipop_Candies/` | 36 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/SweetsIcons/Lollipops/` | 37 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/SweetsIcons/MixedCandies/` | 4 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/SweetsIcons/PumpkinCandies/` | 6 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/SweetsIcons/RadialCandies/` | 5 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/SweetsIcons/WrappedCandies/` | 8 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Icons/WhiteIcons/` | 60 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/LevelMap/` | 3 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
| `Assets/GUIPack-Halloween/Sources/PSD/Popups/` | 3 | PSD 分层源（含 `Backgrounds/`、`Caracters/`、`LevelMap/`、`Popups/`、`Buttons/`、`Icons/`） |
