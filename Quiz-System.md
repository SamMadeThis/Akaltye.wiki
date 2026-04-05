<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Quiz System</h1>
<h2>Quiz Modes</h2>

Mode key | Display name | Description
-- | -- | --
guess | Guess the Word | See English definition → pick Arrernte word (4 options)
meaning | Meaning Match | See Arrernte word → pick correct English meaning (4 options)
gap | Fill the Gap | Complete example sentence with the missing Arrernte word
match | Match Synonym | Tap to pair Arrernte words with their English meanings
shuffle | Game Shuffle | Cycles through guess → meaning → gap → meaning → guess


<h3>Quiz log entry shape</h3>
<pre><code class="language-javascript">{
  mode:  "Meaning Match",    // display name of quiz mode
  score: 7,                  // correct answers
  total: 10,                 // total questions
  pct:   70,                 // Math.round(score/total*100)
  time:  "14:32",            // HH:MM
  date:  "5 Apr",            // human-readable date
  iso:   "2026-04-05T..."    // ISO timestamp for sorting
}
</code></pre>
<p>Up to 50 entries kept (oldest dropped). Shown in practice screen (last 6) and history page (all).</p>
<hr>
<h2>Auto-Seen System</h2>
<p>Words are marked as seen automatically after the user stays on a card for <strong>1.5 seconds</strong>. Rapidly skipping does not inflate seen counts.</p>
<p>The timer is cancelled on navigation (<code>clearTimeout</code>) and restarted fresh on each new card.</p>
<p>Seen count and last-seen timestamp are stored per word in <code>lexicon_seen</code>.</p></body></html><!--EndFragment-->
</body>
</html>

<p>Practice screen </p>
<img width="600"  alt="image" src="https://github.com/user-attachments/assets/af777328-20eb-4fff-ae27-800c2f5d5089" />
