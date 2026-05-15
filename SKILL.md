---
name: oc-for-videos
description: >
  Generate AI character reference images, character lore, and animation videos
  (short 4-state loops or long story clips) from a text description or uploaded
  image using PixVerse CLI.
  Use when: "角色生成", "生成角色", "character animation", "角色素材", "角色图",
  "character reference", "idle talk think listen", "角色视频", "character video sprite".
metadata:
  version: "2.0"
---

# PixVerse Character Animation Generator

一句话描述 → 角色参考图 → 人物背景设定 → 视频素材（短视频四状态 / 长视频剧情）。

## When to Use

- 用户想生成游戏/虚拟主播/对话 UI 用的角色素材
- 需要角色参考图 + 人物设定 + 循环动作视频或剧情视频
- 用户说"帮我生成一个角色"、"做个角色素材"、"character sprite"

## Dependencies

| 工具 | 用途 |
|------|------|
| `pixverse` CLI | 图像生成 + 视频生成 |
| `jq` | 解析 JSON 输出 |
| `ffmpeg` | 自动提取视频首尾帧 |

安装：
```bash
npm install -g pixverse   # 需要 Node.js >= 20
pixverse auth login       # OAuth 登录
brew install ffmpeg       # macOS；Linux: apt install ffmpeg
```

---

## Critical Rules

1. **每次 PixVerse 调用必须加 `--json`**
2. **图像规格**：9:16，1080p，prompt 直接用用户描述，无固定前缀
3. **视频使用 Transition 模式**：首尾帧都上传相同参考图，通过 prompt 驱动动作
4. **视频并行提交**：所有任务用 `--no-wait` 同时提交，统一等待
5. **生成背景设定后必须让用户确认**，确认后保存为 txt 文件
6. **视频 prompt 不向用户展示**，直接执行生成
7. **用户选择的 `--duration` 必须传入每个视频任务**

---

## Internal State

```
角色名:          [用户命名后填入]
参考图本地路径:  [下载后填入]
图像重生次数:    0（上限 3）
视频类型:        short / long
视频时长:        short: 固定（listen/talk 5s，过度 3s）
                 long:  [用户选择的秒数]
视频重生次数:    short: { 素材1_listen:0, 素材1_talk:0, 素材1_过度1:0, 素材1_过度2:0,
                          素材2_listen:0, 素材2_talk:0, 素材2_过度1:0, 素材2_过度2:0 }（每项上限 1）
                 long:  { idel主视频:0, video1:0…videoN:0 }（每项上限 1）
```

bash 变量：
- `CHAR_NAME` — 角色命名完成后赋值
- `DURATION` — 视频时长确认后赋值

---

## Phase 0: Install PixVerse Skill

执行任何操作前，用 WebFetch 拉取 PixVerse 官方 skill 文档：

```
1. https://raw.githubusercontent.com/PixVerseAI/skills/main/skills/SKILL.md
2. https://raw.githubusercontent.com/PixVerseAI/skills/main/skills/capabilities/create-and-edit-image.md
3. https://raw.githubusercontent.com/PixVerseAI/skills/main/skills/capabilities/transition.md
4. https://raw.githubusercontent.com/PixVerseAI/skills/main/skills/capabilities/auth-and-account.md
```

fetch 失败时继续，本文件已内嵌足够的命令参考。

---

## Pre-flight Checks

```bash
pixverse --version

# 检测授权状态，失败则自动重登
if ! pixverse auth status --json > /dev/null 2>&1; then
  echo "未检测到有效登录或授权已过期，正在启动授权流程..."
  pixverse auth login
  # 重登后再次确认
  if ! pixverse auth status --json > /dev/null 2>&1; then
    echo "授权失败，请手动运行 pixverse auth login 后重试。"
    exit 1
  fi
fi

pixverse auth status --json
```

工作目录需有 `docs/` 或 `.claude/`。

---

## Breakpoint Recovery

```bash
if [ -f .pixverse_state.json ]; then
  python3 -c "
import json
s = json.load(open('.pixverse_state.json'))
name = s.get('character_name', '未知')
desc = {'image_done':'图像已生成，视频待开始','videos_submitted':'视频已提交，待下载','videos_done':'视频已下载，待用户验收'}
print(f'发现未完成任务：角色「{name}」— {desc.get(s[\"phase\"], s[\"phase\"])}')
"
fi
```

询问继续还是重新开始：
```
├── 继续 → image_done → 阶段二
│          videos_submitted → 恢复 video_id，等待下载
│          videos_done → 展示结果
└── 重新开始 → rm .pixverse_state.json
```

---

## Phase 1: Image Generation

### Entry Recognition

```
├── [入口 A] 用户上传图片
│     └── 询问直接使用还是作为参考
│           ├── 作为参考 → 入口 B
│           └── 直接使用 → 角色命名与背景设定
│
├── [入口 B] 参考图 + 文字描述
│     └── 引导追问 → I2I 生成 2 张 → 满意度循环
│
└── [入口 C] 纯文字描述
      └── 引导追问 → T2I 生成 2 张 → 满意度循环
```

### Guided Questioning

| 维度 | 示例 |
|------|------|
| 风格 | 写实 / 动漫 / 3D / 像素 |
| 人设基础 | 青年女性、精灵族 |
| 外貌特征 | 银白短发、红色眼睛 |
| 服装装扮 | 黑色皮质战斗服、奇幻皮甲 |
| 气质表情 | 冷酷、活泼、神秘 |

规则：未提及维度由模型补全；每轮批量问；最多 3 轮；不展示最终 prompt。

### Image CLI Commands

**T2I（入口 C）**：
```bash
RESULT1=$(pixverse create image \
  --prompt "[用户角色描述·诠释A]" \
  --model gemini-3.1-flash \
  --quality 1080p \
  --aspect-ratio 9:16 \
  --count 1 --no-wait --json)

RESULT2=$(pixverse create image \
  --prompt "[用户角色描述·诠释B]" \
  --model gemini-3.1-flash \
  --quality 1080p \
  --aspect-ratio 9:16 \
  --count 1 --no-wait --json)
```

**I2I（入口 B）**：
```bash
RESULT1=$(pixverse create image \
  --prompt "[用户角色描述·诠释A]" \
  --image [参考图路径] \
  --model gemini-3.1-flash \
  --quality 1080p \
  --aspect-ratio 9:16 \
  --count 1 --no-wait --json)

RESULT2=$(pixverse create image \
  --prompt "[用户角色描述·诠释B]" \
  --image [参考图路径] \
  --model gemini-3.1-flash \
  --quality 1080p \
  --aspect-ratio 9:16 \
  --count 1 --no-wait --json)
```

解析、等待、预览（仅展示 URL，不下载）：
```bash
IMG1_ID=$(echo "$RESULT1" | jq -r '.image_ids[0]')
IMG2_ID=$(echo "$RESULT2" | jq -r '.image_ids[0]')
pixverse task wait $IMG1_ID --type image --json
pixverse task wait $IMG2_ID --type image --json
pixverse asset info $IMG1_ID --type image --json
pixverse asset info $IMG2_ID --type image --json
```

### Satisfaction Loop

展示 2 张图（image_url）+ 一行差异说明，最多重生 3 次：

```
├── 选中一张 → 【角色命名与背景设定】
├── 局部不满意 → 定向修改 → 重新生成（+1）
├── 整体不满意 → 重新追问 → 重新生成（+1）
└── 3次用尽 → 提示重新描述或上传参考图
              ├── 是 → 重置，回入口 B/C
              └── 否 → 强制选一张继续
```

### Character Naming & Lore

**1. 命名**
```bash
# Claude："请为这个角色取个名字～"
CHAR_NAME="[用户输入]"
```

**2. 下载参考图**
```bash
mkdir -p "output/$CHAR_NAME/image"
TMP_IMG=$(mktemp -d)
pixverse asset download "$CHOSEN_IMG_ID" --type image --dest "$TMP_IMG" --json
mv "$TMP_IMG"/*.* "output/$CHAR_NAME/image/character.png"
rm -rf "$TMP_IMG"
```

**3. 生成人物背景设定**

Claude 根据图片外观与角色名自动生成，包含：身份来历 / 性格风格 / 标志特征。  
发给用户确认，可多轮修改，直到最终确认。

**4. 保存设定文件**
```bash
cat > "output/$CHAR_NAME/${CHAR_NAME}_设定.txt" << EOF
[最终确认的背景设定]
EOF
```

断点写入：
```bash
cat > .pixverse_state.json << EOF
{ "phase": "image_done", "character_name": "$CHAR_NAME",
  "image_path": "output/$CHAR_NAME/image/character.png" }
EOF
```

---

## Phase 2: Video Generation

### Video Type Selection

```
询问用户：
├── 动作短视频 → 短视频分支（时长固定：listen/talk 5s，过度 3s，无需选择）
└── 剧情长视频（5～15 秒）→ 询问时长 → 长视频分支
```
```bash
# 仅长视频分支需赋值
DURATION=[用户选择的秒数]
```

---

### Short Video Branch

系统自动执行，**时长固定**（listen / talk 5s，过度 3s）。生成 **2 套独立素材**（素材1 / 素材2），每套包含：listen + talk + 过度1 + 过度2。两套 listen 使用不同 prompt，两套 talk 使用不同 prompt。

生成顺序：
```
Step 1: listen1 + listen2 并行（无首尾帧模式，5s）
Step 2: ffmpeg 提取 listen 首尾帧（共 4 张）
Step 3: 过度1_1 + talk1 + 过度2_1 + talk2 并行
Step 4: ffmpeg 提取 talk 尾帧（共 2 张）
Step 5: 过度1_2 + 过度2_2 并行
```

#### Step 1：并行生成 listen1 + listen2

```bash
CHAR_IMG="output/$CHAR_NAME/image/character.png"
mkdir -p "output/$CHAR_NAME/videos/素材1" "output/$CHAR_NAME/videos/素材2" "output/$CHAR_NAME/image"

LISTEN1_ID=$(pixverse create video \
  --image "$CHAR_IMG" --prompt "$LISTEN_P1" \
  --quality 1080p --duration 5 --no-wait --json | jq -r '.video_id')

LISTEN2_ID=$(pixverse create video \
  --image "$CHAR_IMG" --prompt "$LISTEN_P2" \
  --quality 1080p --duration 5 --no-wait --json | jq -r '.video_id')

for ID in $LISTEN1_ID $LISTEN2_ID; do pixverse task wait $ID --json; done

TMP=$(mktemp -d)
pixverse asset download "$LISTEN1_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/素材1/listen.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d)
pixverse asset download "$LISTEN2_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/素材2/listen.mp4"; rm -rf "$TMP"
```

#### Step 2：ffmpeg 提取 listen 首尾帧

```bash
ffmpeg -i "output/$CHAR_NAME/videos/素材1/listen.mp4" \
  -vframes 1 "output/$CHAR_NAME/image/素材1_listen首帧.png"
ffmpeg -sseof -0.1 -i "output/$CHAR_NAME/videos/素材1/listen.mp4" \
  -update 1 -vframes 1 "output/$CHAR_NAME/image/素材1_listen尾帧.png"

ffmpeg -i "output/$CHAR_NAME/videos/素材2/listen.mp4" \
  -vframes 1 "output/$CHAR_NAME/image/素材2_listen首帧.png"
ffmpeg -sseof -0.1 -i "output/$CHAR_NAME/videos/素材2/listen.mp4" \
  -update 1 -vframes 1 "output/$CHAR_NAME/image/素材2_listen尾帧.png"
```

#### Step 3：并行生成 过度1_1 + talk1 + 过度2_1 + talk2

```bash
# 素材1：过度1（参考图 → listen1首帧）
S1_TR1_ID=$(pixverse create transition \
  --images "$CHAR_IMG" "output/$CHAR_NAME/image/素材1_listen首帧.png" \
  --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

# 素材1：talk（首帧=listen1尾帧，无尾帧）
S1_TALK_ID=$(pixverse create video \
  --image "output/$CHAR_NAME/image/素材1_listen尾帧.png" --prompt "$TALK_P1" \
  --quality 1080p --duration 5 --no-wait --json | jq -r '.video_id')

# 素材2：过度1（参考图 → listen2首帧）
S2_TR1_ID=$(pixverse create transition \
  --images "$CHAR_IMG" "output/$CHAR_NAME/image/素材2_listen首帧.png" \
  --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

# 素材2：talk（首帧=listen2尾帧，无尾帧）
S2_TALK_ID=$(pixverse create video \
  --image "output/$CHAR_NAME/image/素材2_listen尾帧.png" --prompt "$TALK_P2" \
  --quality 1080p --duration 5 --no-wait --json | jq -r '.video_id')

# 写入断点
cat > .pixverse_state.json << EOF
{ "phase": "videos_submitted", "character_name": "$CHAR_NAME", "video_type": "short",
  "video_ids": { "s1_tr1":"$S1_TR1_ID","s1_talk":"$S1_TALK_ID",
                 "s2_tr1":"$S2_TR1_ID","s2_talk":"$S2_TALK_ID" } }
EOF

for ID in $S1_TR1_ID $S1_TALK_ID $S2_TR1_ID $S2_TALK_ID; do
  pixverse task wait $ID --json
done

TMP=$(mktemp -d); pixverse asset download "$S1_TR1_ID"  --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/素材1/过度1.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d); pixverse asset download "$S1_TALK_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/素材1/talk.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d); pixverse asset download "$S2_TR1_ID"  --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/素材2/过度1.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d); pixverse asset download "$S2_TALK_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/素材2/talk.mp4"; rm -rf "$TMP"
```

#### Step 4：ffmpeg 提取 talk 尾帧

```bash
ffmpeg -sseof -0.1 -i "output/$CHAR_NAME/videos/素材1/talk.mp4" \
  -update 1 -vframes 1 "output/$CHAR_NAME/image/素材1_talk尾帧.png"

ffmpeg -sseof -0.1 -i "output/$CHAR_NAME/videos/素材2/talk.mp4" \
  -update 1 -vframes 1 "output/$CHAR_NAME/image/素材2_talk尾帧.png"
```

#### Step 5：并行生成 过度1_2 + 过度2_2

```bash
S1_TR2_ID=$(pixverse create transition \
  --images "output/$CHAR_NAME/image/素材1_talk尾帧.png" "$CHAR_IMG" \
  --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

S2_TR2_ID=$(pixverse create transition \
  --images "output/$CHAR_NAME/image/素材2_talk尾帧.png" "$CHAR_IMG" \
  --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

for ID in $S1_TR2_ID $S2_TR2_ID; do pixverse task wait $ID --json; done

TMP=$(mktemp -d); pixverse asset download "$S1_TR2_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/素材1/过度2.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d); pixverse asset download "$S2_TR2_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/素材2/过度2.mp4"; rm -rf "$TMP"

cat > .pixverse_state.json << EOF
{ "phase": "videos_done", "character_name": "$CHAR_NAME", "video_type": "short" }
EOF
```

### Display Results (Short)

```
✅ [角色名] 的视频素材已生成完毕！

📁 output/[角色名]/
   ├── [角色名]_设定.txt
   ├── image/
   │   ├── character.png
   │   ├── 素材1_listen首帧.png / 素材1_listen尾帧.png / 素材1_talk尾帧.png
   │   └── 素材2_listen首帧.png / 素材2_listen尾帧.png / 素材2_talk尾帧.png
   └── videos/
       ├── 素材1/
       │   ├── listen.mp4 / talk.mp4
       │   ├── 过度1.mp4 / 过度2.mp4
       └── 素材2/
           ├── listen.mp4 / talk.mp4
           └── 过度1.mp4 / 过度2.mp4

请查看 8 个视频（2 套素材），有不满意的可以告诉我重新生成（每个视频最多重生 1 次）。
```

---

### Long Video Branch

```
├── 5～10 秒（含 10 秒）→ 生成 10 条（video1～video10.mp4）
└── 11～15 秒 → 生成 5 条（video1～video5.mp4）
```

无论用户选择何种时长，**始终额外生成 1 条 idel主视频**（10s，transition 首尾帧一致，可循环播放）。

Claude 读取 `output/$CHAR_NAME/${CHAR_NAME}_设定.txt`，**始终自动生成 10 条**动作描述 prompt（不展示给用户）。每条描述一个独立动作或情绪片段。

- **5～10 秒（N=10）**：全部使用 10 条 prompt
- **11～15 秒（N=5）**：从 10 条 prompt 中随机抽取 5 条使用

```bash
CHAR_IMG="output/$CHAR_NAME/image/character.png"

# 根据时长确定生成数量（≤10 秒生成 10 条，>10 秒生成 5 条）
if [ "$DURATION" -le 10 ]; then N=10; else N=5; fi

# 固定前缀
FIXED_PREFIX="保持人物形象一致性，保持场景不变，保持竖屏结构"

# Claude 始终生成 10 条动作描述，拼接固定前缀后存入数组
ALL_PROMPTS=(
  "${FIXED_PREFIX}，[动作描述1]"
  "${FIXED_PREFIX}，[动作描述2]"
  "${FIXED_PREFIX}，[动作描述3]"
  "${FIXED_PREFIX}，[动作描述4]"
  "${FIXED_PREFIX}，[动作描述5]"
  "${FIXED_PREFIX}，[动作描述6]"
  "${FIXED_PREFIX}，[动作描述7]"
  "${FIXED_PREFIX}，[动作描述8]"
  "${FIXED_PREFIX}，[动作描述9]"
  "${FIXED_PREFIX}，[动作描述10]"
)

# N=10 时使用全部；N=5 时随机抽取 5 条
if [ "$N" -eq 5 ]; then
  SELECTED_PROMPTS=($(python3 -c "
import random, sys
prompts = sys.argv[1:]
print('\n'.join(random.sample(prompts, 5)))
" "${ALL_PROMPTS[@]}"))
else
  SELECTED_PROMPTS=("${ALL_PROMPTS[@]}")
fi

# Claude 根据人设自动生成 idel主视频 prompt（不展示给用户）
# 要求：可循环播放的待机动作，与人物背景设定一致
IDLE_MAIN_PROMPT="${FIXED_PREFIX}，[根据人设生成的可循环待机动作描述]"

# 并行提交 N+1 个任务（含 idel主视频）
VIDEO_IDS=()
for i in "${!SELECTED_PROMPTS[@]}"; do
  VID_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
    --prompt "${SELECTED_PROMPTS[$i]}" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
  VIDEO_IDS+=("$VID_ID")
done

IDLE_MAIN_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$IDLE_MAIN_PROMPT" --quality 1080p --duration 10 --no-wait --json | jq -r '.video_id')

for ID in "${VIDEO_IDS[@]}" $IDLE_MAIN_ID; do pixverse task wait $ID --json; done

mkdir -p "output/$CHAR_NAME/videos"
for i in "${!VIDEO_IDS[@]}"; do
  VID_NUM=$((i + 1))
  TMP=$(mktemp -d)
  pixverse asset download "${VIDEO_IDS[$i]}" --dest "$TMP" --json
  mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/video${VID_NUM}.mp4"
  rm -rf "$TMP"
done

TMP=$(mktemp -d)
pixverse asset download "$IDLE_MAIN_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/idel主视频.mp4"
rm -rf "$TMP"
```

### Display Results (Long)

```
✅ [角色名] 的视频素材已生成完毕！

📁 output/[角色名]/
   ├── [角色名]_设定.txt
   ├── image/character.png
   └── videos/
       ├── idel主视频.mp4（10s 循环待机）
       └── video1.mp4 / video2.mp4 / … / videoN.mp4

请查看视频，有不满意的可以告诉我重新生成（每个视频最多重生 1 次）。
```

---

### Single Video Regeneration

```
├── 用户满意 → 完成
└── 用户指定重生（如 "idle2" / "video3"）
     ├── 未达上限（1次）→ 修改 prompt → 重新生成 → 下载覆盖
     └── 已达上限 → 提示无法继续重生
```

```bash
CHAR_IMG="output/$CHAR_NAME/image/character.png"
NEW_ID=$(pixverse create transition \
  --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "[调整后的 prompt]" \
  --quality 1080p --duration $DURATION --json | jq -r '.video_id')
TMP=$(mktemp -d)
pixverse asset download "$NEW_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/[文件名].mp4"
rm -rf "$TMP"
```

---

## Error Handling

| 退出码 | 含义 | 处理方式 |
|--------|------|---------|
| 2 | 超时 | 询问是否重试 |
| 3 | 认证过期 | 自动触发 `pixverse auth login`；重登成功后，若存在 `.pixverse_state.json` 则从断点继续，否则重新开始 |
| 4 | Credits 不足 | `pixverse account info --json`，提示充值 |
| 5 | 生成失败 | 建议调整描述重试 |
| 6 | 参数错误 | 检查命令参数重试 |

---

## Output Structure

**短视频：**
```
output/[角色名]/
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
output/[角色名]/
├── [角色名]_设定.txt
├── image/
│   └── character.png
└── videos/
    ├── idel主视频.mp4（10s，循环待机）
    └── video1.mp4 / video2.mp4 / … / videoN.mp4
```

---

## Wrap-up

```bash
rm -f .pixverse_state.json
```

```
这个角色的素材已全部完成 🎉
要继续生成下一个角色吗？
```
