# Connotation Search Procedure

## Why This Step Exists

Names live in the wild. They'll be spoken in meetings, typed in URLs, abbreviated
in Slack, printed on swag, googled by strangers, and encountered by people from
cultures and generations you didn't think about. A name that scores well on your
rubric can still be a disaster if it means something terrible in Portuguese or
contains an unfortunate substring.

This step is your last line of defense. It's also your best source of unexpected
upside — connotation search sometimes reveals that a name has a beautiful
etymology or cultural resonance you didn't plan.

## The Checklist

Run every check for every surviving candidate. Don't skip checks because a name
"seems fine." The worst connotation disasters are always the ones nobody thought
to look for.

### Layer 1: Name Collisions (web search)

Search for each of these. Use web search tools, not your training data — names
are registered and trademarked constantly, and your knowledge may be outdated.

| Query | What you're looking for |
|-------|------------------------|
| `"[name]"` | Exact matches. Existing products, companies, bands, projects. |
| `"[name]" [domain]` | Same-domain collision. "[name] software" or "[name] band" etc. |
| `"[name]" site:github.com` | Existing repos. |
| `"[name]" site:npmjs.com` | Existing packages (for JS tools). |
| `"[name]" site:pypi.org` | Existing packages (for Python tools). |
| `"[name]" trademark` | Registered trademarks or obvious mark conflicts. |
| `[name].com` | Domain availability or an obvious domain collision. |

**Scoring collisions:**
- **0 (clear)**: No meaningful results. The namespace is open.
- **-1 (minor)**: Exists but in a completely different domain. A restaurant
  in Ohio shares the name with your dev tool. Probably fine.
- **-2 (same domain)**: Exists in your domain or an adjacent one. Confusing
  for users. Risky for SEO. Possible trademark issues.
- **-3 (fatal)**: A well-known product, company, or trademarked term.
  Disqualify unless user explicitly accepts the risk.

### Layer 2: Phonetic & Auditory

Say the name out loud. Then ask:

- **Homophones**: What other words does it sound like?
  "Flicker" is fine. "Niggardly" is a real English word that sounds like
  something else entirely — phonetic risk regardless of etymology.
- **Fast speech**: Say it fast 5 times. Does it blur into something else?
  "Jotly" said fast sounds like "jollity" — fine. But check.
- **Rhyme associations**: What rhymes with it? Are any of those rhymes vulgar,
  violent, or politically charged?
- **Spoonerism risk**: Swap the first consonants of a two-word name.
  "Smart Fella" → "Fart Smella." Check every two-word name this way.

### Layer 3: Textual & Visual

Write the name in every form it will appear:

| Form | Check for |
|------|-----------|
| lowercase | Embedded substrings: `therapist`, `penisland`, `kidsexchange` |
| ALLCAPS | Different word boundaries: `MEGAFLICKS` vs `mega flicks` |
| camelCase | Ambiguous breaks: `iTunesPodCast` vs `iTunesPod Cast` |
| URL form | `[name].com` — does it parse differently as a domain? |
| Hashtag | `#[name]` — any substring issues when squished? |
| Acronym | If multi-word, what do the initials spell? |

### Layer 4: Cross-Language

For any name that will reach an international audience, check meaning in:

**Tier 1 (always check):**
- Spanish (500M+ speakers)
- French (300M+ speakers)
- Mandarin Chinese (pinyin romanization)
- Arabic (romanized)
- Hindi (romanized)
- Portuguese (260M+ speakers)

**Tier 2 (check for global products):**
- German, Japanese, Korean, Russian, Italian, Turkish, Vietnamese, Thai

**How to check:**
- Search `"[name]" meaning [language]`
- Search `"[name]" [language] translation`
- If the name is a real English word, search its direct translation and check
  whether the reverse translation has unintended meanings

**Common traps:**
- "Gift" means "poison" in German
- "Nova" means "doesn't go" in Spanish (no va) — Chevy learned this the hard way
- "Mist" means "manure" in German
- "Latte" means "erection" in some German dialects
- Numbers: 4 is unlucky in Chinese/Japanese/Korean (sounds like "death")

### Layer 5: Cultural & Historical

- **Historical figures/events**: Was this the name of a dictator, a massacre,
  a slaver, a concentration camp? Search `[name] history` and `[name] war`.
- **Religious terms**: Does it reference something sacred in any major religion?
  Even oblique references can offend.
- **Political charge**: Could this be read as taking a political side?
  Names containing "liberty," "patriot," "revolution," "woke" etc. carry baggage.
- **Generational slang**: Search `[name] slang` and `[name] urban dictionary`.
  Slang shifts fast. What's neutral today may be vulgar in 2 years.
- **Meme association**: Has this word become a meme? Meme associations are sticky
  and hard to overwrite.

### Layer 6: Positive Discovery

Not everything you find will be bad. Look for:

- **Etymology**: What's the word's origin? Latin, Greek, Old English roots can
  add depth. "Cleave" comes from Old English *clēofan* (to split) — the
  auto-antonym has been baked in for a thousand years.
- **Cultural resonance**: Does the name connect to a myth, a tradition, or a
  concept in another culture that enriches its meaning?
- **Visual associations**: Does the name evoke a strong visual? This helps
  with logo design and brand memory.
- **Musical quality**: Does the name have a rhythm, a cadence, an internal
  rhyme that makes it pleasant to say?

Record positive discoveries. They become ammunition for selling the name
to stakeholders, writing the "about" page, or designing the logo.

## After the Search

Update the scoring table with:
1. A new **Collision** column for any name that had collision results
2. Revised **Inappropriate** scores based on findings
3. Tooltip notes explaining what was found (both positive and negative)
4. A **Connotation status** indicator:
   - ✓ Clean — passed all checks, no issues
   - ⚠ Flagged — minor issue found, user should be aware
   - ✗ Disqualified — fatal issue found

Names marked ✓ have earned trust. They've been pressure-tested beyond the
rubric. This matters — a name with a net score of 8 and a clean connotation
check is often a better pick than a name with a net score of 10 that hasn't
been checked yet.

## Running Connotation Search at Scale

When processing 30+ candidates, triage:

1. **Quick scan all survivors**: One web search per name, check first page of
   results. Takes ~30 seconds per name. Disqualify obvious collisions.
2. **Deep scan top 10**: Full checklist on the top 10 scorers. This is where
   you spend the time.
3. **Final sweep on winner**: Run every check one more time before presenting
   the final recommendation.

This tiered approach prevents spending 20 minutes researching a name that
would have been cut anyway.
