# 科研/项目汇报 PPT 制作 Skill 优化说明

Use this reference for scientific project reports, competition defenses, engineering project PPTs, thesis/project defenses, and reference-PPT learning tasks. The goal is not to copy a sample deck, but to reuse its communication rules: controlled information density, modular structure, visual explanation, and oral-defense friendliness.

## 1. Core Principles

Treat PPT as a visual outline for oral reporting, not as a paper pasted onto slides.

- One slide should help the speaker explain one step in the story.
- Each slide needs one clear center message, one visual or structural anchor, and only enough text to support explanation.
- Use the deck to guide attention: title states the page role or conclusion, navigation marks the current section, and visual objects explain relationships.
- Preserve room for oral explanation. Do not write the full speech script on the slide.
- Prefer restrained academic style: light background, one main accent color, consistent navigation, simple lines, and high readability.

## 2. Information Density Control Rules

Use these density targets unless the user explicitly asks for appendix-style detail.

- Core viewpoints per slide: 1 main idea, with 2-4 supporting points.
- Text per supporting point: 8-18 Chinese characters for labels; 18-35 Chinese characters for explanatory bullets; avoid paragraph blocks.
- Total body copy: usually 80-180 Chinese characters. Up to 230 is acceptable only when the slide has a strong diagram and clear grouping. Over 250 usually requires splitting.
- Visual objects: 1 dominant visual, or 2-4 coordinated modules. Avoid 5+ equal-weight blocks unless the slide is a process overview.
- Keywords: 3-6 highlighted terms per slide. Use accent color only for technical choices, key metrics, limitations, or conclusions.
- Whitespace: target 30-45% open space on normal content slides. Dense evidence slides may go lower, but margins and grouping must remain visible.
- Speaking time: design each mainline slide for 30-60 seconds of explanation. A slide that requires 2+ minutes usually contains multiple slides' worth of logic.

When to use graphics instead of text:

- Use a flow diagram for sequence, signal path, data path, experimental route, or software pipeline.
- Use a module diagram for hardware blocks, system architecture, app/cloud/device relationships, and feature fusion.
- Use a comparison table/paired panels for existing methods, advantages vs. limitations, or alternative technologies.
- Use a labeled screenshot/photo/PCB/figure when physical form, interface, circuit layout, or measurement result is the evidence.
- Use a timeline/roadmap only when time order or staged progress matters.

When to split a slide:

- The slide has more than one main claim.
- The title needs "and" / "同时" / "此外" to cover unrelated content.
- More than 4 support modules have equal weight.
- A visual plus its explanation both compete for attention.
- Font must drop below readable body size to fit content.
- The page cannot be explained in one clear spoken paragraph.

Over-empty warning signs:

- One small icon or sentence floats without evidence, example, or transition value.
- The slide only repeats a section title but does not create rhythm or emphasis.
- The audience cannot infer why the page exists.

Over-full warning signs:

- The slide has paragraphs instead of short phrases.
- Multiple diagrams, screenshots, or formulas fight for first attention.
- More than two hierarchy levels are active at once: title, subtitle, module labels, bullets, callouts, footnotes, and captions all look equally important.
- Decorative containers are louder than the technical content.

Professional but not crowded:

- Use a fixed top navigation or section marker to orient the audience.
- Keep titles large and short; move detail into grouped modules or speaker notes.
- Give diagrams enough space to be read at thumbnail size.
- Use thin outlines, simple arrows, and consistent rounded/rectangular containers only when they encode grouping.
- Keep the same color system across the deck: neutral base + one academic accent + one alert/emphasis color.

## 3. Page Structure Rules

Choose page structures by reporting function.

### Background Pain Point Page

Purpose: explain why the project matters.

Structure:

- Left/right comparison, or two problem blocks plus a bottom conclusion bar.
- 2 key pain points, each with 1 short explanation.
- 1-2 supporting icons/photos/tables only if they clarify the pain.
- Bottom takeaway states the research necessity.

Avoid: long literature review paragraphs and vague titles like "研究背景".

### Field Status / Gap Page

Purpose: show existing methods and unresolved contradiction.

Structure:

- Two-column method comparison: method name, advantages, limitations.
- Highlight the trade-off that motivates the project, e.g. portability vs. accuracy, low power vs. stability.
- End with a conclusion sentence that bridges to the proposed solution.

### Solution Overview Page

Purpose: make the full system understandable in one glance.

Structure:

- Horizontal or circular pipeline: sensing -> transmission -> acquisition -> analysis -> storage/record.
- Each step gets one keyword label and one image/icon/module.
- Use bottom labels for outputs or application value.

Rule: this page should answer "what did you build and how does information flow?"

### Technical Route Page

Purpose: connect hardware, algorithm, software, and evaluation.

Structure:

- One central path or architecture map.
- Use arrows only for real data/control direction.
- Group modules by function: acquisition, conditioning, control, communication, analysis, display/record.

### Hardware Design Page

Purpose: explain a physical or circuit subsystem.

Structure:

- Left: circuit schematic, PCB, photo, or component layout.
- Right: 2-3 technical design decisions with bold keywords.
- Each decision should include why it matters, not just component names.

Density rule: one hardware slide should cover one subsystem. Do not combine sensor, filter, power, MCU, and PCB unless it is an overview.

### Algorithm Flow Page

Purpose: explain model, signal processing, or feature fusion.

Structure:

- Data input -> preprocessing -> feature extraction -> fusion/model -> output score/result.
- Use labels for feature categories and what each contributes.
- If showing formulas/models, pair them with a plain-language interpretation.

### Software Platform Page

Purpose: explain user-facing workflow and backend/device communication.

Structure:

- Left: app screenshot or device UI.
- Right: function modules or step flow.
- Keep bullets action-oriented: scan, connect, subscribe, estimate, filter, score, record.

### Results / Analysis Page

Purpose: prove the project works.

Structure:

- One dominant chart/waveform/screenshot/table.
- 2-3 callouts that state what the result proves.
- Use direct labels instead of distant legends.

If there is no real result yet, label the slide honestly as "当前验证" or "阶段性结果" and do not overclaim.

### Future Outlook Page

Purpose: show credible next steps.

Structure:

- 3 steps max, ordered by feasibility or priority.
- Each step: action + expected improvement.
- Avoid placeholder copy. Outlook pages must be specific, e.g. "提高心搏峰检测准确性", not generic "继续优化".

## 4. Text Expression Rules

- Use conclusion-first titles when possible: "低功耗与稳定性仍难兼顾" is better than "领域现状".
- Use short phrases, not thesis prose.
- Put keywords in labels: "电荷放大电路", "有源双 T 陷波器", "FlutterBluePlus", "Butterworth 低通滤波".
- Explain why each technical point matters: "节省空间", "抑制工频干扰", "保证不同设备兼容性".
- Do not leave template placeholder text such as "在这里输入..." in final output.
- Keep technical abbreviations consistent and define them once if needed.

## 5. Visual Expression Rules

Use visuals as explanation, not decoration.

- Flowchart: use for process, route, signal/data path.
- Module diagram: use for system architecture and hardware/software relationship.
- Comparison diagram: use for method trade-offs and problem analysis.
- Annotated screenshot/photo: use for hardware form, app interface, PCB, experimental result, waveform, or physical evidence.
- Feature explanation diagram: use for algorithm features and model inputs, but keep it conceptual and tied to the actual data.

Visual restraint:

- Icons should label concepts or functions; do not add icons just to fill space.
- Arrows must mean direction, progression, or transformation.
- Decorative backgrounds should be subtle enough not to reduce contrast.
- Keep one dominant accent color and reserve red/orange for critical values, limitations, or warnings.

## 6. Defense-Friendly Rules

- Every slide must be explainable as one spoken paragraph: "这页要说明..."
- Keep enough detail for judges to ask informed questions, but not so much that they read instead of listening.
- Use section navigation to show where the talk is: background, status, solution, hardware, algorithm/software, outlook.
- Dense technical pages should have a visible hierarchy: object -> design decision -> significance.
- Include proof objects for claims: circuit images, PCB, app screenshot, waveform, module flow, or measured result.
- Move backup-level details, full parameters, long derivations, and exhaustive method descriptions to appendix/backup.

## 7. Self-Check List

Before finalizing each slide, check:

- Does this slide have one unique center message?
- Can the title or first visual communicate the point within 5 seconds?
- Can any text be compressed into a keyword, label, or speaker note?
- Is every icon, arrow, box, or line explaining a relationship?
- Does the slide fit a 30-60 second oral explanation?
- Is the content density consistent with adjacent slides?
- Is the visual hierarchy clear: title, module label, evidence, note?
- Are there any template placeholders, generic filler copy, or empty slides?
- Does the page leave explanation space for the speaker?
- Is the slide professional without becoming crowded or over-designed?

## Common Low-Quality PPT Problems To Avoid

- Pasting paper paragraphs directly onto slides.
- Using one slide to cover background, method, result, and outlook at once.
- Adding icons or shapes that do not explain content.
- Using generic titles that do not summarize the slide's conclusion.
- Changing style, colors, navigation, or typography every few slides.
- Alternating between empty title pages and overloaded text pages without rhythm.
- Over-designing with shadows, gradients, 3D, or excessive decorative graphics.
- Keeping unfinished template pages or placeholder sentences in the final deck.
