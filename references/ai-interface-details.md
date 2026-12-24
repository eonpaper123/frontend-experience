# AI interface details: input, streaming, and split panes

Use this reference for chat composers, streaming output, preview panes, and their container behavior. The five checks are independent; apply only those needed by the target interface.

## Five behavior and geometry checks

1. **IME confirmation must not send.** Use the editor's composition state and `KeyboardEvent.isComposing` so an IME confirmation Enter completes text composition without triggering the business action. Cover Enter, Shift+Enter, the submit button, and form submission. Do not add a global timer, user-agent branch, or legacy key-code patch from an unverified browser anecdote. If a target browser and IME still misfire, capture that real event order, fix the demonstrated path, and verify that a later independent Enter still submits. The [UI Events definition](https://www.w3.org/TR/uievents/#dom-keyboardevent-iscomposing) describes the composition flag; it does not prove identical browser behavior.
2. **Streaming follow follows reading intent.** Before content grows, record whether the reader is at the bottom. Auto-follow only while that state remains active. Scrolling upward, dragging the scrollbar, or using keyboard navigation releases control immediately. When away from the bottom, expose a focusable “Jump to latest” control; restore following after that control is activated or the user deliberately returns to the bottom. New content must not steal focus. Image loading, reflow, and container resize must not pull a reader away from history. A line-count threshold is a tuning example, not a platform rule.
3. **Remove decorative boxes without removing necessary boundaries.** Use spacing and surface changes when nested borders repeat the same hierarchy. Keep boundaries required for focus, input, selection, and high-contrast modes. Touch and keyboard behavior cannot depend on hover. Reserve stable border space or use outline/inset treatment so a selected stroke does not shift adjacent layout.
4. **Concentric radii require matching geometry.** For truly nested curves with a uniform gap, `outer radius = inner radius + actual gap` is a useful starting relationship. Include border geometry in the gap. Do not apply the formula mechanically to pills, nonuniform padding, different corner families, or CSS radii clamped by element size. Inspect the corner gap at the actual dimensions and zoom.
5. **Split panes must cancel, recover, and support keyboard input.** Record the starting ratio before drag and use the project's pointer-capture strategy. If an iframe requires a transparent interaction shield, create it only during the drag and always remove it on pointer up, cancellation, or lost capture. Escape restores the initial ratio; a committed pointer up stores the new ratio. Any double-click reset or collapse threshold must respect content minimums. A collapsed pane needs a reachable restore action, a defined focus destination, and preserved drafts. Provide a labeled, focusable separator with directional-key adjustment. The [APG Window Splitter pattern](https://www.w3.org/WAI/ARIA/apg/patterns/windowsplitter/) is a semantics and keyboard candidate; its own page identifies the pattern as work in progress, so it is not a production component.

<a id="message-grouping"></a>
## Message grouping, bubble rhythm, and action alignment

Reuse the project's spacing tokens. Keep optical adjustments inside their component, and use the [blur-assisted spacing check](de-ai-ui-checklist.md#squint-test) to inspect whitespace without inventing a second type or spacing system.

1. **Establish ownership before spacing.** Treat each utterance as a visual group. Keep an attached image near its question; keep user-facing processing status, generated files, copy/feedback actions, and other answer controls near the answer they belong to. Paragraphs in one long answer do not automatically become separate turns. Separate turns from the same sender must not merge merely because they share an avatar. A visible product status is not a request to expose private chain-of-thought or internal reasoning.
2. **Create a two-level rhythm.** Let `g_in` describe the gap between message content and its owned media, status, file, or actions, and let `g_between` describe the gap between adjacent turns. Require `g_in < g_between`. A candidate ratio of `g_in : g_between = 1 : 3–4` can help establish the distinction before mapping it to existing tokens; it is an adjustable example, not a hard metric, a line-height rule, or permission to shrink control targets. Recheck product density, text scaling, narrow screens, and tall content so an attachment or action row never looks closer to the next turn.
3. **Align actions with the content column.** Use the logical start edge of the message body as the action row's alignment line. Mirror it with reading direction and the existing bubble layout rather than aligning to the viewport or avatar's outer edge. Include content padding in the reference. Do not stretch controls merely to align both sides; keep icon optical corrections inside the control and preserve hit areas and focus outlines.
4. **Keep ownership clear after state changes.** Test a representative conversation containing an image question, user-facing streaming status, a long answer, a generated file, and a following short message. Grouping must remain clear after status replacement, image/file loading, and action-row visibility changes. A compact layout may keep surface color or necessary boundaries; spacing-led grouping is not an instruction to remove every border. Reading position and focus still follow the streaming rules above.

**Acceptance:** apply the blur-assisted check until text detail is subdued but message groups remain visible, then identify the start and end of every turn and the owner of each attachment and action. If adjacent turns still merge, revisit ownership, `g_in` versus `g_between`, and the alignment line; first confirm that the preview is not over-blurred, and do not treat spacing as the only possible cause or increase gaps without limit. Remove the blur and verify reading order, wrapping, alignment, target size, and focus at normal size, narrow width, and increased text size. Activate copy and feedback once and confirm each affects the intended message. This visual check does not replace contrast, accessibility, or actual interaction acceptance.

<a id="streaming-text-reveal"></a>
## Streaming text: pace, granularity, and reveal

Use this route for streamed answers, writing, search summaries, user-facing step or tool status, and code blocks. Identify the affected surface and its actual readability problem first. For prewritten titles or typewriter copy, use [text motion vocabulary](text-motion-vocabulary.md); preserve the reading-intent and message-ownership rules above.

### Keep reception, display, and completion separate

- Buffer received text and adjust display pace gradually to the queue size instead of painting every transport token immediately. A display lag near `0.4 s` is one adjustable starting experiment, not a fixed first-character wait, a network target, or a measured optimum. Fast input must not build an unbounded visual backlog, and slow input must not wait merely to satisfy that example.
- Choose granularity from language, content, and throughput. A slow reveal can use whole grapheme clusters; faster input may advance by words or sentences. Preserve Chinese text, emoji, and combining sequences. Transport chunks and model tokens are not visual word boundaries. Code and structured data must retain newlines, indentation, and parser or renderer boundaries; do not split code, JSON, or tables at sentence punctuation or rebuild an entire code block per character.
- On real completion, promptly show the remaining received text. Stop the old display queue when a response is stopped, fails, or is replaced. Retain the text actually received and the truthful outcome; do not invent an ending or leave an animation implying that generation continues. Selection, copying, links, and code use the real text, while readers browsing history retain their position.

### Select one suitable reveal

These labels describe optional visual directions, not installed components or verified reproductions. Adapt one to the existing design rather than layering all five on one answer.

| Direction | Scoped use |
| --- | --- |
| Soft edge | A soft colored leading edge can identify newly arriving text; use project tokens and leave completed text clear. |
| Decode | Brief decorative glyph substitution is suitable only where the product permits it. The substitutes must never become body text, copied text, code, or assistive-technology output. |
| Pixel trail | Consider a local trail only when the established visual language uses pixels; inspect long-answer and target-device cost. |
| Blur in | Resolve only the new fragment quickly to readable text without repeatedly blurring content already read. |
| Rise | Move only the new fragment using project timing and distance; avoid whole-answer reflow or displacement of the reading position. |

A rose-curve waiting animation is another optional first-segment idea. It does not specify a formula, shape, color, or implementation, and does not replace an established loader by default. End it when the first content arrives or the request is cancelled or fails; its state follows the actual request.

### Implementation, tuning, and accessibility

- Keep the existing streaming protocol. SSE transports content; `requestAnimationFrame` can schedule presentation; OKLCH and canvas are optional color or drawing choices. These are separate responsibilities, not a required stack. If using rAF, advance from elapsed time rather than a fixed character count per frame. Reconcile the current queue after a background pause instead of replaying a long stale backlog. See [MDN's rAF reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame).
- For a tuning decision, list surface/content type, observed problem, proposed granularity and effect, target display lag, trial duration or intensity, and acceptance evidence. Mark `0.4 s` as adjustable and unknown values as experiments. Present choices first when requested; otherwise continue within the existing implementation authorization. A temporary tuning panel is optional, not a new production setting or dependency.
- Under `prefers-reduced-motion: reduce`, remove decorative edge, decode, trail, blur, rise, and waiting motion, plus artificial display lag. Show the real text already received immediately and the complete value on completion. Keep truthful waiting, stop, and error feedback while the stream is still active; never wait for an unknown final value or fabricate one.
- Hide decorative visual splits and intermediate glyphs from assistive technology while keeping a real-text version available to read, select, and copy. Do not hide its actionable links or buttons. Character updates must not cause character-by-character speech. On real completion, submit the complete response once through an already-present polite, atomic live region, and prevent duplicate announcements from an ancestor message log. Announce stopping or failure truthfully rather than as success. Verify the result with the target screen reader and browser. See [MDN's aria-live reference](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live).

### Copyable task prompt

```text
Review streaming text on [surface]. List the current problem and suggested
granularity, reveal, display lag, trial intensity, and acceptance evidence.
Buffer received content and tune display pace to the backlog; treat 0.4 s only
as an adjustable display-lag experiment, never a first-character delay.
Preserve graphemes, code/data structure, real text, selection, copying, and
reading position. Choose one fitting reveal; a rose-curve first-content wait
is optional and has no prescribed implementation. Reuse the existing protocol
and components. On completion, stopping, error, or replacement, settle received
content truthfully and stop the old queue. Reduced motion removes decorative
lag and motion. Keep real text and controls accessible; announce completion
once without duplicate log speech. Trial unknown parameters on the target.
```

Test slow, bursty, and ordinary streams through completion, stopping, and failure. Received and final displayed text must agree without missing or duplicate text or residual queues. Check Chinese, emoji, code, structured data, history reading, selection/copying, keyboard input, reduced motion, and completion/status announcements. Inspect long content at narrow widths and in supported themes for clarity and rendering cost. These are implementation acceptance conditions, not claims that this guide ran a product.

## Target-runtime acceptance

- Exercise a real Chinese IME: composition, cancellation, consecutive confirmations, and a deliberate send. When Safari is a supported target, use the real browser and IME rather than synthetic keyboard events.
- During streaming, read older content with pointer, scrollbar, and keyboard; use Jump to latest; return to bottom; and load media that changes height. Reading position and focus must remain under user control.
- Drag a splitter across preview content, cancel with Escape, lose pointer capture, resize to a narrow layout, collapse and restore, and adjust it by keyboard. The temporary shield must be gone afterward, and uncommitted ratios and content must remain intact.
- Confirm focus and selected strokes do not move layout. Inspect touch, zoom, high contrast, and reduced motion.
- In a representative multi-turn conversation, identify each turn and its attachments/actions before and after streaming status replacement and media loading. Verify the same grouping after narrow layout and text scaling, then activate a message action and confirm it affects the correct turn.

## Source and evidence boundary

The interaction topics were inspired by the public Xiaohongshu note [“Five details for AI interfaces”](https://xhslink.cn/o/893y6m5Vac). This is an independently written engineering synthesis. It includes no source media or code, introduces no dependency, and does not claim that the source product, every browser, or a future implementation has passed these checks.

The streaming-text directions were informed by a supplied poster attributed to 枯白叽设计. The five effect labels, rose-curve waiting idea, and approximate display lag are source suggestions, not measured results. No public implementation or source code was supplied. The lifecycle, content-boundary, and accessibility requirements here are independently written engineering guidance; no poster, source media, or component implementation is redistributed.
