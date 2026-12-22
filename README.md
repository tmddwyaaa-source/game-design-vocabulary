# 游戏设计术语实练

一个在制作游戏时学习设计术语的 Codex 技能。用当前原型里的一个问题，串起观察、术语、开发提示词、对照试玩和复述。术语地图包含 16 类、48 个条目，每类都有可带进试玩的观察问题。另有[玩法与决策](references/play-and-decisions.md)和[感知与系统](references/perception-and-systems.md)共 15 个场景，支持跨类型选词。原有三课练习像素视差与 2D 镜头、镜头特效与速度感，以及游戏 UI 的交互与状态。每次使用默认留一道题，按已掌握的概念提高难度。

查词和学习按需阅读。制作、优化和评审完整阅读[核心设计知识](references/vocabulary.md)第 2 节与[制作验收及全局关联目录](references/production-review.md)，再按影响补齐相关专题。全面品质审查通读全部设计资料。

[艺术指导与视觉判断](references/art-direction.md)帮助判断哪些细节值得保留。维护者发布前按[能力回归检查](tests/regression.md)对照旧版。

深入实练：[实时 HUD](references/hud-and-attention.md) · [世界与界面](references/world-and-interface.md) · [社交与回放](references/presence-and-replay.md) · [动作串联](references/camera-effects-and-speed.md)

当前版本 v1.7.0 · [更新记录](CHANGELOG.md)

## 重量详细版专区

[打开 guided 分支与安装说明](https://github.com/tmddwyaaa-source/game-design-vocabulary/tree/guided) · [独立更新记录](https://github.com/tmddwyaaa-source/game-design-vocabulary/blob/guided/CHANGELOG.md) · [下载 guided-v1.1.0](https://github.com/tmddwyaaa-source/game-design-vocabulary/archive/refs/tags/guided-v1.1.0.zip)

需要详细引导时安装 guided 分支，使用 `$game-design-vocabulary-guided` 调用。重量版提供七步指导、实战案例和纠偏示范，可与轻量版并存。下方命令安装 main 轻量版。

## 安装到另一台电脑

在那台电脑的 Codex 里发送这句话即可交给它安装：

> 请从 https://github.com/tmddwyaaa-source/game-design-vocabulary 安装这个技能到我的个人 Codex 技能目录。

也可以用 Git 安装。Windows PowerShell：

~~~powershell
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
git clone https://github.com/tmddwyaaa-source/game-design-vocabulary.git (Join-Path $codexDir 'skills/game-design-vocabulary')
~~~

macOS 或 Linux：

~~~sh
git clone https://github.com/tmddwyaaa-source/game-design-vocabulary.git "${CODEX_HOME:-$HOME/.codex}/skills/game-design-vocabulary"
~~~

还可以在 GitHub 选择 **Code → Download ZIP**，把解压出的目录改名为 game-design-vocabulary，再放进个人 Codex 技能目录。保留目录中的 SKILL.md 和 references 文件夹。

## 开始练习

> $game-design-vocabulary 用我正在做的原型带我练一轮。挑一个能复现的体验问题，讲清两个相关术语，给我一条开发提示词和一个两分钟的对照练习。

[技能入口](SKILL.md) · [术语地图](references/vocabulary.md) · [2D 镜头与像素画面](references/2d-camera-and-pixel-art.md) · [镜头特效与速度感](references/camera-effects-and-speed.md) · [游戏 UI 的交互与状态](references/game-ui-interaction-and-states.md) · [渐进问答](references/adaptive-quiz.md)
