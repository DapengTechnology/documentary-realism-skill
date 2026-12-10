# 纪录片真实感视频提示词撰写 Skill

专注于撰写与迭代**超写实观察式纪录片风格**的 AI 视频生成提示词（适用于 Seedance、Sora、Veo、可灵、Runway 等视频模型），不绑定任何特定平台的视频生成工具。

A dedicated prompt-writing skill for crafting ultra-realistic observational documentary video prompts: five-part structure, microscopic skin/pore realism, strictly no-dialogue ambient audio, visual/presence contrast, one-by-one sequential interactions, and multi-clip series continuity.

## 核心能力

- **标准五段式结构**：前提与身份设定 → 分镜/秒级时间轴 → 摄影与视觉风格 → 声音设计（默认绝对无对白） → 负面提示词
- **毛孔级真实清透肤质**：保留细腻可见毛孔、细小面部绒毛、自然肤色层次、眼下纹理与微表情，同时保持自然清透健康肌肤，避免过多痤疮痘痘、粗糙斑驳与 AI 塑料磨皮肌
- **绝对无对白环境音（默认硬规则）**：全程无对话、无旁白、无歌声、无煽情 BGM，只列具体真实的现场环境音
- **强反差结构工程**：
  - *日常 vs 震撼*（如普通卧室开门见太空地球与卫星：前半段彻底平淡，零提前剧透）
  - *普通人 vs 巨星气场*（如后台平常松弛走路，跨过黑色幕布瞬间切换挺拔自信状态）
- **逐个顺序互动规则**：走动中多人互动（如后台拍肩、击掌鼓励）强制「一次一人、完全离开再出现下一位」，避免一拥而上或围堵
- **多段 10s/15s 拆分与无缝衔接**：锁定人物身份、发型、妆容、服装与场馆，设计跨段衔接帧并附连续性对照表
- **参考图场景转译**：只提取空间规模、多层看台、灯光与人群氛围，不照搬参考图的人物、服装、动作与文字标志
- **配套衍生模式**：支持日常切片选题策划、中英互译、局部定点修改以及抖音等短视频配套文案

## 覆盖典型题材

1. **自然户外纪录片**（BBC《地球脉动》/ 国家地理风格：雪山攀登、冷红肤质、微表情特写与回眸）
2. **日常生活切片**（城市通勤、雨天便利店、深夜回家、厨房做饭等无剧本观察式系列）
3. **日常反差科幻纪录片**（普通生活空间突然衔接宏大奇观）
4. **演唱会后台与登台纪录片**（后台逐个拍肩鼓励 → 穿过幕布进入 360° 多层荧光棒体育场 → 演出后化妆间镜前留白）

## 文件结构

```text
documentary-video-prompts/
├── SKILL.md                              # 核心提示词撰写规范与工作流
├── references/
│   └── modules-and-templates.md          # 可复用英文控制模块、负面词库与四大题材模板
├── skill.yaml                            # 兼容元信息
└── README.md                             # 说明文档
```

## 安装

将整个目录放到你的全局 skills 目录（以 Antigravity 为例）：

```bash
~/.gemini/config/skills/documentary-video-prompts/
```

安装后，在对话中提出「写一条纪录片质感视频提示词」「强化毛孔真实感」「拆成两个 10 秒」「给几个日常纪录片选题」等需求时即可自动触发。
