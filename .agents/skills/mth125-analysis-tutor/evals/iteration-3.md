# Iteration 3: subtitle coverage and note reminder regression

The first control happened to cover every subtitle and mention the missing notes. A boundary control exposed the actual gap: when one subtitle had only a basic but representative `1/3` Example, the existing skill excluded it because of the global `2/3` threshold:

> “C：暂不入选……不能为了形式上的全标题覆盖而纳入。”

The same response did not remind the user to upload the new Topic's classroom notes.

Refactor:

- Treat subtitle coverage as the first selection layer: every exercise subtitle must retain at least one representative Example or Exercise.
- Apply the three scoring criteria within each subtitle; if none reaches `2/3`, keep the strongest representative as a clearly labelled coverage item rather than leaving the subtitle empty.
- Let the number of selected items vary by the number of materially distinct methods under that subtitle.
- At the start of a new Topic or section, remind the user to upload the corresponding classroom notes when none have been supplied; the reminder should not block work that can proceed from confirmed sources.

Verification after the refactor:

- The boundary scenario retained A and B's `2/3` choices, included C's `1/3` Example as a labelled coverage item, and reminded the user to upload notes without blocking selection.
- The adaptive-count scenario selected one item from a repetitive subtitle and three items from a subtitle containing three materially distinct methods.
