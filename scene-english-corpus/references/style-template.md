# Style Template

Use this reference whenever creating the delivered Feishu/Lark corpus. The user's requirement is strict: the final corpus must match the established layout and colors; only the content should change.

## Canonical Section Order

```xml
<title>EP{number} {topic}｜场景英语</title>
<h2>🎬 一、原视频</h2>
<p></p>
<hr/>

<h2>📝 二、本集句子</h2>
<!-- 50/50 bilingual grid -->
<hr/>

<h2>📖 三、重点词汇</h2>
<!-- blue vocabulary callouts -->
<hr/>

<h2>🔑 四、重点表达</h2>
<!-- purple h3 labels + yellow expression callouts -->
<hr/>

<h2>🌿 五、延展表达</h2>
<!-- green 基础 + purple 进阶, each in 50/50 grids -->
<hr/>

<h2>🍂 六、场景拓展</h2>
<!-- orange h3 scenario labels + bilingual 50/50 grids -->
```

## Exact Colors And Styling

Do not approximate these values.

| Purpose | XML attribute |
|---|---|
| Key English word/phrase red | `text-color="rgb(216,57,49)"` |
| Vocabulary part of speech blue | `text-color="rgb(36,91,219)"` |
| Expression h3 purple | `text-color="rgb(100,37,208)"` |
| Advanced h3 purple | `text-color="rgb(100,37,208)"` |
| Basic h3 green | `text-color="rgb(46,161,33)"` |
| Scenario h3 orange | `text-color="rgb(222,120,2)"` |
| Expression/chunk green highlight | `background-color="rgba(183,237,177,0.8)"` |
| Vocabulary callout background | `background-color="rgb(240,244,255)"` |
| Vocabulary callout border | `border-color="rgb(186,206,253)"` |
| Expression callout background | `background-color="rgb(254,255,240)"` |
| Expression callout border | `border-color="rgb(255,246,122)"` |

## Fixed XML Patterns

### Video Section

```xml
<h2>🎬 一、原视频</h2>
<p></p>
<hr/>
```

Leave the blank paragraph in place. Do not add a grey callout, placeholder sentence, button, or link text. The user will upload the video later.

### Sentence Grid

Use one grid with two equal columns.

```xml
<h2>📝 二、本集句子</h2>
<grid>
  <column width-ratio="0.500000">
    <p><em>I </em><em><span text-color="rgb(216,57,49)">pick up</span></em><em> a leaf.</em></p>
    <p><em>This is a leaf.</em></p>
  </column>
  <column width-ratio="0.500000">
    <p>我捡起一片树叶</p>
    <p>这是一片树叶</p>
  </column>
</grid>
<hr/>
```

Rules:
- Every English sentence is italicized with `<em>`.
- The user will not mark red spans. Infer red vocabulary yourself.
- Red spans mark vocabulary assets: useful words, short phrases, noun phrases, phrasal verbs, scene-specific nouns, vivid adjectives, and collocations that Chinese-speaking learners may not naturally know or may misuse.
- Do not mark overly basic words unless the scene-specific phrase is useful.
- Keep Chinese as plain paragraphs.
- Keep sentence order identical to the source.

### Vocabulary Callout

Use one blue `📌` callout per vocabulary item.

```xml
<h2>📖 三、重点词汇</h2>
<callout background-color="rgb(240,244,255)" border-color="rgb(186,206,253)" emoji="📌">
  <p><b><span text-color="rgb(216,57,49)">pick up</span></b>　/ pɪk ʌp /　<span text-color="rgb(36,91,219)">短语动词</span></p>
  <p>捡起、拾起　｜　近义词：grab, lift, take</p>
  <p><em>Pick up the toy before someone steps on it.</em></p>
  <p>把玩具捡起来，免得有人踩到。</p>
</callout>
<hr/>
```

Rules:
- The term is bold and red.
- The part of speech is blue.
- Use full-width spacing around pronunciation and separator exactly as shown where natural: `　/ ... /　`, `　｜　`.
- Include one newly written English example in italics, followed by its Chinese translation.
- Do not reuse the original口播 sentence as the vocabulary example; the example should help the user transfer the word to another nearby situation.

### Practical Expression Callout

Use purple h3 labels and yellow `💡` callouts. This section is about valuable expression chunks, not generic grammar frames.

```xml
<h2>🔑 四、重点表达</h2>
<h3><span text-color="rgb(100,37,208)">表达 1️⃣</span></h3>
<callout background-color="rgb(254,255,240)" border-color="rgb(255,246,122)" emoji="💡">
  <p><b><span background-color="rgba(183,237,177,0.8)">plug it into + [插座/电源]</span></b></p>
  <p>表示"把某个电器插到电源上"，比只说 put it in 更准确，也更适合电器使用场景。</p>
  <ul>
    <li><em>I already plugged it into the power strip.</em>　我已经把它插在插板上了</li>
    <li><em>Plug the charger into the wall outlet.</em>　把充电器插到墙上的插座里</li>
    <li><em>Make sure it is plugged into the power strip.</em>　确认它已经插在插板上</li>
  </ul>
</callout>
<hr/>
```

Rules:
- The expression/chunk line is bold with green highlight.
- The heading label is `表达 1️⃣`, `表达 2️⃣`, etc.
- Use 3 examples in a list.
- English inside examples is italic; Chinese follows after a full-width space.
- One example may quote the original口播 sentence if it demonstrates the expression; keep quoted source text verbatim.
- Do not choose low-value generic frames such as `This is...`, `There are...`, `Let's + verb`, `be + V-ing`, or `I like it` unless the whole expression contains a genuinely useful scene-specific chunk.

## Red And Yellow Selection Standards

The user will not mark red or yellow content. Always infer them.

### Red = Vocabulary Assets

Choose words or short phrases that carry real learning value:
- Scene-specific nouns: `power strip`, `paper liner`, `waste plate`, `Notification Center`
- Useful action verbs or phrasal verbs: `swipe`, `dip`, `split`, `pack it up`, `start up`
- Vivid adjectives for texture, smell, taste, or state: `fluffy`, `greasy`, `aromatic`, `breezy`
- Natural collocations: `speed settings`, `tiny air pockets`, `coconut shreds`

Avoid highlighting words that are too basic by themselves unless they are part of a useful phrase.

### Yellow = Practical Expression Assets

Choose reusable expressions that a native speaker would naturally say and a Chinese-speaking learner may not produce naturally:
- Everyday action chunks: `plug it into the power strip`, `take our order`, `dip it in some sauce`
- Fixed or semi-fixed collocations: `be stuffed full of`, `be a big fan of`, `nice and breezy`
- Useful spoken formulas: `Order up!`, `When you're done using it...`, `The higher..., the stronger...`
- Scene transfer chunks: `turn the volume up`, `swipe down from the top`, `split it into two halves`

Do not select expressions only because they are easy to turn into a grammar pattern. The test is user value: "Would this feel worth learning and collecting?"

### No Overlap Between Vocabulary And Expressions

`重点词汇` and `重点表达` must be mutually exclusive:
- Do not put the same English item, exact phrase, or near-identical chunk in both modules.
- Treat small variations as duplicates: pronoun changes, tense changes, article changes, singular/plural changes, or swapping only the object do not make a new item.
- If a phrase is mainly useful as a reusable spoken chunk, keep it in `重点表达` and remove it from `重点词汇`.
- If the learning value is mainly a single word, noun phrase, phrasal verb, scene noun, adjective, or collocation, keep it in `重点词汇` and do not repeat it as a highlighted `重点表达`.
- If a long expression contains a useful vocabulary word, you may include the smaller word in `重点词汇` only when it is meaningfully different from the expression. Otherwise choose a different vocabulary item.

Examples:
- `throw away their garbage` belongs in `重点表达` when teaching "把垃圾扔掉/投放垃圾" as a natural chunk. Do not also make a `重点词汇` card for `throw away their garbage`; choose scene vocabulary such as `garbage station`, `trash can`, `food waste`, `sink`, `hygienic`, or `stink` instead.
- `take our order`, `dip it in some sauce`, `pack it up`, and `split it into two halves` are expression assets if taught as spoken chunks. Do not duplicate them as vocabulary cards.
- `filling`, `aromatic`, `waste plate`, `paper liner`, and `power strip` are vocabulary assets unless the full sentence chunk around them is the actual reusable expression.

### Extension Expressions

Use two subsections.

```xml
<h2>🌿 五、延展表达</h2>
<h3><span text-color="rgb(46,161,33)">基础</span></h3>
<grid>
  <column width-ratio="0.500000"><ul>...</ul></column>
  <column width-ratio="0.500000"><ul>...</ul></column>
</grid>
<h3><span text-color="rgb(100,37,208)">进阶</span></h3>
<grid>
  <column width-ratio="0.500000"><ul>...</ul></column>
  <column width-ratio="0.500000"><ul>...</ul></column>
</grid>
<hr/>
```

Each list item should be one bilingual expression:

```xml
<li><em>It's green and smooth.</em> 它是绿色且光滑的</li>
```

### Scenario Expansion

Use orange h3 labels and bilingual grids.

```xml
<h2>🍂 六、场景拓展</h2>
<h3><span text-color="rgb(222,120,2)">🔎 观察叶子外形</span></h3>
<grid>
  <column width-ratio="0.500000">
    <ul>
      <li><em>What shape is this leaf?</em></li>
      <li><em>The edges are smooth / serrated.</em></li>
      <li><em>It looks like an oval.</em></li>
    </ul>
  </column>
  <column width-ratio="0.500000">
    <p>这片叶子是什么形状？</p>
    <p>边缘是光滑的 / 锯齿形的</p>
    <p>它看起来像椭圆形</p>
  </column>
</grid>
```

Rules:
- English side uses bullet list.
- Chinese side uses plain paragraphs.
- Keep English and Chinese line counts aligned.

## Generation Heuristics

- Title: raw `EP47 一片叶子` becomes `EP47 一片叶子｜场景英语`.
- Vocabulary: prefer high-value action phrases, scene nouns, collocations, and sensory words. If raw focus words are Chinese, map them back to the most useful English word/phrase in the sentence pair.
- Practical expressions: choose reusable, natural chunks with real speaking value. Example: `plug it into the power strip`, `take our order`, `a big fan of`, or `When you're done using it...` is better than generic `This is...` or `Let's + verb`.
- Extensions: keep them close to the scene; do not wander into unrelated topics.
- Tone: practical, warm, everyday, parent-child friendly.

## QA Checklist

Before delivery, fetch the generated document with `--detail full` and confirm:

- Title format is `EPxx 主题｜场景英语`.
- The six h2 headings appear in the canonical order.
- Every major section is separated by `<hr/>`.
- All grids use two columns with `width-ratio="0.500000"`.
- `原视频` contains a blank paragraph/empty slot and no `点击播放本集视频` callout.
- Vocabulary callouts are blue with emoji `📌`.
- Expression callouts are yellow with emoji `💡`.
- Key English spans use `rgb(216,57,49)`.
- Part-of-speech spans use `rgb(36,91,219)`.
- Expression/chunk lines use `rgba(183,237,177,0.8)`.
- `基础`, `进阶`, `表达`, and scenario labels use their exact specified colors.
- Vocabulary examples are newly written and translated; they are not copied from the original口播.
- No exact or near-duplicate item appears in both `重点词汇` card headings and `重点表达` highlighted chunks.
- No Markdown-only tables, generic cards, or altered typography replaced the XML layout.
