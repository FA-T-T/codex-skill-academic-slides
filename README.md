# Codex Skill: Academic Slides

这是一个面向学术汇报、论文讲解、科研 poster 和系统架构图的 Codex Skill。它默认调用 GPT Image 2 后端，将一份完整论文、TeX 项目、Word 文档、Markdown/TXT 段落，或者包含 `figures/`、`images/`、`assets/` 的研究项目文件夹，转换为统一风格的 image-native 学术展示材料。

这个仓库的根目录就是一个可安装的 Codex Skill。安装后，Codex 可以在用户请求“生成 PPT”“做 proofsheet”“生成 poster”“画系统架构图”“根据论文生成汇报 slides”时自动调用该 skill。

## 核心定位

该 skill 不追求把生成后的图片反向还原成可编辑文本框。它的判断是：对于学术材料，视觉一致性和内容保真比伪可编辑性更重要。GPT Image 2 负责生成高质量的学术版式、解释性结构、视觉语言和概念图；真实论文图、实验曲线、公式图、架构图和截图则优先以原始像素确定性嵌入，避免模型重绘导致数字、坐标轴、公式或作者意图漂移。

默认视觉风格是白底、浅色系、低装饰、高信息密度的 Nature / Science 风格。适合组会汇报、论文复现说明、投稿前内部讲解、项目 proposal、系统方法图和科研 poster。

## 能做什么

支持的输入形态包括完整论文项目文件夹、单个 `.tex` 文件、`.docx` 文档、`.md` / `.txt` 段落，以及带有真实图片资产的目录。TeX 项目会解析 `\includegraphics`，Word 文档会提取正文和内嵌图片，普通文本则由 Codex 根据科学叙事生成合适的视觉结构。

支持的输出形态包括完整 image-native PPTX、PPTX proofsheet、单页 poster、单张系统架构图、方法 pipeline、paper illustration 风格图和 contact sheet。所有产物会保存在同一个 `slides/<slug>_<timestamp>/` 目录中，便于复查、复用和迭代。

## 输出结构

一次完整生成通常会得到如下目录：

```text
slides/<slug>_<YYYYMMDD_HHMMSS>/
  source_text.md
  source_inventory.json
  content_manifest.md
  storyboard.md
  style_bible.md
  deck_manifest.json
  assets/
    reference_images/
    original_assets/
  prompts/
    slide_01.md
    slide_02.md
  images/
    slide_01_base.png
    slide_01.png
    slide_02.png
  composites/
    slide_01_composite.json
  review/
    slide_01_review.md
    deck_review.md
  outputs/
    deck.pptx
    contact_sheet.png
    proofsheet.pptx
```

其中 `content_manifest.md` 是内容真值表，`storyboard.md` 是故事板，`style_bible.md` 是风格约束，`prompts/` 保存逐页 GPT Image 2 prompt，`images/` 保存最终 slide 图片，`outputs/` 保存可直接展示的 PPTX 和 proofsheet。

## 模板模式

`complete_deck` 用于完整汇报 PPTX。它适合从论文、报告或项目目录生成 10 到 18 页左右的学术 deck，默认包含 cover，但不强制生成章节过渡页。

`proofsheet` 用于把已有 slide images 打包为缩略图校样 PPTX。它是审阅工件，不会重新生成内容，适合快速检查整套 slides 的风格一致性、错字、图像漂移和信息密度。

`poster` 用于单页 poster 或 graphical abstract 风格的研究总结。默认生成 16:9 digital poster，并打包为一页 PPTX。

`architecture_diagram` 用于单张系统架构图、方法 pipeline、软件栈、实验流程图或技术 schematic。该模式要求 prompt 明确列出模块、输入、输出和每条箭头的来源与目标，避免出现无意义的装饰箭头。

## 安装

推荐安装到 Codex 的全局 skills 目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/FA-T-T/codex-skill-academic-slides.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/ppt-image"
```

该 skill 依赖 GPT Image 2 后端。请先安装并配置 `gpt-image-2-skill`，通常路径为：

```text
${CODEX_HOME:-$HOME/.codex}/skills/gpt-image-2-skill
```

如果你使用的是 skill installer，也可以从 GitHub 安装本仓库。由于本仓库根目录包含 `SKILL.md`，repo 根目录就是 skill root。

## 运行前提

需要可用的 OpenAI API key 或 `gpt-image-2-skill` 支持的 OpenAI-compatible provider 配置。还需要 Node.js 环境，以及 `pptxgenjs` 和 `sharp`。在 Codex Desktop 中，通常可以通过 `load_workspace_dependencies` 获得 bundled Node.js 和 bundled `node_modules`。如果脚本找不到 Node 包，可以设置：

```bash
export CODEX_NODE_MODULES=/path/to/node_modules
```

如果要从 `.docx` 或 `.tex` 项目中抽取素材，系统 Python 即可运行基础流程。PDF figure 的 PNG preview 需要 PyMuPDF；缺失时不会阻断主流程，只是不会自动渲染 PDF 预览。

## 使用示例

从一篇完整论文项目生成学术汇报 PPTX：

```text
使用 ppt-image，根据 /path/to/paper_project 生成 15 页左右的学术汇报 PPTX，信息密度适中，保留真实 figure，风格接近 Nature/Science。
```

从一段文字生成系统架构图：

```text
使用 ppt-image，根据下面的方法描述生成一张系统架构图，输出为一页 PPTX 和 PNG。
```

从已有 slide images 生成 proofsheet：

```text
使用 ppt-image，把 /path/to/slides/deck/images/slide_*.png 打包成 proofsheet.pptx 和 contact_sheet.png，不要重新生成图片。
```

从 Word 文档生成 poster：

```text
使用 ppt-image，根据 /path/to/report.docx 生成一页 16:9 学术 poster，保留文档中已有的实验图。
```

## 内容保真原则

该 skill 遵循 reference-first 策略。真实实验图、结果曲线、表格截图、公式图和作者手工绘制的架构图优先保留。只有在没有合适素材，或者用户明确要求重新解释视觉表达时，才让 GPT Image 2 生成替代图。

每一页 slide 在 storyboard 中都需要声明视觉来源模式。`preserve-source-figure` 表示原始图必须保真嵌入；`reference-guided-redesign` 表示可以参考原图语义并重绘；`agent-generated` 表示没有可用原图，由 Codex 根据内容生成视觉结构。

## Prompt 设计

该 skill 的 prompt 结构遵循 OpenAI image generation prompting guide 中的 Prompting Fundamentals、Scientific / Educational Visuals、Slides / Diagrams / Charts / Productivity Images。每页 prompt 都会显式写出目标、产物类型、受众、五秒理解目标、层级布局、锁定文字、锁定数据、科学约束、排版约束和负面约束。

这不是简单的“把论文摘要丢给图像模型”。正确流程是先抽取事实，形成内容 manifest，再写 storyboard 和 style bible，最后逐页生成或合成图片。

## 文件说明

`SKILL.md` 是 Codex 读取的主说明文件。`templates/` 里保存四种输出模式的模板。`scripts/prepare_deck_sources.py` 用于抽取输入文档和图片素材。`scripts/composite_refs.mjs` 用于把真实图确定性嵌入 slide base。`scripts/pack_image_deck.mjs` 用于把 PNG slides 打包成 PPTX、proofsheet 和 contact sheet。`scripts/pack_image_deck.py` 是旧版 Python fallback。

## 限制

最终 PPTX 是 image-native PPTX，主要目标是展示保真和视觉质量，而不是逐字逐对象编辑。它不会把 GPT Image 2 生成的整页图片自动还原为可编辑 PowerPoint 文本框。对于精确公式、数值图表和坐标轴，最可靠做法仍然是保留原始素材或在外部用确定性工具生成图，再由该 skill 负责版式和汇报表达。

## License

Apache License 2.0。详见 [LICENSE](LICENSE)。
