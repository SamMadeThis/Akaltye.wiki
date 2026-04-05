<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Learning Science &amp; Progression System</h1>
<p>A reference document for the design and future implementation of Akaltye's word mastery and player progression system. Based on established vocabulary acquisition research and Australian Indigenous languages education policy.</p>
<hr>
<h2>Research Foundation</h2>
<h3>Core Finding — Exposures Needed</h3>
<p><strong>Paul Nation (2001)</strong> — the leading researcher in second language vocabulary acquisition:</p>
<blockquote>
<p>A word needs to be encountered <strong>10–15 times in varied contexts</strong> before it is reliably retained.</p>
</blockquote>
<p>This is the most widely cited figure in language learning research and forms the basis of the mastery model below.</p>
<p>📖 Nation, I.S.P. (2001). <em>Learning Vocabulary in Another Language.</em> Cambridge University Press. <a href="https://www.cambridge.org/core/books/learning-vocabulary-in-another-language/9A3E674C7A784F5ABEBF4C3B1BDBEF3B">Cambridge Core</a></p>
<hr>
<h3>The Forgetting Curve — Ebbinghaus (1885)</h3>
<p>Still the foundation of modern spaced repetition systems:</p>
<ul>
<li>Without review, <strong>50% of new information is forgotten within 1 hour</strong></li>
<li><strong>70% is forgotten within 24 hours</strong></li>
<li>Each <strong>spaced review</strong> resets and extends the retention window dramatically</li>
</ul>
<p><strong>Implication for Akaltye:</strong> Reviewing a word once is not enough. The system should encourage users to return to words over multiple sessions, not just study them intensively in one sitting.</p>
<p>📖 Ebbinghaus, H. (1885). <em>Über das Gedächtnis.</em> Leipzig: Duncker &amp; Humblot. <a href="https://www.gutenberg.org/ebooks/7749">Translated English edition via Project Gutenberg</a></p>
<hr>
<h3>Spaced Repetition Systems (SRS)</h3>
<p>Duolingo's internal research (Settles &amp; Meeder, 2016) using their Half-Life Regression model found that approximately <strong>8–12 correctly recalled instances spread over time</strong> is the threshold for durable retention.</p>
<p>Apps like Anki and Duolingo use spaced repetition because:</p>
<blockquote>
<p>7 well-timed exposures beats 20 exposures in one sitting.</p>
</blockquote>
<p>📖 Settles, B. &amp; Meeder, B. (2016). <em>A Trainable Spaced Repetition Model for Language Learning.</em> Proceedings of ACL 2016, pp. 1848–1858.</p>
<ul>
<li><a href="https://aclanthology.org/P16-1174/">Full paper — ACL Anthology</a></li>
<li><a href="https://doi.org/10.18653/v1/P16-1174">DOI: 10.18653/v1/P16-1174</a></li>
<li><a href="https://blog.duolingo.com/how-we-learn-how-you-learn/">Duolingo blog explainer</a></li>
<li><a href="https://github.com/duolingo/halflife-regression">Source code &amp; data — GitHub</a></li>
</ul>
<hr>
<h3>Vocabulary Acquisition Stages — Nation &amp; Webb</h3>

Stage | What it means | Exposures needed
-- | -- | --
Noticing | Seen it, no meaning recalled yet | 1–2
Recognition | Can recognise it with context | 3–5
Recall | Can retrieve meaning unprompted | 7–10
Production | Can use it correctly in a sentence | 12–15+
Mastery | Automatic, no conscious effort | 15–20+


<p>📖 Webb, S. (2007). <em>The effects of repetition on vocabulary knowledge.</em> Applied Linguistics, 28(1), 46–65.</p>
<ul>
<li><a href="https://doi.org/10.1093/applin/aml048">DOI: 10.1093/applin/aml048</a></li>
<li><a href="https://academic.oup.com/applij/article-abstract/28/1/46/174744">Oxford Academic abstract</a></li>
</ul>
<hr>
<h3>Overall Average Score</h3>
<p>Show alongside level as a secondary metric — average % score across all quiz sessions:</p>
<pre><code>Level: Intermediate
Words mastered: 47 / 325
Average quiz score: 74%
</code></pre>
<p>Average score tells users how they perform in the moment; mastery count tells them how much of the language they've consolidated over time. Both metrics together give a fuller picture.</p>
<hr>
<h2>Context: Why This Matters for Arrernte</h2>
<p>Akaltye is not a general-purpose language app. The research and policy context around <strong>endangered and revival language learning</strong> shapes how the progression system should be designed.</p>
<h3>Northern Territory Policy — <em>Keeping Indigenous Languages and Cultures Strong</em></h3>
<p>The NT Department of Education's official curriculum policy for Indigenous Languages and Cultures recognises that:</p>
<ul>
<li>All NT students should have access to education in Indigenous Languages and Cultures that reflects and respects their background</li>
<li>Schools should develop meaningful programs by listening to, observing and working with <strong>Indigenous Elders as the custodians of the languages</strong></li>
<li>The NT ILC Curriculum is organised across three strands: <strong>Country/Land, People and Kinship, and Natural Environment</strong></li>
<li>Four learner pathways are provided: First Language, Language Revitalisation, Second Language, and Language and Cultural Awareness</li>
</ul>
<p>The NT policy recommends <strong>at least 2 hours per week</strong> of structured language study for revitalisation learners — reflecting the reality that without immersive context, structured repetition is essential.</p>
<blockquote>
<p>"Strong ownership by local language Custodians and speakers is fundamental to the development of an Indigenous Language and Culture program."
— NT ILC Curriculum</p>
</blockquote>
<p>🔗 <a href="https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures">NT Department of Education — Indigenous Languages and Cultures policy</a>
🔗 <a href="https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures">NT ILC Curriculum documents (all pathways)</a></p>
<p><strong>Implication for Akaltye's mastery threshold:</strong> Arrernte learners have no immersive environment outside of community and family. This directly informs the decision to set the mastery threshold <strong>higher than what general SRS research suggests</strong> — 25 weighted points rather than the 8–12 that suffices for majority languages.</p>
<hr>
<h3>Yalbilinya National First Languages Education Project (First Languages Australia, 2021)</h3>
<p>The <em>Yalbilinya</em> report examines best-practice implementation of the Australian Curriculum Framework for Aboriginal Languages and Torres Strait Islander Languages across all states and territories. Several findings are directly relevant to Akaltye's design:</p>
<p><strong>On the three learner pathways:</strong>
The Framework defines a <strong>Language Revival Learner Pathway (LR)</strong> — the most common pathway in Australia — for situations where:</p>
<ul>
<li>The language is not currently used for everyday communication in any community</li>
<li>The language is being revived, renewed or reclaimed by speakers</li>
<li>Learners identify with the language and culture but do not yet speak much of it</li>
</ul>
<p>This is the context most Akaltye users operate in. The report notes that revitalisation learners need intensive, structured support — a digital tool like Akaltye sits within this model as a supplementary resource.</p>
<p><strong>On repetition and time:</strong></p>
<blockquote>
<p>"The number of teaching hours per week and continuity of teaching across the school years are strong predictors of language learning."</p>
</blockquote>
<p>The NT recommends at least 2 hours/week for revitalisation learners. For app learners with no classroom support, <strong>frequent short sessions spread over time</strong> are preferable to marathon single-session study — this validates Akaltye's session-based approach and the spaced repetition logic of the future mastery system.</p>
<p><strong>On the importance of active recall:</strong>
The report notes that passive exposure to language resources alone is insufficient — learners need <strong>active production tasks</strong> to develop lasting competency. This directly supports Akaltye's quiz-heavy approach and the principle that quiz scores count more toward mastery than card views.</p>
<p><strong>On digital tools in revival contexts:</strong>
The report identifies digital resources — including apps — as part of the ecosystem of resources communities can draw on, alongside Elders, language centres, and classroom programs. Apps work best as a complement, not a replacement, for community-led learning.</p>
<p><strong>On data and outcomes:</strong>
The report identifies a critical gap: very little data is collected on the effectiveness of language programs. Akaltye's tracking of words seen, quiz performance, and mastery levels is a small contribution to addressing this — building evidence for what digital tools can offer in revival contexts.</p>
<p>🔗 <a href="https://static1.squarespace.com/static/603c934c25c28820314562e0/t/64f69b5e99de09032cd870ef/1753678630029/Education+report+9+screen.pdf">Yalbilinya: National First Languages Education Project — Full Report (PDF)</a>
🔗 <a href="https://www.firstlanguages.org.au/">First Languages Australia</a></p>
<hr>
<h2>Implementation Plan</h2>
<blockquote>
<p><strong>Status: Not yet implemented.</strong> Current system tracks seen counts and quiz totals only. The following describes what needs to be built.</p>
</blockquote>
<h3>Phase 1 — Per-word Quiz Results (Backend)</h3>
<p><strong>What needs to change in <code>practice.js</code> and <code>scramble.html</code>:</strong></p>
<ul>
<li>Record which specific words were answered correctly/incorrectly in each quiz session</li>
<li>Record whether a hint was used for that word</li>
<li>Record which quiz type produced the answer (MC, gap, scramble)</li>
</ul>
<p><strong>New Firestore structure:</strong></p>
<pre><code>users/{uid}/word_results/{word}/
  totalWeightedScore: number     // running weighted total
  correctCount: number           // total correct recalls
  lastPracticed: ISO timestamp
  sessions: [
    {
      date: ISO,
      quizType: 'meaning' | 'guess' | 'gap' | 'scramble',
      correct: boolean,
      hintUsed: boolean,
      pointsAwarded: number
    }
  ]
</code></pre>
<p><strong>New localStorage key:</strong></p>
<pre><code>lexicon_word_results: {
  "Kwatye": {
    weightedScore: 8.5,
    correctCount: 5,
    lastPracticed: "2026-04-05T...",
    masteryLevel: "recall"
  }
}
</code></pre>
<h3>Phase 2 — Mastery Calculation (Frontend)</h3>
<p><strong>New function in <code>sync.js</code>:</strong></p>
<pre><code>function getMasteryLevel(weightedScore) {
  if (weightedScore &gt;= 25) return 'mastery';
  if (weightedScore &gt;= 15) return 'recall';
  if (weightedScore &gt;=  8) return 'recognition';
  if (weightedScore &gt;=  3) return 'noticing';
  return 'unseen';
}
</code></pre>
<p><strong>New function to calculate player level:</strong></p>
<pre><code>function getPlayerLevel(wordResults) {
  const mastered = Object.values(wordResults)
    .filter(w =&gt; w.weightedScore &gt;= 25).length;

  if (mastered &gt;= 251) return { level: 'Fluent',       mastered };
  if (mastered &gt;= 151) return { level: 'Advanced',     mastered };
  if (mastered &gt;=  31) return { level: 'Intermediate', mastered };
  return                      { level: 'Beginner',     mastered };
}
</code></pre>
<h3>Phase 3 — Profile Page Updates</h3>
<p>Display on <code>profile.html</code>:</p>
<ul>
<li>Player level badge (Beginner / Intermediate / Advanced / Fluent)</li>
<li>Words mastered count with progress bar toward next level</li>
<li>Average quiz score across all sessions</li>
<li>Words by mastery stage (how many at Noticing / Recognition / Recall / Mastery)</li>
<li>"Words to review" — words seen but not yet practiced in a quiz</li>
</ul>
<h3>Phase 4 — Spaced Repetition Hints (Optional, Later)</h3>
<p>Surface words that are due for review based on time since last practiced:</p>
<ul>
<li>Word practiced 7+ days ago → suggest it in the next quiz</li>
<li>Word at Recognition for 14+ days without improvement → flag for review</li>
</ul>
<p>This could appear as a "Review Due" filter option in <code>practice.html</code> alongside the existing Seen/Unseen filters.</p>
<hr>
<h2>Key Design Principles</h2>
<ol>
<li><strong>Passive exposure alone cannot achieve mastery</strong> — viewing cards counts but at half-weight. Active recall in quizzes is required.</li>
<li><strong>Production tasks count double</strong> — Fill the Gap and Sentence Scramble are harder cognitively and should advance mastery faster, rewarding users who engage with harder quiz modes.</li>
<li><strong>Hints reduce mastery gain</strong> — if a hint is used and the word is answered correctly, only unassisted-recall points are awarded (1.0 not 1.5). The system doesn't penalise for using hints but it doesn't reward equally.</li>
<li><strong>Level is based on mastery count, not quiz averages</strong> — quiz scores are shown but level is not a function of them. This prevents gaming the system by replaying easy quizzes.</li>
<li><strong>Higher threshold for endangered language context</strong> — the 25-point mastery threshold is deliberately set higher than what general SRS research suggests, reflecting the reality that Arrernte learners have no immersive environment to supplement app learning. This is supported by both the NT ILC policy's emphasis on sustained structured practice and the Yalbilinya report's finding that time-on-task is the strongest predictor of language learning outcomes.</li>
<li><strong>App as complement, not replacement</strong> — Akaltye is designed to supplement community-led learning, family, and Elder knowledge. The mastery system supports learners to build vocabulary as a foundation, not as a substitute for speaking with Arrernte people.</li>
</ol>
<hr>
<h2>References</h2>
<ul>
<li>
<p>Nation, I.S.P. (2001). <em>Learning Vocabulary in Another Language.</em> Cambridge University Press. → <a href="https://www.cambridge.org/core/books/learning-vocabulary-in-another-language/9A3E674C7A784F5ABEBF4C3B1BDBEF3B">Cambridge Core</a></p>
</li>
<li>
<p>Ebbinghaus, H. (1885). <em>Über das Gedächtnis.</em> Leipzig: Duncker &amp; Humblot. → <a href="https://www.gutenberg.org/ebooks/7749">English translation — Project Gutenberg</a></p>
</li>
<li>
<p>Settles, B. &amp; Meeder, B. (2016). <em>A Trainable Spaced Repetition Model for Language Learning.</em> Proceedings of ACL 2016, pp. 1848–1858. → <a href="https://aclanthology.org/P16-1174/">ACL Anthology</a> · <a href="https://doi.org/10.18653/v1/P16-1174">DOI</a></p>
</li>
<li>
<p>Webb, S. (2007). <em>The effects of repetition on vocabulary knowledge.</em> Applied Linguistics, 28(1), 46–65. → <a href="https://academic.oup.com/applij/article-abstract/28/1/46/174744">Oxford Academic</a> · <a href="https://doi.org/10.1093/applin/aml048">DOI</a></p>
</li>
<li>
<p>Hinton, L. (2001). <em>Language Revitalization: An Overview.</em> In Hinton &amp; Hale (Eds.), The Green Book of Language Revitalization in Practice. → <a href="https://books.google.com.au/books?id=R3RbAAAAMAAJ">Google Books</a></p>
</li>
<li>
<p>Leonard, W.Y. (2008). <em>When Is an Endangered Language "Authentic"?</em> American Indian Culture and Research Journal, 32(2). → <a href="https://uclajournals.org/doi/10.17953/aicr.32.2.e38257q50731337r">UCLA press</a></p>
</li>
<li>
<p>Northern Territory Department of Education. (2016, revised). <em>Keeping Indigenous Languages and Cultures Strong: A Plan for the Teaching and Learning of Indigenous Languages and Cultures in Northern Territory Schools.</em> → <a href="https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures">NT Education policy page</a></p>
</li>
<li>
<p>First Languages Australia. (2021). <em>Yalbilinya: National First Languages Education Project — Report on Best Practice Implementation of the Framework for Aboriginal Languages and Torres Strait Islander Languages.</em> → <a href="https://static1.squarespace.com/static/603c934c25c28820314562e0/t/64f69b5e99de09032cd870ef/1753678630029/Education+report+9+screen.pdf">Full report PDF</a></p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Learning Science & Progression System

A reference document for the design and future implementation of Akaltye's word mastery and player progression system. Based on established vocabulary acquisition research and Australian Indigenous languages education policy.

---

## Research Foundation

### Core Finding — Exposures Needed

**Paul Nation (2001)** — the leading researcher in second language vocabulary acquisition:

> A word needs to be encountered **10–15 times in varied contexts** before it is reliably retained.

This is the most widely cited figure in language learning research and forms the basis of the mastery model below.

📖 Nation, I.S.P. (2001). *Learning Vocabulary in Another Language.* Cambridge University Press. [[Cambridge Core](https://www.cambridge.org/core/books/learning-vocabulary-in-another-language/9A3E674C7A784F5ABEBF4C3B1BDBEF3B)](https://www.cambridge.org/core/books/learning-vocabulary-in-another-language/9A3E674C7A784F5ABEBF4C3B1BDBEF3B)

---

### The Forgetting Curve — Ebbinghaus (1885)

Still the foundation of modern spaced repetition systems:

* Without review, **50% of new information is forgotten within 1 hour**
* **70% is forgotten within 24 hours**
* Each **spaced review** resets and extends the retention window dramatically

**Implication for Akaltye:** Reviewing a word once is not enough. The system should encourage users to return to words over multiple sessions, not just study them intensively in one sitting.

📖 Ebbinghaus, H. (1885). *Über das Gedächtnis.* Leipzig: Duncker & Humblot. [[Translated English edition via Project Gutenberg](https://www.gutenberg.org/ebooks/7749)](https://www.gutenberg.org/ebooks/7749)

---

### Spaced Repetition Systems (SRS)

Duolingo's internal research (Settles & Meeder, 2016) using their Half-Life Regression model found that approximately **8–12 correctly recalled instances spread over time** is the threshold for durable retention.

Apps like Anki and Duolingo use spaced repetition because:

> 7 well-timed exposures beats 20 exposures in one sitting.

📖 Settles, B. & Meeder, B. (2016). *A Trainable Spaced Repetition Model for Language Learning.* Proceedings of ACL 2016, pp. 1848–1858.
- [[Full paper — ACL Anthology](https://aclanthology.org/P16-1174/)](https://aclanthology.org/P16-1174/)
- [[DOI: 10.18653/v1/P16-1174](https://doi.org/10.18653/v1/P16-1174)](https://doi.org/10.18653/v1/P16-1174)
- [[Duolingo blog explainer](https://blog.duolingo.com/how-we-learn-how-you-learn/)](https://blog.duolingo.com/how-we-learn-how-you-learn/)
- [[Source code & data — GitHub](https://github.com/duolingo/halflife-regression)](https://github.com/duolingo/halflife-regression)

---

### Vocabulary Acquisition Stages — Nation & Webb

| Stage | What it means | Exposures needed |
| --- | --- | --- |
| Noticing | Seen it, no meaning recalled yet | 1–2 |
| Recognition | Can recognise it with context | 3–5 |
| Recall | Can retrieve meaning unprompted | 7–10 |
| Production | Can use it correctly in a sentence | 12–15+ |
| Mastery | Automatic, no conscious effort | 15–20+ |

📖 Webb, S. (2007). *The effects of repetition on vocabulary knowledge.* Applied Linguistics, 28(1), 46–65.
- [[DOI: 10.1093/applin/aml048](https://doi.org/10.1093/applin/aml048)](https://doi.org/10.1093/applin/aml048)
- [[Oxford Academic abstract](https://academic.oup.com/applij/article-abstract/28/1/46/174744)](https://academic.oup.com/applij/article-abstract/28/1/46/174744)

---

### Overall Average Score

Show alongside level as a secondary metric — average % score across all quiz sessions:

```
Level: Intermediate
Words mastered: 47 / 325
Average quiz score: 74%
```

Average score tells users how they perform in the moment; mastery count tells them how much of the language they've consolidated over time. Both metrics together give a fuller picture.

---

## Context: Why This Matters for Arrernte

Akaltye is not a general-purpose language app. The research and policy context around **endangered and revival language learning** shapes how the progression system should be designed.

### Northern Territory Policy — *Keeping Indigenous Languages and Cultures Strong*

The NT Department of Education's official curriculum policy for Indigenous Languages and Cultures recognises that:

- All NT students should have access to education in Indigenous Languages and Cultures that reflects and respects their background
- Schools should develop meaningful programs by listening to, observing and working with **Indigenous Elders as the custodians of the languages**
- The NT ILC Curriculum is organised across three strands: **Country/Land, People and Kinship, and Natural Environment**
- Four learner pathways are provided: First Language, Language Revitalisation, Second Language, and Language and Cultural Awareness

The NT policy recommends **at least 2 hours per week** of structured language study for revitalisation learners — reflecting the reality that without immersive context, structured repetition is essential.

> "Strong ownership by local language Custodians and speakers is fundamental to the development of an Indigenous Language and Culture program."
> — NT ILC Curriculum

🔗 [[NT Department of Education — Indigenous Languages and Cultures policy](https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures)](https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures)
🔗 [[NT ILC Curriculum documents (all pathways)](https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures)](https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures)

**Implication for Akaltye's mastery threshold:** Arrernte learners have no immersive environment outside of community and family. This directly informs the decision to set the mastery threshold **higher than what general SRS research suggests** — 25 weighted points rather than the 8–12 that suffices for majority languages.

---

### Yalbilinya National First Languages Education Project (First Languages Australia, 2021)

The *Yalbilinya* report examines best-practice implementation of the Australian Curriculum Framework for Aboriginal Languages and Torres Strait Islander Languages across all states and territories. Several findings are directly relevant to Akaltye's design:

**On the three learner pathways:**
The Framework defines a **Language Revival Learner Pathway (LR)** — the most common pathway in Australia — for situations where:
- The language is not currently used for everyday communication in any community
- The language is being revived, renewed or reclaimed by speakers
- Learners identify with the language and culture but do not yet speak much of it

This is the context most Akaltye users operate in. The report notes that revitalisation learners need intensive, structured support — a digital tool like Akaltye sits within this model as a supplementary resource.

**On repetition and time:**
> "The number of teaching hours per week and continuity of teaching across the school years are strong predictors of language learning."

The NT recommends at least 2 hours/week for revitalisation learners. For app learners with no classroom support, **frequent short sessions spread over time** are preferable to marathon single-session study — this validates Akaltye's session-based approach and the spaced repetition logic of the future mastery system.

**On the importance of active recall:**
The report notes that passive exposure to language resources alone is insufficient — learners need **active production tasks** to develop lasting competency. This directly supports Akaltye's quiz-heavy approach and the principle that quiz scores count more toward mastery than card views.

**On digital tools in revival contexts:**
The report identifies digital resources — including apps — as part of the ecosystem of resources communities can draw on, alongside Elders, language centres, and classroom programs. Apps work best as a complement, not a replacement, for community-led learning.

**On data and outcomes:**
The report identifies a critical gap: very little data is collected on the effectiveness of language programs. Akaltye's tracking of words seen, quiz performance, and mastery levels is a small contribution to addressing this — building evidence for what digital tools can offer in revival contexts.

🔗 [[Yalbilinya: National First Languages Education Project — Full Report (PDF)](https://static1.squarespace.com/static/603c934c25c28820314562e0/t/64f69b5e99de09032cd870ef/1753678630029/Education+report+9+screen.pdf)](https://static1.squarespace.com/static/603c934c25c28820314562e0/t/64f69b5e99de09032cd870ef/1753678630029/Education+report+9+screen.pdf)
🔗 [[First Languages Australia](https://www.firstlanguages.org.au/)](https://www.firstlanguages.org.au/)

---

## Implementation Plan

> **Status: Not yet implemented.** Current system tracks seen counts and quiz totals only. The following describes what needs to be built.

### Phase 1 — Per-word Quiz Results (Backend)

**What needs to change in `practice.js` and `scramble.html`:**

* Record which specific words were answered correctly/incorrectly in each quiz session
* Record whether a hint was used for that word
* Record which quiz type produced the answer (MC, gap, scramble)

**New Firestore structure:**

```
users/{uid}/word_results/{word}/
  totalWeightedScore: number     // running weighted total
  correctCount: number           // total correct recalls
  lastPracticed: ISO timestamp
  sessions: [
    {
      date: ISO,
      quizType: 'meaning' | 'guess' | 'gap' | 'scramble',
      correct: boolean,
      hintUsed: boolean,
      pointsAwarded: number
    }
  ]
```

**New localStorage key:**

```
lexicon_word_results: {
  "Kwatye": {
    weightedScore: 8.5,
    correctCount: 5,
    lastPracticed: "2026-04-05T...",
    masteryLevel: "recall"
  }
}
```

### Phase 2 — Mastery Calculation (Frontend)

**New function in `sync.js`:**

```
function getMasteryLevel(weightedScore) {
  if (weightedScore >= 25) return 'mastery';
  if (weightedScore >= 15) return 'recall';
  if (weightedScore >=  8) return 'recognition';
  if (weightedScore >=  3) return 'noticing';
  return 'unseen';
}
```

**New function to calculate player level:**

```
function getPlayerLevel(wordResults) {
  const mastered = Object.values(wordResults)
    .filter(w => w.weightedScore >= 25).length;

  if (mastered >= 251) return { level: 'Fluent',       mastered };
  if (mastered >= 151) return { level: 'Advanced',     mastered };
  if (mastered >=  31) return { level: 'Intermediate', mastered };
  return                      { level: 'Beginner',     mastered };
}
```

### Phase 3 — Profile Page Updates

Display on `profile.html`:

* Player level badge (Beginner / Intermediate / Advanced / Fluent)
* Words mastered count with progress bar toward next level
* Average quiz score across all sessions
* Words by mastery stage (how many at Noticing / Recognition / Recall / Mastery)
* "Words to review" — words seen but not yet practiced in a quiz

### Phase 4 — Spaced Repetition Hints (Optional, Later)

Surface words that are due for review based on time since last practiced:

* Word practiced 7+ days ago → suggest it in the next quiz
* Word at Recognition for 14+ days without improvement → flag for review

This could appear as a "Review Due" filter option in `practice.html` alongside the existing Seen/Unseen filters.

---

## Key Design Principles

1. **Passive exposure alone cannot achieve mastery** — viewing cards counts but at half-weight. Active recall in quizzes is required.
2. **Production tasks count double** — Fill the Gap and Sentence Scramble are harder cognitively and should advance mastery faster, rewarding users who engage with harder quiz modes.
3. **Hints reduce mastery gain** — if a hint is used and the word is answered correctly, only unassisted-recall points are awarded (1.0 not 1.5). The system doesn't penalise for using hints but it doesn't reward equally.
4. **Level is based on mastery count, not quiz averages** — quiz scores are shown but level is not a function of them. This prevents gaming the system by replaying easy quizzes.
5. **Higher threshold for endangered language context** — the 25-point mastery threshold is deliberately set higher than what general SRS research suggests, reflecting the reality that Arrernte learners have no immersive environment to supplement app learning. This is supported by both the NT ILC policy's emphasis on sustained structured practice and the Yalbilinya report's finding that time-on-task is the strongest predictor of language learning outcomes.
6. **App as complement, not replacement** — Akaltye is designed to supplement community-led learning, family, and Elder knowledge. The mastery system supports learners to build vocabulary as a foundation, not as a substitute for speaking with Arrernte people.

---

## References

* Nation, I.S.P. (2001). *Learning Vocabulary in Another Language.* Cambridge University Press. → [[Cambridge Core](https://www.cambridge.org/core/books/learning-vocabulary-in-another-language/9A3E674C7A784F5ABEBF4C3B1BDBEF3B)](https://www.cambridge.org/core/books/learning-vocabulary-in-another-language/9A3E674C7A784F5ABEBF4C3B1BDBEF3B)

* Ebbinghaus, H. (1885). *Über das Gedächtnis.* Leipzig: Duncker & Humblot. → [[English translation — Project Gutenberg](https://www.gutenberg.org/ebooks/7749)](https://www.gutenberg.org/ebooks/7749)

* Settles, B. & Meeder, B. (2016). *A Trainable Spaced Repetition Model for Language Learning.* Proceedings of ACL 2016, pp. 1848–1858. → [[ACL Anthology](https://aclanthology.org/P16-1174/)](https://aclanthology.org/P16-1174/) · [[DOI](https://doi.org/10.18653/v1/P16-1174)](https://doi.org/10.18653/v1/P16-1174)

* Webb, S. (2007). *The effects of repetition on vocabulary knowledge.* Applied Linguistics, 28(1), 46–65. → [[Oxford Academic](https://academic.oup.com/applij/article-abstract/28/1/46/174744)](https://academic.oup.com/applij/article-abstract/28/1/46/174744) · [[DOI](https://doi.org/10.1093/applin/aml048)](https://doi.org/10.1093/applin/aml048)

* Hinton, L. (2001). *Language Revitalization: An Overview.* In Hinton & Hale (Eds.), The Green Book of Language Revitalization in Practice. → [[Google Books](https://books.google.com.au/books?id=R3RbAAAAMAAJ)](https://books.google.com.au/books?id=R3RbAAAAMAAJ)

* Leonard, W.Y. (2008). *When Is an Endangered Language "Authentic"?* American Indian Culture and Research Journal, 32(2). → [[UCLA press](https://uclajournals.org/doi/10.17953/aicr.32.2.e38257q50731337r)](https://uclajournals.org/doi/10.17953/aicr.32.2.e38257q50731337r)

* Northern Territory Department of Education. (2016, revised). *Keeping Indigenous Languages and Cultures Strong: A Plan for the Teaching and Learning of Indigenous Languages and Cultures in Northern Territory Schools.* → [[NT Education policy page](https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures)](https://education.nt.gov.au/policies/curriculum/indigenous-languages-and-cultures)

* First Languages Australia. (2021). *Yalbilinya: National First Languages Education Project — Report on Best Practice Implementation of the Framework for Aboriginal Languages and Torres Strait Islander Languages.* → [[Full report PDF](https://static1.squarespace.com/static/603c934c25c28820314562e0/t/64f69b5e99de09032cd870ef/1753678630029/Education+report+9+screen.pdf)](https://static1.squarespace.com/static/603c934c25c28820314562e0/t/64f69b5e99de09032cd870ef/1753678630029/Education+report+9+screen.pdf)