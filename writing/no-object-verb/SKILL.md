---
name: object-verbs
description: Find and remove the "inanimate objects perform actions" idiom from prose (a label that "hashes", a core "decided by" its children, a table that "tells", a read that "skips"), and log every change. Use when editing papers, docs or reports for this tell of machine-written text, or when asked to check a draft for object verbs, animate verbs or agentless prose.
---

# object-verbs

Machine-written prose gives things the verbs of people. A label "hashes its
bases", a core is "decided by its children", a filter "judges" a span, a read
"skips" an exon, an error "costs" a seed. Human technical writers mostly keep
verbs of intention, perception, judgment, speech, commerce and social
relation for agents that can have them. This skill finds the idiom, replaces
it, and keeps a log of every replacement.

## The test

For each finite verb and each passive with a "by" phrase, ask two questions.

1. **Who or what is the grammatical agent?** (In a passive, the "by" phrase.)
2. **Could that agent do this literally?** A person, a team, a program or a
   named procedure can compute, choose, store, report. A data object, a
   quantity, a property, a table, a figure or a section cannot decide, see,
   pay, tell, agree, keep, want, offer or survive.

If the answer to 2 is no, it is an instance. Passive voice is not the fault;
"is decided by its children" fails because children do not decide, and
"is determined by its children" passes.

## Verbs to search for

Search for these first, then read the whole text once, because the list is
never complete.

| Class | Examples |
|---|---|
| judgment, intention | decide, choose, judge, want, try, prefer, favor, refuse, insist, know, learn |
| perception, speech | see, observe, notice, tell, say, announce, reveal, admit, ask, answer |
| commerce | pay, cost, charge, credit, buy, earn, spend, owe, afford |
| social | agree, disagree, vote, compete, cooperate, inherit, lead, trail, win, lose, beat |
| possession, handling | keep, carry, hold, give, take, send, offer, collect, reuse, drop, hand |
| life, movement | survive, die, live, meet, visit, skip, drift, land, sit, reach |
| acting on itself | "a label that hashes", "a list that sorts", "a score that ranks", "a table that splits" |

## Fixes, in order of preference

1. **Name the real agent.** "We compute", "the mapper scores", "the user
   sets". *The label hashes its bases* → *we hash the bases into a label*.
2. **Use a stative or relational verb.** is, has, contains, equals, depends
   on, is determined by, is a function of, occurs in, corresponds to, is due
   to. *Each core has a label that hashes its bases* → *each core has a
   label, a hash of its bases*. *Transcripts agree on these placements* →
   *transcripts have the same placements*.
3. **Use an agentless passive or a framing phrase** when the agent is obvious
   or beside the point. *The preset maps it first* → *with this preset it is
   mapped first*. *The DP observes a transcript only through…* → *the DP
   depends on a transcript only through…*.
4. **Turn the verb into a noun.** *The transition pays γ and earns w* → *its
   cost is γ and its gain is w*.

Prefer the shortest fix that is true. Do not trade one metaphor for another
("the label encodes" for "the label hashes" is no better if the label does
no encoding). Do not change the technical claim; if the honest agent is
unclear, read the surrounding text or the code until it is clear.

## What to keep

These are ordinary human usage. Leave them unless the user says otherwise.

- **Software, algorithms and methods as agents** for what they do when run:
  the mapper maps, stores, reports, discards; the chainer sorts; the model
  lowers the error.
- **Relational and spatial verbs**: share, span, contain, overlap, match,
  differ, lie, follow, precede, cross.
- **Causal verbs with a physical or logical cause**: an edit changes the
  parse, a mutation removes the site, rescue raises the mapped fraction.
- **Fixed idioms of the field**: the bound holds, the invariant fails, a
  string agrees with S on W, reads map to a transcript, a walk visits a
  node, results suggest, Table 2 reports, Figure 1 shows.
- **Imperatives in pseudocode**: keep, drop, charge, credit.

When in doubt, ask whether a careful human author in this field would write
the sentence in a methods section. If so, keep it and note it under
"deliberately kept".

## Procedure

1. Work on a branch. Read the whole document, section by section; do not rely
   on the search list alone. Include captions, footnotes, tables and
   supplements.
2. For each instance, write the replacement and record it at once (format
   below). Apply edits in batches with a script that requires each "before"
   string to match exactly once, so nothing is changed by accident.
3. Rebuild the document after each batch. If the venue has a page or word
   limit, compare the page breaks with the original build; these fixes tend
   to lengthen sentences, and a few extra lines can push a float onto a new
   page. Tighten the replacements (not unrelated text) until the layout is
   back within the limit.
4. Re-run the search on the result; a tightening pass can reintroduce the
   idiom.
5. Regenerate any derived text (plain-text abstracts and the like).
6. Deliver: the edited source, the log, the counts per section, the list of
   deliberate keeps, and any other errors noticed in passing (fix obvious
   typos, and log them separately).

## Log format

One entry per change, grouped by section, kept in the branch (for example
`revisions/object-verbs.md`):

```
### <Section>
1. **Before:** …the 64-bit label that hashes its bases…
   **After:** …a 64-bit label, a hash of its bases…
   **Why:** a label does not hash.
```

Keep the "before" text verbatim so a reviewer can search for it in the old
version, and update the "after" text if the passage is revised again.
