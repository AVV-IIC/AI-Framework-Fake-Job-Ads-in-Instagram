FAKE Analyzer — Research Prototype v0.4

NEW IN v0.4
- Refreshed responsive dashboard UI with a modern gradient header, metric cards and clearer analysis sections.

FEATURES FROM v0.3
Added EM: Emoji & Symbolic Signalling as a sixth psychological-persuasion dimension.
Examples include urgency (🚨⏰🔥), reward (💰💸), calls to action (👇👉📲),
celebration/success (🎉🏆✨), and trust/approval (✅).

SCORING
- LUS = mean(T, D, I, R)
- PPS = mean(SC, A, SP, RW, EA, EM)
- RPIS = LUS × PPS

EM is a preliminary emoji/symbol lexicon frequency signal. The current version does not
infer emoji meaning from surrounding context, detect images, or interpret emoji sequences
in OCR/video. Emoji presence alone is not evidence of fraud.

CONFIDENCE
The displayed evidence confidence is a heuristic evidence-support indicator:
- 65% phrase/symbol match count support
- 35% matched phrase/symbol diversity
It is NOT a probability of fraud, calibrated model confidence, or statistical confidence interval.

HOW TO RUN
1. Extract the ZIP file.
2. Open index.html in a modern browser.
3. Paste recruitment text or upload a .txt file.
4. Click Analyse content.

LIMITATIONS
- Rule/keyword baseline only.
- Limited English and selected Tanglish phrase lexicon.
- No robust Tamil script NLP, transliteration normalisation, semantic inference, OCR,
  ASR, video analysis, employer verification, or trained fraud classification.
- High urgency/persuasion does not prove fraud.
- Validate lexicon, weights, annotations and confidence calibration before reporting results.
