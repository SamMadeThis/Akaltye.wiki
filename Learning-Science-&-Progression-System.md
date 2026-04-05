<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Learning Science &amp; Progression System</h1>
<p>A reference document for the design and future implementation of Akaltye's word mastery and player progression system. Based on established vocabulary acquisition research.</p>
<hr>
<h2>Research Foundation</h2>
<h3>Core Finding — Exposures Needed</h3>
<p><strong>Paul Nation (2001)</strong> — the leading researcher in second language vocabulary acquisition:</p>
<blockquote>
<p>A word needs to be encountered <strong>10–15 times in varied contexts</strong> before it is reliably retained.</p>
</blockquote>
<p>This is the most widely cited figure in language learning research and forms the basis of the mastery model below.</p>
<h3>The Forgetting Curve — Ebbinghaus (1885)</h3>
<p>Still the foundation of modern spaced repetition systems:</p>
<ul>
<li>Without review, <strong>50% of new information is forgotten within 1 hour</strong></li>
<li><strong>70% is forgotten within 24 hours</strong></li>
<li>Each <strong>spaced review</strong> resets and extends the retention window dramatically</li>
</ul>
<p><strong>Implication for Akaltye:</strong> Reviewing a word once is not enough. The system should encourage users to return to words over multiple sessions, not just study them intensively in one sitting.</p>
<h3>Spaced Repetition Systems (SRS)</h3>
<p>Duolingo's internal research (Settles &amp; Meeder, 2016) using their Half-Life Regression model found that approximately <strong>8–12 correctly recalled instances spread over time</strong> is the threshold for durable retention.</p>
<p>Apps like Anki and Duolingo use spaced repetition because:</p>
<blockquote>
<p>7 well-timed exposures beats 20 exposures in one sitting.</p>
</blockquote>
<h3>Vocabulary Acquisition Stages — Nation &amp; Webb</h3>

Stage | What it means | Exposures needed
-- | -- | --
Noticing | Seen it, no meaning recalled yet | 1–2
Recognition | Can recognise it with context | 3–5
Recall | Can retrieve meaning unprompted | 7–10
Production | Can use it correctly in a sentence | 12–15+
Mastery | Automatic, no conscious effort | 15–20+


<h3>Overall Average Score</h3>
<p>Show alongside level as a secondary metric — average % score across all quiz sessions:</p>
<pre><code>Level: Intermediate
Words mastered: 47 / 325
Average quiz score: 74%
</code></pre>
<p>Average score tells users how they perform in the moment; mastery count tells them how much of the language they've consolidated over time. Both metrics together give a fuller picture.</p>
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
<pre><code class="language-javascript">function getMasteryLevel(weightedScore) {
  if (weightedScore &gt;= 25) return 'mastery';
  if (weightedScore &gt;= 15) return 'recall';
  if (weightedScore &gt;=  8) return 'recognition';
  if (weightedScore &gt;=  3) return 'noticing';
  return 'unseen';
}
</code></pre>
<p><strong>New function to calculate player level:</strong></p>
<pre><code class="language-javascript">function getPlayerLevel(wordResults) {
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
<li>
<p><strong>Passive exposure alone cannot achieve mastery</strong> — viewing cards counts but at half-weight. Active recall in quizzes is required.</p>
</li>
<li>
<p><strong>Production tasks count double</strong> — Fill the Gap and Sentence Scramble are harder cognitively and should advance mastery faster, rewarding users who engage with harder quiz modes.</p>
</li>
<li>
<p><strong>Hints reduce mastery gain</strong> — if a hint is used and the word is answered correctly, only unassisted-recall points are awarded (1.0 not 1.5). The system doesn't penalise for using hints but it doesn't reward equally.</p>
</li>
<li>
<p><strong>Level is based on mastery count, not quiz averages</strong> — quiz scores are shown but level is not a function of them. This prevents gaming the system by replaying easy quizzes.</p>
</li>
<li>
<p><strong>Higher threshold for endangered language context</strong> — the 25-point mastery threshold is deliberately set higher than what general SRS research suggests, reflecting the reality that Arrernte learners have no immersive environment to supplement app learning.</p>
</li>
</ol>
<hr>
<h2>References</h2>
<ul>
<li>Nation, I.S.P. (2001). <em>Learning Vocabulary in Another Language.</em> Cambridge University Press.</li>
<li>Ebbinghaus, H. (1885). <em>Über das Gedächtnis.</em> Leipzig: Duncker &amp; Humblot.</li>
<li>Settles, B. &amp; Meeder, B. (2016). <em>A Trainable Spaced Repetition Model for Language Learning.</em> Proceedings of ACL 2016.</li>
<li>Hinton, L. (2001). <em>Language Revitalization: An Overview.</em> In Hinton &amp; Hale (Eds.), The Green Book of Language Revitalization in Practice.</li>
<li>Leonard, W.Y. (2008). <em>When Is an Endangered Language "Authentic"?</em> American Indian Culture and Research Journal, 32(2).</li>
<li>Webb, S. (2007). <em>The effects of repetition on vocabulary knowledge.</em> Applied Linguistics, 28(1), 46–65.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>