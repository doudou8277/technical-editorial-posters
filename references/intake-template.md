# 调用方采集模板

未填完「唯一问题 + 名词表 + 区域」之前不要生图。本文件里的示例名词禁止写进真实项目的 prompt。

## 必填

```yaml
product_name:           # 产品显示名，仅出现在标题栏/标注，不要当中心隐喻
one_question:           # 这一张图只回答这一句
poster_type:            # ia-shell | inspiration-map | before-after | motion-contract | surface-moodboard
language:               # UI 标签语言，如 zh-CN。prompt 骨架用英文，标签跟这项
regions:                # 壳层分区：名字、职责、默认开/关、实线还是虚线
nouns:                  # 按钮、列表、状态、面板的准确用词，逐条列出
overlays:               # 浮层：命令面板、对话框、Toast。阴影只给这些
shortcuts:              # 必须画对的快捷键；没有就写 none
accent:                 # none | arrows | focus-ring（只能选一个用途）
forbidden_extra:        # 行业忌讳，加在默认禁止项之后
shell_reference:        # 灵感图 Pass 2/3 必填：真壳层截图或 IA 海报路径
```

`one_question` 写成问句，例如：「哪些区域分别负责身份、队列、主工作、详情？」不要写成「把产品讲完整」。

## 区域怎么写

每条包含四件事：名称、职责、默认可见性、线型。

```text
- 侧栏：身份与队列；默认开；实线
- 主区：列表或时间流 + 输入器；默认开；实线
- 详情/检视：上下文与证据；默认关；虚线叠层
- 命令面板：全局跳转；按快捷键出现；居中浮层 + 轻阴影
```

标题栏不要画常驻搜索框，除非 `overlays` 明确要求另一种搜索。

## 完整示例（虚构笔记 App，可当 dry-run）

```yaml
product_name: Inkbound Notes
one_question: 笔记本、编辑器、大纲分别归哪一栏，命令面板从哪出现？
poster_type: ia-shell
language: zh-CN
regions:
  - 侧栏：笔记本 / 标签 / 废纸篓；默认开；实线
  - 主区：笔记列表 + 编辑器；默认开；实线
  - 大纲面板：大纲 / 反向链接；默认关；虚线
  - 命令面板：⌘K 居中浮层，不是标题栏搜索
nouns:
  - 全部笔记、笔记本、标签、废纸篓、大纲、反向链接、今日
  - 新建笔记、回到刚才
overlays:
  - ⌘K 命令面板
shortcuts:
  - ⌘N 新建笔记
  - ⌘K 命令面板
accent: focus-ring
forbidden_extra:
  - 不要画日历热力图
  - 不要把笔记画成书本吉祥物
shell_reference: （若做 inspiration-map，附一张本产品的壳层图）
```

## 格式示例（桌面 Agent 壳层，禁止原样复用）

下面只示范「名词要写多具体」。这些词属于某一个来源产品，**换项目时必须整表替换**，不得当作本 skill 的默认文案。

```yaml
# 勿复用
nouns:
  - 需要处理、进行中、最近、新建任务
  - 计划、工具、审批、消息
  - 上下文、变更、证据、产物、追踪
  - 回到刚才、回到底部
overlays:
  - 命令面板是浮层，不是标题栏搜索
  - 检视器默认关闭，用虚线表示
```

## 缺字段时问什么

一次最多问两件关键缺口：

1. 这一张图的唯一问题是什么？
2. 侧栏 / 主区 / 可选面板 / 浮层分别叫什么、默认开还是关？
