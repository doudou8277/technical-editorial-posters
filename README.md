# technical-editorial-posters

文档级**单色技术编辑风**生图 Skill。给 Agent 用：规划海报、IA 线框、灵感收口图、去 AI 味对照、动效合同。不是品牌主视觉，不是像素级界面还原。

换产品时只换名词表和分区，不换 Pass 协议。

## 何时用

- 桌面生产力、Agent / IDE 壳层、本地优先工具需要一张「能当合同读」的图
- 方案评审、信息架构对齐、灵感来源收口、给 Agent 的视觉约束
- 用户提到：技术编辑风、单色说明书海报、IA 线框、灵感地图、去 AI 味、视觉合同

不要用在：App Store 截图、落地页、吉祥物、用户测试高保真、精确中文终稿（字要后处理）。

完整范围写在 [SKILL.md](SKILL.md) 的「推荐使用范围与场景」。

## 安装

把本仓库放到 Agent 能读到的 skills 目录（或做符号链接）：

```bash
git clone https://github.com/doudou8277/technical-editorial-posters.git

ln -sfn "$(pwd)/technical-editorial-posters" ~/.claude/skills/technical-editorial-posters
ln -sfn "$(pwd)/technical-editorial-posters" ~/.cursor/skills/technical-editorial-posters
```

新开一轮对话后再触发。本 skill 不绑定某一个生图 API；有参考图能力即可（Cursor GenerateImage、Seedream、Flux 等）。

## 结构

```text
technical-editorial-posters/
├── SKILL.md
├── references/
│   ├── intake-template.md
│   ├── poster-types.md
│   ├── pass-protocol.md
│   ├── prompt-skeleton.md
│   └── qa-checklist.md
└── assets/examples/          # 气质样本，禁止复用图上的产品名词
```

## 核心合同（摘要）

1. 一张图一个问题。
2. 白底 hairline，强调色只给箭头或焦点环。
3. 虚线 = 默认关闭；阴影只给浮层。
4. Pass 1 定构图 → Pass 2 对照参考只改 3–5 条 → 中心若是隐喻，Pass 3 只喂真壳层参考、丢掉旧海报。
5. 中心写「把参考窗口缩小放到正中」，不写 pearl / quiet / 吉祥物。
6. 生图只锁构图；文字后处理。

## 许可

[MIT](LICENSE)
