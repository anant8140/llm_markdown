# llm_markdown

[![pub](https://img.shields.io/pub/v/llm_markdown.svg)](https://pub.dev/packages/llm_markdown)
[![points](https://img.shields.io/pub/points/llm_markdown)](https://pub.dev/packages/llm_markdown/score)
[![likes](https://img.shields.io/pub/likes/llm_markdown)](https://pub.dev/packages/llm_markdown/score)
[![CI](https://github.com/anant8140/llm_markdown/actions/workflows/ci.yml/badge.svg)](https://github.com/anant8140/llm_markdown/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Streaming Markdown widget for Flutter chat apps that show AI replies from
ChatGPT, Gemini, Claude, Ollama or any other LLM, as the text arrives.

**[Try the live demo in your browser](https://anant8140.github.io/llm_markdown/)**

<img src="https://raw.githubusercontent.com/anant8140/llm_markdown/main/doc/demo.gif" width="320" alt="A reply streaming in: a thinking section, an alert, a code block, a drawn diagram, math, a table and a checklist">

If you render a streaming reply with a regular Markdown widget, the whole
text is parsed again on every chunk. That gets slow on long answers, you see
raw `**` and backticks until the closing ones arrive, and code blocks flicker
when they get highlighted.

This package fixes that:

- Only the last unfinished block is parsed again. Finished blocks are built
  once and cached.
- Unfinished syntax is closed before rendering, so `**bold`, an open code
  fence or a half-typed `[link](https://...` already looks right. Tables show
  up once the header row is done.
- Text is revealed at a steady speed instead of in bursts, and it speeds up
  if it falls behind.
- Code blocks have a copy button and get syntax highlighting once closed.
- LaTeX math: `$...$`, `\(...\)`, `$$...$$` and `\[...\]`. Prices like
  "$5 and $10" are left alone.
- Reasoning from `<think>...</think>` (DeepSeek, Qwen, ...) or from a separate
  reasoning stream goes into a collapsible "Thought for 12s" section.
- The newest characters fade in as they appear.
- Screen readers don't read half sentences; the reply is announced once
  it's done. Arabic, Hebrew and other right-to-left text gets the right
  direction per paragraph, even in a left-to-right app.
- Optional auto-scroll that stops when the user scrolls up to read, and a
  "jump to latest" button.
- GitHub extras: alerts (`> [!NOTE]`), footnotes, task lists, tables,
  `<details>`, plus citation chips (`[1]`), `==highlight==`, `||spoiler||`,
  `:emoji:` and a few safe HTML tags.
- Code blocks with line numbers, wrapping, collapsing, 13 themes and your
  own header buttons, in a code font that comes with the package.
- Mermaid flowcharts, state, class, sequence and ER diagrams, gantt charts,
  mindmaps, timelines and pie charts are drawn, and SVG images too.
- A selectable area with a menu for your own actions ("Ask about this").
- Find-in-chat highlighting, a table of contents, image zoom, previews with
  `maxLines`, and a sliver mode for very long replies.
- Your own syntaxes and widgets for any element.
- Depends only on `flutter/widgets.dart`, so it works with `material_ui`, the
  old `flutter/material.dart`, Cupertino or no design library at all.

It doesn't talk to any model API. You give it text, it renders it.

## Install

```sh
flutter pub add llm_markdown
```

## Usage

With a controller:

```dart
final controller = StreamingMarkdownController();

// build()
StreamingMarkdown(controller: controller)

// when the reply comes in
await for (final chunk in model.generate(prompt)) {
  controller.append(chunk);
}
controller.complete();
```

`controller.addStream(stream)` does the loop for you. `controller.text` has
the full markdown, e.g. for a "copy reply" button.

Straight from a stream:

```dart
StreamingMarkdown.stream(replyStream)
```

A stream can only be listened to once, so inside a `ListView` (items get
disposed when they scroll away) keep a controller per message instead.

Or from text you already keep in your state:

```dart
StreamingMarkdown.text(message.text, isComplete: message.done)
```

If the new text starts with the old one, only the added part is processed.

### Math

Formulas are found and kept intact while they stream; drawing them is up to
you, so you can pick the math package. With
[`flutter_math_fork`](https://pub.dev/packages/flutter_math_fork):

```dart
StreamingMarkdown(
  controller: controller,
  mathBuilder: (context, tex, display) => Math.tex(
    tex,
    mathStyle: display ? MathStyle.display : MathStyle.text,
  ),
)
```

A formula that is still arriving shows its source until it's closed. Without
a `mathBuilder` the source is shown.

### Thinking

If the reply starts with `<think>...</think>`, that part goes into a section
above the answer. It shows "Thinking..." while it streams and "Thought for
Ns" after. For APIs that send reasoning separately:

```dart
controller.appendThinking(reasoningChunk);
controller.append(answerChunk);
```

`showThinking: false` drops it, `thinkingInitiallyExpanded: true` opens it,
and `thinkingLabel` changes the title (e.g. to translate it).

### Chat list

```dart
SelectionArea(
  child: ListView(
    controller: scrollController,
    children: [
      for (final message in messages)
        StreamingMarkdown(
          controller: message.controller,
          autoScrollController: scrollController,
        ),
    ],
  ),
)
```

`SelectionArea` comes from your design library and makes the text
selectable. With `ListView(reverse: true)` you don't need
`autoScrollController`.

## Options

| Option | Default | |
| --- | --- | --- |
| `smoothing` | `Smoothing.adaptive()` | also `.none()`, `.gentle()`, `.fast()`, `.typewriter()`, `.wordByWord()`; `fadeLength: 0` turns the fade off |
| `revealLimit` | – | show text only up to this position, for replies read aloud; see [Reading replies aloud](#reading-replies-aloud) |
| `style` | from context | see [Styling](#styling) |
| `onLinkTap` | – | called with the link URL |
| `allowedLinkSchemes` / `allowedImageSchemes` | http, https, mailto, tel / http, https | other links show as text |
| `onCitationTap` | – | called with `1` for a `[1]` chip |
| `imageBuilder` | `Image.network` | |
| `onImageTap` / `zoomImages` | – / `true` | a tap opens the image full screen with pinch-to-zoom |
| `codeBlockBuilder` | built-in | return `null` to fall back to the default |
| `codeBlocks` | `CodeBlockOptions()` | see [Code blocks](#code-blocks) |
| `highlightCode` | `true` | |
| `mathBuilder` | – | draws LaTeX, see above; without it math shows as Unicode (`x²`, `α`) |
| `showThinking` / `thinkingInitiallyExpanded` / `thinkingLabel` | `true` / `false` / English | |
| `showToolCalls` / `toolCallBuilder` | `true` / – | the lines for the tools the model calls |
| `showToolCallArguments` | `true` | say what a tool call is about on its line |
| `tableBuilder` | – | wrap tables, with their cells as text, for a "Copy as CSV" button |
| `showCursor` / `cursorStyle` | `true` / block | also bar, underline, dots |
| `placeholder` | – | shown until the first text arrives, e.g. `MarkdownShimmer()` |
| `errorBuilder` | – | shown after `controller.completeWithError(error)` |
| `onComplete` / `onTextChanged` | – | |
| `tapToSkip` | `false` | a tap shows the rest of the reply at once |
| `updateInterval` | every frame | rebuild less often on slow phones |
| `fadeBottomEdge` | `false` | fade the last line while text arrives |
| `newlinesAsBreaks` | `false` | treat a single newline as a line break |
| `autoScrollController` | – | follow the reply while at the bottom |
| `headings` | – | a `MarkdownHeadings` for a table of contents |
| `searchQuery` / `searchHighlightColor` | – | marks matches, ignoring case |
| `maxLines` / `fadeOverflow` | – / `true` | previews |
| `sliver` | `false` | builds blocks lazily inside a `CustomScrollView` |
| `syntax` | everything on | `MarkdownSyntax(dollarMath: false, ...)`, your own syntaxes |
| `elementBuilders` | – | your widget for any element, by tag |
| `diagrams` | `true` | draw finished ` ```mermaid ` blocks |
| `announceWhenDone` | `true` | screen readers read the reply when it ends |
| `detectTextDirection` | `true` | per-paragraph direction from the first letter |

The controller can `pause()`, `resume()`, `skipAnimation()` and `replay()`,
and reads model streams directly:

```dart
// the raw bytes of a streaming response, reasoning included
await controller.addOpenAIStream(response.stream);
await controller.addAnthropicStream(response.stream);
await controller.addGeminiStream(response.stream); // streamGenerateContent?alt=sse
await controller.addOllamaStream(response.stream); // /api/chat or /api/generate
```

`addOpenAIStream` also reads the OpenAI-compatible endpoints of other
providers, such as Ollama's `/v1/chat/completions`, OpenRouter, Groq and
DeepSeek.

### A whole chat screen

[llm_markdown_chat](https://pub.dev/packages/llm_markdown_chat) gives the
screen around the replies: message list, input box, send and stop, copy
and try again, with any model:

```dart
final chat = LlmChatController(
  onReply: (prompt, reply, history) async {
    final response = await client.send(buildRequest(history, prompt));
    await reply.addOpenAIStream(response.stream);
  },
);

LlmChatView(controller: chat)
```

### Firebase AI and the Flutter AI Toolkit

With Firebase AI Logic (`firebase_ai`), add
[llm_markdown_firebase_ai](https://pub.dev/packages/llm_markdown_firebase_ai)
and hand it the response stream:

```dart
final model = FirebaseAI.googleAI().generativeModel(model: 'gemini-2.5-flash');
controller.addFirebaseAIStream(model.generateContentStream([Content.text(prompt)]));
```

In `LlmChatView` from `flutter_ai_toolkit`, show the replies with
`llm_markdown` through `responseBuilder`. The toolkit gives only the text so
far, so `completeAfter` counts a reply as done once it stops growing:

```dart
LlmChatView(
  provider: provider,
  responseBuilder: (context, response) => StreamingMarkdown.text(
    response,
    completeAfter: const Duration(seconds: 1),
  ),
)
```

### Tool calls and sources

When the model calls a tool (a web search, one of your functions), the
adapters record it in `controller.toolCalls`, and the reply shows a line for
it at the top: "Using web search…", then "Used web search". Change the words
with `MarkdownLabels(toolCall: ...)`, build the line yourself with
`toolCallBuilder`, or hide it with `showToolCalls: false`.

The line also says what the call is about, as the model writes it: "Using
web search  Paris weather". That is `MarkdownToolCall.summary`, the first
text among the call's arguments, read while they are still arriving
(`argumentsSoFar`); `showToolCallArguments: false` leaves it out.

Pages the model cites go to `controller.sources`. With Anthropic, `[1]`
chips are put after the text each source supports; OpenAI's text already
carries its links, and Gemini's grounding gives the pages without marks in
the text. Source `n` is `sources[n - 1]`:

```dart
StreamingMarkdown(
  controller: controller,
  onCitationTap: (n) => launchUrl(Uri.parse(controller.sources[n - 1].url!)),
)
```

Without an adapter, call `startToolCall`, `addToolCallArguments`,
`finishToolCall` and `addSource` yourself.

### Code blocks

```dart
StreamingMarkdown(
  controller: controller,
  codeBlocks: CodeBlockOptions(
    lineNumbers: true,
    collapseAfterLines: 30,
    highlightWhileStreaming: true,
    actionsBuilder: (context, code, language) => [
      if (language == 'python') TextButton(onPressed: () => run(code), child: Text('Run')),
    ],
  ),
  style: StreamingMarkdownStyle.of(context).copyWith(codeTheme: CodeThemes.githubDark),
)
```

`wrapLines` wraps long lines instead of scrolling sideways, and
`copyButtonBuilder` replaces the copy button. Code is set in JetBrains Mono,
which comes with the package (about 270 KB in your app), so it looks the
same on every platform. For another font, pass `monospace:` to
`StreamingMarkdownStyle.fromColors`.

### Tables

Tables scroll sideways when they are wider than the reply. `tableBuilder`
wraps a table and gets its cells as text:

```dart
StreamingMarkdown(
  controller: controller,
  tableBuilder: (context, table, data) => Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: [
      TextButton(
        onPressed: () => Clipboard.setData(ClipboardData(text: data.toCsv())),
        child: const Text('Copy as CSV'),
      ),
      table,
    ],
  ),
)
```

`toCsv()` quotes cells that need it, and `toTsv()` pastes into spreadsheets
as cells. Both put a `'` before a cell a spreadsheet would run as a formula
(`=SUM(...)`), since the text comes from a model.

### Long replies and chats

```dart
final headings = MarkdownHeadings();

StreamingMarkdown(controller: controller, headings: headings, searchQuery: query);

// a table of contents
for (final heading in headings.headings)
  GestureDetector(onTap: () => headings.scrollTo(heading.id), child: Text(heading.text));

// over the chat list, in a Stack
JumpToLatest(
  controller: scrollController,
  content: controller,
  builder: (context, jump) => FilledButton(onPressed: jump, child: Text('New messages')),
)
```

Headings get GitHub's ids, so `[Setup](#setup)` links scroll too. For a
reply with thousands of lines, `sliver: true` puts the blocks straight into a
`CustomScrollView` and builds only those on screen.

### Reading replies aloud

When a reply is also spoken, `revealLimit` keeps the screen behind the
voice: the whole reply streams in and is parsed as usual, but text shows
only up to the position you give.

```dart
final spoken = ValueNotifier(0);

StreamingMarkdown(
  controller: controller,
  revealLimit: voiceOn ? spoken : null, // null: shown as usual
);

// from your text-to-speech progress, a position in controller.text
spoken.value = endOfSentenceBeingSpoken;
```

The position counts in `controller.text`, the Markdown, so if you speak
the reply sentence by sentence, give the end of the sentence being spoken.
Smoothing still applies up to the limit, lowering it hides text again, and
a tap or `skipAnimation()` shows everything. Turning the voice off in the
middle (`null`) reveals the rest as usual. `controller.reset()` clears the
reply, cached blocks included, if it is pulled while being spoken.

The spoken position belongs to your app, so `reset()` doesn't touch it.
When a reply is pulled or a new one starts, stop the voice and set
`spoken.value = 0`; otherwise the next reply shows up to the old position
at once.

### Your own syntax

Any `package:markdown` syntax can be added, and any element drawn your way:

```dart
StreamingMarkdown(
  controller: controller,
  syntax: MarkdownSyntax(inlineSyntaxes: [MentionSyntax()]),
  elementBuilders: {
    'mention': (context, element, isComplete) => Chip(label: Text('@${element.textContent}')),
    'blockquote': (context, element, isComplete) => null, // null keeps the default
  },
)
```

A custom block syntax must not contain blank lines, because a block is
finished at the first blank line while the reply streams.

### Diagrams and SVG

A ` ```mermaid ` block is shown as code while it streams and drawn as soon
as its closing fence arrives, with a "Show code" switch under it.
Flowcharts (`graph` / `flowchart`, with subgraphs), state diagrams
(`stateDiagram-v2`, with composite states and notes), class diagrams
(`classDiagram`, with notes and cardinalities), sequence diagrams, ER
diagrams (`erDiagram`), gantt charts, mindmaps, timelines, pie charts, git
graphs (`gitGraph`), user journeys (`journey`), quadrant charts
(`quadrantChart`), sankey diagrams (`sankey-beta`) and xy charts
(`xychart-beta`, bars and lines) are drawn natively, without a WebView.
Flowcharts, state and class diagrams take the diagram's own colors from
`classDef`, `class`, `:::`, `style` and `linkStyle` (fill, stroke,
stroke-width, color, stroke-dasharray); text on a filled node turns black or
white to stay readable. Other kinds (requirement, C4, block, ...) and lines
these readers don't understand stay code blocks; hand those to another
renderer with `codeBlockBuilder` if you need them:

```dart
codeBlockBuilder: (context, code, language, isComplete) {
  if (language != 'mermaid' || MermaidDiagram.supports(code)) return null;
  return isComplete ? MyWebViewMermaid(code) : null;
},
```

`MermaidDiagram(source)` is a widget of its own too. Images whose address
ends in `.svg` are drawn with `flutter_svg`.

### Selecting text

```dart
MarkdownSelectionArea(
  actions: [
    MarkdownSelectionAction(
      label: 'Ask about this',
      onSelected: (text) => askAbout(text),
    ),
  ],
  child: chatList,
)
```

The menu has Copy, Select all and your actions, and `copyLabel` /
`selectAllLabel` translate the first two. It uses no design library. A
Material or Cupertino `SelectionArea` around the chat works as well, if you
prefer its look.

### Styling

The default style takes the text style from `DefaultTextStyle` and the accent
(links, checkboxes, cursor) from `DefaultSelectionStyle`. Material and
Cupertino apps set both from their theme. To set it yourself:

```dart
StreamingMarkdownTheme(
  style: StreamingMarkdownStyle.compact(
    textStyle: theme.textTheme.bodyMedium!,
    accentColor: theme.colorScheme.primary,
  ).copyWith(blockPadding: {'h2': EdgeInsets.only(top: 8)}),
  child: chat,
)
```

`StreamingMarkdownTheme` styles every `StreamingMarkdown` below it; a
widget's own `style` wins. Besides `fromColors` there are the `compact`,
`spacious` and `terminal` presets. In a Material app the style can live in a
`ThemeExtension` whose `lerp` calls `StreamingMarkdownStyle.lerp`.

### Full control of the design

Nothing about the look is fixed. From the smallest change to the biggest:

| You want to change | Use |
| --- | --- |
| Fonts, text colors, heading sizes, links | `textStyle`, `headingStyles`, `linkStyle`, `inlineCodeStyle` |
| Spacing | `blockSpacing`, `listIndent`, `blockPadding`, `tableCellPadding` |
| Code blocks | `codeBlockDecoration`, `codeBlockTextStyle`, `codeBlockHeaderStyle`, `codeTheme`, `CodeBlockOptions.copyButtonBuilder` / `actionsBuilder` |
| Quotes, tables, rules, alerts | `blockquoteDecoration`, `tableHeaderColor`, `dividerColor`, `alertColors` |
| Highlight, spoiler, key caps, citation chips | `highlightColor`, `spoilerColor`, `kbdDecoration`, `citationDecoration`, `citationTextStyle` |
| List bullets | `bullets: ['→', '–']` |
| Diagrams | `diagramStyle: MarkdownDiagramStyle(nodeColor:, lineColor:, pieColors:, ...)` |
| Thinking section | `thinkingStyle`, or `thinkingBuilder` for your own widget |
| Cursor | `cursorStyle`, or `cursorBuilder` for your own widget |
| Image viewer | `imageBarrierColor`, or `onImageTap` to open your own |
| Selection menu | `MarkdownSelectionArea(menuColor:, menuTextStyle:, handleColor:)`, or `menuBuilder` |
| Any element at all | `elementBuilders: {'blockquote': ..., 'table': ..., 'li': ..., 'cite': ...}` |
| Every built-in word | `labels: MarkdownLabels(copy: ..., showCode: ..., alertTitles: {...})` |

All the names in the first rows are parts of `StreamingMarkdownStyle`; change
them with `copyWith`.

```dart
StreamingMarkdown(
  controller: controller,
  style: StreamingMarkdownStyle.of(context).copyWith(
    highlightColor: Colors.yellow.withValues(alpha: 0.4),
    bullets: const ['→'],
    diagramStyle: MarkdownDiagramStyle(
      nodeColor: scheme.secondaryContainer,
      nodeBorderColor: scheme.secondary,
      lineColor: scheme.outline,
    ),
  ),
  labels: const MarkdownLabels(copy: 'Kopieren', alertTitles: {'tip': 'Tipp'}),
  cursorBuilder: (context, textStyle) => const MyBlinkingDot(),
  thinkingBuilder: (context, thinking) => MyThinkingCard(
    title: thinking.label,
    busy: !thinking.done,
    child: thinking.content,
  ),
)
```

### Without Flutter

The parser is its own pure Dart package,
[llm_markdown_parser](https://pub.dev/packages/llm_markdown_parser): the
incremental parser, `healIncompleteMarkdown`, `markdownToPlainText`,
`splitThinking` and `serverSentEvents`. Use it on a server, in a CLI or in
an isolate. From a Flutter app, `package:llm_markdown/parser.dart` gives the
same thing.

Two more pure Dart packages from this repository go well with it:
[server_sent_events](https://pub.dev/packages/server_sent_events), an SSE
client for AI APIs (POST, cancel, reconnect, web), and
[partial_json](https://pub.dev/packages/partial_json), which parses JSON
while it streams in, for structured output and tool arguments.

## Coming from flutter_markdown

`flutter_markdown` is discontinued; `flutter_markdown_plus` carries it on
for regular Markdown. For AI chat replies that stream in, the same screen
moves over like this:

| flutter_markdown / flutter_markdown_plus | llm_markdown |
| --- | --- |
| `MarkdownBody(data: text)` | `StreamingMarkdown.text(text)` |
| `Markdown(data: text)`, which scrolls | `StreamingMarkdown.text(text)` in your `ListView`, or `sliver: true` in a `CustomScrollView` |
| `setState` with the whole text on every chunk | a `StreamingMarkdownController` and `append(chunk)` |
| `onTapLink: (text, href, title) {}` | `onLinkTap: (url) {}` |
| `styleSheet: MarkdownStyleSheet(p:, code:, h1:, a:, ...)` | `style: StreamingMarkdownStyle.of(context).copyWith(textStyle:, inlineCodeStyle:, headingStyles:, linkStyle:, ...)`, or `StreamingMarkdownStyle.fromColors(...)`; see [Styling](#styling) |
| `selectable: true` | wrap the chat in `MarkdownSelectionArea` |
| `imageBuilder: (uri, title, alt) {}` | `imageBuilder: (context, uri, alt) {}` |
| `builders: {'tag': MyElementBuilder()}` | `elementBuilders: {'tag': (context, element, isComplete) => ...}` |
| `extensionSet: md.ExtensionSet.gitHubWeb` | on already: tables, task lists, strikethrough, autolinks, footnotes |
| `syntaxHighlighter: ...` | built in; pick colors with `style.codeTheme` |
| `softLineBreak: true` | `newlinesAsBreaks: true` |

```dart
// before
MarkdownBody(
  data: message.text,
  onTapLink: (text, href, title) => open(href),
)

// after
StreamingMarkdown.text(
  message.text,
  isComplete: message.done,
  onLinkTap: open,
)
```

## Performance

A 12,800-character reply streamed in 12-character chunks every 16 ms, on a
Mac Studio in profile mode:

| | build avg | build p90 | worst frame |
| --- | --- | --- | --- |
| llm_markdown | 0.65 ms | 1.56 ms | 16.0 ms |
| `MarkdownBody` with the whole text per chunk | 6.01 ms | 12.53 ms | 16.1 ms |

Phones are slower, so expect both columns to be several times higher there.
Chunks that arrive within one frame are drawn once. On slow phones,
`updateInterval: Duration(milliseconds: 50)` rebuilds at most every 50 ms
instead of every frame.
To run it yourself: `flutter run --profile -t lib/benchmark.dart` in
`example/`.

Memory and total time, for a 20,000-character reply in 2,472 chunks against
`flutter_markdown_plus` rebuilt with the whole text per chunk (debug mode,
three runs; details and caveats in [benchmark/](https://github.com/anant8140/llm_markdown/tree/main/benchmark)):

| | memory peak | total time | 95% of chunks under |
| --- | --- | --- | --- |
| llm_markdown | +123 to +131 MB | 11.1 to 12.3 s | 7.6 to 8.6 ms |
| flutter_markdown_plus | +282 to +294 MB | 144.7 to 147.9 s | 135 to 140 ms |

## How it works

The text is split into blocks only at points where nothing that comes later
can change the block before it (a blank line before a new paragraph, the end
of a heading, a closing code fence, ...). Those blocks are parsed once with
[`markdown`](https://pub.dev/packages/markdown). The last block is healed and
parsed again whenever new text arrives, at most once per frame.

The tests stream sample replies one character at a time, line by line and in
random chunks, plus a few thousand generated documents and every example of
the CommonMark and GitHub specs, and check that every finished block matches
a normal parse of the full text. Golden images guard the look.

## Limitations

- Once a footnote definition appears, the reply is parsed as a whole again
  (correct, just not incremental). With the definitions at the end of the
  reply, where models write them, an 18,000-character reply took 13% longer
  to parse; with one at the very start it is far slower.
- Raw HTML is shown as text, apart from `<sub> <sup> <kbd> <mark> <u>
  <ins> <small> <b> <strong> <i> <em> <s> <del> <strike> <code> <br>`
  around plain text, and `<details>`.
- Inline math in single `$` has to fit on one line; `\( ... \)` may run
  over line ends.
- Mermaid: the kinds listed under "Diagrams and SVG" only. Styling reads
  fill, stroke, stroke-width, color and stroke-dasharray (hex colors and
  common CSS names) on flowchart, state and class nodes and on flowchart
  edges; other CSS, `rgb()` colors and styling of subgraphs are left out.
  Gantt charts read `YYYY-MM-DD` dates and day or week durations only. Git
  graphs are always drawn left to right, and a cherry-pick is a tagged
  commit without a line to its source. Xy charts are always vertical. Sankey
  and xy chart config blocks, and quadrant point styling, are ignored.
- LaTeX layout comes from the package you give to `mathBuilder`.
- `markdown` 7.3.1 crashes on a link definition ending in a backslash
  (`[a]: /b\`); this package works around it, and shows the text as it is
  if the parser ever throws.

Tested on Flutter 3.35 and 3.50.

## License

MIT. The bundled JetBrains Mono font is under the SIL Open Font License 1.1
(`fonts/OFL.txt`).
