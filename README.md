# 纪录片真实感视频提示词撰写 Skill

专注于撰写与迭代**超写实观察式 35mm 纪录片/独立电影风格**的 AI 视频生成提示词（适用于 Muse / Muse Video 2、Seedance、Sora、Veo、可灵、Runway 等视频模型），不绑定任何特定平台的视频生成工具。

A dedicated prompt-writing skill for crafting ultra-realistic 35mm observational documentary video prompts: pure-positive single-box output (with optional dual-box negative prompt), deliberate low-key underexposure against AI front fill-light, anti-AI-template bone structure with fine pores & restrained natural skin imperfections, physically real cinema editorial cuts, strictly no-dialogue ambient audio, visual/presence contrast, one-by-one sequential interactions, and multi-clip series continuity.

## 核心能力

- **单框纯正向默认输出 + 彻底杜绝粉红大象**：单段 10s 提示词控制在 **150–320 词**左右的简洁短句；针对 Muse / Sora / Veo / Seedance 等**无独立负面框的单框视频模型，默认完全不输出 `Negative Prompt:` 块**（避免单框把 `plastic skin / beauty filter / HDR` 正向读进去导致塑料美颜反噬！仅在用户明确使用双框工具时附精简纯静态负面词）；正负面**绝对禁止**出现 `turning around / reversing direction / U-turn / stepping back` 等动作词，方向与风景稳定完全靠纯正向轨迹稳锁
- **四段式纯正向默认结构（双框可选第五段负面词）**：前提与身份设定 → 0–10s 分镜时间轴 → 摄影、欠曝曝光与 35mm 胶片色彩 → 声音设计（默认绝对无对白） → （仅双框按需附）精简静态负面提示词
- **破“AI 清冷模板脸” + 细致毛孔与克制自然皮肤瑕疵（严禁脏污/冻伤特效妆）**：显式锚定普通无光环路人骨相（`ordinary, unglamorous / plain everyday features`）、无修素颜哑光肤质、清晰可见的细致毛孔与**克制真实的自然皮肤瑕疵**（淡淡陈旧痘印、细小原生痣或淡雀斑、自然肤色不均、眼下微影与鼻尖冷红）；同时**严禁堆砌 `gritty / wind-chapped / heavy frost on eyelashes / dry cracked lips`** 等极端词，防止新版模型画成灰泥斑、假白霜睫毛的末日游戏 CG 特效妆
- **35mm 独立电影锚点 + 强压欠曝暗部（专治新版 Muse/Veo/Grok 自动正面补光与暗部抬灰）**：默认使用 `East Asian indie film / 35mm film stock / natural lens softness / fine organic 35mm film grain`，**禁用易触发商业壁纸或 PS5 CG 的 `4K / National Geographic / expedition camera / backlit crystals`**；通过 **`Deliberately underexposed low-key overcast daylight` + `half in deep natural shadow` + `rich crushed black shadows`** 强行按死 AI 自动给人脸打暖白正面柔光箱补光的通病；材质优先选用**厚重哑光吸光织物**（粗毛呢、哑光棉感羽绒、粗针织毛线），避开易出橡胶塑料反光的湿滑硬壳冲锋衣
- **实拍物理镜头法则（85mm 浅景深特写 + 实拍硬切取代超物理倒飞拉远）**：人物表情特写优先采用 **85mm 贴脸浅景深光学虚化**（避免暴露中景程序贴图）；行进跟拍默认采用 **45° 前侧机位（front-three-quarter side tracking）**；当单段 10s 需要同时呈现**贴脸特写与大雪山/山谷全景**时，使用 **`Clean editorial film cut to a wide static 35mm landscape shot`** 实拍双镜头硬切（或拆两段 10s），严禁写“3 秒从贴脸特写倒飞拉成高空全景”这种逼迫模型切进 CG/无人机特效模式的超物理运镜
- **人物唯一性锁（防分身/同桌复制）**：单人场景显式声明房间总人数与空桌空椅状态（主角起身离开后显式注明原座位保持空置），多人场景强制区分配角年龄、发型与衣着颜色，负面词兜底排除主角分身与同脸复制
- **真实手写与落笔出字因果锁**：黑板/笔记本写字场景强制锁定落笔前区域完全空白、笔迹严格跟随笔尖实时显现（禁止字先于笔出现或描摹预设文字），并明确要求略带潦草、粗细不均、微倾斜的真实手写体而非印刷体
- **真实枪械抛壳、重武器与战术光学物理**：单发步枪/手枪锁死单颗空弹壳仅从机匣右侧（2–4 点钟方向）抛出、弹头不可见不吐整弹壳；重武器/直升机加特林改用真实封闭收壳袋（正向禁用“弹壳流”防满屏乱落）、显式写出双手摆枪追踪与 1:1 枪口落点共线（配合微弱 1/5 曳光锚定）、强化强噪环境下的前景清晰枪声混音分层；夜视采用真实白磷光学质感而非廉价绿屏
- **绝对无对白环境音（默认硬规则）**：全程无对话、无旁白、无歌声、无煽情 BGM，只列具体真实的现场环境音
- **强反差结构工程**：
  - *日常 vs 震撼*（如普通卧室开门见太空地球与卫星：前半段彻底平淡，零提前剧透）
  - *普通人 vs 巨星气场*（如明亮实用灯光后台平常松弛走路，跨过黑色幕布瞬间切换挺拔自信状态）
- **迎面逐个致意规则（《切尔诺贝利》式沉静送行）**：主角持续直线前行，前方沿路迎面而来的工作人员强制「一次一人、从前景迎面进入→安静庄重鼓掌或沉稳有力拍肩→擦肩退入身后背景留白再现下一位」，杜绝一拥而上、身后窜出或商业式浮夸击掌
- **严格 10s 单段与多段 10s 自动拆分衔接**：单条提示词严格限定为 10 秒（不生成其他秒数）；内容超出 10 秒时自动拆分为多段 10s 连续提示词，锁定人物身份、发型、妆容、服装与场馆，设计跨段衔接帧并附连续性对照表
- **参考图场景转译**：只提取空间规模、多层看台、灯光与人群氛围，不照搬参考图的人物、服装、动作与文字标志
- **配套衍生模式**：支持日常切片选题策划、中英互译、局部定点修改以及抖音等短视频配套文案

## 覆盖典型题材

1. **自然户外 35mm 独立纪实片**（冷阴天雪山攀登、哑光厚棉服、干净素颜毛孔与微瑕特写、实拍硬切大远景山脊）
2. **站台/城市冷调日常生活切片**（35mm 低照度欠曝站台特写、城市通勤、雨天便利店、深夜回家、厨房做饭等无剧本观察式系列）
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
