---
name: "concept-lineage"
description: "Trace an AI safety term back to its origin and forward through its successors, renames and the experiments that tested it. Use when the user meets unfamiliar jargon or asks where an idea came from."
---

# Concept Lineage

Take one AI safety term and return a dated chain: where it came from, what it turned into, and what evidence now bears on it. The goal is to compress years of forum and paper history into something a newcomer can read in two minutes.

## Input

A term or phrase (for example "mesa-optimization", "corrigibility", "sandbagging"). If the term has more than one sense in the field, ask which one the user means, or trace each briefly.

## Steps

1. **Define it.** One plain sentence, no other jargon. If another term is unavoidable, define that too.

2. **Find the origin.** Search for the earliest use: author, date, source. Separate who coined the term from who popularized it when they differ.

3. **Build the chain.** List, in date order:
   - Predecessors: earlier ideas the term refined or replaced
   - Successors: later terms that narrowed, broadened or renamed it
   - Near-synonyms: terms used interchangeably, with the actual difference between them

4. **Predict first.** In an interactive session, before showing the empirical nodes, ask the user what result they would expect if the concept were real. Skip this if the user says to.

5. **Add the empirical grounding.** The first experiments or demonstrations that tested the concept, and what they found. If there are none, say the concept is still theoretical.

6. **State the current status.** One of: in active use, superseded (by what), or contested (over what).

7. **Give the shortest reading path.** At most three sources, in reading order, that take someone from zero to current.

## Rules

- Every node needs a date and a link. Search the web for each; do not date or attribute from recall. If the origin is uncertain, write "earliest found" rather than "first".
- Keep the chain to eight nodes or fewer. Cut side branches before cutting the main line.
- For each step in the chain, say what changed: a rename, a narrowing, a broadening, or a move from theory to evidence.
- Do not editorialize about whether the concept is a real risk.

## Output

```
TERM: <term>
DEFINITION: <one sentence>
STATUS: <in use | superseded by X | contested over Y>

LINEAGE
<year> <node> (<author>, <link>) - <what changed from the previous node>
<year> ...

NEAR-SYNONYMS
<term> - <how it differs>

EVIDENCE
<year> <experiment> (<link>) - <finding in one sentence>

READ IN THIS ORDER
1. ...
```