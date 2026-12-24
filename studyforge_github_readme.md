# StudyForge · Universal Local-First Interactive Study Workbench

Turn **any** study notes, slides, CSV decks, or PDFs into an **Adaptive-Depth Zoomable Mind Map, Illustrated Note Cards (with auto SVG flows & Wikimedia Commons diagrams), 3D Flashcards, Glossary Table, Source-First Q&As, and Randomized Quizzes** — all inside a **single self-contained HTML file**.

> **100% Client-Side & Privacy-First**: No accounts, no backend servers, no tracking. Your files, progress, UI language preference, and optional AI API key stay exclusively in your browser's `localStorage`.

## ✨ Features / 核心功能

* **Bring Your Own Files (多格式导入)**
  * Drag & drop `.pdf`, `.md`, `.txt`, `.csv` / `.tsv` (Anki & Quizlet compatible), `.html`, or `.json` backups.
  * Layout-aware PDF extractor reconstructs slide headings (`##` / `###`), cleans page numbers, textbook figure citations & raw URLs, and rescues embedded image links.
* **Adaptive-Depth Inline Mind Map (自适应层级思维导图)**
  * Does **not** force a rigid 4-level structure — automatically adapts tree depth (2, 3, 4, or 5+ levels) to match the real chapter/subtopic hierarchy of your uploaded file.
  * Scroll to zoom, drag to pan, fit-to-view, expand/collapse branches, and click any leaf node to open inline explanations, process flows, exam tips, and diagrams right inside the canvas.
* **Instant UI Language Switcher (`EN` / `中/EN` / `中文`)**
  * Switch the entire interface seamlessly between English, Bilingual (`中/EN`), and Simplified Chinese with one click in the top header.
* **Illustrated Notes + Auto Wikimedia Diagrams (图文结合笔记)**
  * Color-coded chapter cards featuring narrative explanations, subtopic breakdowns, side-by-side comparison boxes, auto-generated SVG sequence diagrams, and optional Wikimedia Commons diagram matching with source attribution.
* **Dual Summarization Engine (双引擎总结)**
  * **Offline Local Engine**: Works 100% offline with zero API key.
  * **Optional BYOK AI Summarizer**: Bring your own **Google Gemini** or **OpenAI-compatible** API key to synthesize raw slides into structured deep study guides (and click **`✨ AI Deep Summary`** anytime on an imported unit).
* **3D Flashcards, Source-First Q&As & Randomized Quizzes**
  * Prioritizes real example/review questions extracted from your source file before supplementary practice questions.
  * Focus deck & grid wall views, mastery tracking, Fisher-Yates shuffled Multiple-Choice & Self-Recall quizzes, **Cross-Unit Mega Quiz**, and one-click **Retry Missed Only**.

## 🚀 How to Use / 如何使用

1. **Open the App**: Visit the live GitHub Pages link (or download `index.html` and double-click to open locally in any browser).
2. **Pick UI Language**: Toggle **`EN` / `中/EN` / `中文`** in the top bar anytime.
3. **Optional — Add an AI Key**: Click **`🧠 AI Key`** and paste your own Gemini / OpenAI-compatible key (leave blank to use the free offline parser).
4. **Import Material**: Drag & drop your files, paste notes on the left, or click **`✨ Try Illustrated Sample Demo`**.
5. **Study & Track Progress**: Switch between **Mind Map**, **Illustrated Notes**, **Flashcards & Quiz**, and **Q&A** tabs.

## 🤖 Built-In AI Formatting Prompt (内置提示词)

If you prefer not to enter an API key, click **`✨ AI Prompt`** inside StudyForge (or copy the prompt below) and paste it into ChatGPT / Gemini / Claude along with your slides:

```
Convert the following study material into detailed, exam-ready StudyForge Markdown:
1. Include a single # Unit Title.
2. Dynamically structure ## Major Sections, ### Subtopics, and #### Sub-subtopics based strictly on the actual hierarchy and density of the source file — do NOT force a fixed number of sections or fixed 4-level mind map depth.
3. Do NOT only output bare "Term: one-line definition" flashcards! Under each section/subtopic:
   - Write full, clear explanation paragraphs covering core mechanisms, cause-and-effect, comparisons, and concrete examples from the file.
   - Show step-by-step processes using arrows (Step 1 -> Step 2 -> Step 3).
   - Include concise bullet points formatted as "- **Term**: concise definition" for auto-generating Flashcards.
4. Where a diagram helps understanding, include a Markdown image line like: ![Diagram caption](https://...)
5. Q&A section (strict priority):
   - First, extract and thoroughly answer ALL example questions, review questions, or case studies that actually appear in the source file.
   - Afterwards, append 2-4 supplementary practice questions covering key exam traps.
   - Format every pair as "Q: ..." and "A: ..." on separate lines.
6. Remove slide noise, page numbers, garbled characters, raw URLs, and boilerplate.
```

## 🔐 Privacy Note

All processing happens locally in your browser. If you enable the optional AI summarizer, requests go **directly** from your browser to the official API endpoint you configured.