# Workflow — 视频生成阶段

## 概述

基于图像生成阶段确认的角色参考图，为每张图生成视频素材，由系统自动生成，用户在剪映帧提取步骤中介入。

---

## 视频规格

### 基础规范
- **分辨率**：1080p
- **尺寸比例**：9:16（竖屏）
- **帧数**：24帧

### 生成数量
- **短视频**：2 套素材（素材1 / 素材2），每套 listen + talk + 过度1 + 过度2，共 8 条；另附 6 张帧截图
- **长视频**：idel主视频（固定 10s）+ story 视频（5～10 秒生成 10 条，11～15 秒生成 5 条）

---

## 视频类型选择

进入视频生成阶段前，询问用户：

> "你想生成哪种类型的视频？"
> - **动作短视频**：生成 2 套素材（素材1 / 素材2），每套含 listen + talk + 过度1 + 过度2，**无需选择时长**（listen/talk 5s，过渡 3s）
> - **剧情长视频**（5～15 秒）：根据角色设定自动生成剧情动作，数量按时长决定

```
├── 动作短视频 → 进入【短视频分支】
└── 剧情长视频 → 进入【长视频分支】
```

---

## 短视频分支

### 生成顺序

```
Step 1: listen1 + listen2 并行（无首尾帧，5s，不同 prompt）
    ↓
Step 2: ffmpeg 提取 listen1 / listen2 的首帧和尾帧（共 4 张）
    ↓
Step 3: 过度1_1 + talk1 + 过度2_1 + talk2 并行（4 任务）
    ↓
Step 4: ffmpeg 提取 talk1 / talk2 的尾帧（共 2 张）
    ↓
Step 5: 过度1_2 + 过度2_2 并行
```

### 各视频规格（每套相同，两套 listen/talk prompt 不同）

| 文件 | 模式 | 首帧 | 尾帧 | 时长 |
|------|------|------|------|------|
| listen.mp4 | 图生视频 | 用户参考图 | — | 5s |
| 过度1.mp4 | Transition | 用户参考图 | listen首帧 | 3s |
| talk.mp4 | 图生视频 | listen尾帧 | — | 5s |
| 过度2.mp4 | Transition | talk尾帧 | 用户参考图 | 3s |

### 帧提取（ffmpeg 自动）

**Step 2**：从两套 listen 提取首尾帧：
```bash
ffmpeg -i "output/[角色名]/videos/素材1/listen.mp4" -vframes 1 "output/[角色名]/image/素材1_listen首帧.png"
ffmpeg -sseof -0.1 -i "output/[角色名]/videos/素材1/listen.mp4" -update 1 -vframes 1 "output/[角色名]/image/素材1_listen尾帧.png"
ffmpeg -i "output/[角色名]/videos/素材2/listen.mp4" -vframes 1 "output/[角色名]/image/素材2_listen首帧.png"
ffmpeg -sseof -0.1 -i "output/[角色名]/videos/素材2/listen.mp4" -update 1 -vframes 1 "output/[角色名]/image/素材2_listen尾帧.png"
```

**Step 4**：从两套 talk 提取尾帧：
```bash
ffmpeg -sseof -0.1 -i "output/[角色名]/videos/素材1/talk.mp4" -update 1 -vframes 1 "output/[角色名]/image/素材1_talk尾帧.png"
ffmpeg -sseof -0.1 -i "output/[角色名]/videos/素材2/talk.mp4" -update 1 -vframes 1 "output/[角色名]/image/素材2_talk尾帧.png"
```

### 工作流链路

```
[图像生成阶段] ─→ 用户确认参考图
                  │
      ┌───────────┴───────────┐
      ↓                       ↓
  Step 1: listen1（5s）   Step 1: listen2（5s）
      │                       │
      └───────────┬───────────┘
                  ↓
      Step 2: ffmpeg 提取 listen1/2 首尾帧
                  │
  ┌───────────────┼───────────────┐
  ↓       ↓       ↓       ↓
过度1_1  talk1  过度2_1  talk2
 (3s)   (5s)   (3s)    (5s)
  │       │       │       │
  └───────┴───────┴───────┘
                  ↓
      Step 4: ffmpeg 提取 talk1/2 尾帧
                  │
           ┌──────┴──────┐
           ↓             ↓
        过度1_2        过度2_2
         (3s)          (3s)
           │             │
           └──────┬──────┘
                  ↓
     [生成完毕，展示 8 个视频（2 套素材）]
```

### 用户交互

- **视频生成过程**：全程自动执行，无需用户介入
- **结果展示**：生成完毕后，展示 2 套素材共 8 个视频和 6 张帧截图

#### 满意度循环 — 单视频重生机制

```
展示 8 个视频（素材1 + 素材2）
 │
 ├── 用户满意 ──────────────────→ 完成
 │
 └── 用户不满意（有具体反馈）
      └── 对单个视频重生
           ├── 每个视频最多重生 1 次
           └── 重生完成 → 展示更新后的视频
```

---

## 长视频分支

### 时长选择

询问用户选择视频时长（5～15 秒）：

```
├── 5～10 秒（含 10 秒）→ 生成 10 条 story 视频
└── 11～15 秒 → 生成 5 条 story 视频
```

无论时长，**始终额外生成 1 条 idel主视频**（10s，transition 首尾帧一致，可循环播放）。

### Prompt 自动生成

生成视频前，Claude 读取 `output/[角色名]/[角色名]_设定.txt`，根据人物设定**始终自动生成 10 条**简单动作描述，**不展示给用户**。

每条 prompt 描述一个独立的动作或情绪片段，风格简洁，聚焦于角色的肢体动作与表情变化。

每条 prompt 均以固定前缀开头：**"保持人物形象一致性，保持场景不变，保持竖屏结构"**，后接动作描述。

- **5～10 秒（含 10 秒，生成 10 条视频）**：全部使用 10 条 prompt
- **11～15 秒（生成 5 条视频）**：从 10 条 prompt 中随机抽取 5 条使用

**idel主视频 prompt**：Claude 根据人设自动生成，要求动作可循环、符合角色性格的自然待机状态，固定前缀相同。

### 技术方案：Pixverse Transition 模式

首尾帧上传相同参考图，通过 prompt 驱动动作。idel主视频同样使用 transition 模式，固定 10s。

### 工作流链路

```
读取 [角色名]_设定.txt
 │
 └── Claude 自动生成 N 条 story prompt + 1 条 idel主视频 prompt（均不展示）
      │
      └── 并行提交 N+1 个 Pixverse 任务
           │
           └── 生成完毕，展示 idel主视频 + N 个 story 视频
```
                └── 用户不满意
                     └── 对单个视频重生（每个视频最多 ×1）
```

---

## 文件存放规范

**短视频：**
```
output/
 └── [角色名]/
      ├── [角色名]_设定.txt
      ├── image/
      │   ├── character.png
      │   ├── 素材1_listen首帧.png / 素材1_listen尾帧.png / 素材1_talk尾帧.png
      │   └── 素材2_listen首帧.png / 素材2_listen尾帧.png / 素材2_talk尾帧.png
      └── videos/
           ├── 素材1/
           │   ├── listen.mp4 / talk.mp4
           │   └── 过度1.mp4 / 过度2.mp4
           └── 素材2/
               ├── listen.mp4 / talk.mp4
               └── 过度1.mp4 / 过度2.mp4
```

**长视频：**
```
output/
 └── [角色名]/
      ├── [角色名]_设定.txt
      ├── image/
      │   └── character.png
      └── videos/
           ├── idel主视频.mp4（10s，循环待机）
           └── video1.mp4 / video2.mp4 / … / videoN.mp4
```
