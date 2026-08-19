# 英文 Prompt 骨架

生图模型对英文构图指令更稳。把 UI 标签按 intake 的 `language` 嵌进去。方括号是必须替换的槽，不要原样留下。

## Pass 1 通用骨架

```text
Create a technical editorial documentation poster, not a marketing landing page.

Type: [ia-shell | inspiration-map | before-after | motion-contract | surface-moodboard]
This poster answers exactly one question: [one_question]

Must appear, labeled with the product's real nouns:
[bullet list from intake.nouns and intake.regions]

Layout: [from poster type]
Line: thin near-black hairlines, 8–12px corner radius, at most two gray fills
Color: monochrome; accent color only for [arrows | focus ring | none]
Dashed stroke = closed-by-default or optional overlay, never a placeholder column
Shadow only on floating overlays (command palette), never on the window or cards
Callouts: TOP = dimensions, LEFT = structure, RIGHT = behavior

Window chrome: macOS traffic lights, no persistent search field in the title bar
Command palette: centered floating overlay if the intake includes it

Forbidden: purple, neon, glow, glassmorphism, 3D, photoreal people, emoji, mascot,
seashell, pearl, poetic metaphor as the center subject, marketing bento grid,
Inter as a display face, lorem ipsum, [forbidden_extra]

UI labels in [language]. No dummy latin. Shortcuts must match intake.

Output aspect: [16:9 for ia-shell / before-after / motion-contract; 4:3 for inspiration-map]
```

## 中心句（灵感图 / 任何「产品在正中」的图）

用这一句，不要改成更美的句子：

```text
Scale down the desktop application window from the shell reference and place
that real window in the exact center. The center is a usable UI shell
(sidebar + main workspace + input), not a mascot, logo, pearl, orb, or symbol.
```

## Pass 2 骨架

```text
Edit the attached poster. Keep composition, regions, and monochrome technical
editorial style. Change only these items:

1. [change]
2. [change]
3. [change]
4. [optional]
5. [optional]

Do not add new sections. Do not recolor chrome. Do not introduce a mascot.
[If inspiration-map:] Use the additional shell reference as the identity of the center window.
```

## Pass 3 骨架（只喂壳层参考）

```text
Create the inspiration-map poster again. Ignore any previous poster.
The only visual identity for the center is the attached desktop shell screenshot.

Scale that window down and put it in the exact center.
Keep [N] surrounding source cards and a bottom row of short principles.
Monochrome technical editorial; hairlines; dashed = default-closed; shadow only on the palette overlay.
UI labels: [nouns]. Aspect 4:3.

Forbidden: mascot, pearl, seashell, orb, poetic center, purple, glow, glass, 3D.
```

## 按类型追加的一句

**ia-shell**

```text
Three-pane desktop shell: sidebar, main workspace, optional inspector as a dashed overlay.
```

**inspiration-map**

```text
Hub-and-spoke: real shell window in the center, one signal control per source card, principles as a bottom bar of short words.
```

**before-after**

```text
Same information architecture on both sides. Left shows typical AI-slop UI. Right shows this monochrome contract.
```

**motion-contract**

```text
Diagram of rest / enter / emphasize / exit with duration in ms and easing names. Arrows for travel, no motion blur.
```

**surface-moodboard**

```text
Material board of hairline, two grays, radius, focus ring, dashed overlay, overlay shadow. Spec slices, not a fake full app.
```
