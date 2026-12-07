# 2D 镜头与像素画面

## 视差滚动

坐车时，近处护栏掠过得快，远处山脊动得慢。2D 视差用不同图层在屏幕上的相对位移重现这个深度线索。

- **Parallax Scrolling（视差滚动）**是镜头移动时，按各层的视差倍率滚动，形成远近感。
- **Depth Layers（深度分层）**按画面中感到的距离摆放对象。可以从远景山脊、中景厂房、玩法地面和近景栏杆开始。玩法层负责角色、碰撞地形和需要读清的物件，测试时也要看前景是否遮住这些信息。
- **Parallax Factor（视差倍率）**是图层相对屏幕的位移与镜头位移的比例幅度。在普通横向镜头的约定下，镜头向右 100 像素，倍率 0.2 的远景向左 20 像素，倍率 1.0 的地面向左 100 像素，倍率 1.25 的栏杆向左 125 像素。倍率 0 将这个轴上的镜头视差位移设为零。倍率可以按轴单独设定。
- **Autoscroll（自动滚动）**随时间改变一层的位置。云可以同时受镜头视差和自身漂移影响。镜头静止时，云依然能以设定的像素每秒速度移动。
- **Seamless Tiling（无缝平铺）**让相邻背景副本在接缝处连续。素材边缘要能拼合，重复间距也要和实际渲染宽度匹配。走过接缝再折返，检查空隙、重叠和明显跳变。
- **Pixel Snapping（像素对齐）**把最终绘制位置贴到渲染网格上。视差可先用小数计算，再在绘制时对齐。用低速镜头和一像素细边检查模糊、闪烁或步进。整数缩放解决的是每个美术像素在输出端占多大的像素块，可以单独检查。

[Godot 的 2D 视差指南](https://docs.godotengine.org/en/stable/tutorials/2d/2d_parallax.html) · [Godot 的滚动参数](https://docs.godotengine.org/en/stable/classes/class_parallax2d.html) · [Unity 的像素对齐接口](https://docs.unity3d.com/cn/Packages/com.unity.render-pipelines.universal%4012.1/api/UnityEngine.Experimental.Rendering.Universal.PixelPerfectCamera.html)

### 两分钟对照练习

> 做一个横向像素场景，让远山、厂房、玩法地面、栏杆的水平视差倍率可调，试验组先用 0.2 / 0.55 / 1.0 / 1.25，基线四层都用 1.0。两组使用同一画面、角色位置和镜头路线。先让镜头向右移动 100 个逻辑像素，确认各层分别向左移动 20、55、100、125 像素。再低速折返，观察远近感、图层接缝，以及前景经过时能否看清角色和危险。

试完再问：镜头停住时还想让云飘，哪一个术语描述这次变化？等用户回答后指出，自动滚动随时间变化，视差滚动由镜头移动驱动。

## 镜头跟随

- **Camera Dead Zone（镜头死区）**是画面内允许跟随目标自由移动的区域。试玩时在区域内左右小挪，再走出边界，观察镜头开始跟随的时点。
- **Look-ahead（镜头前瞻）**根据目标速度或方向把构图向前偏移，早一点露出前路。试玩时分别直走、急停和掉头，观察预览空间够不够，以及方向变化时画面是否突然摆动。

[Unity Cinemachine 的镜头构图说明](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachinePositionComposer.html)

## 战斗可读性

- **Telegraphing（动作预警）**让玩家在动作生效前读到危险，例如敌人抬手蓄力，并用地面提示标出影响范围。试玩时问玩家能不能在命中前说出危险来自谁、落在哪里。
- **Silhouette Readability（剪影可读性）**是仅凭外轮廓还认得出角色或动作的程度。用游戏实际镜头距离，把角色做成单色剪影，再在拥挤场景里辨认敌我与蓄力姿势。

[Riot Games 的特效与玩法清晰度说明](https://www.riotgames.com/en/artedu/visual-effects)
