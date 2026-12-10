# Presentation

Turns a research report from `Apex/Research/` into a polished Reveal.js slide deck, delivered as a **single-file HTML artifact**, then logs it to the `Artifacts` tab.

## 1. Parse the request
- The topic is everything before `--research`. With no topic, ask: "Which topic or report should I present?"
- `--research` means: if no report matches, run `research.md` first, then continue.

## 2. Find the source report
1. **Link given:** if the owner pastes a Doc link, use it.
2. **Match:** list the Docs in `Apex/Research/`. Score each one:
   - +1 for each topic word in the Doc name;
   - +2 for each topic word in its `Tags:` line.
   Break ties with the newest date prefix.
3. **Nothing matches:** with `--research`, run `research.md` and use the new Doc. Otherwise stop: `No report found for "<topic>". Say "research <topic>" first, or add --research.`
4. **Top two scores tie:** list the top 3 by name and date, ask which one, and stop.

Read the whole report: title, date, tags, Summary, Key Findings, Detail, Open Questions, Sources.

## 3. Plan the slides (before any code)
Aim for 12–15 slides. Give every slide one layout class from `references/design-brief.md`:

| # | Slide | Layout | Content |
|---|---|---|---|
| 1 | Title | `layout-hero` | Report title + date |
| 2 | Executive summary | `layout-impact` | The Summary, cut to one strong sentence |
| 3 | Section | `layout-divider` | e.g. "Key Findings" |
| 4–10 | Content | mix of `layout-split`, `layout-standard`, `layout-impact` | Key Findings + Detail |
| 11 | Section | `layout-divider` | e.g. "Open Questions" |
| 12 | Open questions | `layout-standard` | if present |
| 13 | Sources | `layout-standard` | links from the report only |

- Every deck uses all 5 layouts: at least 1 hero, 2 dividers, 2 splits and 1 impact.
- The same layout never appears on two consecutive slides.
- At most 4 bullets per slide, or 3 if any bullet wraps. Overflow goes into `<aside class="notes">`.
- Use the `layout-danger` modifier for warnings or critical negative findings.
- **No new facts.** Everything on the slides comes from the report.

## 4. Build the artifact
Create one HTML artifact titled `<Report title> — deck`:
- **Reveal.js from cdnjs:** `https://cdnjs.cloudflare.com/ajax/libs/reveal.js/5.1.0/reveal.min.css` and `.../reveal.min.js`. No other theme CSS.
- **All custom CSS inline** in one `<style>` block, implementing `references/design-brief.md` in full: fonts, root scale, rem type scale, palette variables, grain, gradient mesh, callouts, slide numbers, accent rules, danger slides, and the Reveal compatibility rules.
- **`Reveal.initialize`** uses the brief's config exactly (1920×1080, `transition: 'none'`, `backgroundTransition: 'none'`).
- **Bullets** step through with `class="fragment fade-in"` only.
- **No images:** no hotlinked images; atmosphere comes from CSS/SVG only.
- **Complete:** no placeholder text. The deck must be presentable as delivered.

Before writing, run through the brief's checklist silently: fonts, 16px root, rem sizes, nothing below 1.875rem except eyebrows, all 5 layouts, no consecutive repeats, grain present, instant cuts.

## 5. Log it
Append a row to `Apex Lists` → `Artifacts`:
- `date` today
- `type` `presentation`
- `title` the artifact title
- `source_doc_link` the report link
- `artifact_link` blank
- `notes` `<N> slides · unpublished`

## 6. Reply
```
Deck: <title> (<N> slides)
Source: <report Doc link>
Logged to Artifacts.
Present: open the artifact full screen · arrows to move · S for speaker notes · F for full screen.
To share: Publish the artifact, then send me "log link <url>".
```
