# 游戏设计术语地图

原始术语表的 16 类适合按领域浏览。按玩家遇到的问题查词，可跳到[玩法与决策](play-and-decisions.md)或[感知与系统](perception-and-systems.md)。地图之外的概念也可直接讲解。

## 1. Game feel · 操作手感

- **Coyote Time（离地宽限）**：走出平台边缘后仍可在短窗口内起跳，容许稍晚的按键。
- **Jump Buffering（跳跃缓冲）**：把起跳条件尚未满足时的提前按键留一小段时间，条件满足时消费一次。
- **Hitstop（命中停顿）**：命中时短暂冻结或近乎冻结选定的动作，让玩家感到撞击。描述暂停对象、持续时间、恢复时点和输入处理。

观察：在台边和落地前分别故意错开按键。命中停顿可用相同攻击做开关对照，观察连招节奏和反馈。

[Celeste 开发者的按键宽限案例](https://maddymakesgames.com/articles/celeste_and_forgiveness/index.html)

## 2. Fun and motivation · 乐趣与动机

- **Core Loop（核心循环）**：玩家反复执行的一组行动和结果，例如清怪、拾取经验、升级、以新能力继续战斗。
- **Meta Loop（局外循环）**：跨越一次局内循环或对局的进度，例如结算解锁角色，再用新角色开局。
- **Meaningful Choice（有意义的选择）**：选项在不同局面下存在真实取舍，例如单体伤害适合打精英，范围伤害适合处理怪群。

- **Core Mechanic（核心机制）**：玩家用来改变局面的主要动作或规则。转动镜片是操作，观察光路、调整镜片、读懂结果再尝试才构成循环。
- **Player Motivation（玩家动机）**：玩家愿意继续的理由，可能是好奇、表达、掌握技巧或情绪期待。观察玩家在没有额外奖励时主动做了什么。
- **Agency（能动性）与反馈**：玩家能否按意图行动、察觉后果并调整下一步？可以让玩家看清镜片已转动，同时保留光路谜底。
- **Feedback Loop（反馈循环）**：结果反过来改变后续条件，例如收益让下一轮生产更快。留意优势是否持续扩大，以及落后时还有哪些选择。

观察：换一个局面，选择会改变吗？失败后玩家想试什么？若体验靠悬念或氛围推进，追踪期待如何建立和兑现，允许没有局外成长或重复游玩。

## 3. Responsiveness · 响应体验

- **Perceived Latency（感知延迟）**：玩家感受到操作到可察觉反馈的等待，受首个反馈出现时点和状态表达影响。
- **Instant Feedback（即时反馈）**：输入发生时立刻给出可见或可听的确认，例如按钮下压、轮廓变化或确认音。
- **Optimistic UI（乐观界面）**：先按成功更新界面，等实际结果再确认或修正。例如先显示收藏已添加，失败时恢复并提示。

观察：用慢动作录屏找首个反馈时点。提交失败时检查界面能否回到一致状态。

## 4. Interface · 界面

- **Visual Hierarchy（视觉层级）**：用位置、大小、对比和留白让信息有阅读先后。
- **Progressive Disclosure（渐进披露）**：先显示当前决定所需的信息，在展开、聚焦或后续阶段给详细信息。
- **Recognition over Recall（识别优于回忆）**：把需要的信息或选项呈现在界面上，例如升级卡同时展示当前数值与升级后数值。

观察：让玩家扫一眼升级界面，记录先看哪里、要查什么、能否解释选择。

## 5. Responsiveness and multiplayer · 联机与系统正确性

- **Client-side Prediction（客户端预测）**：本机先执行玩家自己的输入，减少等待权威状态期间的操作延迟。
- **Server Reconciliation（服务器状态校正）**：客户端接受服务器确认的状态，再应用尚未获确认的本地输入，纠正预测偏差。
- **Idempotency（幂等性）**：同一逻辑操作重复应用，效果与一次相同。例如同一结算凭据重试只发一次奖励。

观察：模拟延迟看本机移动是否及时、权威状态回来后是否收敛。重复提交同一结算并检查奖励账本。

[客户端预测与校正的运行示例](https://www.gabrielgambetta.com/client-side-prediction-server-reconciliation.html)

## 6. Performance · 性能

- **Frame Budget（帧预算）**：目标帧率对每帧处理时间的约束。60 FPS 对应约 16.67 ms 的帧间隔。
- **Frame Pacing（帧呈现节奏）**：连续帧呈现时间的均匀程度。规律的间隔让镜头运动更顺。
- **Percentile Frame Times（分位帧时间）**：P99 帧时间是约 99% 的采样帧时间不超过的值，用于看慢帧尾部。

观察：固定镜头路径和场景负荷，比较帧时间曲线和 P99。确认尖峰在 CPU、GPU 或其他等待环节后再选优化。

## 7. Light · 光照

- **PBR（基于物理的渲染）**：一组基于物理近似的材质和光照模型，让表面在不同灯光下有一致的材质反应。
- **Global Illumination（全局光照，GI）**：在直接照明之外模拟场景中的间接光传递，例如红墙反弹光把地板附近染红。
- **Image-based Lighting（基于图像的照明，IBL）**：用环境图像提供入射光信息，常用于环境漫反射和镜面反射照明。

观察：固定曝光，切换间接光照，观察背光面和反弹色。

## 8. Shadows and darkness · 阴影与暗部

- **Contact Shadows（接触阴影）**：强化物体靠近表面处的短距离阴影，例如脚底贴地。
- **Ambient Occlusion（环境光遮蔽，AO）**：近处几何遮挡环境光，令凹角、接缝和交界处更暗。
- **Shadow Bias（阴影偏移）**：调整阴影判定中的深度偏移。太小容易自遮蔽斑纹，太大会出现阴影脱离。

观察：用脚底和墙缝分别检查贴地、暗部层次与自遮蔽斑纹。

[Unreal Engine 的环境光遮蔽说明](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-distance-field-ambient-occlusion-in-unreal-engine)

## 9. Materials and surfaces · 材质与表面

- **Roughness / Metalness（粗糙度／金属度）**：粗糙度控制高光和反射的扩散程度，金属度控制材质采用金属或非金属的着色响应。
- **Normal Mapping（法线贴图）**：改变着色用的表面法线，使光照呈现细微凹凸，几何外轮廓保持原状。
- **Decals（贴花）**：把弹痕、污迹或标识叠到已有表面。

观察：同一灯光下比较抛光金属与磨砂金属，再用侧光看细节。需要轮廓变化时考虑实际几何形体。

[Unreal Engine 的粗糙度与金属度示例](https://dev.epicgames.com/documentation/unreal-engine/creating-shiny-materials-in-unreal-engine?lang=en-US)

## 10. Reflections · 反射

- **SSR（屏幕空间反射）**：利用当前画面已有的颜色和深度估算反光，视野外信息缺失时容易出现边缘消失。
- **Reflection Probes（反射探针）**：在一个位置采集或烘焙周围环境，用于近似该区域内的环境反射。
- **Planar Reflections（平面反射）**：为镜子或平水面从镜像视点重绘反射视图。

观察：让反射中的物体走出主摄像机视野，观察反光能否保留。比较前后画面与 GPU 时间。

[Unreal Engine 的反射方式对照](https://dev.epicgames.com/documentation/unreal-engine/introduction-to-rendering-in-unreal-engine-for-unity-developers)

## 11. Sky, air and water · 天空、空气与水

- **Aerial Perspective（空气透视）**：大气散射与吸收让远处物体趋近空气颜色，反差降低。
- **Volumetric Fog（体积雾）**：在三维空间中计算雾与光的相互作用，可呈现雾中光束和局部阴影。
- **Refraction（折射）**：光穿越不同介质的界面时发生偏折，例如隔着水面看到水底轮廓位移。

观察：分别用远山轮廓、穿雾灯束和水下物体验证这三种效果。

[Unreal Engine 的体积雾说明](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine)

## 12. Camera · 镜头与画面稳定性

- **Exposure（曝光）**：调整画面亮度响应的基准。自动曝光随场景亮度适应。
- **Tone Mapping（色调映射）**：将场景高动态范围映射到显示范围，决定诸如亮部过渡的观感。
- **TAA（时间抗锯齿）**：利用多帧历史减少锯齿和闪烁，历史重用有误时会拖影。

观察：过门时看亮度变化，固定曝光比较高光过渡，移动镜头看细线闪烁和拖影。

[Unreal Engine 的色调映射示例](https://dev.epicgames.com/documentation/en-us/unreal-engine/color-grading-and-the-filmic-tonemapper-in-unreal-engine)

## 13. Geometry and detail · 几何与细节

- **Silhouette Detail（轮廓细节）**：能从物体外边界看出来的形体信息，例如肩甲凸起。
- **Bevelled Edges（倒角边）**：给锐边增加窄小过渡面，让侧光形成可读的边缘高光。
- **Alpha Testing（透明度测试）**：用阈值保留或丢弃片元，适合保留清楚边缘的树叶、铁丝网等镂空物。

观察：关掉材质细节，用逆光和远距离检查敌我形体是否仍可分辨。

## 14. Nature · 自然环境

- **Procedural Scattering（程序化散布）**：按规则布置草、石头和树，例如以坡度和湿度决定密度。
- **Foliage Translucency（植被透光）**：让背光透过薄叶并散射，使叶脉和颜色在逆光中有层次。
- **Terrain Blending（地表融合）**：让物件底部与附近地表共享部分颜色、材质或遮罩，形成自然接缝。

观察：在同一片地形检查规则是否造成规律排列，观察逆光叶片与石头底部接缝。

## 15. Audio · 音频

- **Spatial Audio（空间音频）**：让听者感知声音的空间位置。HRTF 可借助耳机用双耳线索模拟方向。
- **Audio Occlusion（声音遮挡）**：墙等障碍出现时调整音量或滤波，例如隔墙的脚步更闷。
- **Adaptive Music（自适应音乐）**：依据战斗、探索等游戏状态调整音乐层、段落或过渡。

观察：闭眼辨认方向、隔墙状态和战斗开始时点，检查提示音是否被背景盖住。

[Unreal Engine 的空间音频与声音遮挡](https://dev.epicgames.com/documentation/en-us/unreal-engine/audio-engine-overview-in-unreal-engine)

## 16. Production and quality · 制作与质量

- **Playtesting（试玩测试）**：让目标玩家操作，在真实任务中观察他们怎么做、在哪里犹豫。
- **A/B Captures（A/B 录屏或截图）**：固定场景、镜头和操作，分别采集两个版本，比较一个改动对应的差异。
- **Visual Regression Testing（视觉回归测试）**：用可复现的截图或渲染捕获与基线比较，发现非预期画面变化。

观察：先定义单个问题，再选真实玩家行为或固定场景画面对照。对照截图可以发现画面变化，玩家反馈可用于判断变化是否改善体验。
