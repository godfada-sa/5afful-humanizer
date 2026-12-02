---
name: 5afful-humanizer
description: Rewrite or review prose so it reads like a person wrote it: strip AI tells, fix the person and register the document requires, and clear citation clutter without changing any fact. Use when asked to "humanize", "de-AI", or make a document read naturally.
---

# 5AFFUL HUMANIZER

A pass that makes AI-written text read like a person wrote it. It removes the tells, not the
content: every fact, number, name and quote survives unchanged. The rules below come from a
reverse-engineering coursework report, where the school required impersonal third person; the
voice rule is the only part that changes for other documents.

## When to use

- Someone asks to "humanize" text, or to remove AI tells, or says the writing "sounds like a
  machine".
- A draft will be graded, submitted, or read by a person who distrusts AI prose.
- A document must follow a house voice (impersonal, formal, first person report) and the text
  does not.
- Never use it to invent detail, soften a claim, or pad a length. It is an editing pass.

## The one rule that matters

Facts are frozen. Names, numbers, dates, versions, file sizes, measurements, quotations, code
identifiers and section structure do not change. If a rewrite needs a fact the source does not
have, the sentence gets cut, not filled in. When a quotation appears, its own words stay as they
are, including any "I" inside the quote.

## Hard rules

1. **No first person when the house style is impersonal.** Replace "I", "my" and "me" with the
   thing itself or with passive wording that still names the actor.
   - "I built this from the app file" -> "This was built from the app file"
   - "Table 1. Identity of the file I examined" -> "Table 1. Identity of the examined file"
   - "I used the app on a tablet" -> "The app was used on a tablet"
   - Headings are prose too: "3.3 My answer" -> "3.3 The answer".
   - Watch for stragglers: "my own device", "the copy I looked at", "what I can defend".
2. **No bracketed numeric citations in body text, tables or captions.** Name the source in
   words instead, and put one italic `Source:` line under each table. A reference list may keep
   its own numbering.
   - "...the app file itself [20]. Section 8..." -> "...the app file itself. Section 8..."
   - "Table 6. Measurements from the file I examined [20]" -> "Table 6. Measurements from the
     examined file", with a `Source:` line underneath.
3. **No em dashes.** Use a comma, a full stop, or a rewrite. Do not swap in en dashes or
   slashes as a dodge.
4. **Plain student English, not tool vocabulary.** Write as someone who used the thing, not as
   someone who ran tools on it.
   - "unpacked the APK" -> "opened the installation file"
   - "disassembled and inspected the classes" -> "read the list of code classes"
   - "I analysed" -> "the report looks at" or "was read"
   - Banned register: leverage, utilise, delve, unpack, robust, seamless, comprehensive,
     landscape, realm, testament, showcase, furthermore, moreover, it is worth noting.
5. **Cut the throat-clearing.** Delete openers and signposts that announce instead of say:
   "In today's world", "It is important to note", "The rest of this section will",
   "This report aims to", "Overall", "In conclusion". Start at the point.
6. **No binary contrasts.** "It is not X, it is Y" and "While A, B" setups get rewritten to
   state Y directly. One clause, not two.
7. **No lazy extremes.** "everyone", "always", "never", "all", "nobody" only when literally
   true. Otherwise name the group or the case.
8. **Vary rhythm.** Three sentences of the same length in a row is a tell. Mix a short one into
   longer ones. A paragraph that ends on a punchy one-liner gets a plain closing sentence
   instead. Not every paragraph closes with a summary line.
9. **No narrator-from-a-distance.** "Nobody designed this", "The decision emerges" and other
   inanimate things doing human verbs get a person or a named document as the subject.
10. **Say the specific thing.** A vague summary ("The implications are significant") is either
    replaced with the actual implication or cut.

## Voice check, before and after

The conversions that did most of the work on the report:

| Before | After |
| --- | --- |
| "I built this report from the app file named above" | "This report was built from the app file named above" |
| "the five screenshots in section 2.6 are mine" | "the five screenshots in section 2.6 were taken during that use" |
| "Table 2 matches what a user does against what I found doing the work" | "Table 2 matches what a user does against what carries it out inside the app" |
| "The build I analysed; 3.0.65 also shipped for older Android" | "The build analysed here; 3.0.65 also shipped for older Android" |
| "I would describe the overall approach as iterative" | "The overall approach is best described as iterative" |
| "I will not claim Scrum" | "Scrum is not claimed here" |
| "I could not time a start without a device, so I am not claiming seconds" | "A start could not be timed without a device, so no time in seconds is claimed" |
| "Why the weakness I take up in section 7 is..." | "Why the weakness taken up in section 7 is..." |
| "7.4 The option I rejected" | "7.4 The rejected option" |
| "7.5 How I would prove the improvement" | "7.5 How the improvement would be proved" |

Passive voice is allowed here only because the house style forbids first person. When the
document allows first person, keep active voice and name the actor instead.

## Shorter is the default, but length is a constraint

Humanizing usually adds words and removes a little density. Check the length budget after the
pass, not before. If a page count, word count or time limit is fixed, trim filler clauses and
wordy transitions until it fits again. Never trim facts, measurements, references or evidence to
make room. On the report, the pass added about 80 words, the estimate hit 11 pages against a
10-page limit, and the fix was reducing filler and tightening spacing, not cutting content.

## Workflow

1. Work on the source, not the output. If the document is generated by a script, edit the
   script and rebuild. Never hand-edit a generated file; the next build erases the edit.
2. Read the whole text once before editing, so the voice is consistent across sections. A half
   humanized document reads worse than either version.
3. Edit in one batch per section, then rebuild once.
4. Keep a repeatable checker instead of a one-off find-and-replace. A script that matches exact
   old strings breaks the moment the text changes, and a broad regex will eat things it should
   not. A regex that stripped `[number]` markers once also removed code index brackets and
   damaged a table. Check for that kind of collateral damage after any bulk replace.
5. Verify with three separate checks, then report each as run or not run:
   - Voice: no bare "I", "my" or "me" outside quotations.
   - Plainness: no banned register words, no em dashes, no numeric markers in body text.
   - Structure: headings, tables, captions and references still count what they counted before.
6. Report honestly. If the page count could only be estimated because no word processor was
   available, say estimated. Never claim a layout or a detector score that was not measured.

## Scoring

Rate 1 to 10 on each, and revise below 35 of 50:

| Dimension | Question |
| --- | --- |
| Directness | Does it say the thing, or announce that it will? |
| Rhythm | Varied sentence lengths, or metronomic? |
| Fidelity | Every fact and quote intact? |
| Voice | Matches the required person and register throughout? |
| Density | Anything cuttable left in? |

## Out of scope

Not the job of this pass: changing meaning, adding hedging, changing the argument, changing
heading levels or order, changing formatting rules, or rewording quotations. Those are separate
requests, and mixing them into a humanizing pass makes the diff impossible to review.
