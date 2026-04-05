# Design Decisions

A log of significant design and technical choices made during development, and the reasoning behind them. Useful context for future contributors or when revisiting a decision.

---

## Architecture

### `words-data.js` as single source of truth
**Decision:** All 325 words live in one exported JS module imported by both `words.js` and `practice.js`.  
**Why:** Previously both files had their own hardcoded word arrays that drifted out of sync. One file means one place to add, edit or remove words.

### `groups[]` array derived from `tags[]`
**Decision:** Each word has both `tags` (fine-grained, e.g. `animals`) and `groups` (top-level, e.g. `country`), with `groups` auto-derived at generation time.  
**Why:** Avoids duplicating the group logic in both the generator and the app. The mapping lives in one place — the generator script comments and `words-data.js` header.

### ES modules (`type="module"`) throughout
**Decision:** All JS files use ES module `import`/`export` syntax.  
**Why:** Enables clean imports between files without bundlers. Required for Firebase SDK imports. All HTML script tags use `type="module"`.

---

## UI & Visual Design

### White word card on dark page
**Decision:** The word card uses a white (`#ffffff`) background against the dark page.  
**Why:** Creates a strong visual hierarchy — the card is the focus. The contrast between white card and dark page makes the word immediately prominent without needing extra visual decoration.

### Arrernte word in near-black
**Decision:** `.word` uses `--clr-dark` (`#121010`) on the white card.  
**Why:** Maximum contrast (21:1) on white. Previously used ochre which only achieved 4.71x — functional but visually less striking for the primary element.

### Country colours for interactive elements
**Decision:** Tags, next button, fav/bookmark buttons use red earth (`#8B2500`) and ochre (`#B87333`).  
**Why:** Visually represents the land and culture the language comes from. Central Australian colours — red sandstone of Mparntwe, warm ochre of the landscape — give the app a sense of place that generic UI colours can't.

### Mauve kept for nav/brand chrome
**Decision:** `--clr-primary-a0` (`#c9afc2`) stays on nav border, logo, chips, quiz UI.  
**Why:** Separates brand identity from content interaction. Country colours are for the word card layer; mauve is the app's ambient personality.

### Definition — left border line only, no background fill
**Decision:** Removed the pink background from the definition block, keeping only the left accent border.  
**Why:** On the white card, a pink fill inside a white card felt heavy and created too many competing backgrounds. The left line provides hierarchy without visual noise.

### Tags filled with red earth, white text
**Decision:** Tags use filled `--clr-earth` background rather than outline style.  
**Why:** On a white card, outline tags with subtle colours were unreadable at small sizes. A filled pill with white text is immediately legible at `10px` font size. Multiple attempts with lighter colours failed contrast checks.

---

## Quiz Design

### Fill the Gap falls back to Meaning Match
**Decision:** If a word has no example sentence, `buildGap()` returns a Meaning Match question instead.  
**Why:** The previous fallback ("The word ___ means X") was trivially easy and felt broken. A genuine MC question is more useful to the learner than a giveaway.

### Definition cycling across sessions
**Decision:** `firstDef()` rotates through all definitions of a word across calls using a module-level Map.  
**Why:** Words like Mwarre have 9 definitions. Always showing definition[0] wastes those senses. Cycling means users gradually encounter all meanings.

### Auto-seen after 1.5s, not manual
**Decision:** Removed the "mark as seen" button; words auto-mark after 1.5s on the card.  
**Why:** Users were forgetting to tap the button. Rapid swipe-through should not pollute seen counts, so 1.5s is long enough to show intent but short enough to feel natural.

---

## Accessibility

### WCAG AA contrast enforced across all text
**Decision:** Four colour tokens were corrected when contrast audit found failures.  
**Why:** The app is built to support language learners including older community members and people with low vision. Contrast isn't optional.

### 44×44px minimum tap targets for icon buttons
**Decision:** Fav and bookmark buttons are fixed at 44×44px.  
**Why:** Apple and Google both recommend 44px as the minimum comfortable tap target on mobile. The buttons sit between prev and next so accidental taps are already a risk.

---

## Future Considerations

- **Rude Words group** — tags and group exist in the data structure, words not yet added. Requires community consultation about what's appropriate to include.
- **Audio pronunciation** — phonetic guides exist for all words but audio recordings would significantly improve language learning outcomes.
- **Example sentences** — only 49/325 words have examples. Expanding this is the highest-impact improvement to quiz quality.
- **Community contributions** — the spreadsheet model works for one editor but a form-based submission flow would allow language custodians to contribute directly.