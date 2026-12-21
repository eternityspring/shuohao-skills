# H3 视频提示词 · 全能参考格式（默认）

方法论学自 MiniMax 官方仓库 `MiniMax-AI/MiniMax-H3` 的 `skills/h3-prompt-writing/references/ref-en.txt`（全参考模式，Ref2VA），**内化成本 skill 自带文档，不依赖任何外部 skill**。下面是转述和本 skill 的约定，示例都取自本 skill 的《渡口》样例。写每段的 `h3Prompt` 默认照这份做，结构部分有质量门逐字对账。

**正文内容怎么写（一个运镜、动作要做得完、台词逐字、声音分层）见 `shot-writing.md`，本文只讲全能参考格式特有的语法和字段。** 另一种格式（多图对齐，要先出分镜图）见 `h3-prompt.md`。

## 什么时候使用这种格式

- **默认使用它。** 每段只挂设定图（场景、人物、道具），不需要先出分镜图。
- 它面向 H3 开源模型（本地 ComfyUI 等）。官方说明：H3-Context-IR 把复杂输入整理成这种中间表示，H3-Base 照它生成；不接 Context-IR 的话，官方建议照提示词指南自己写。本 skill 就是后一种。
- 已经出了每切的分镜图、想把每一格的构图钉死时，改用多图对齐格式（`h3-prompt.md`）。**同一份 storyboard 只能选一种**，混用 validate 会拦。

## 附件：挂哪几张图、按什么顺序

由程序推导，不用手写：

1. 这一段所在场次的**场景设定图**
2. 画内**人物**的设定图，按在本段第一次出场的顺序（画外音 `VO` 不挂图）
3. 画内**道具**的设定图，按第一次出场的顺序

第 N 张就是 `<Picture N>`，对应 `<Subject N>`。`export` 按这个顺序把 `<名字>-sheet.png` 拷成 `<段号>/ref-<N>.png`，`prompt.md` 头部写明对照；报告的 H3 页签上方也列出同样的对照。Seedance 参考图路径使用同一个顺序。

- **官方上限 9 张。** 超过了门会拦：拆段，或者删减这一段的 `cut.props`。程序不会静默裁剪——提示词里的标签和附件必须一一对应。
- 设定图按名字找，`export` 要给 `--outline` 和 `--art`，否则只能按编号找（`C01-sheet.png`）。

## 语言

- **六段全英文。** 只有 `<d>` 里的台词和歌词、画面里真实可见的文字保留原文。
- 没有中文版：`promptLang` 必须是 `en`（默认就是）。
- **禁角色名**，主体定义里同样使用通用身份。

## 结构（六段，顺序固定，字段名各占一行开头）

```text
subject_definitions:
<Subject 1> is the old wooden ferry pier in <Picture 1>, reaching into dense white fog, with wet dark planks, …
<Subject 2> is the slender nineteen-year-old young woman in <Picture 2>, with centre-parted black hair in two long braids, …
…

summary:
[reference generation] A foggy cold open at <Subject 1>: <Subject 2> runs along the riverbank clutching <Subject 5>, …

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 2], [Shot 3], [Shot 4]): fully_preserved - the wet dark planks, … are retained.
<Subject 3> (appears in [Shot 2], [Shot 3]): fully_preserved - the ferryman's hunched build, … are retained.
…

detailed_description:
[Shot 1] A medium tracking shot follows <Subject 2>, the slender young woman with two long braids …, as she runs …
[Shot 2] At 00:03.000, the shot cuts to an extreme wide static shot as the wet dark planks of <Subject 1> emerge …

overall_soundscape:
Rapid running footsteps splash along a wet riverside path, …

non_diegetic_music:
Sustained low strings at a very slow tempo, barely above silence.
```

### subject_definitions

- 一个主体一行：`<Subject N> is <通用身份> in <Picture N>, <要照着保留的外观特征>`。
- **场景和道具同样定义成 Subject。** 官方的规矩：只用来定义人物、场景、服装、画风的图，不单列 `<Picture N>` 条目，而是在对应的 Subject 定义里注明来源。正文里只使用 `<Subject N>`。
- 特征从上游摘录：角色卡 `cast.json` 的 `image.prompt`、场景卡与道具卡 `art.json` 的 `image.prompt`，都是英文，摘录成一句——人物写脸、发型、服装、手持物；场景写结构、材质、标志物；道具写材质和辨识特征。
- 只定义本段要挂图的主体。画外说话人、没挂图的东西不进这里。

### summary

- 一小段英文，以 `[reference generation]` 开头——只挂设定图时，官方任务类型就是这一个。挂分镜图当帧锚才会多出 `keyframe completion`，本 skill 暂不支持混挂。
- 概括主体和镜头流程，**只使用上面定义过的标签**，不引入新标签。

### retention_analysis

- 每个主体一行，固定行式：`<Subject N> (appears in [Shot a], [Shot b]): <标记> - <保留了什么>`。
- **出场镜头由分镜推导**：人物看 `cut.characters`，道具看 `cut.props`，场景每一镜都在。validate 逐字对账——切镜改了，这里必须一起改。
- 标记四选一：`fully_preserved`（完全保留）、`partially_preserved`（部分保留）、`attribute_transfer`（特征转到另一个主体上）、`weak_reference`（只保留大致的风格或氛围）。设定图是来锁身份的，一般都是 `fully_preserved`。
- 这一段不写 `(Sx)`。

### detailed_description

- **画风开场句不手写。** 官方要求在 `[Shot 1]` 之前使用一两句英文写画风（`The target video uses …`）。本仓库的规矩是画风由调用方统一附加，所以 `detailed_description:` 下一行直接是 `[Shot 1]`；`export --style <文件>` 把画风句插到这个位置。手写了门会拦。
- 镜头标记与多图对齐相同：`[Shot 1]` 不带时刻，之后是 `[Shot N] At MM:SS.mmm,`，等于前面分镜秒数的累计。**每个镜头独立一行。**
- 每一镜写清：构图与景别、主体的外观和在画面里的位置、环境与光线、动作和状态变化、运镜、此刻的声音。不要写成剧情梗概，也不要写成「参考了哪张图」的清单。构图量化字段（`lens`、`cameraPosition`、`composition`、`eyeline`、`focus`）和段级 `blocking` 是现成的素材，翻译成英文写进去。官方给的常见长度是 350–500 词；台词密的段以装下完整台词为先。
- **主体第一次清楚出场时**，在标签后面写出它的特征、位置、此刻的动作：`<Subject 2>, the slender young woman with two long braids and a navy-blue student tunic, runs …`。之后的镜头继续使用同一个标签，不再重新定义。
- **这一切画内有谁，它的 `[Shot k]` 段落里就要出现谁的标签**（`cut.characters` 与 `cut.props`，门逐切查）。不在这一切画内的主体，除了画外说话，不要写进这一切。场景标签至少出现一次。
- 运镜词规则同 `h3-prompt.md`：官方英文词（static shot、push in、tracking shot……），写进自己那一行。

### 说话人与台词

- 台词逐字进 `<d>[Chinese] …</d>`，一个标点都不许动（门逐字查）。
- **说话人是本段主体（挂了设定图）**：写成 `<Subject N> (Sx)`，门会查这一切的段落里有没有这个写法。人在画外但仍是本段主体时，保持同样写法并注明 off-screen。
- **说话人不是本段主体**（画外音 `VO`、本段没挂图的人）：写一个稳定的声音描述加 `(Sx)`，例如 `a cold young female voice (S1)`。
- `(Sx)` 按本段实际发声的先后编号，全段稳定；第一次出现给音色锚点（年龄段、音色、语速、语气）。
- 画外音沿用官方句式：`says in an off-screen voiceover … while their lips remain completely closed`。

### overall_soundscape / non_diegetic_music

规则同 `h3-prompt.md`：声景写环境声和动作声，不复述台词；配乐写配器、速度和变化，没有就写 `N/A`。字段名单独一行，内容写在下一行。

## validate 逐字对账的部分

1. 六个字段名齐全、各占一行开头、顺序固定
2. `summary` 以 `[reference generation]` 开头
3. 每个主体都有定义行 `<Subject N> is …`，注明来源 `<Picture N>`；编号与附件顺序一致；没有超出附件数的标签，没有 `<Video N>` / `<Audio N>`
4. `retention_analysis` 每行的开头 `<Subject N> (appears in …):` 由分镜推导、逐字对账；标记在四个枚举里；不写 `(Sx)`
5. `detailed_description` 直接从 `[Shot 1]` 开始；切点时刻逐个对；每一切画内主体的标签出现在自己的段落里
6. 一段的附件不超过 9 张
7. 台词逐字进 `<d>`；挂了设定图的说话人写成 `<Subject N> (Sx)`
8. `<d>` 之外全英文；禁角色名；运镜词在自己的段落里

主体相关的几条要知道这一段在哪一场，所以需要 `--script`（validate 本来就要求给）。

## 没有实测过的地方

- **多视图设定图**（一张图里排着正面、侧面、背面）会不会被认成好几个人，官方文档没说；Seedance 的官方指南明确警告过这个问题。生成结果里出现重复人物时，换成单视图的正面全身图。
- 托管服务（不是本地 ComfyUI）收到六段结构后会不会再改写一遍，未知。
