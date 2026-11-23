---
name: "crux-map"
description: "Locate an AI safety source or claim in the disagreement landscape: the cruxes it rests on, who holds the opposing view, and the strongest critique. Use when the user asks what a claim is arguing against."
---

# Crux Map

Take one AI safety source or claim and show what it is arguing against. The output is a map of disagreement, not a summary and not a verdict.

## Input

A paper, post, link, pasted text, or a single claim. If given a link, fetch and read it before anything else.

## Steps

1. **Extract the central claims.** At most three. Restate each in one sentence. If the source is ambiguous about what it claims, ask the user which reading they mean before continuing.

2. **Find the cruxes.** A crux is an upstream belief that, if flipped, would flip the claim. Check these standard axes and keep only the ones that actually bear on the claim:
   - Timelines to transformative AI
   - Takeoff speed
   - How hard alignment is
   - Whether current paradigms scale to dangerous capability
   - Whether governance and coordination are tractable
   - Which risk dominates: misuse, misalignment, or structural
   - Whether empirical or theoretical work is the better bet

   Add any crux specific to the source. Aim for two to five in total.

3. **Ask before revealing.** In an interactive session, ask the user where they sit on each crux before showing the positions. Skip this if the user says to.

4. **Fill each crux.** For each one, give:
   - The position the source takes, marked as stated or inferred
   - The strongest opposing position
   - A named representative of the opposing position, with a link
   - What evidence would move the crux

5. **Find the strongest critique.** Search for the best existing direct response to the source. If none exists, say so, then write one and label it as generated.

## Rules

- Search the web for every attribution and link. Never attribute a position to a person from recall alone. If no source turns up, write "no source found" rather than guessing.
- Mark every position as stated (with a quote location or section) or inferred.
- Give no verdict on who is right unless the user asks for one.
- Do not flatten the map into two sides. Cruxes are independent; people agree on one and split on another.
- Present the opposing position in the form its holders would endorse.

## Output

```
SOURCE: <title, author, date, link>

CLAIMS
1. ...

CRUXES
| Crux | Source's position (stated/inferred) | Strongest opposing position | Held by (link) | Evidence that would move it |

STRONGEST CRITIQUE
<existing: author, link, two-sentence gist | generated: labelled as such>

BACKLINK ENTRY
<source> -> <critique> -> <response to critique, if any>
```

The backlink entry is one line, suitable for pasting into an index of sources and their critics.