# 纪录片真实感 Skill

超写实纪录片风格视频提示词 skill：分镜时间轴、无对白环境音、系列连续性（同一个人、衣服不变）、一对一后台互动。

A skill for writing ultra-realistic documentary-style video prompts: timed scenes, no-dialogue ambient audio, series continuity (same person, outfit unchanged), and one-by-one backstage interactions.

## 安装

把整个仓库复制到 Muse 的 custom skills 目录：

```bash
cp -r 纪录片真实感skill ~/workspace/custom-skills/documentary-video-prompts
```

也可以直接用这个名字的文件夹。装好后，在对话里提到纪录片视频提示词时，Muse 会自动按这个 skill 的写法生成。

## 写法要点

- 五段式结构：前提、分镜时间轴（0–2 秒、2–8 秒、8–10 秒）、摄影、音频、负面提示词
- 超写实纪录片质感：可见毛孔、细小面部绒毛、自然微表情，不用美颜、不磨皮、不夸张表演
- 全程无对白：无对话、无旁白、无歌声、无背景音乐，只留脚步声、环境声、观众声等真实环境音
- 系列连续性：默认一直是同一个人（相同面容、发型、妆容、服装、体型），服装全程不变，除非特别说明换人
- 互动规则：一次只来一个人，每次互动完全结束再来下一个，不围堵、不群触
- 参考图只参考舞台类型（圆顶体育场、长条形主舞台、多层看台、应援灯海），不参考人物、服装、舞蹈动作和文字标志

## 适用场景

- 韩国 K-pop 演唱会后台纪录片
- 体育场演出、演唱会入场
- 第一人称城市夜景、直升机航拍等超写实纪录片风格视频

## 文件

- `SKILL.md`：skill 正文
- `skill.yaml`：skill 描述信息
