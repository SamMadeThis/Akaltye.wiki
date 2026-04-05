<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Akaltye — Project Wiki</h1>
<p>A language learning app for Eastern &amp; Central Arrernte, built to support preservation and revitalisation of language spoken by fewer than 4,000 people.</p>
<p><strong>Live site:</strong> https://akaltye.netlify.app<br>
<strong>Repository:</strong> https://github.com/SamMadeThis/Akaltye</p>
<hr>
<p>Home page</p>
<img width="400"  alt="image" src="https://github.com/user-attachments/assets/cda33d25-62e9-47a2-906c-8fd264945608" />




<h2>Quick Links</h2>

  |  
-- | --
Deployment & Services | Netlify, Firebase, GitHub Actions, secrets
Design System | Fonts, colours, icons, WCAG fixes
Word Data & Lexicon | words-data.js structure, groups, tags
Quiz System | Modes, localStorage, scoring
Design Decisions | Rationale behind key choices


<hr>
<h2>File Structure</h2>
<pre><code>Akaltye/
├── index.html
├── firebase.json
├── assets/
├── css/
│   └── styles.css              ← global styles, all pages
├── js/
│   ├── words-data.js           ← single source of truth, 325 words
│   ├── words.js                ← word card browser
│   ├── practice.js             ← quiz engine
│   ├── app.js                  ← Firebase init + auth UI
│   ├── main.js                 ← shared utilities
│   ├── firebase-config.js      ← Firebase project config
│   └── sync.js                 ← Firestore read/write helpers
└── pages/
    ├── explore.html            ← lexicon group browser
    ├── words.html              ← word card browser
    ├── practice.html           ← quiz hub
    ├── history.html            ← quiz history
    ├── profile.html            ← user profile + stats
    ├── saved.html              ← favourites + bookmarks
    ├── login.html              ← sign-in page
    └── resources.html          ← language resources
</code></pre></body></html><!--EndFragment-->
</body>

<p>Nav Menu</p>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/608e0a84-87e2-408f-87fb-354226277da9" />


</html>

## Akaltye — Project Wiki

A language learning app for Eastern & Central Arrernte, built to support preservation and revitalisation of language spoken by fewer than 4,000 people.

**Live site:** https://akaltye.netlify.app  
**Repository:** https://github.com/SamMadeThis/Akaltye

---

## Quick Links

| | |
|---|---|
| [[Deployment & Services](link)](Deployment-&-Services) | Netlify, Firebase, GitHub Actions, secrets |
| [[Design System](https://github.com/SamMadeThis/Akaltye/wiki/Design-system)](Design-System) | Fonts, colours, icons, WCAG fixes |
| [[Word Data & Lexicon](https://github.com/SamMadeThis/Akaltye/wiki/Word-data-and-lexicon)](Word-Data-&-Lexicon) | words-data.js structure, groups, tags |
| [[Quiz System](https://github.com/SamMadeThis/Akaltye/wiki/Quiz-System)](Quiz-System) | Modes, localStorage, scoring |
| [[Design Decisions](https://github.com/SamMadeThis/Akaltye/wiki/Design-Decisions)](Design-Decisions) | Rationale behind key choices |

---

## Tech Stack

| Layer | Tool |
|---|---|
| Hosting | Netlify |
| Auth | Firebase Authentication (Google Sign-in) |
| Database | Firebase Firestore |
| CI/CD | GitHub Actions |
| Analytics | Google Analytics (gtag) |
| Icons | Font Awesome |
| Fonts | Google Fonts — Lora, Vollkorn, Roboto Mono |

---

## File Structure

```
Akaltye/
├── index.html
├── firebase.json
├── assets/
├── css/
│   └── styles.css              ← global styles, all pages
├── js/
│   ├── words-data.js           ← single source of truth, 325 words
│   ├── words.js                ← word card browser
│   ├── practice.js             ← quiz engine
│   ├── app.js                  ← Firebase init + auth UI
│   ├── main.js                 ← shared utilities
│   ├── firebase-config.js      ← Firebase project config
│   └── sync.js                 ← Firestore read/write helpers
└── pages/
    ├── explore.html            ← lexicon group browser
    ├── words.html              ← word card browser
    ├── practice.html           ← quiz hub
    ├── history.html            ← quiz history
    ├── profile.html            ← user profile + stats
    ├── saved.html              ← favourites + bookmarks
    ├── login.html              ← sign-in page
    └── resources.html          ← language resources
```