# Samples · 10 张精选样图

> **01** 是 skill 宣传海报（机器人 mascot + 手绘质感，定 README 头图），**02-10** 是 9 个办公场景的实际样图。
> 每张图都对应 `examples/` 里的一个 prompt 模板，可以直接 copy-paste 修改。

## 01 · skill 宣传海报（mascot）

```bash
gpt-image generate \
  --prompt "Isometric 3D illustration of a friendly retro robot mascot with a single cyclops eye and rounded body, wearing a beret and a striped scarf, sitting cross-legged on a stack of giant colored pencils, painting a vibrant landscape on a floating canvas screen with a paintbrush, small polaroid-style cards with tiny generated landscape thumbnails floating around, Memphis design color palette of teal, coral, mustard yellow and cream, hand-painted texture with visible brush strokes, slight paper grain throughout, 8K, illustration, no text, no letters, no characters, no words" \
  --preset ppt_cover_169 --quality hd --format png
```

**反 AI 痕迹的几个关键词**：`hand-painted texture with visible brush strokes` / `slight paper grain throughout` / `Memphis design color palette` / `isometric 3D illustration` —— 把"塑料感"压下去。

## 图例

| #  | 文件 | 场景 | 预设 | 质量 | 关联模板 |
|----|------|------|------|------|----------|
| 01 | `01-skill-intro-poster.png` | **skill 宣传海报**（机器人 mascot + 孟菲斯色） | `ppt_cover_169` | hd | — |
| 02 | `02-ppt-cover-tech-cyan.png` | PPT 科技蓝绿（futuristic） | `ppt_cover_169` | hd | [`examples/ppt_cover.md` §2](../examples/ppt_cover.md) |
| 03 | `03-ppt-cover-3d-glass.png` | PPT 3D 渲染光感（Caravaggio） | `ppt_cover_169` | hd | [`examples/ppt_cover.md` §7](../examples/ppt_cover.md) |
| 04 | `04-ppt-slide-section-divider.png` | PPT 章节分隔（brutalist） | `ppt_slide_169` | standard | [`examples/ppt_slide.md` §1](../examples/ppt_slide.md) |
| 05 | `05-avatar-business-man.png` | 商务男性头像（Rembrandt） | `avatar_2k` | hd | [`examples/avatar.md` §1](../examples/avatar.md) |
| 06 | `06-poster-environmental.png` | 公益环保海报（Lubezki） | `poster_a3` | hd | [`examples/poster.md` §7](../examples/poster.md) |
| 07 | `07-social-douyin-cover.jpg` | 抖音竖屏封面（Tim Walker） | `mobile_916` | standard | [`examples/social.md` §5](../examples/social.md) |
| 08 | `08-ecommerce-chocolate-truffle.png` | 食品特写（James Beard style） | `mobile_34` | hd | [`examples/ecommerce.md` §3](../examples/ecommerce.md) |
| 09 | `09-logo-tech-startup.png` | 科技初创 logo（Pentagram） | `logo_square` | standard | [`examples/logo.md` §2](../examples/logo.md) |
| 10 | `10-sticker-kawaii-cat.png` | 萌系表情贴纸（Pixar） | `sticker_circle` | standard | [`examples/sticker.md` §1](../examples/sticker.md) |

> **怎么生成的**：用 `./bin/gpt-image generate --prompt ... --preset ... --quality ...` 一条命令一张图。
> **token 消耗**：平均 ~5,500 tokens/张，hd 翻倍。
> **历史记录**：`history.jsonl` 包含每张图的时间戳 / prompt / url / tokens / 耗时。

## 怎么用这些样图

**1. 直接看效果**
打开 `02-ppt-cover-tech-cyan.png` 这类文件，对比 prompt 文字和实际出图，理解"五要素 + 艺术参考"组合能产生什么效果。

**2. 复制 prompt 微调**
打开 `examples/ppt_cover.md`，找到对应章节的代码块，把 `Futuristic AI keynote cover...` 替换成你的描述，主体词改一下就行。

**3. 用作"风格锚点"**
把样图作为参考图用 edit 派生新版本：

```bash
./bin/gpt-image edit \
  --image samples/02-ppt-cover-tech-cyan.png \
  --prompt "Same futuristic teal palette and node network style, but the subject is a glowing data dashboard instead of neural network" \
  --preset ppt_cover_169 \
  --quality hd
```

## 风格覆盖

| 维度 | 覆盖 |
|------|------|
| 色彩 | 深蓝 / 青绿 / 暖金 / 黑金 / 冷暖对比 / 透明 |
| 主体 | 几何抽象 / 3D 物体 / 人物 / 自然 / 食物 / logo / 表情 |
| 光线 | 体积光 / 棚拍 / Rembrandt / 戏剧侧光 / 顶光 / Rim light |
| 风格 | 极简 / 写实 / 卡通 / 3D 渲染 / Pixar 3D / 平面矢量 |
| 场景 | 商务 / 公益 / 社交 / 电商 / 品牌 / 表情 |

你的需求如果在这 10 张范围内，可以直接复用 prompt；新场景按 `examples/` 里的五要素结构自己写一条。
