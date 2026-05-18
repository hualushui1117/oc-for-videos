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
| `pixverse` CLI | 图像生成 + 视频生成（主通道） |
| `jq` | 解析 JSON 输出 |
| `ffmpeg` | 自动提取视频首尾帧 |
| LibTV Python scripts | 视频生成（备用通道，PixVerse 失败时自动切换） |

安装：
```bash
npm install -g pixverse   # 需要 Node.js >= 20
pixverse auth login       # OAuth 登录
brew install ffmpeg       # macOS；Linux: apt install ffmpeg

# LibTV：无需安装，脚本在 projects/libtv-skills-main/skills/libtv-skill/scripts/
# 需配置环境变量：
export LIBTV_ACCESS_KEY="your_access_key"
```

---

## Critical Rules

1. **每次 PixVerse 调用必须加 `--json`**
2. **图像规格**：9:16，1080p，prompt 直接用用户描述，无固定前缀
3. **视频使用 Transition 模式**：Talk/Listen/idle主视频首尾帧相同；过度1无尾帧（图生视频）；过度2首帧为前过度-尾帧图，尾帧为参考图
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
视频时长:        short: 固定（talk/listen 3s，过度 3s）
                 long:  agent 自动决定（5～10s）
视频重生次数:    short: { 过度1:0, talk1:0, talk2:0, listen1:0, listen2:0, 过度2:0 }（每项上限 1）
                 long:  { idle主视频:0, video1:0…videoN:0 }（每项上限 1）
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
├── 动作短视频 → 短视频分支（时长固定：listen/talk 3s，过度 3s，无需选择）
└── 剧情长视频 → 长视频分支（时长由 agent 自动决定，5～10s）
```
```bash
# 长视频分支：agent 根据角色设定复杂度自动选定时长（5～10s），无需询问用户
DURATION=[agent 自动决定的秒数，范围 5～10]
```

---

### Short Video Branch

系统自动执行，**时长固定**（talk/listen 3s，过度 3s）。共生成 6 个视频。

生成顺序：
```
Step 1: 生成 过度1（图生视频，3s，首帧=参考图，无尾帧，前过度 prompt）
Step 2: ffmpeg 提取 过度1 尾帧 → 前过度-尾帧图.png
Step 3: 并行生成 talk1 + talk2 + listen1 + listen2 + 过度2（5 个任务）
```

#### Step 1：生成 过度1

```bash
CHAR_IMG="output/$CHAR_NAME/image/character.png"
mkdir -p "output/$CHAR_NAME/videos" "output/$CHAR_NAME/image"

TRANS1_ID=$(pixverse create video \
  --image "$CHAR_IMG" \
  --prompt "$QIAN_GUODU_P" \
  --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

pixverse task wait $TRANS1_ID --json

TMP=$(mktemp -d)
pixverse asset download "$TRANS1_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/过度1.mp4"; rm -rf "$TMP"
```

> `$QIAN_GUODU_P`：从 `prompt.md` 前过度部分随机选取 1 条。

#### Step 2：ffmpeg 提取 过度1 尾帧

```bash
FRONT_FRAME="output/$CHAR_NAME/image/前过度-尾帧图.png"

ffmpeg -sseof -0.1 -i "output/$CHAR_NAME/videos/过度1.mp4" \
  -update 1 -vframes 1 "$FRONT_FRAME"
```

#### Step 3：并行生成 talk1 + talk2 + listen1 + listen2 + 过度2

```bash
TALK1_ID=$(pixverse create transition \
  --images "$FRONT_FRAME" "$FRONT_FRAME" \
  --prompt "$TALK_P1" --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

TALK2_ID=$(pixverse create transition \
  --images "$FRONT_FRAME" "$FRONT_FRAME" \
  --prompt "$TALK_P2" --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

LISTEN1_ID=$(pixverse create transition \
  --images "$FRONT_FRAME" "$FRONT_FRAME" \
  --prompt "$LISTEN_P1" --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

LISTEN2_ID=$(pixverse create transition \
  --images "$FRONT_FRAME" "$FRONT_FRAME" \
  --prompt "$LISTEN_P2" --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

# 过度2：前过度-尾帧图 → 参考图
TRANS2_ID=$(pixverse create transition \
  --images "$FRONT_FRAME" "$CHAR_IMG" \
  --prompt "$HOU_GUODU_P" --quality 1080p --duration 3 --no-wait --json | jq -r '.video_id')

# 写入断点
cat > .pixverse_state.json << EOF
{ "phase": "videos_submitted", "character_name": "$CHAR_NAME", "video_type": "short",
  "video_ids": { "talk1":"$TALK1_ID","talk2":"$TALK2_ID",
                 "listen1":"$LISTEN1_ID","listen2":"$LISTEN2_ID",
                 "trans2":"$TRANS2_ID" } }
EOF

for ID in $TALK1_ID $TALK2_ID $LISTEN1_ID $LISTEN2_ID $TRANS2_ID; do
  pixverse task wait $ID --json
done

TMP=$(mktemp -d); pixverse asset download "$TALK1_ID"   --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/talk1.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d); pixverse asset download "$TALK2_ID"   --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/talk2.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d); pixverse asset download "$LISTEN1_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/listen1.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d); pixverse asset download "$LISTEN2_ID" --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/listen2.mp4"; rm -rf "$TMP"

TMP=$(mktemp -d); pixverse asset download "$TRANS2_ID"  --dest "$TMP" --json
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/过度2.mp4"; rm -rf "$TMP"

cat > .pixverse_state.json << EOF
{ "phase": "videos_done", "character_name": "$CHAR_NAME", "video_type": "short" }
EOF
```

> `$TALK_P1` / `$TALK_P2`：从 `prompt.md` Talk 部分随机选取 2 条不同变体。  
> `$LISTEN_P1` / `$LISTEN_P2`：从 `prompt.md` Listen 部分随机选取 2 条不同变体。  
> `$HOU_GUODU_P`：从 `prompt.md` 后过度部分选取 1 条。

### Display Results (Short)

```
✅ [角色名] 的视频素材已生成完毕！

📁 output/[角色名]/
   ├── [角色名]_设定.txt
   ├── image/
   │   ├── character.png
   │   └── 前过度-尾帧图.png
   └── videos/
       ├── 过度1.mp4（3s）
       ├── talk1.mp4 / talk2.mp4（3s）
       ├── listen1.mp4 / listen2.mp4（3s）
       └── 过度2.mp4（3s）

请查看 6 个视频，有不满意的可以告诉我重新生成（每个视频最多重生 1 次）。
```

---

### Long Video Branch

固定生成 10 条 story 视频（video1～video10.mp4），时长由 agent 根据角色设定复杂度自动决定（5～10s）。

**始终额外生成 1 条 idle主视频**（10s，transition 首尾帧一致，可循环播放）。

**生成 prompt 前，先询问用户：**
```
你是否希望这个角色有哪些特别的状态或动作？
（例如：发呆、扭头、挥手……有的话请描述，没有直接跳过即可）
```
- 用户提供描述 → 将其融入 10 条动作描述中（固定前缀不变，只调整动作内容部分）
- 用户跳过 → 完全根据人物背景设定自动生成

Claude 读取 `output/$CHAR_NAME/${CHAR_NAME}_设定.txt`，**自动生成 10 条**动作描述 prompt（不展示给用户）。每条描述一个独立动作或情绪片段。同时根据角色设定复杂度自动选定 `$DURATION`（5～10s 之间的整数）。

```bash
CHAR_IMG="output/$CHAR_NAME/image/character.png"

# 固定前缀
FIXED_PREFIX="保持人物形象一致性，保持场景不变，保持竖屏结构"

# Claude 生成 10 条动作描述，并自动决定 DURATION（5～10s）
DURATION=[agent 自动决定]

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

# Claude 根据人设自动生成 idle主视频 prompt（不展示给用户）
# 要求：可循环播放的待机动作，与人物背景设定一致
IDLE_MAIN_PROMPT="${FIXED_PREFIX}，[根据人设生成的可循环待机动作描述]"

# 并行提交 11 个任务（10 条 story + idle主视频）
VIDEO_IDS=()
for i in "${!ALL_PROMPTS[@]}"; do
  VID_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
    --prompt "${ALL_PROMPTS[$i]}" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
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
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/idle主视频.mp4"
rm -rf "$TMP"
```

### Display Results (Long)

```
✅ [角色名] 的视频素材已生成完毕！

📁 output/[角色名]/
   ├── [角色名]_设定.txt
   ├── image/character.png
   └── videos/
       ├── idle主视频.mp4（10s 循环待机）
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
| 5 | 生成失败 | **自动切换 LibTV 备用通道**重新生成该视频（见 LibTV Fallback 章节） |
| 6 | 参数错误 | 检查命令参数重试 |

---

## LibTV Fallback

当 PixVerse 某个视频任务退出码为 5 时，自动用 LibTV 补生成，下载到相同路径。

LibTV 脚本路径：`projects/libtv-skills-main/skills/libtv-skill/scripts/`

### Fallback 流程

```bash
LIBTV_SCRIPTS="projects/libtv-skills-main/skills/libtv-skill/scripts"

# Step 1：上传参考图（或前过度-尾帧图），获取 OSS URL
UPLOAD_RESULT=$(python3 "$LIBTV_SCRIPTS/upload_file.py" "$CHAR_IMG")
IMG_URL=$(echo "$UPLOAD_RESULT" | python3 -c "import sys,json; print(json.load(sys.stdin)['url'])")

# Step 2：创建 session，将 prompt + 图片 URL 一起发送
SESSION_RESULT=$(python3 "$LIBTV_SCRIPTS/create_session.py" \
  "请生成一段视频，角色参考图：$IMG_URL，要求：[原始 prompt]，时长约 [DURATION] 秒，保持竖屏构图")
SESSION_ID=$(echo "$SESSION_RESULT" | python3 -c "import sys,json; print(json.load(sys.stdin)['sessionId'])")

# Step 3：轮询直到完成（每 8 秒查一次）
while true; do
  sleep 8
  QUERY=$(python3 "$LIBTV_SCRIPTS/query_session.py" "$SESSION_ID")
  STATUS=$(echo "$QUERY" | python3 -c "
import sys, json
msgs = json.load(sys.stdin).get('messages', [])
assistant_msgs = [m for m in msgs if m.get('role') == 'assistant' and m.get('content')]
print('done' if assistant_msgs else 'pending')
")
  [ "$STATUS" = "done" ] && break
done

# Step 4：下载到与 PixVerse 相同的目标路径
TMP=$(mktemp -d)
python3 "$LIBTV_SCRIPTS/download_results.py" "$SESSION_ID" --output-dir "$TMP"
mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/[目标文件名].mp4"
rm -rf "$TMP"
```

> - Transition 模式（首尾帧相同）：上传参考图，prompt 中说明"首尾帧一致，角色做出[动作]后回到原始姿态"  
> - 过度1（图生视频）：上传参考图，prompt 描述角色动作方向，无首尾帧约束  
> - LibTV 不支持精确时长控制，prompt 中写"约 Xs"作为参考  
> - 若 `LIBTV_ACCESS_KEY` 未设置，跳过 fallback，提示用户手动配置

---

## Output Structure

**短视频：**
```
output/[角色名]/
├── [角色名]_设定.txt
├── image/
│   ├── character.png
│   └── 前过度-尾帧图.png
└── videos/
    ├── 过度1.mp4（3s）
    ├── talk1.mp4 / talk2.mp4（3s）
    ├── listen1.mp4 / listen2.mp4（3s）
    └── 过度2.mp4（3s）
```

**长视频：**
```
output/[角色名]/
├── [角色名]_设定.txt
├── image/
│   └── character.png
└── videos/
    ├── idle主视频.mp4（10s，循环待机）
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
