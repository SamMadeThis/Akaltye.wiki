<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Word Data &amp; Lexicon</h1>
<h2>Source File</h2>
<p><strong>Spreadsheet:</strong> <code>updload_5APRIL_LEXICON.xlsx</code> (kept privately — do not commit to repo)</p>
<p><strong>Generated file:</strong> <code>js/words-data.js</code> — regenerate from the spreadsheet when adding new words.</p>
<p>The spreadsheet has 4 sheets:</p>
<ul>
<li><code>akaltye_lexicon_updated</code> — main word list (source of truth)</li>
<li><code>Quiz Bank</code> — manual quiz questions (legacy)</li>
<li><code>Add New Word</code> — template for new entries</li>
<li><code>Sound Guide</code> — pronunciation reference</li>
</ul>
<hr>
<h2>Word Object Shape</h2>
<p>Every word in <code>WORDS</code> has this structure:</p>
<pre><code class="language-javascript">{
  word:       "Kwatye",              // Arrernte word string (case-sensitive)
  phonetic:   "Kwa-dja",            // pronunciation guide
  pos:        "noun",               // part of speech
  definition: ["Water", "Rain"],    // array — all senses/meanings
  tags:       ["beginner", "weather"], // fine-grained category tags
  groups:     ["country", "level"], // derived top-level groups (auto-generated)
  examples:   ["Sentence with word in context (Translation)."], // 0–2 items
  notes:      "Optional variant form or dialect note"  // optional field
}
</code></pre>
<h3>Parts of Speech used</h3>
<p><code>noun</code> · <code>verb</code> · <code>adjective</code> · <code>adverb</code> · <code>pronoun</code> · <code>interjection</code> · <code>interrogative</code> · <code>determiner</code> · <code>demonstrative</code> · <code>phrase</code></p>
<hr>
<h2>Lexicon Group Structure</h2>
<p>Groups are the top-level categories shown on the Explore page. Each group is derived from one or more fine-grained tags. This mapping lives in:</p>
<ul>
<li>Comments at the top of <code>words-data.js</code></li>
<li>The <code>GROUP_SUBTAGS</code> object in <code>explore.html</code> and <code>practice.html</code></li>
</ul>

Group | Sub-tags it covers
-- | --
people | family, people, interaction, communication, classroom, command
country | nature, animals, plants, weather, country, place names, travel
emotions | emotion, states, thinking
body | body
language | verb, grammar, pronoun, describing, quantity, location, movement, colour
daily life | food, objects, time
culture | culture, spiritual
cheeky | cheeky, fun
rude | rude, curses
level (separate filter) | beginner, intermediate, advanced


<hr>
<h2>Adding New Words</h2>
<ol>
<li>Add a row to <code>akaltye_lexicon_updated</code> sheet in the spreadsheet</li>
<li>Fill: Word, Phonetic, Part of Speech, Definition 1–3, Example 1–2, Tags, Notes</li>
<li>For <strong>rude/cheeky</strong> words not in the spreadsheet, add the word string to <code>EXTRA_TAGS</code> in the generator script</li>
<li>Re-run the generator script to rebuild <code>words-data.js</code></li>
<li>Commit and push — GitHub Actions will redeploy</li>
</ol>
<h3>Tags for new words</h3>
<p>Always include a <strong>level tag</strong> (<code>beginner</code>, <code>intermediate</code>, or <code>advanced</code>) plus at least one <strong>category tag</strong>.</p>
<p>For words that are cheeky or rude, add <code>cheeky</code>, <code>fun</code>, <code>rude</code>, or <code>curses</code> as extra tags — they will automatically appear in the Cheeky and Rude Words lexicon groups.</p>
<hr>
<h2>Definition Cycling</h2>
<p>Words with multiple definitions (e.g. Mwarre has 9 senses) cycle through them across quiz sessions using a module-level <code>defIndex</code> Map in <code>practice.js</code>. This means users gradually encounter all meanings of a word, not just the first one.</p>
<hr>
<h2>Example Sentences</h2>
<p>Only 49 of 325 words currently have example sentences. The <strong>Fill the Gap</strong> quiz type requires an example sentence — if none exists, it falls back to a <strong>Meaning Match</strong> question instead of the hollow "The word ___ means X" fallback.</p>
<p>Adding more example sentences is the single highest-impact improvement to quiz quality.</p></body></html><!--EndFragment-->
</body>
</html>