# Humanizer SEO

A skill for Claude Code and OpenCode that rewrites and expands **English B2B SEO content** so it sounds more natural, fits buyer search intent, and is more usable for export websites. It is especially suited to product pages, collection pages, solution pages, and FAQ-rich industrial landing pages.

This version is built for workflows where the user already has:
- a target keyword
- a page outline (H1/H2/H3)
- a rough AI draft or section notes
- optional reference materials such as website copy, company intros, specs, PDFs, or case information

The skill then helps:
- expand H2 sections based on H3 bullets
- absorb and remove raw H3 prompts from the final page copy
- humanize AI-generated text
- preserve SEO meaning without keyword stuffing
- add FAQ sections
- organize technical/spec content
- integrate useful company and product facts from references

## Best fit scenarios

Use this skill when you need to create or refine:
- English product pages
- category / collection pages
- waste sorting or recycling equipment pages
- industrial machinery landing pages
- buyer-facing solution pages
- SEO pages that need FAQ and technical support content

## What makes this version different from the original Humanizer

The original Humanizer focused on removing signs of AI-generated writing.

**Humanizer SEO** keeps that goal, but adds:
- page-type awareness
- SEO-aware rewriting
- H2/H3 outline expansion
- FAQ generation guidance
- specification / parameter section support
- B2B industrial writing rules
- reference extraction and integration

In short:
> It is not just a humanizer. It is a humanizer for English SEO pages.

## Installation

### Claude Code

Clone directly into Claude Code's skills directory:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/blader/humanizer.git ~/.claude/skills/humanizer-seo
```

Or copy the skill file manually if you already have this repo cloned:

```bash
mkdir -p ~/.claude/skills/humanizer-seo
cp SKILL.md ~/.claude/skills/humanizer-seo/
```

### OpenCode

Clone directly into OpenCode's skills directory:

```bash
mkdir -p ~/.config/opencode/skills
git clone https://github.com/blader/humanizer.git ~/.config/opencode/skills/humanizer-seo
```

Or copy the skill file manually if you already have this repo cloned:

```bash
mkdir -p ~/.config/opencode/skills/humanizer-seo
cp SKILL.md ~/.config/opencode/skills/humanizer-seo/
```

> **Note:** OpenCode also scans `~/.claude/skills/` for compatibility, so a single clone into `~/.claude/skills/humanizer-seo/` works for both tools.

## Usage

### Basic invocation

```text
/humanizer-seo

[paste your content here]
```

Or ask directly:

```text
Please use humanizer-seo to rewrite this English SEO page.
```

## Recommended input format

The skill works best when you provide structured input.

### Example input

```text
Keyword:
Waste Bag Opener Machine

SEO Title:
Waste Bag Opener Machine for Waste Sorting | Single & Double Shaft Solutions

Meta Description:
Efficient waste bag opener machines for MSW sorting plants. Explore single shaft and double shaft bag openers for high throughput, reduced material damage, and optimized waste separation.

Keywords:
bag opener machine, waste bag opener, MSW bag opener, single shaft bag opener, double shaft bag opener, garbage bag breaking machine, waste sorting equipment, bag opener for recycling plant

Page Type:
Collection page

Target Word Count:
1500-2000 words

Outline:
H1: Waste Bag Opener Machine for Efficient Waste Sorting
H2: What Is a Waste Bag Opener Machine?
H3:
- Definition of waste bag opener in MSW sorting
- Why bag opening is critical before sorting
- Bag opener vs shredder: key differences

H2: Types of Waste Bag Opener Machines
H3:
- Single shaft bag opener machine
- Double shaft bag opener machine
- Key differences and suitable scenarios

H2: FAQ
H3:
- What is the difference between a bag opener and a shredder?
- What capacity can a bag opener handle?
- Will the machine damage recyclable materials?

References:
- Company exports to more than 100 countries
- Provides customized sorting line design
- Can integrate bag opener with trommel screen and air separator
- [paste catalog text / website copy / project notes]
```

## Expected behavior

When given H2 + H3 structure, the skill should:
1. write full section content under each H2
2. use the H3 bullets as drafting logic
3. absorb the H3 ideas into natural paragraphs
4. remove the raw H3 bullet prompts from the final output
5. keep the final copy suitable for an English website page

## Reference handling

You can also provide:
- a website URL
- client company introduction
- technical parameter lists
- PDF catalog text
- case studies
- project notes
- Chinese notes about the company or product

The skill should extract useful details and integrate them where relevant, such as:
- company strength
- export experience
- engineering support
- applications
- project capability
- technical specifications
- after-sales details

### Important rule
The skill should **not invent facts**.
If exact values or claims are not provided, it should:
- keep the wording cautious
- use a parameter table template if needed
- avoid fake certifications, case studies, throughput numbers, or unsupported claims

## Output expectations

Depending on the task, the output may include:
- full page copy
- rewritten section copy
- FAQ block
- parameter/specification block
- brief editor notes

A typical strong output for a product or collection page includes:
1. main body copy
2. FAQ section
3. technical/spec table or suggested fields
4. short notes about placeholders that still need real data

## Writing principles

### The skill should:
- sound natural in English
- fit B2B industrial website style
- preserve keyword relevance
- avoid keyword stuffing
- answer buyer questions clearly
- remove obvious AI-writing signals
- avoid generic marketing fluff
- integrate references naturally

### The skill should avoid:
- empty hype
- repetitive keyword use
- fake authority language
- generic intros and conclusions
- obvious AI phrasing like:
  - "In today's fast-paced world"
  - "It is worth noting that"
  - "At its core"
  - "not only ... but also ..." used mechanically
  - "cutting-edge" / "robust" / "seamless" as filler

## Example use case

A user may already have:
- a keyword from Semrush
- related terms from Google suggestions
- a page structure generated by ChatGPT

Then they use **Humanizer SEO** to complete the next part of the workflow:
- expand each H2 section from H3 bullets
- rewrite content into stronger English SEO copy
- add FAQ
- add parameter logic
- integrate company and product information from references
- reduce obvious AI detection signals in the final copy

## References

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)

## Version history

- **3.0.0** - Repositioned the skill as **Humanizer SEO** for English B2B SEO content. Added page-type-aware rewriting, H2/H3 expansion guidance, FAQ support, parameter/spec handling, and reference extraction/integration rules.
- **2.5.1** - Added a passive-voice / subjectless-fragment rule, raising the total to 29 patterns.
- **2.5.0** - Added patterns for persuasive framing, signposting, and fragmented headers; expanded negative parallelisms to cover tailing negations; tightened wording around em dash overuse; fixed frontmatter wording to use "filler phrases".
- **2.4.0** - Added voice calibration: match the user's personal writing style from samples.
- **2.3.0** - Added pattern #25: hyphenated word pair overuse.
- **2.2.0** - Added a final "obviously AI generated" audit + second-pass rewrite prompts.
- **2.1.1** - Fixed pattern #18 example (curly quotes vs straight quotes).
- **2.1.0** - Added before/after examples for all 24 patterns.
- **2.0.0** - Complete rewrite based on raw Wikipedia article content.
- **1.0.0** - Initial release.

## License

MIT
