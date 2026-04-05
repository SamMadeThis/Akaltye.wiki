<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Design System</h1>

<h2>Fonts</h2>

Font | CSS Variable | Used for
-- | -- | --
Lora 400–700 (+ italic) | --font-display | Headings, logo, word display on card
Vollkorn 400–900 (+ italic) | --font-body | Body copy, definitions, examples, buttons
Roboto Mono 300 | --font-mono | Badges, labels, metadata, timestamps, chips


<hr>
 
## Icons
 
**Font Awesome**
 
### Icons in use
 
| Icon | FA class | Location |
|---|---|---|
| Heart outline | `fa-regular fa-heart` | Favourite button (inactive) |
| Heart solid | `fa-solid fa-heart` | Favourite button (active) |
| Bookmark | `fa-solid fa-bookmark` | Bookmark button |
| Clock | `fa-regular fa-clock` | History tile |
| Message | `fa-regular fa-message` | All Words tile |
| People line | `fa-solid fa-people-line` | People lexicon tile |
| Leaf | `fa-solid fa-leaf` | Country lexicon tile |
| Face grin beam | `fa-regular fa-face-grin-beam` | Emotions lexicon tile |
| Child reaching | `fa-solid fa-child-reaching` | Body lexicon tile |
| Language | `fa-solid fa-language` | Language lexicon tile |
| Sun | `fa-solid fa-sun` | Daily Life lexicon tile |
| Fire | `fa-solid fa-fire` | Culture lexicon tile |
| Face grin squint tears | `fa-regular fa-face-grin-squint-tears` | Cheeky lexicon tile |
| Triangle exclamation | `fa-solid fa-triangle-exclamation` | Rude Words lexicon tile |
| Star outline | `fa-regular fa-star` | Beginner level tile |
| Star half stroke | `fa-solid fa-star-half-stroke` | Intermediate level tile |
| Star solid | `fa-solid fa-star` | Advanced level tile |
| Dice | `fa-solid fa-dice` | Game Shuffle mode card |
| Question | `fa-solid fa-question` | Guess the Word mode card |
| Book open | `fa-solid fa-book-open` | Meaning Match mode card |
| Pencil | `fa-solid fa-pencil` | Fill the Gap mode card |
| Link | `fa-solid fa-link` | Match Synonym mode card |
| Note sticky | `fa-regular fa-note-sticky` | Word Cards also-link |
 
---


## Colour Palette
 
### Brand — Dusty Mauve/Pink
 
Used for: nav border, logo accent, hamburger lines, chip active states, progress bars, quiz UI, toast.
 
| Token | Hex | Notes |
|---|---|---|
| `--clr-primary-a0` | `#c9afc2` | Main brand accent |
| `--clr-primary-a10` | `#cfb8c9` | |
| `--clr-primary-a20` | `#d5c0cf` | |
| `--clr-primary-a30` | `#dbc9d6` | Hover borders |
| `--clr-primary-a40` | `#e1d2dd` | |
| `--clr-primary-a50` | `#e7dbe4` | Card border, button border |
| `--clr-primary-a60` | `#ede4ea` | |
| `--clr-primary-a70` | `#f3edf1` | |
 
### Country Colours — Red Earth + Ochre
 
Inspired by the Central Australian landscape. Used for: word card tags, next button, fav/bookmark buttons, definition and notes border lines.
 
| Token | Hex | Inspiration |
|---|---|---|
| `--clr-earth` | `#8B2500` | Deep red sandstone — Uluru, Mparntwe rock |
| `--clr-ochre` | `#B87333` | Warm copper ochre — dry grass, painted rock |
 
### Surface — Warm Dark Greys
 
| Token | Hex | Used for |
|---|---|---|
| `--clr-surface-a0` | `#1c1919` | Page content background |
| `--clr-surface-a10` | `#312e2e` | |
| `--clr-surface-a20` | `#474444` | Borders, phonetic text on white card |
| `--clr-surface-a30` | `#8a8888` | Timestamps |
| `--clr-surface-a40` | `#919090` | Muted labels, exit button, log-clear |
| `--clr-surface-a50` | `#a8a6a6` | Notes text, progress labels |
| `--clr-surface-a60` | `#abaaaa` | |
| `--clr-surface-a70` | `#c7c6c6` | Explore tile labels |
 
### Tonal Surface — Warmer/Pinker Dark Greys
 
| Token | Hex | Used for |
|---|---|---|
| `--clr-surface-tonal-a0` | `#2b2627` | App wrapper, chip bg, mode cards |
| `--clr-surface-tonal-a10` | `#3f3a3b` | POS badge bg, quiz q-card bg |
| `--clr-surface-tonal-a20` | `#545051` | Example text on white card |
 
### Semantic
 
| Token | Hex | Used for |
|---|---|---|
| `--clr-success-a10` | `#47d5a6` | Correct answer feedback |
| `--clr-danger-a10` | `#e85f5f` | Wrong answer feedback |
 
### Base
 
| Token | Hex |
|---|---|
| `--clr-dark` | `#121010` |
| `--clr-light` | `#ffffff` |
 
---
 
## Spacing Scale
 
| Token | Value | px |
|---|---|---|
| `--space-1` | `0.25rem` | 4px |
| `--space-2` | `0.5rem` | 8px |
| `--space-3` | `0.75rem` | 12px |
| `--space-4` | `1rem` | 16px |
| `--space-5` | `1.25rem` | 20px |
| `--space-6` | `1.5rem` | 24px |
| `--space-8` | `2rem` | 32px |
 
---
 
## Border Radius Scale
 
| Token | Value | Used for |
|---|---|---|
| `--radius-sm` | `8px` | Tags, small badges |
| `--radius-md` | `14px` | Cards, mode cards |
| `--radius-lg` | `18px` | Word card, large panels |
| `--radius-pill` | `99px` | Chips, pills, toast |
 
---
 
## WCAG Contrast Fixes
 
These tokens were corrected from their original values to pass WCAG AA (4.5x for normal text):
 
| Token | Old hex | New hex | Contrast | Fixed issue |
|---|---|---|---|---|
| `--clr-surface-a30` | `#5f5c5c` | `#8a8888` | 4.95x ✅ | Timestamps were failing at 2.64x |
| `--clr-surface-a40` | `#777575` | `#919090` | 4.68x ✅ | Muted labels were failing at 3.25x |
| `--clr-surface-a50` | `#918f8f` | `#a8a6a6` | 4.61x ✅ | Notes text was failing at 3.47x |
| `--clr-danger-a10` | `#d94a4a` | `#e85f5f` | 5.18x ✅ | Wrong answer feedback was 4.18x |
 
---
 




<h2>Word Card Design</h2>
<p>The word card uses a <strong>white background</strong> (<code>#ffffff</code>) against the dark page, creating a strong visual focus on the word. Key colour decisions:</p>
<ul>
<li><strong>Arrernte word</strong> — near-black <code>#121010</code> for maximum contrast</li>
<li><strong>Definition</strong> — transparent background, left border line in <code>--clr-earth</code></li>
<li><strong>Tags</strong> — filled <code>--clr-earth</code> (red earth) with white text</li>
<li><strong>Notes</strong> — left border in <code>--clr-ochre</code></li>
<li><strong>Phonetic</strong> — <code>--clr-surface-a20</code> (dark on white)</li>
<li><strong>Examples</strong> — <code>--clr-surface-tonal-a20</code> (dark on white)</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
<img width="600"  alt="image" src="https://github.com/user-attachments/assets/a0ed8266-c9d3-4f86-b6fd-d7ca239df4e5" />
