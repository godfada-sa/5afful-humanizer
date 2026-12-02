# 5AFFUL HUMANIZER

A skill that rewrites AI-written prose so it reads like a person wrote it, without touching a
single fact.

It came out of a real job: a 10-page coursework report that had to stay within a page limit,
sound like a student rather than a language model, and follow a fixed house style (impersonal
third person, no numeric citations in the body, black headings). The rules here are the ones
that actually changed that document, not a generic list of writing advice.

## What it does

- Removes first person where the document requires an impersonal voice, including in headings
  and table captions.
- Turns bracketed citation markers into sources named in words, with one `Source:` line under
  each table.
- Deletes em dashes, throat-clearing openers, binary "not X but Y" contrasts and vague summary
  sentences.
- Replaces tool and reviewer vocabulary with plain wording.
- Checks the length budget after the pass, because humanizing adds words and page limits do not
  move.

## What it will not do

It will not invent detail, soften a claim, reorder sections or reword a quotation. Facts,
measurements, references and structure are frozen. If a sentence needs something the source
does not say, the sentence is cut.

## Files

```
5afful-humanizer/
├── SKILL.md    # the rules, the before/after table, the workflow
└── README.md
```

## Using it

**Claude Code or another skill-aware agent:** add this folder as a skill. `SKILL.md` carries
the `name` and `description` frontmatter those tools read.

**Freebuff:** the same rules are installed as the account skill `humanize-prose`.

**Any other model or chat:** paste `SKILL.md` into the system prompt or project knowledge, then
ask for the text to be humanized.

**Claude Projects:** upload `SKILL.md` to project knowledge.

## How to ask for it

Plain instructions work best:

> Humanize section 3. Keep every number and quote. It has to fit on one page, and the house
> style is impersonal third person with no numeric citations.

Name the budget and the voice up front. The pass will hit the style; it cannot guess a page
limit.

## The checklist

Before handing text back:

- Any "I", "my" or "me" outside a quotation?
- Any bracketed numbers in body text, tables or captions?
- Any em dashes?
- Any sentence announcing what the next sentence will do?
- Any "not X, it is Y" construction?
- Any paragraph that ends on a punchy one-liner?
- Any vague claim ("the implications are significant") that should name the thing?
- Still inside the page or word budget?

## Credit

Built by [@godfada-sa](https://github.com/godfada-sa) from the humanizing pass used on the
Scratch Android reverse-engineering report.
