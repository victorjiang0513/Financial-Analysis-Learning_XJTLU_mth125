# Iteration 4: explicit assessment-priority regression

The existing skill noticed a teacher-declared assessment priority, but the minimal-list and `2/3` rules still removed two foundational layers. It selected only structural recognition and integrated application, saying:

> “暂不选 A 的基础定义题和标准公式变形题；若完成后还有时间，再优先补定义与边界条件题。”

This leaves an exam priority labelled “understanding and application” without its boundary conditions or standard manipulation model.

Refactor:

- Treat an explicit teacher- or user-declared assessment priority as a selection constraint before ordinary scoring.
- Build the smallest staged set that covers the materially distinct abilities present: definitions and boundary cases, standard operations, structural recognition, and integrated application or error control.
- Keep a necessary foundational calibration item even when it scores below `2/3`; do not inflate the set with method duplicates.
- Store the concrete Topic-specific priority in `MTH125_STUDY_INDEX.md`; keep only the reusable selection rule in the Skill.

Verification after the refactor:

- The full-layer scenario retained one item for each of the four distinct assessment abilities and reduced non-priority subtitles to one representative item each.
- The no-padding scenario selected only the two abilities actually present under the priority subtitle and removed seven method-duplicate items.
