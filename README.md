# 游戏设计术语 · 重量详细版

**guided / v1.1.0** · [重量版更新记录](CHANGELOG.md) · [轻量版 main](https://github.com/tmddwyaaa-source/game-design-vocabulary/tree/main)

适合希望 Agent 按步骤讲解、诊断和验收的创作者。基于轻量版 v1.7.0 的课程，加入七步工作流程和[实战对照](references/guided-cases.md)。[技能入口](SKILL.md)按请求决定讲解、交接或实施范围。

## 安装到其他电脑

在 Codex 中发送下面这句话。

> 请从 https://github.com/tmddwyaaa-source/game-design-vocabulary 的 guided 分支根目录安装游戏设计术语重量版到个人技能目录 game-design-vocabulary-guided。

Windows PowerShell 首次安装也可执行以下命令。

~~~powershell
$skillRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
git clone --single-branch --branch guided https://github.com/tmddwyaaa-source/game-design-vocabulary.git (Join-Path $skillRoot 'skills/game-design-vocabulary-guided')
~~~

需要固定版本时，可[下载 guided-v1.1.0](https://github.com/tmddwyaaa-source/game-design-vocabulary/archive/refs/tags/guided-v1.1.0.zip)，将解压后直接包含 SKILL.md 的目录命名为 game-design-vocabulary-guided，放入个人技能目录。

## 调用

在新会话中输入：

> $game-design-vocabulary-guided 切换滑翔后像急刹，但速度表没变。请一步步排查，并写一段给制作 Agent 的提示词。

重量版按名称调用，可与轻量版并存。同一设备使用同一 Codex 个人目录时共享学习进度，尊重暂停设置。个人记录不随仓库同步。
