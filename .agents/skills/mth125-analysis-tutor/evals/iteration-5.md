# Iteration 5: geometric-series exception scope

The first assessment-priority refactor was too broad. In a non-geometric-series control, it retained a `1/3` definition item solely because the teacher emphasized that subtitle:

> “定义边界基础题 — 1/3……作为必要基础校准题。”

The user clarified that this protection is required only for geometric-series-related selection. Other content must retain the existing subtitle-coverage, `2/3`, and deduplication rules.

Refactor:

- Store the geometric-series selection ladder as a Topic-specific exception in `MTH125_STUDY_INDEX.md`.
- Make the Skill apply index-recorded exceptions only inside their explicit scope.
- Outside that scope, keep the original scoring and concise-selection behavior unchanged.

Verification after the refactor:

- The geometric-series scenario retained four distinct layers: boundary calibration, standard manipulation, hidden-structure recognition, and integrated error control.
- The non-geometric control dropped the `1/3` foundation item and returned to the ordinary concise-selection rule.
