# Name Generation Strategy Guide

## Strategy 1: Literal

Name it what it does. The most boring strategy, but it sets a clarity baseline.
If nothing else beats the literal name on net score, the literal name might be right.

**Strengths:** Maximum clarity, zero interpretation required.
**Weaknesses:** Forgettable, generic, often already taken.

**When to use:** CLI tools, internal utilities, anything where discoverability
matters more than personality. If someone needs to `pip install` it, they should
be able to guess the name.

**Examples:**
- `black` (Python formatter — literal: it makes everything one color)
- `grep` (literally: Global Regular Expression Print)
- "Spell Check," "File Finder," "Word Counter"

**Anti-pattern:** Don't dress up a literal name with unnecessary adjectives.
"Smart Word Analyzer Pro" is worse than "Word Analyzer."

---

## Strategy 2: Metaphor

Draw from a domain adjacent to but different from the thing itself.
The best metaphor names create a whole world you can extend.

**Strengths:** Sticky, evocative, extensible (sub-features can use the same metaphor).
**Weaknesses:** Can obscure purpose. Risk of being too clever.

**When to use:** Products, brands, creative tools, anything where personality matters.

**How to find good metaphor domains:**
1. What does the tool DO physically? (dig, split, sort, filter, connect)
2. What professions do that same physical action?
   - Digging → mining, archaeology, gardening
   - Splitting → butchery, woodworking, geology
   - Filtering → coffee, chemistry, water treatment
   - Connecting → sewing, welding, networking
3. What vocabulary does that profession use?
4. Do any of those words have double meanings relevant to your project?

**Examples:**
- Docker (shipping containers → software containers)
- Slack (nautical: slack in a rope → relaxed communication)
- Apache Kafka (author who wrote about bureaucratic nightmares → message queues)
- Cleave Hitch (sailing knot named after "cleave" → paradoxical pun tool)

**Anti-pattern:** Don't force a metaphor domain that doesn't connect.
If you're naming a database tool "Falcon," there should be a reason beyond
"falcons are cool."

---

## Strategy 3: Reference

Allude to something in culture, science, literature, or history.

**Strengths:** Instant depth for people who get the reference. Conversation starter.
**Weaknesses:** Excludes people who don't get it. Can feel pretentious. References
age badly (what's clever today is cringe in 5 years).

**When to use:** Tools for a specific community that shares cultural context.

**Quality test:** The name should work even if you DON'T get the reference.
"Pandora" works as a music service even if you don't know Greek mythology.
"Ozymandias" as a project management tool only works if you've read Shelley.

**Examples:**
- Jupyter (Julia + Python + R, but also references Galileo's Jupiter notebooks)
- Redis (REmote DIctionary Server, but sounds like a name)
- Prometheus (monitoring tool — he gave humans fire/knowledge, Zeus punished him)

**Anti-pattern:** Schrödinger's Anything. Putting "Schrödinger's" in front of a
noun was clever in 2010. It now signals "I took one physics class and want you
to know about it."

---

## Strategy 4: Portmanteau

Blend two words into one.

**Strengths:** Compact, often catchy, can communicate two ideas simultaneously.
**Weaknesses:** HIGH cringe risk. Portmanteaus are the junk food of naming —
satisfying in the moment, regrettable later. The pun version (jamming "pun" into
other words) is especially hazardous.

**When to use:** Consumer brands where catchiness is paramount. Use VERY sparingly
for technical tools.

**Quality test:** Does the portmanteau sound like it could be a real word?
"Brunch" passes. "Punreliable" does not.

**Cringe scale for portmanteaus:**
- **0 cringe:** The blend creates a word that sounds natural and both source words
  are clearly audible. (Brunch, Podcast, Labradoodle)
- **-1 cringe:** The blend works but one source word dominates. (Pinterest = Pin + Interest,
  but most people just hear "Pinterest")
- **-2 cringe:** The blend requires the reader to actively decode it, and the
  decoding moment feels like being handed a business card at a networking event.
  (Amazeballs, Funemployment, Infotainment)
- **-3 cringe:** The blend jams a keyword into an unrelated word and expects you
  to find it delightful. (Punderful, Groan-acopia, Datalicious)

**Anti-pattern:** If your portmanteau would work as a hashtag on a brand's
Instagram post, it's probably cringe.

---

## Strategy 5: Reclamation

Take an existing, common word and make it mean something new in your context.

**Strengths:** Instantly memorable (it's already a word you know). Creates a
satisfying "aha" when the connection clicks. Clean, simple, elegant.
**Weaknesses:** SEO nightmare. Hard to trademark. Might not convey purpose.

**When to use:** When you find a word whose existing meaning maps perfectly
to your concept. Don't force it — reclamation only works when the fit is natural.

**Quality test:** Can you explain the connection in one sentence?
- "Cleave: it means both to split apart and to cling together, which is
  exactly what a paradoxical pun does." ✓
- "Bloom: because your code... blooms? Like a flower?" ✗

**Examples:**
- Rust (the programming language — systems programming that prevents "rust"/decay)
- Swift (fast language, also a bird — lightweight, quick)
- Notion (a thought/idea — a workspace for capturing them)
- Cleave (splits AND clings — a tool for words that contradict themselves)

**Anti-pattern:** Don't reclaim a word just because it sounds cool. "Obsidian"
is a great name for a knowledge management tool (volcanic glass → forged under
pressure → hard/permanent). "Obsidian" for a to-do list app is just a word.

---

## Strategy 6: Compound Fracture

Take a compound word or common phrase and re-parse it so the components
mean something new.

**Strengths:** The "aha" moment when someone realizes the compound breaks
two ways. Feels discovered rather than invented.
**Weaknesses:** Can be too clever. If the re-parsing is a stretch, it feels forced.

**When to use:** When you find a phrase where both parsings are natural and relevant.

**Quality test:** Both parsings must be independently grammatical and meaningful.
- "Pivot Table" = Excel pivot table AND a table of pivot words ✓
- "Fault Line" = geological fracture AND a line/row with a flaw ✓
- "Seam Ripper" = sewing tool AND something that rips seams in meaning ✓
- "Over Sight" = supervision AND failing to see = decent but the two parsings
  don't create enough tension ✗

**Anti-pattern:** Don't hyphenate to force the re-parsing. If you need the
hyphen for the second reading to work, the compound fracture isn't natural enough.

---

## Strategy 7: Sound-First

Start with phonetics, rhythm, mouth-feel. Find meaning after.

**Strengths:** Produces names that are pleasant to say, which correlates with
memorability. Can discover combinations that meaning-first approaches miss.
**Weaknesses:** Meaning is often retrofitted and thin. Can produce nonsense.

**When to use:** Consumer brands, apps, anything that needs to be spoken aloud
frequently. Less useful for technical tools.

**Techniques:**
- One punchy syllable (Slack, Stripe, Plaid)
- Two syllables with stress on the first (Notion), or three (Amazon)
- Repeated sounds (Coca-Cola, TikTok, Lululemon)
- Ends in a vowel sound (Spotify, Shopify — the "-ify" suffix)

**Anti-pattern:** Don't add random vowels to make a word look like a startup.
Flickr → fine (2005). Tumblr → fine. Readr, Writr, Codr → stop.

---

## Strategy 8: Negation / Inversion

Name it by what it isn't, what it undoes, or what it opposes.

**Strengths:** Creates intrigue. Implies the tool fixes a problem.
**Weaknesses:** Can be confusing (what does "Unsearch" do?). Negative
framing can feel pessimistic.

**When to use:** When the tool solves a clear problem and the negation
is self-explanatory.

**Examples:**
- Unsplash (photos without the splash/watermark)
- Neverinstall (cloud apps, never install locally)
- The Other Sense (the meaning you didn't see at first)

**Anti-pattern:** Don't negate just for edginess. "Anti-Name" or "Un-Word"
tells you nothing about what the tool actually does.
