---
name: scene-english-corpus
description: Convert a Feishu/Lark English scene video口播 script into the user's fixed delivered 语料库 document. Use when the user provides an English scene口播文档, asks to整理/提炼/生成/交付语料库, or needs Codex to infer valuable red vocabulary and yellow practical expressions, then produce the same layout, colors, highlights, callouts, grids, and typography as their existing 场景英语交付文档.
---

# Scene English Corpus

## Purpose

Turn a raw scene-video口播 document into a polished Feishu/Lark deliverable for users. Preserve the established visual system exactly: only the episode-specific content changes.

## Required Style Reference

Before generating or editing a corpus document, read [style-template.md](references/style-template.md). It contains the exact section order, XML patterns, colors, highlights, callout settings, and QA checklist.

## Workflow

1. Fetch the raw口播 document with full XML:

```bash
lark-cli docs +fetch --api-version v2 --doc "<raw-doc-url-or-token>" --detail full --format json
```

2. If the user provides an existing final corpus/template document, fetch it with full XML too and treat its style attributes as authoritative:

```bash
lark-cli docs +fetch --api-version v2 --doc "<final-doc-or-template-url>" --detail full --format json
```

3. Parse the raw script:
   - Use the title as `EPxx 主题`.
   - Treat alternating English and Chinese paragraphs before `【重点词】` as the core sentence pairs.
   - Treat lines after `【重点词】` as rough topic hints only. Do not depend on the user to mark red or yellow spans.
   - Infer the red vocabulary and yellow practical expressions yourself using the language-value rules below.

4. Build the deliverable in the fixed six-section structure:
   - `🎬 一、原视频`
   - `📝 二、本集句子`
   - `📖 三、重点词汇`
   - `🔑 四、重点表达`
   - `🌿 五、延展表达`
   - `🍂 六、场景拓展`

5. Use XML for Feishu/Lark creation or overwrite. Do not use Markdown for the final document because Markdown will lose callout, grid, color, and highlight fidelity.

6. Create or update the Feishu document with `docs +create` or `docs +update --command overwrite`, always passing `--api-version v2`.

7. Fetch the result with `--detail full` and verify the style checklist in [style-template.md](references/style-template.md). Fix any mismatched color, callout, highlight, section order, or grid before telling the user it is done.

## Content Rules

- Preserve the original口播 English and Chinese sentences verbatim. Do not rewrite, paraphrase, polish, translate, or alter wording, punctuation, or order when transferring them into `本集句子`. Only highlighting/italic/color spans may be added around the unchanged text.
- In `本集句子`, italicize every English sentence. Add red highlights around the vocabulary/short phrases that are worth learning; the user will not mark these for you.
- Red highlights and `重点词汇` are for vocabulary assets: useful single words, noun phrases, phrasal verbs, technical/scene-specific nouns, vivid adjectives, and collocations that Chinese-speaking learners may not naturally know or may misuse.
- Yellow-highlighted `重点表达` is for expression assets: practical, reusable, natural chunks that native speakers would say and Chinese learners may say stiffly or incorrectly. These may be phrases, collocations, chunks, sentence patterns, or short spoken formulas. Do not force everything into a grammar-frame label.
- Exclude low-value basics from `重点表达`, such as generic `This is...`, `There are...`, `Let's + verb`, `be + V-ing`, or `I like it`, unless the whole expression contains a genuinely useful scene-specific chunk.
- Before writing `重点词汇` and `重点表达`, build two separate candidate lists and de-duplicate them. These two modules must not explain the same English item, exact phrase, or near-identical chunk. If an item is a reusable spoken chunk, put it in `重点表达`; if it is a lexical item without a reusable expression structure, put it in `重点词汇`.
- In `重点词汇`, choose 3-10 high-value words or phrases. Include pronunciation, part of speech, Chinese meaning, near synonyms, one newly written example sentence, and a Chinese translation of that new example. Do NOT use the original口播 sentence as the vocabulary example.
- In `重点表达`, choose 3-10 valuable reusable expressions from the scene. Each expression gets a highlighted expression/chunk, short Chinese explanation focused on usage value, and three examples. One example may quote the original口播 sentence if it demonstrates the expression; keep any quoted source sentence verbatim. The remaining examples should broaden practical reuse.
- In `延展表达`, include `基础` and `进阶`, each with concise bilingual expressions in two equal columns. These expressions are extensions for the scene — they may be newly composed and do NOT need to match the原口播稿 wording.
- In `场景拓展`, include 3-5 adjacent use scenarios. Each scenario uses a bilingual 50/50 grid: English bullets on the left, Chinese translations on the right. These bullets describe related scenes beyond the original episode and may be freely composed; they do NOT need to come from or match the原口播稿.

## Non-Negotiables

- Do not modify the original口播稿 sentence content. The English and Chinese sentences from the source script must appear in `本集句子` exactly as written — no rewording, no grammar "fixes", no smoothing, no merging, no splitting, no reordering, no translation changes. If a sentence looks wrong, surface it to the user instead of editing it.
- Do not ask the user to mark red/yellow content. Infer it yourself from the scene, raw sentence pairs, optional `【重点词】` hints, and the language-value standards in this skill.
- Do not duplicate content between `重点词汇` and `重点表达`. Exact matches and near-duplicates are forbidden, including simple changes in pronoun, tense, article, or object. Example: if `throw away their garbage` is used as a `重点表达`, do not also create a `重点词汇` card for `throw away their garbage`; choose another vocabulary item such as `garbage station`, `food waste`, `sink`, or `hygienic`.
- Do not use original口播 lines as `重点词汇` example sentences. Vocabulary examples must be newly written and translated.
- When `重点表达` examples quote the original口播稿, keep those quoted English and Chinese lines exactly as written. `重点词汇`, `延展表达`, and `场景拓展` may be newly composed where specified.
- Do not change fonts, section order, emoji headings, callout colors, border colors, text colors, highlight colors, or grid ratios unless the user explicitly asks.
- Do not replace the template with a generic article layout, card layout, table layout, or Markdown-only layout.
- In `原视频`, do not create the grey `点击播放本集视频` callout. Leave an empty paragraph/blank slot below the heading so the user can upload the video later, then continue with the horizontal separator.
- Do not remove horizontal separators, bilingual columns, vocabulary callouts, expression callouts, or colored h3 labels.
- When copying from an existing final template, preserve all style attributes and edit text content only.
