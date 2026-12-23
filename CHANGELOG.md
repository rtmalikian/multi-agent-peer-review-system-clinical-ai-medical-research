# Changelog

## Version 2.0.0 · 23 December 2026

A multi-agent-only expansion of the peer review system. Every gate is performed by agents. No gate is a human reviewer gate, and no external human review is claimed. The human author remains accountable for the final text (PROTOCOL.md Rules 1 and 2).

Influenced by the NEJM AI accelerated human+AI review process described by Manrai, Ouyang, Hogan and Kohane (NEJM AI. 2025;2(12):AIe2501175. doi:10.1056/AIe2501175. PMID: 42932522), and by the sequenced process diagram the author reviewed on 23 December 2026: editorial screening, handling-editor decision, expert review alongside AI-assisted review, a dedicated statistical review, group editorial discussion, and a final decision. Elements adapted into this multi-agent pre-submission system: a dedicated statistical review sequenced after panel review, more than one model family in the review process, and independent first judgement before exposure to other reviewers or conclusions. This system differs in kind from NEJM AI review: it is pre-submission review under one accountable human author, not journal peer review.

Added:

- Gate 0 kill criteria: named contribution, strongest existing paper identified, and a recorded reason this paper should exist beside it, before panel cost is spent. Independent handling-editor agent where the author built the thing being evaluated.
- Rule 12, model diversity and conclusion blinding: model and version recorded per reviewer; sceptic and statistical reviewer on a different model family from the panel majority where available; two-phase Gate 2 review, blinded judgement first, spin check after unblinding.
- Gate 6, dedicated statistical review: fresh agent, neither analyst nor panel reviewer, re-runs the analysis where materials allow, judges estimand, model, denominators, multiplicity, missing data and protocol deviations, with Blocker authority. Signed not-applicable note where there is no quantitative claim.
- Gate 7, clean-room reproducibility rebuild: fresh agent rebuilds headline tables and figures from snapshot and code in a clean environment, without the author's outputs, and compares values.
- Gate 8, research-integrity and literature-currency review: retractions and expressions of concern, duplicate, salami, text and figure overlap, registration, ethics and funding verification, refreshed literature search, and citation stance on headline claims.
- Rule 15, reviewer calibration: persona, prompt and model combinations carry seeded-error scorecards, or an explicit uncalibrated label. Diversity claims stay labelled unproven until the seeded-error study in EVALUATION.md shows them.
- Gate 10, post-publication surveillance: scheduled agent checks for retractions, contradicting evidence, reader signals and record integrity, feeding dated amendments through the same gates.
- New prompts 07 to 09 and templates for the rebuild, integrity and currency, and surveillance gates. EVALUATION.md amended before any run: blinded scorer agents replace human scorers, and Arm D tests a mixed-model persona panel at matched budget.

Gate numbering changed: the former Gate 6 final integrity gate is now Gate 9. The worked example in `examples/WORKED_EXAMPLE.md` is a historical v1.0 record and keeps its original numbering.

## Version 1.0.0 · 5 November 2026

First release. Persona-based panel of 5 to 7 agents chosen per article, looped Gates 0 to 6, severity taxonomy with Blockers that cannot be averaged away, response matrix, re-review loops, final integrity gate, and the pre-registered seeded-error evaluation protocol.
