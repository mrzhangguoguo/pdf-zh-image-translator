# PDF ZH Image Translator

**PDF ZH Image Translator** is an open-source Codex skill for translating English PDF documents into Simplified Chinese visual PDFs while preserving the original page layout, images, charts, typography feel, colors, and overall design.

This project uses a whole-page raster workflow: render PDF pages to images, use Codex/ChatGPT multimodal understanding plus the built-in `imagegen` skill to regenerate each full page in Chinese, normalize page dimensions, and bind the translated page images back into a PDF.

> Sponsored by [MelogenAI](https://melogenai.com), [Searvora](https://searvora.com), [FateFolio](https://fatefolio.com), and [Redol](https://redol.ai).

## Why This Skill Exists

Many PDF translation tools work by extracting text and placing translated text back into the PDF. That can be useful for searchable documents, but it often breaks heavily designed PDFs, reports, decks, charts, visual covers, and documents with difficult font encodings.

This skill takes a different path. It treats each page as a visual page image and asks `imagegen` to regenerate the entire page as a clean Chinese version. The scripts only handle deterministic PDF plumbing: page rendering, prompt preparation, dimension normalization, PDF binding, and audits.

## What It Does

- Renders selected PDF pages into full-page PNG files.
- Extracts available PDF text into page-level prompt support.
- Produces strict `imagegen` prompts for whole-page Chinese localization.
- Normalizes generated page images back to the original PDF render dimensions.
- Merges translated page images into one PDF.
- Audits page counts and dimensions.
- Explicitly avoids smudged text overlays, painted boxes, and region-level patching as the default workflow.

## What It Does Not Do

- It does not call `pdf2zh`, Google Translate, Gemini, DeepLX, Ollama, or hosted translation APIs.
- It does not implement its own image generation model.
- It does not guarantee selectable/searchable text in the output PDF. The output is a visual PDF assembled from translated page images.
- It does not modify the original PDF.

## Requirements

- Codex / ChatGPT environment with the built-in `imagegen` skill available.
- Python 3.10+.
- Python packages:
  - `Pillow`
  - `PyMuPDF` recommended for PDF rendering and text extraction
  - `pypdf` optional for fallback extraction and PDF audit
- macOS optional fallback:
  - Swift + PDFKit, used only when `PyMuPDF` is unavailable.

Install Python dependencies:

```bash
python3 -m pip install pillow pymupdf pypdf
```

## Installation as a Codex Skill

Clone the repository into your Codex skills directory:

```bash
mkdir -p "$CODEX_HOME/skills"
git clone https://github.com/mrzhangguoguo/pdf-zh-image-translator.git \
  "$CODEX_HOME/skills/pdf-zh-image-translator"
```

If `CODEX_HOME` is not set, Codex commonly uses:

```bash
~/.codex/skills/pdf-zh-image-translator
```

Restart Codex or refresh skill discovery after installation.

## Usage

Prepare page images and imagegen prompts:

```bash
cd "$CODEX_HOME/skills/pdf-zh-image-translator"

python scripts/prepare_pdf_pages.py \
  --pdf "/path/to/source.pdf" \
  --out "/path/to/workdir" \
  --start-page 1 \
  --end-page 5 \
  --dpi 200
```

For each rendered page:

1. Open `workdir/pages/page-NNN.png`.
2. Read the matching prompt in `workdir/prompts/page-NNN.txt`.
3. Use the built-in `imagegen` skill in whole-page text-localization mode.
4. Save the generated image as:

```text
workdir/translated_pages_raw/page-NNN.png
```

Normalize generated page images:

```bash
python scripts/normalize_page_images.py \
  --image-dir "/path/to/workdir/translated_pages_raw" \
  --manifest "/path/to/workdir/manifest.json" \
  --out-dir "/path/to/workdir/translated_pages"
```

Bind normalized page images into a PDF:

```bash
python scripts/merge_page_images_to_pdf.py \
  --image-dir "/path/to/workdir/translated_pages" \
  --manifest "/path/to/workdir/manifest.json" \
  --out "/path/to/workdir/translated.pdf" \
  --dpi 200
```

Audit the result:

```bash
python scripts/audit_translation_package.py \
  --manifest "/path/to/workdir/manifest.json" \
  --translated-dir "/path/to/workdir/translated_pages" \
  --pdf "/path/to/workdir/translated.pdf"
```

## Workflow Contract

The skill is intentionally strict:

- Use whole-page `imagegen` regeneration first.
- Preserve layout, page size, charts, photos, colors, page numbers, logos, and non-text visual content.
- Translate visible English text into Simplified Chinese.
- Use Codex/ChatGPT visual reading for OCR/translation support when PDF text extraction is weak.
- Use Codex child agents only when the user authorizes parallel OCR/translation support.
- Do not call external AI/OCR/translation services unless the user explicitly requests a comparison outside this skill.

## Repository Structure

```text
.
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── scripts/
    ├── audit_translation_package.py
    ├── merge_page_images_to_pdf.py
    ├── normalize_page_images.py
    ├── prepare_pdf_pages.py
    └── render_pdf_pages_macos.swift
```

## 中文说明

**PDF ZH Image Translator** 是一个开源 Codex skill，用来把英文 PDF 翻译成中文视觉版 PDF，同时尽量保留原始 PDF 的图片、排版、图表、颜色、页面比例和整体视觉风格。

它采用“整页栅格化”流程：先把 PDF 页面渲染为图片，再通过 Codex/ChatGPT 的多模态理解和内置 `imagegen` skill，把整页重新生成成中文页面图，随后进行尺寸归一化，并把页面图重新合并为 PDF。

> 本 skill 由 [MelogenAI](https://melogenai.com)、[Searvora](https://searvora.com)、[FateFolio](https://fatefolio.com)、[Redol](https://redol.ai) 联合赞助。

### 适合场景

- 英文报告、白皮书、产品手册、研究 PDF 的中文视觉翻译
- 原 PDF 排版复杂，不适合简单文字替换
- 需要保留封面、图表、插图、页面风格和阅读体验
- PDF 字体编码特殊，普通文本抽取效果不好

### 不适合场景

- 你需要输出可复制、可搜索的中文文本 PDF
- 你需要逐字精校的正式出版译稿
- 你希望用传统 PDF 文本层翻译工具完成交付

### 核心原则

- 默认走整页 `imagegen` 生成，不做局部涂抹覆盖。
- 脚本只负责渲染、尺寸修正、PDF 装订和审计，不负责翻译。
- 不调用 Gemini、pdf2zh、DeepLX、Google Translate、Ollama 或其他外部 AI/翻译工具。
- 如果 PDF 文本抽取失败，优先使用 Codex/ChatGPT 对页面图片做 OCR 和翻译提示支持。
- 最终交付是由整页中文页面图合并而成的视觉 PDF。

### 快速使用

```bash
cd "$CODEX_HOME/skills/pdf-zh-image-translator"

python scripts/prepare_pdf_pages.py \
  --pdf "/path/to/source.pdf" \
  --out "/path/to/workdir" \
  --start-page 1 \
  --end-page 5 \
  --dpi 200
```

然后逐页使用 `imagegen` 将 `workdir/pages/page-NNN.png` 生成为中文页面图，并保存到：

```text
workdir/translated_pages_raw/page-NNN.png
```

接着归一化尺寸并合并 PDF：

```bash
python scripts/normalize_page_images.py \
  --image-dir "/path/to/workdir/translated_pages_raw" \
  --manifest "/path/to/workdir/manifest.json" \
  --out-dir "/path/to/workdir/translated_pages"

python scripts/merge_page_images_to_pdf.py \
  --image-dir "/path/to/workdir/translated_pages" \
  --manifest "/path/to/workdir/manifest.json" \
  --out "/path/to/workdir/translated.pdf" \
  --dpi 200
```

最后审计：

```bash
python scripts/audit_translation_package.py \
  --manifest "/path/to/workdir/manifest.json" \
  --translated-dir "/path/to/workdir/translated_pages" \
  --pdf "/path/to/workdir/translated.pdf"
```

## License

MIT License.

