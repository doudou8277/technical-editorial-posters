---
name: technical-editorial-posters
description: >
  Use when generating documentation posters, IA wireframes, information-architecture
  diagrams, inspiration or source maps, before/after anti-AI UI comparisons,
  motion-contract or design-token diagrams, surface moodboards, visual contracts
  for agents, or planning-doc illustrations for desktop productivity apps,
  agent/IDE shells, or local-first tools. Use whenever the user wants 技术编辑风,
  单色说明书海报, 信息架构线框图, 灵感来源图, 去AI味对照图, 动效合同图, 视觉合同,
  or artwork that should read as a macOS tool spec—not marketing, mascot, 3D,
  landing page, App Store screenshot, or pixel-perfect mockup. Use for
  GenerateImage, Seedream, Flux, or any reference-image poster workflow of this
  kind, even if the user does not name this skill.
license: MIT
compatibility: >
  Any image generator that accepts text prompts and optional reference images
  (Cursor GenerateImage, Seedream, Flux, Midjourney). This skill governs visual
  contracts and pass protocol, not a specific API.
metadata:
  author: doudou8277
  version: "1.0.0"
  category: design/image-generation
---

# 技术编辑风生图

文档级单色技术编辑海报。生图只锁构图与气质；终稿文字后处理。换产品时只换 intake，不换本协议。

未采集 intake 之前不要生图。读完本节后，按海报类型打开对应 reference。

## 推荐使用范围与场景

**适合的产品：** 桌面生产力、Agent / IDE 壳层、本地优先工具、文档型控制台。界面是「窗口 + 侧栏 + 面板」，需要看起来像说明书，而不是营销站。

**适合的任务：**

| 场景 | 选哪种海报 |
|---|---|
| 方案评审、对齐「东西放哪」 | `ia-shell` |
| 收口灵感来源、禁止项、原则 | `inspiration-map` |
| 去 AI 味、新旧原则对照 | `before-after` |
| 时长 / 缓动 / 位移写成合同 | `motion-contract` |
| 材质、线宽、灰阶、圆角 | `surface-moodboard` |
| 给 Agent 看的视觉合同 | 上表里最贴那个问题的一种 |

**适合的阶段：** 规划与对齐。构图先于像素，允许生图错字。

**不要用：** 像素级还原、用户测试高保真、App Store 截图、品牌主视觉、落地页、吉祥物、3D、消费品牌花哨视觉、信息流/电商大促/游戏宣传、需要精确中文排版的终稿。

**可迁移前提：** 产品是工具不是角色；图要能被工程师当合同读。调用方提供名词表、分区、语言、那一张图要回答的唯一问题。本 skill 不内置任何产品的专有用词。

## 执行顺序

1. 采集 intake。缺「一图一问」或名词表就问，不要用本仓库示例名词顶替。模板：[references/intake-template.md](references/intake-template.md)
2. 选一种海报。五种变体：[references/poster-types.md](references/poster-types.md)
3. 按 [references/pass-protocol.md](references/pass-protocol.md) 跑 Pass 1 → 2，中心若仍是隐喻再跑 Pass 3。
4. 英文 prompt 用 [references/prompt-skeleton.md](references/prompt-skeleton.md) 填空。UI 标签语言跟 intake，不要混。
5. 结构对了再后处理贴字。对照 [references/qa-checklist.md](references/qa-checklist.md)。

风格样本只看气质，禁止把图上的产品名、按钮文案写进 prompt：[assets/examples](assets/examples)

## 风格合同

- 底：白 / 浅灰。线：近黑 hairline。面：最多两档灰。圆角 8–12px。线性 outline 图标。
- **颜色立法：** 默认单色。强调色只用于流向箭头或焦点环，禁止用于 chrome、侧栏、卡片、标题。
- **虚实立法：** 虚线 = 默认关闭 / 非占位栏。阴影只给浮层（命令面板、弹出菜单），不给窗口和卡片。
- **一张图一个问题。** IA 管归属，地图管来源，禁止两张图抢同一叙事。
- 标注习惯：上 = 尺寸，左 = 结构，右 = 行为。
- **禁止：** 紫、霓虹、glow、玻璃拟态、3D、真人、emoji、吉祥物、贝壳/珍珠/诗意隐喻、营销 bento、标题栏常驻搜索框、Inter 展示字体、lorem ipsum。

命令面板是居中浮层，不是标题栏搜索框——除非 intake 明确写了另一种搜索。

## 中心身份（灵感图必守）

中心必须是「缩小后的真桌面窗口 / 真面板」，不能是吉祥物、logo、珍珠、贝壳、光斑、抽象符号。

Prompt 里写操作，不写气质：

- 写：`scale down the desktop app window from the shell reference and place that window in the exact center`
- 不写：`quiet pearl`、`the soul of the product`、产品名当中心主体、任何动物/器物隐喻

若 Pass 2 中心仍是隐喻：Pass 3 **只喂壳层参考，去掉旧海报参考**。旧海报里的吉祥物会压过文字指令。

## 工具无关

用调用方当前的生图工具。本 skill 要的是：

- 能出图
- Pass 2 / 3 能附参考图（`reference_image_paths` 或等价参数）

不要为了「更像海报」改用营销模版或加渐变。

## 后处理

1. 构图过关再修字：用 Figma / HTML / 设计工具覆盖标题、标注、按钮。不要指望生图把中文排准。
2. 灵感图中心若仍是隐喻：把真壳层缩略直接贴上，或跑 Pass 3。
3. 错位超过两处：再跑 Pass 2，不重开 Pass 1。

## 常见失败

| 失败 | 原因 | 修法 |
|---|---|---|
| 中心变成吉祥物 / 珍珠 / 贝壳 | 诗意描述，或旧海报参考压过壳层 | 改成「缩小参考窗口放到正中」；Pass 3 只喂壳层 |
| 紫渐变、glow、玻璃 | 模型默认 AI 海报 | 重申禁止项；参考图用本风格样本 |
| 标题栏出现搜索框 | 把命令面板理解成 chrome | 写明 command palette is a centered overlay |
| 可选栏画成实线永久栏 | 没写虚实立法 | 虚线 + 标注 default-closed |
| 一张图又讲 IA 又讲灵感 | 问题没收口 | 拆成两张，各一个问题 |
| 用了示例产品的名词 | 把 sample intake 当默认 | 只用调用方名词表 |
