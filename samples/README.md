# Samples · 10 张精选样图

> 用 skill 实际跑出来的 10 张示例图，覆盖主要办公场景。
> 每张图都对应 `examples/` 里的一个 prompt 模板，可以直接 copy-paste 修改。

## 图例

| #  | 文件 | 场景 | 预设 | 质量 | 关联模板 |
|----|------|------|------|------|----------|
| 01 | `01-ppt-cover-business-navy.png` | PPT 商务深蓝（cinematic） | `ppt_cover_169` | hd | [`examples/ppt_cover.md` §1](../examples/ppt_cover.md) |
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
打开 `01-ppt-cover-business-navy.png` 这类文件，对比 prompt 文字和实际出图，理解"五要素 + 艺术参考"组合能产生什么效果。

**2. 复制 prompt 微调**
打开 `examples/ppt_cover.md`，找到对应章节的代码块，把 `Epic cinematic corporate keynote cover...` 替换成你的描述，主体词改一下就行。

**3. 用作"风格锚点"**
把样图作为参考图用 edit 派生新版本：

```bash
./bin/gpt-image edit \
  --image samples/01-ppt-cover-business-navy.png \
  --prompt "Same cinematic dark blue mood and volumetric lighting, but the subject is a financial chart instead of bokeh particles" \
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
