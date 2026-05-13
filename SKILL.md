---
name: pixverse-character-animation-generator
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

安装：
```bash
npm install -g pixverse   # 需要 Node.js >= 20
pixverse auth login       # OAuth 登录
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
视频时长:        [用户选择的秒数]
视频重生次数:    short: { idle1:0…listen3:0 }（每项上限 1）
                 long:  { video1:0…videoN:0 }（每项上限 1）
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
├── 动作短视频（1～5 秒）→ 询问时长 → 短视频分支
└── 剧情长视频（5～15 秒）→ 询问时长 → 长视频分支
```
```bash
DURATION=[用户选择的秒数]
```

---

### Short Video Branch

系统自动执行。读取 `prompt.md` 获取各状态 3 条变体。

```bash
CHAR_IMG="output/$CHAR_NAME/image/character.png"

# 并行提交 12 个任务
IDLE1_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$IDLE_P1" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
IDLE2_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$IDLE_P2" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
IDLE3_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$IDLE_P3" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
TALK1_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$TALK_P1" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
TALK2_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$TALK_P2" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
TALK3_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$TALK_P3" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
THINK1_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$THINK_P1" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
THINK2_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$THINK_P2" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
THINK3_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$THINK_P3" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
LISTEN1_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$LISTEN_P1" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
LISTEN2_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$LISTEN_P2" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
LISTEN3_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
  --prompt "$LISTEN_P3" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')

# 写入断点
cat > .pixverse_state.json << EOF
{ "phase": "videos_submitted", "character_name": "$CHAR_NAME",
  "video_type": "short", "duration": $DURATION,
  "video_ids": { "idle1":"$IDLE1_ID","idle2":"$IDLE2_ID","idle3":"$IDLE3_ID",
    "talk1":"$TALK1_ID","talk2":"$TALK2_ID","talk3":"$TALK3_ID",
    "think1":"$THINK1_ID","think2":"$THINK2_ID","think3":"$THINK3_ID",
    "listen1":"$LISTEN1_ID","listen2":"$LISTEN2_ID","listen3":"$LISTEN3_ID" } }
EOF

# 统一等待
for ID in $IDLE1_ID $IDLE2_ID $IDLE3_ID $TALK1_ID $TALK2_ID $TALK3_ID \
          $THINK1_ID $THINK2_ID $THINK3_ID $LISTEN1_ID $LISTEN2_ID $LISTEN3_ID; do
  pixverse task wait $ID --json
done

# 下载重命名
mkdir -p "output/$CHAR_NAME/videos"
for PAIR in \
  "$IDLE1_ID:idle1" "$IDLE2_ID:idle2" "$IDLE3_ID:idle3" \
  "$TALK1_ID:talk1" "$TALK2_ID:talk2" "$TALK3_ID:talk3" \
  "$THINK1_ID:think1" "$THINK2_ID:think2" "$THINK3_ID:think3" \
  "$LISTEN1_ID:listen1" "$LISTEN2_ID:listen2" "$LISTEN3_ID:listen3"; do
  VID_ID="${PAIR%%:*}"; VID_NAME="${PAIR##*:}"
  TMP=$(mktemp -d)
  pixverse asset download "$VID_ID" --dest "$TMP" --json
  mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/${VID_NAME}.mp4"
  rm -rf "$TMP"
done

cat > .pixverse_state.json << EOF
{ "phase": "videos_done", "character_name": "$CHAR_NAME", "video_type": "short" }
EOF
```

### Display Results (Short)

```
✅ [角色名] 的视频素材已生成完毕！

📁 output/[角色名]/
   ├── [角色名]_设定.txt
   ├── image/character.png
   └── videos/
       ├── idle1.mp4 / idle2.mp4 / idle3.mp4
       ├── talk1.mp4 / talk2.mp4 / talk3.mp4
       ├── think1.mp4 / think2.mp4 / think3.mp4
       └── listen1.mp4 / listen2.mp4 / listen3.mp4

请查看 12 个视频，有不满意的可以告诉我重新生成（每个视频最多重生 1 次）。
```

---

### Long Video Branch

```
├── 5～10 秒（含 10 秒）→ 生成 10 条（video1～video10.mp4）
└── 11～15 秒 → 生成 5 条（video1～video5.mp4）
```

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

# 并行提交 N 个任务
VIDEO_IDS=()
for i in "${!SELECTED_PROMPTS[@]}"; do
  VID_ID=$(pixverse create transition --images "$CHAR_IMG" "$CHAR_IMG" \
    --prompt "${SELECTED_PROMPTS[$i]}" --quality 1080p --duration $DURATION --no-wait --json | jq -r '.video_id')
  VIDEO_IDS+=("$VID_ID")
done

for ID in "${VIDEO_IDS[@]}"; do pixverse task wait $ID --json; done

mkdir -p "output/$CHAR_NAME/videos"
for i in "${!VIDEO_IDS[@]}"; do
  VID_NUM=$((i + 1))
  TMP=$(mktemp -d)
  pixverse asset download "${VIDEO_IDS[$i]}" --dest "$TMP" --json
  mv "$TMP"/*.mp4 "output/$CHAR_NAME/videos/video${VID_NUM}.mp4"
  rm -rf "$TMP"
done
```

### Display Results (Long)

```
✅ [角色名] 的视频素材已生成完毕！

📁 output/[角色名]/
   ├── [角色名]_设定.txt
   ├── image/character.png
   └── videos/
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
| 3 | 认证过期 | 提示 `pixverse auth login` |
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
│   └── character.png
└── videos/
    ├── idle1.mp4 / idle2.mp4 / idle3.mp4
    ├── talk1.mp4 / talk2.mp4 / talk3.mp4
    ├── think1.mp4 / think2.mp4 / think3.mp4
    └── listen1.mp4 / listen2.mp4 / listen3.mp4
```

**长视频：**
```
output/[角色名]/
├── [角色名]_设定.txt
├── image/
│   └── character.png
└── videos/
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
