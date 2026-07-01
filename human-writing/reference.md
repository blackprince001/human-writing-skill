# Reference: full catalog of AI-writing tells

Companion to `SKILL.md`. Load this when you want the exhaustive list — every
category of tell from Wikipedia's [Signs of AI
writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), plus the
full flagged-vocabulary list. Source is CC BY-SA 4.0.

Important caveat, straight from the source: these are *signs*, not proof. Human
writers use every one of these constructions sometimes. The tell is
**clustering** — many of them, densely, in text that also says little. A single
em dash or one "moreover" means nothing. Judge the whole, not the word.

---

## 1. Content and meaning

| Tell | What it looks like | Fix |
| --- | --- | --- |
| Undue emphasis on significance | "marks a pivotal moment", "stands as a testament", "reflects broader trends" | State the fact; let it carry its own weight |
| Notability puffery | Listing every outlet that mentioned the subject; "active social media presence" | Cite the best source once; drop the rest |
| Superficial analysis | Trailing "-ing" clauses that assert synthesis: "…, highlighting its impact" | Cut the clause or back it with evidence |
| Promotional language | Travel-brochure adjectives; press-release tone | Describe neutrally |
| Vague attribution | "experts suggest", "observers argue", "studies show" — no name | Name the source or delete the claim |
| Challenges/future-prospects formula | "Despite challenges… poised to play a growing role" | Stop when the content ends |
| Improper lead / definition | Treating a list title or broad topic as a proper noun to be "defined" | Discuss the subject directly |

## 2. Language and grammar

- **Copula avoidance:** *serves as, functions as, stands as, features, boasts*
  instead of *is / has*.
- **Negative parallelisms:** *not only X but also Y*; *not X, but Y*; *X rather
  than Y* used as reflexive filler.
- **Rule of three:** tripled adjectives/clauses (*strategic, efficient, and
  sustainable*) regardless of what the meaning needs.
- **Elegant variation:** cycling synonyms to avoid repeating a word (*artist →
  creative practitioner → visual theorist*) until it reads as thesaurus abuse.
- **Filler transitions:** sentence-initial *Moreover, Furthermore,
  Additionally, In conclusion, It is important to note that.*

### Flagged vocabulary (high-frequency AI words)

These words are not banned — they cluster in AI text. If several appear on one
page, look hard.

> additionally, align (with), aims to, boasts, bolster, capture (the essence),
> commitment to, complex/complexity, comprehensive, crucial, cutting-edge,
> delve, demonstrate, dive into, elevate, emphasize, enduring, enhance, ensure,
> essential, evolving, fascinating, folks, foster, framework, functionality,
> garner, groundbreaking, holistic, in the realm of, interplay, intricate,
> journey, keen, landscape, leverage, meticulous, moreover, navigate,
> nestled, notably, nuanced, paradigm, pivotal, profound, realm, renowned,
> resonate, rich (tapestry/heritage), robust, seamless, showcase, significant,
> stands as, streamline, tapestry, testament, underscore, unleash, unlock,
> unwavering, vibrant, vital

## 3. Style and formatting

- Title Case in headings ("Impact Of Technology") instead of sentence case.
- Excessive boldface for emphasis ("key takeaways" style) mid-prose.
- Inline-header lists: **Term:** description, **Term:** description — when the
  content is really prose.
- Em-dash overuse for emphasis or clause separation.
- Tables in odd places or with unconventional layout.
- Curly/smart quotes where the document uses straight quotes (or vice versa).
- Heading levels skipped (H2 → H4).
- Horizontal rules / thematic breaks placed right before headings.

## 4. Markup and technical (Wikipedia-specific, but instructive)

- Markdown (`**bold**`, `*italic*`) left in a wikitext context.
- Broken references, unclosed brackets, malformed templates.
- Citation problems: dead links, invalid or mismatched DOIs/ISBNs, book cites
  with no page number, leftover UTM tracking parameters in URLs.
- References to things that don't exist: fake shortcuts, invented policies or
  templates, nonexistent categories.

## 5. Chat/comment artifacts (text a model forgot to strip)

- Canned assurances: "This is high-quality, good-faith content adhering to all
  policies."
- Unprompted offers: "I welcome feedback and am open to suggestions."
- Knowledge-cutoff disclaimers: "As of my last update…", speculation about gaps
  in sources.
- Emoji used as section markers or emphasis.
- Placeholder text left in: "[citation needed]", "[example needed]", "insert X
  here".

---

## On detection accuracy (why this is guidance, not a test)

The source is candid about limits:

- Automated AI detectors have **non-trivial error rates** and are easily fooled
  by light editing.
- Unaided human judgment is near **chance**.
- Experienced reviewers using LLMs heavily reach ~90% accuracy — but still
  produce **false positives**.
- Ordinary human language is increasingly **shaped by exposure to LLMs**, so the
  patterns blur over time.

Practical upshot for writing: don't game a detector. Write with specific
content, a real voice, and no filler. That defeats every tell on this list at
the source, because the tells are mostly symptoms of having nothing to say.
