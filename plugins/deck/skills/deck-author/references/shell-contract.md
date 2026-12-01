# Shell HTML contract

What a section file may contain and how `deck/shell.html` reads it. What to write is in
`.claude/rules/deck-copy.md`; design and procedure decisions are in `.claude/rules/deck-authoring.md`.
This file owns markup only.

A deck keeps its own `shell.html`: `deck-sync` only prints its diff against the template. A class this
file names that the deck's shell lacks (`.ex`, `span.tag` and `.body.stack` came in 2.1.0; `p.caution`,
`.tag.suggest`, `.anno`, `.reveal-box`, `.cover.backdrop`, `--title-weight` and the `.shot-row` zoom came in 2.2.0) renders
unstyled until its rules are ported from that diff, so check the deck's shell before using a new class.

## Contents

- Section files and inline style
- One slide
- Class vocabulary
- ralphdev-light parts
- Message layouts
- Mockups and flow diagrams
- Shell-filled reusable parts
- Panels
- Screen description card
- Motion
- Dev server edit mode

## Section files and inline style

- `deck/sections/NN-*.html` holds `<section class="slide">` blocks and nothing else. The build splices
  them into `<!-- SECTIONS -->` in `shell.html` in file-name order and puts `deck/motions/*.js` into
  `<!-- MOTION_SCRIPTS -->`. Never edit the built `deck/index.html`.
- No `<style>`, no CSS classes of your own. Use shell classes only.
- Images: reference `assets/<file>` only.
- Inline `style` is allowed only for these properties, and never on an element that carries `data-anim`
  (the dev server strips it on save; put the layout on the parent):

| Property | Where |
|---|---|
| `width`, `height`, `max-width` | any container, `figure.shot`, `.orca-win`, `.phone`, `.app-media`, an `img` or inline SVG |
| `max-height` | an `img` in a `.shot-row` (all images of one row get the same value) |
| `margin`, `margin-top`, `margin-bottom` | any container or button, for vertical rhythm |
| `grid-template-columns` | a `.split` or `.notes` that needs a different ratio (a `.convert` whose left text wraps takes `.convert.wide`) |
| `grid-column` | a `div.reveal-group` spanning a grid body (`grid-column:1 / -1`) |
| `position:absolute` + `left` + `top` (+ `width`/`height`) | only on a direct child of a `.boxflow`, in the same pixel space as its `svg.links` viewBox |

Anything else repeated twice belongs in `shell.html` as a class.

- `<br>` is allowed in two places only: inside `.lead`, at the start of the second subject when a
  two-subject lead would wrap (see deck-copy "한 줄"), and inside `.fbox` box text. Titles never take
  `<br>`; the shell balances them.
- Close every inline SVG element with an end tag (`<path ...></path>`). A self-closing `/>` is expanded
  by the browser on save and produces a diff.
- Inside panels and attributes write `<`, `>`, `&` as `&lt;`, `&gt;`, `&amp;`.

## One slide

```html
<section class="slide" data-section="S2" aria-label="S2-04 메모 앱의 로그인 흐름">
  <h2>메모 앱의 로그인 흐름</h2>
  <p class="lead">처음 로그인하면 앱이 기기마다 토큰을 따로 저장한다.</p>
  <div class="body split">
    <ul class="points">
      <li>이메일 링크를 누르면 앱이 열린다.</li>
      <li>토큰이 만료되면 다시 링크를 보낸다.</li>
      <li>로그아웃하면 그 기기의 토큰만 지운다.</li>
    </ul>
    <figure class="shot"><img src="assets/memo-app/login-link.png" alt="이메일 로그인 링크를 누른 뒤 열린 앱 화면"></figure>
  </div>
</section>
```

- `aria-label` is the slide ID plus the `h2` text.
- `data-section="S1".."Sn"` drives the footer progress line and its section text ("S2 섹션명 2 / 5" in `monitor`, "2부 섹션명" in `ralphdev-light`). Section
  names live only in the shell `SECTIONS` array. Which slides carry it is decided in deck-authoring
  ("디자인은 셸에"); a slide without it shows a dimmed progress line.
- The shell injects the footer (progress, wordmark, page number; `monitor` adds the Ralph character), the
  section number on section covers (`monitor` adds a big progress bar), and the section rows of the agenda.
  Never write them.
- Runtime elements are `deck-*` elements or classes with `data-runtime`. Never write `deck-` or
  `data-runtime` in a section file. Authoring classes have no prefix.

## Class vocabulary

| Slide type | Structure |
|---|---|
| Cover | `monitor`: `section.slide.cover > header.brandbar(img.monogram + img.wordmark) + h1 + p.subtitle + div.cover-ralph > img`. `ralphdev-light`: see below |
| Agenda | `h2 + ol.agenda`. The shell adds one row per `SECTIONS` entry. Extra rows only: `li > span.no + h3`; a row before the sections is `li.pre`. Up to 5 rows stack in one column; 6–8 rows go to two columns of 4. Past 8 rows, or `li.pre` with 6 or more sections, the shell's agenda CSS has to change first |
| Tech stack | right after the agenda, no `data-section`, no `span.kind`: h2 + a `.boxflow` in the stack-diagram look (mockups-motion "Stack-diagram look"), 3–6 boxes, tools with one role share a box with their logos side by side, lines show what passes between tools. `.body.stack > .card > span.icon(img) + h3 + p` cards only when the tools pass nothing to each other. The only slide that names every tool |
| Section cover | `section.slide.section-cover[data-section] > h2 + p.lead`. No logos |
| Concept | `h2 + .body > ul.points`, or `.flow > .flow-step(strong + text)`; `.split` puts a figure beside it |
| Procedure | `h2 + .body > ol.steps > li`; a command goes in `pre.code` inside the `li` |
| Capture | `.body.split > (ul.points, figure.shot > img)`. Text longer than the image: `.split.wide-text`. Wide capture: `figure.shot` (inline `height`) then `.notes > p + p`. Several captures side by side: `.shot-row > figure(.off) > img + figcaption` (top-aligned). A box and arrow over a capture: `span.anno` (below). Every `figure.shot` and `.shot-row figure` zooms on click. Files and their `captures.md` log: deck-authoring "화면은 목업으로" |
| Compare | `.body.compare > .col(.off/.on) > h3 + p`; `.on` on the column this deck uses. Numbers: `table.data` (`th.num`, `td.num`, `tr.hl`) |
| Checkpoint | `span.kind` "체크포인트" `+ h2 + .body > ol.checklist > li` |
| Misconception | `span.kind` "오해 바로잡기" `+ h2 + .body > ul.points` |
| Prompt | `span.kind` "프롬프트" `+ h2 + .body > pre.code.scroll` (long text scrolls inside the box) |
| Closing | no `data-section`, no `span.kind`; `h2 + .body > ul.points` or a `.statement` |

Slide label: one `span.kind` immediately before `h2` on a practice slide ("실습 · …") or a checkpoint,
misconception or prompt slide, or "강사 시연" on a slide the instructor shows and learners may repeat;
concept and case slides take none. Wording is in deck-copy ("듣는 사람 자리에서"). `deck-check` enforces both,
matching `<span class="kind">` literally, so the label takes no other attribute.

Example tag: a slide whose result differs per learner (an example clone, a rehearsal run) shows a muted
"예시" tag. With a label, put `ex` on the section (`<section class="slide ex" ...>`) and the shell draws the tag
beside `.kind`; without one, put `<span class="tag">예시</span>` right before the `h2`. The tag is one word on
the label line, not the banned chip row (`class="tags"`).

Proposal tag: a slide whose content the audience has not approved yet (a proposed title, a plan awaiting a
decision) takes `<span class="tag suggest">제안</span>` right before the `h2`, drawn in the accent colour.

Shared classes:

| Class | Use |
|---|---|
| `.lead` | one or two sentences under the title |
| `.body` | fills the remaining height; a paragraph-only body is centered vertically, a body whose only child is `ul.points`, `ol.steps` or `ol.checklist` sits right under the title with larger items |
| `.split` | `.even`, `.wide-text` |
| `code` | inline command or field |
| `.tname` | a table name over a `table.data` or inside an `.fbox`: `<p class="tname"><code>posts</code>게시물</p>` |
| `s` | an old value kept beside its replacement, e.g. the last child of a `.swap`: `<span><s>old</s> <span class="accent">new</span></span>` |
| `pre.code` | `span.k` highlight, `span.c` comment |
| `pre.code.prompt` | a natural-language prompt for an agent (Korean prose): body font instead of mono, so word spacing stays normal. A command stays plain `pre.code` |
| `.accent` | the accent-colour text of deck-copy "표기는 하나로" |
| `.key` | the yellow emphasis of the same rule |
| `.mark` | see below |
| `.logos` | a logo row under the text (`span.logos`) |
| `.warn` | red text for a dangerous choice copied from a real menu or message, such as a "full access" option the audience must not pick; never for emphasis |
| `.row` | mockups or figures side by side, centered as a group, each child keeping its own width; use it instead of a `.boxflow` without lines |

`.mark` is a highlighter band under a phrase (`span` inside `p`/`li`), never with a `.key`; how many and where is
deck-copy's 형광펜 rule. Outline notation: `==구절==`.

`p.caution` is a warning line: `<p class="caution">※ 조건 <span class="mark">놓치면 안 되는 결과</span>.</p>`,
the last child of `.body` (or of a `.split` column). The `※ ` is typed in the text, so the outline and the copy
check see it; the shell only spaces the line from the content above (no inline `margin-top`). In a table cell
write `※` and the `.mark` inline without the class. The shell inverts every
`img[src*="logos/icon-"]` (line icons stroked with `currentColor`); never name a brand logo `icon-*`.

`figure.cut > img` is a small pixel-art cut pinned bottom-right, placed as the sibling after `.body`.
Where and how often is decided by the `deck-assets` skill.

Not used: `p.source` (source line) and `ul.tags` (cover tag chips), even if the shell still styles them.
Sources go in a panel.

### Capture parts

```html
<div class="shot-row">
  <figure><span class="anno"><img src="assets/demo/run-20261105.png" alt="... 입력창에 상자와 화살표 표시"><svg class="anno-mark" viewBox="0 0 1710 1006" preserveAspectRatio="none" aria-hidden="true"><rect x="338" y="898" width="574" height="66" rx="22"></rect><path d="M120 931 H300"></path><polygon points="298,909 334,931 298,953"></polygon></svg></span><figcaption>1. 사이트를 띄워 달라고 하자 오른쪽 창에 열렸다</figcaption></figure>
  <figure><img src="assets/demo/pick-20261105.png" alt="..."><figcaption>2. 번호를 골라 고칠 내용을 썼다</figcaption></figure>
</div>
```

- `span.anno > img + svg.anno-mark` marks where to click on a capture without editing the PNG. The `viewBox` is
  the image's pixel size and `preserveAspectRatio="none"`, so `rect` (box), `path` (arrow shaft) and `polygon`
  (arrowhead) take the capture's own pixel coordinates and stay on the spot at any size and when zoomed. The shell
  strokes them in the highlight colour. Say the mark in the `alt` text. One or two marks per capture.
- In `figure.shot` the annotated image is bounded by the figure's box, so that figure needs a definite size: a
  `.split` column or `.body` gives one; inside a `.row` give it an inline `width` and `height`.
- `.shot-row` captures start on one top line, whatever their ratio or caption length.
- A click on any `figure.shot` (not `.brief` or `.pending`) or `.shot-row figure` toggles `.zoomed`: the capture
  covers the slide, a second click closes it, and a slide change or print closes it. A link in a caption opens the
  link instead. It is CSS and one click handler, so it works from `file://` too.

### Reveal box

A demo prompt the presenter opens on the slide itself, without a panel:

```html
<div class="reveal-box">
  <button type="button" class="reveal-btn" aria-expanded="false">시연 프롬프트 펼치기</button>
  <div class="reveal-body">
    <pre class="code" data-label="1. 연습용 브랜치">연습용 브랜치를 새로 만들어서 그 브랜치로 옮겨 줘.</pre>
    <pre class="code" data-label="2. 되돌리기">방금 바꾼 것 되돌려 줘.</pre>
  </div>
</div>
```

- The button has no `data-panel`; a click folds or unfolds `.reveal-body` and sets `aria-expanded`. Every
  `pre.code` inside keeps its copy button. Each visit to the slide starts folded.
- `?static=1` renders it open and print/PDF shows it open with the button hidden, so the handout carries the
  prompts. Keep the open body inside the slide: two or three short `pre.code`; longer text goes to a panel.
- Use it where the prompt must be on screen during the demo; a prompt read on its own stays a panel.

**Every copyable command or prompt is one `pre.code`**, on a slide or in a panel. The shell draws it as a
terminal window and puts the copy button in its bar. Write only `<pre class="code">원문</pre>`; add
`data-label="PowerShell"` to name the bar. `.term` is for expected-output mockups that are not copied.

## ralphdev-light parts

The `ralphdev-light` shell keeps every class above and adds or changes these. Its colours and fonts come from
`deck/brand/tokens.css` (plugin-owned, overwritten by `deck-sync`); its brand rules are in
`.claude/rules/deck-design.md`.

| Part | Markup | Rule |
|---|---|---|
| Cover | `section.slide.cover > div.wordmark + h1 + p.subtitle`, optional `p.date` (the report date, placed bottom right) and `figure.cover-art > img` (one 3D icon or illustration) | `.key` on one phrase of the `h1`; the wordmark is text (`ralphdev`) in Gasoek One whatever the title font, the shell adds the coral dot |
| Title font | `--display` and `--title-weight` in the shell's `:root` | default NanumSquare ExtraBold 800 (`var(--rd-title)`); the heavier brand look is `--display: var(--rd-display); --title-weight: 400` (Gasoek One). Change both together, in `shell.html` only |
| Title with English | `<h2>검사와 렌더 <span class="en">Check</span></h2>` | the English half is light grey body text |
| Section cover | `section.slide.section-cover[data-section] > figure.icon > img`, optional `h2` + `p.lead` | the shell writes "SECTION n" and the section name from `SECTIONS` (with its optional `en`); the icon goes above them |
| Edge capture | `figure.shot.bleed > img` with a sibling `div.ask > small(프롬프트) + text` | the capture starts at x 420 and runs off the right edge; the prompt box sits over its top-left; one per slide |
| Icon flow | `.body > .iconflow > .node(img + strong + p)` | 3D icon cells from `deck-assets`, 3-5 nodes, the shell draws the coral joins |
| Math | `<math alttext="LaTeX">…</math>` inline, or `div.equation > math[display=block]` | `alttext` holds the LaTeX the outline carries; `check_outline` compares that, not the MathML text. Use `&#x2212;` for minus |

Both templates also take `section.slide.cover.backdrop`: a soft gradient toward `--well` with a `--rule` grid
that fades out behind the title. No glow, neon or extra colour; one class, nothing to write inside. `monitor`
sets `--title-weight: 600` (Plex KR SemiBold); 400 is its lighter option.

The footer shows "N부 섹션명" over the progress line, then the text wordmark and the page number on one line.
Labels are plain coral text above the `h2`, never a pill.

## Message layouts

`.statement` and `.quote` go on `section.slide`; `.versus`, `.hero-num`, `.grid4` (and `.stack`, see the slide table) go on `.body`. Layout is
on the containers only, so any child may carry `data-anim`. All five center vertically and end above
y 900 when the counts below hold. These counts are the per-layout exceptions to the deck-copy 3–5 rule.

| Layout | Use | Counts |
|---|---|---|
| `.statement` | one conclusion sentence or an opening question, 98px, centered. `h2 + p.sub` (optional, one line). No `.body`, no `span.kind` | one per section at most; title within two lines; no `<br>`. When the balanced break splits a phrase, join its words with `&nbsp;` in the `h2` only (outline and aria-label keep plain spaces) and re-render |
| `.versus` | two parties side by side. `.body.versus > .side > h3 + ul.points` | exactly 2 `.side`; 2–4 items per side; `.side.on` on one side or none |
| `.hero-num` | a remembered word or a verified number. In a report deck only after a slide that shows what was counted (an example or a figure); audit counts go to the appendix. `.body.hero-num > div > strong + p` | 2–3 items; with 3, `strong` fits about 5 Hangul or 8 Latin characters |
| `.quote` | a verified external quote. `blockquote > p` then sibling `p.cite > a` | within 3 lines; longer goes to a `data-kind="text"` panel |
| `.grid4` | four items of equal weight, 2×2. `.body.grid4 > .card > span.icon + h3 + p` | exactly 4 cards; `span.icon` optional |

`.statement` and `.versus` are the only slides whose title may state the conclusion (deck-copy "사실만").

```html
<section class="slide statement" data-section="S3" aria-label="S3-09 배포 전 확인은 사람이 한다">
  <h2>배포 전 확인은 <span class="key">사람이 한다</span></h2>
  <p class="sub">에이전트는 체크리스트를 채우고 사람은 결과를 보고 승인한다</p>
</section>
```

```html
<section class="slide" data-section="S3" aria-label="S3-10 사람은 완료 기준을 정하고 AI는 그 기준대로 만든다">
  <h2>사람은 완료 기준을 정하고 AI는 그 기준대로 만든다</h2>
  <div class="body versus">
    <div class="side on">
      <h3>사람</h3>
      <ul class="points">
        <li data-anim="item">완료 기준을 적는다</li>
        <li data-anim="item">결과를 기준과 대조해 merge한다</li>
      </ul>
    </div>
    <div class="side">
      <h3>AI</h3>
      <ul class="points">
        <li data-anim="item">티켓을 구현하고 테스트한다</li>
        <li data-anim="item">리뷰 지적을 반영한다</li>
      </ul>
    </div>
  </div>
</section>
```

- `.versus` vs others: before/after of one thing is `.compare`; numbers are `table.data`. A button row
  under the sides is `div.reveal-group` with `style="grid-column:1 / -1"`.
- `.hero-num`: `strong` is 122px with 2 items and 98px with 3. One `span.key` inside a `strong` at most.
- `.quote`: keep an English original as is; a translation may follow as a second `p` inside
  `blockquote`. The cite name links to the original. The shell draws the opening quote mark.
- `.grid4`: `h3` is one word or noun phrase in the same form across all four; `p` is one line.
  `span.icon` is a 64×64 cell holding a line-icon SVG (`viewBox="0 0 64 64"`, stroked by the shell) or an
  `img` from `assets/logos/`. Ordered items are `ol.steps`; a flow is `.boxflow`.

## Mockups and flow diagrams

| Class | Draws | Structure |
|---|---|---|
| `.term` | terminal output, not copied | `.term > .bar(i, i, i, span title) + pre`; in `pre`: `span.p` prompt, `span.m` muted, `span.ok` success |
| `.tr-win` | chat window | `.tr-win > .bar + .msg.user + .msg.agent`; `.msg > span.who` for the speaker |
| `.orca-win` | ADE/IDE window with three columns | `.orca-win > .orca-side + .orca-main + .orca-panel`. Side: `.orca-head(i×3 + b)`, `.orca-search`, `.orca-nav`, `.orca-label`, `.orca-repo(.orca-badge)`, `.orca-wt(.on)`. Main: `.orca-tabs > span(.on)`, `pre.orca-term(.orca-p, .orca-ok, .orca-dot)`, `.orca-status`. Panel: `.orca-tabs`, `.orca-tree(.d1, .d2, .m, .u > em)`, `.orca-sc(.orca-sc-row, .orca-pr)`. Inline `height` sets the size; add `role="img"` and an `aria-label` |
| `.flow` | static steps in a row | `.flow > .flow-step > strong + text` |
| `.boxflow` | boxes joined by lines | `.boxflow > svg.links + .fbox(.on, .off, .frame) > strong + text + span.out` |
| `.browser-win` | a web page in a browser frame | `.browser-win > .bar(i, i, i, span.url) + .page`; states (`.page.raw`, `.page.before`, `.swap`, `.cursor`) in `references/mockups-motion.md` |
| `.phone` | a mobile app screen in a phone frame | `.phone > .app-top + content + .app-tabs`; content parts `.app-avatars`, `.app-card`, `.app-profile`, `.app-btn`, `.app-grid`. Markup, sizes and adding a part in `references/mockups-motion.md` |

`.boxflow` rules:

- Boxes are HTML (`.fbox`); lines are `path` elements in `svg.links`, which covers the whole `.boxflow`
  (`position:absolute; inset:0`). Arrowheads are short `path`s too, never a `→` glyph.
- The shell centers box text horizontally and vertically; `.fbox.frame` keeps its name tag top-left.
- Line convention: a request is a solid path with an arrowhead; a response is a dashed path
  (`stroke-dasharray="8 8"`) with an arrowhead; a blocked request ends in an ✕ (two short crossing paths).
  An arrow between tables points from the table that holds the number to the table whose id it names.
- `svg.links rect` is a highlight box (no fill, accent stroke); `stroke-dasharray` makes it dashed and
  `data-width` grows it in `hops`. A positioned child `div` may hold a `table.data` under such boxes.
- A row of boxes flows by flex. For a free layout, set the outer `.boxflow` height and place each box
  in its own child `.boxflow` with inline `position:absolute;left;top;width;height`, in the same pixel
  space as the `svg.links` `viewBox` (`viewBox="0 0 1680 350"` for a 1680×350 box). The outer `.boxflow`
  carries an inline `width` equal to the viewBox width whenever it sits in a column narrower than 1680px
  (a `.split` side): otherwise the svg is scaled and centered and the paths drift off the boxes. Moving a box means
  recomputing its paths.
- `svg.links` (`z-index: 0`) always paints under `.fbox` (`z-index: 1`), so a hop dot passes behind a box.
  Against a mockup with no `z-index` (a `.phone` beside another) it paints in DOM order: put the
  `svg.links` last in the `.boxflow` when the dot travels over the mockup; first, it passes behind it.
- More than 5 boxes: split the slide (deck-authoring). `.fbox.on` marks the box the slide is about.
  A shell-filled overview diagram (below) is exempt.
- `.fbox.off` dims a box that is down in the end state; `.fbox.frame` drops the fill of a grouping box.
- A logo goes inside `strong` before the title (`<strong><img src="assets/logos/..." alt="">DNS</strong>`);
  a logo row under the text is `span.logos`. Line labels are `text` in `svg.links` (centered on `x`).
- One real case under the flow: `p.flow-case > img + text` (one line) in its own positioned child
  `.boxflow`. A positioned child may also be a plain `div` holding a `.browser-win` or a `.phone`
  (give the `div` the same `width`/`height` as the mockup).
- Two mockups side by side with no lines between them are a `.row`, not a `.boxflow`.
- `data-anim` goes on `.fbox` or on SVG children, never on the positioned wrapper.

## Shell-filled reusable parts

The way to reuse one diagram on 3 or more slides (an overview map marking the current part). The section
writes one placeholder, `<div class="overview" data-now="2"></div>`; the shell fills it like the agenda
rows. Data attributes carry all that differs per slide.

- The shell holds the part's CSS and its markup (a JS array or function next to `SECTIONS`), inserted in
  the `slides.forEach` loop with `data-runtime` on every inserted element so edit-mode saves drop it.
  Document the part and its attributes in `.claude/rules/deck-local.md`.
- An overview diagram is exempt from the 5-box rule; the per-part slides it leads to keep it.

## Panels

```html
<section class="slide" data-section="S2" aria-label="S2-06 도구 3개의 설치 확인">
  <span class="kind">실습 · 설치 확인</span>
  <h2>도구 3개의 설치 확인</h2>
  <button class="reveal-btn qa" data-panel="q-s2-06" aria-label="세션 질문 보기">Q&amp;A</button>
  <div class="body">
    <ul class="points"><li>버전 확인 명령으로 3개가 모두 설치됐는지 본다.</li></ul>
    <div class="reveal-group">
      <button class="reveal-btn" data-panel="p-s2-06">명령 보기</button>
      <button class="reveal-btn" data-panel="p-s2-06-tip">자주 하는 실수</button>
    </div>
  </div>
  <template class="panel" id="p-s2-06" data-kind="text" data-title="설치 확인 명령">
    <pre class="code" data-label="터미널">git --version
uv --version
gh --version</pre>
  </template>
  <template class="panel" id="p-s2-06-tip" data-kind="text" data-title="자주 하는 실수">
    <p>설치한 뒤 터미널을 새로 열지 않으면 PATH가 갱신되지 않는다.</p>
  </template>
  <template class="panel" id="q-s2-06" data-kind="qa" data-title="이미 설치돼 있으면 어떻게 하나요?">
    <p><strong>질문</strong> 이미 설치된 도구도 다시 설치해야 하나요?</p>
    <p><strong>답</strong> 버전이 출력되면 그대로 쓰고 없는 것만 설치합니다.</p>
  </template>
</section>
```

- Trigger: `button.reveal-btn[data-panel="<id>"]` opens `<template class="panel" id="<id>">` on the same
  slide. Ids are unique in the deck and contain the slide ID.
- `data-kind` is `prompt`, `qa` or `text`; `data-title` is the panel title.
- Prompt and command panels open from a labelled button in the body flow. Two or more buttons on one
  slide go in `div.reveal-group`; loose buttons in a centered text body stack and cover the title.
- A prompt sent as two separate messages stays one panel: the outline's source block separates the messages
  with one blank line, and the panel holds one `pre.code` per message (each gets its own copy button).
- Q&A uses `button.reveal-btn.qa` (`Q&amp;A`, small circle top-right) with an `aria-label`.
- A quoted source inside a panel is `blockquote > p`; the shell draws it apart from the body text (left rule,
  well background, smaller grey text), so do not restyle it.
- The shell gives every `pre.code` a copy button; the copied text is the original without `span.k`,
  `span.c` or button text. A `prompt` panel without `pre.code` copies its whole body from the title bar.
- `<template>` does not render, so it never affects overflow, captures or edit-mode saves. The shell
  mounts `deck-panel` on open and removes it on close. Esc, outside click and the close button close
  it; arrow keys pause and focus stays inside; focus returns to the trigger.
- `?static=1` and print never open panels; print also hides the trigger buttons.
- The panel list for the deck lives in the outline's panel column (deck-authoring "원문은 패널로").

## Screen description card

Stands in for a capture that has not arrived. Same slot and size as `figure.shot`; the shell draws the
screen icon.

```html
<figure class="shot brief" style="height:560px">
  <h3>이 화면에서 확인할 것</h3>
  <ul class="points">
    <li>왼쪽 목록에 오늘 받은 항목이 날짜순으로 보인다.</li>
    <li>오른쪽 위 상태 표시가 완료로 바뀐다.</li>
  </ul>
</figure>
```

- 2–3 items naming what is visible where.
- When the capture arrives, drop `brief` from `class` and replace the inside with
  `<img src="assets/<file>" alt="...">`. Keep the inline `style` so the layout does not move.

## Motion

- `data-motion="<name>"` on a slide runs `window.DECK_MOTIONS[name](slide)` on entry; it returns one GSAP
  timeline. One timeline per slide.
- Each motion lives in its own `deck/motions/<name>.js`:

  ```js
  window.DECK_MOTIONS = Object.assign(window.DECK_MOTIONS || {}, {
    loginFlow(slide) {
      const tl = gsap.timeline();
      tl.from(slide.querySelectorAll('[data-anim="node"]'), { opacity: 0, y: 16, stagger: 0.4 });
      return tl;
    },
  });
  ```

  Do not add functions to the shell's own `MOTIONS` object.
- Use `from`/`fromTo` only, so the authored HTML is the end state. Without GSAP, or if a motion throws,
  the slide still shows its content. `prefers-reduced-motion: reduce` shows the end state at once.
- Every moving element carries `data-anim`. Never give it `style` or `transform` directly; on save the
  dev server strips `style`, `transform` and `data-svg-origin` from `data-anim` elements.
- `data-anim` alone does nothing; the slide needs `data-motion`.
- Render QA uses the end state: `?static=1` or `window.presentation.finishMotion()`.
- **A turn-revealed `fromTo` uses `immediateRender: false`.** `fromTo` applies its from-values when the
  timeline is built, so visible from-values show the element at frame 0, before its turn. Keep the
  default only for an earlier state that should show from the first frame. The render sees only the end state.
- `deck/motions/basic.js` ships `loop`, `convert` and `hops`; use them before writing a motion file.
  Earlier states and the `hops` attributes are in `references/mockups-motion.md`.

## Dev server edit mode

The dev server rebuilds from `sections/*.html` on every request (no watcher; reload after editing). The
plugin script that starts it is documented in the `deck-check` skill.

- `E` or the small top-left badge turns on `contenteditable` for the text elements of the current slide
  and freezes motion at its end state. `Ctrl+S`/`Cmd+S` writes that section back to its
  `sections/*.html` file.
- Only the dev build carries `data-src`/`data-idx` and the edit script; the deployed `index.html` never
  does.
- On save the server strips `data-runtime` elements, `active`/`visible`/`aria-hidden`,
  `contenteditable`/`spellcheck`, `zoomed`, open `deck-panel` elements and GSAP attributes on
  `data-anim` elements. `<template>` blocks are saved as received.
- Not editable in place: shell-injected rows (agenda sections), elements holding `pre.code`, and panel
  text inside `<template>`. Edit those in the section file.
- Text edited here must also be copied into `deck/outline.md`.
