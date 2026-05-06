# AI 角色生成工作流 — 使用手册

> 一句话描述角色 → 自动生成角色参考图 → 自动生成 Idle / Talk / Think / Listen 四个状态的动画视频素材

---

## 目录

1. [这是什么](#这是什么)
2. [环境准备](#环境准备)
3. [快速开始](#快速开始)
4. [输出文件结构](#输出文件结构)
5. [常见问题](#常见问题)

**详细流程说明** → 见 [`SKILL.md`](SKILL.md)

---

## 这是什么

这是一个跑在 **Claude Code** 里的 AI 角色生成工作流。

你只需要用文字描述你想要的角色（比如"一个冷酷的银发女刺客"），或者上传一张参考图，工作流会自动：

1. 生成一张符合规范的 **全身正面角色参考图**（绿幕 / 9:16 竖屏）
2. 基于参考图，自动生成 **4 个状态共 12 条 3 秒循环动画视频**（每状态 3 个变体）：
   - **Idle（待机）**：角色静止站立，放松姿态
   - **Talk（说话）**：嘴部做出说话动作
   - **Think（思考）**：做出思考动作（托腮、摸下巴、挠头等）
   - **Listen（聆听）**：侧耳倾听，专注表情

这些素材非常适合用于：游戏 NPC、虚拟主播、对话 UI、VN 视觉小说等场景。

---

## 环境准备

在开始之前，需要安装以下工具：

### 1. Node.js（版本 >= 20）

访问 [nodejs.org](https://nodejs.org) 下载安装。安装完成后验证：

```bash
node --version
# 应输出 v20.x.x 或更高
```

### 2. PixVerse CLI

PixVerse 是本工作流使用的 AI 生成服务。通过 npm 安装其命令行工具：

```bash
npm install -g pixverse
```

安装完成后，登录你的 PixVerse 账号（首次使用需要注册）：

```bash
pixverse auth login
# 会弹出一个设备授权流程，按提示在浏览器中完成登录
```

验证登录成功：

```bash
pixverse auth status --json
# 应显示你的账号信息
```

> **注意**：PixVerse 生成图像和视频需要消耗账号 Credits（积分）。请确保账号有足够余额，可通过 `pixverse account info --json` 查看余额。

### 3. ffmpeg（可选，仅透明背景处理时需要）

如果你需要将生成结果处理成**透明背景版本**（用于叠加不同场景），才需要安装 ffmpeg。

**macOS**（使用 Homebrew）：
```bash
brew install ffmpeg
```

**Windows**：
前往 [ffmpeg.org](https://ffmpeg.org/download.html) 下载，并将 `ffmpeg.exe` 所在目录添加到系统 PATH。

**Linux**：
```bash
sudo apt install ffmpeg   # Ubuntu/Debian
```

### 4. jq

`jq` 用于解析 PixVerse CLI 的 JSON 输出，是工作流正常运行的必要依赖。

**macOS**（使用 Homebrew）：
```bash
brew install jq
```

**Linux**：
```bash
sudo apt install jq   # Ubuntu/Debian
```

**Windows**：
前往 [jqlang.github.io/jq](https://jqlang.github.io/jq/download/) 下载，并将其添加到系统 PATH。

### 5. Claude Code

确保你在 **Claude Code** 客户端（桌面版 / VS Code 插件 / 命令行）中操作，并将工作目录切换到本项目根目录（即包含 `SKILL.md` 和 `docs/` 的目录）。

---

## 快速开始

在 Claude Code 中，直接输入以下命令启动工作流：

```
/角色生成
```

或者，直接描述你想要的角色，Claude 会自动识别并启动工作流：

```
帮我生成一个冷酷的银发女刺客角色素材
```



> 完整流程说明（环境检查、断点恢复、三个入口、引导追问等）详见 [`SKILL.md`](SKILL.md)。

---

## 输出文件结构

生成完成后，所有文件会保存在项目根目录的 `output/` 文件夹中：

```
output/
└── [角色名]/                        # 例：冰川战士
    ├── image/
    │   └── character.png            # 原始参考图（绿幕，9:16）
    ├── image无背景版/               # 透明背景版（可选）
    │   └── character无背景版.png
    ├── videos/
    │   ├── idle1.mp4 / idle2.mp4 / idle3.mp4
    │   ├── talk1.mp4 / talk2.mp4 / talk3.mp4
    │   ├── think1.mp4 / think2.mp4 / think3.mp4
    │   └── listen1.mp4 / listen2.mp4 / listen3.mp4
    └── videos无背景版/              # 透明背景版（可选）
        ├── idle无背景版1.webm / idle无背景版2.webm / idle无背景版3.webm
        ├── talk无背景版1.webm / talk无背景版2.webm / talk无背景版3.webm
        ├── think无背景版1.webm / think无背景版2.webm / think无背景版3.webm
        └── listen无背景版1.webm / listen无背景版2.webm / listen无背景版3.webm
```

生成多个角色时，每个角色独立存放：

```
output/
├── 冰川战士/
├── 月光精灵/
└── 暗夜探手/
```

---

## 常见问题

**Q：一次生成需要消耗多少 Credits？**

大约消耗：图像生成（2 张）+ 视频生成（12 条）。具体消耗量以 PixVerse 官网当前定价为准。

---

**Q：生成的视频为什么镜头固定、背景不动？**

这是有意为之的设计。使用首尾帧相同的参考图，可以确保镜头不动、背景固定，只有角色本身做出动作。这样的视频可以直接叠加在任意背景上使用，是游戏/应用 UI 素材的标准做法。

---

**Q：透明背景处理需要 ffmpeg，但我不想安装怎么办？**

透明背景处理是可选步骤，跳过没有任何影响。原始的 MP4 视频（绿幕）同样可以直接使用，只是无法叠加在非绿色背景上。

---

**Q：我可以批量生成多个角色吗？**

可以。单个角色全部完成后，Claude 会询问是否继续生成下一个角色。每次从头描述即可，输出文件互相独立，不会覆盖。

---

**Q：可以用真人照片作为参考图吗？**

可以上传照片作为参考，但最终生成结果会受到 PixVerse 内容审核限制。建议使用插画/动漫风格的参考图，成功率更高。

---

**Q：生成的视频分辨率是多少？**

- 参考图：1080p，9:16 竖屏
- 视频：1080p，9:16 竖屏，3 秒时长

---

全部完成后，Claude 会提示：

```
这个角色的素材已全部完成 🎉
要继续生成下一个角色吗？（从头开始 /角色生成）
```
