FAKE Analyzer — Research Prototype v0.6

Expanded lexical matching based on phrases manually transcribed from the supplied Instagram
recruitment screenshots. Additions include Tanglish/Romanised Tamil variants, job-role and
recruitment vocabulary, application instructions, salary/reward phrases, urgency/scarcity
language, social-proof references, emotional hooks and additional emojis/symbols.

Examples: "immediate joiners only", "today itself", "walk-in", "send resume", "send portfolio",
"direct DM", "link in bio", "pin comment", "team expand aagudhu", "come join the squad",
"talent irukka", "salary target", "salary kudukkuranga", "up to 50k", "limited openings only",
"freshers-a irundhalum paravaayillai", "strong career start".

Interpretation: These are indicators of recruitment communication, urgency, persuasion or
calls to action. Their presence does NOT establish that a job offer is fake. Terms such as
"HR", "verified", "salary" and "freshers" are context-dependent and may appear in legitimate
advertisements. Treat scores as research signals, not fraud verdicts.

Scoring:
- LUS = mean(T, D, I, R)
- PPS = mean(SC, A, SP, RW, EA, EM)
- RPIS = LUS × PPS

The displayed confidence is a heuristic evidence-support indicator, not a probability of fraud,
calibrated model confidence, or statistical confidence interval.

Limitations: Rule/keyword baseline only; partial Tanglish coverage; limited Tamil-script support;
no robust transliteration normalisation, semantic inference, OCR, ASR, video analysis, employer
verification, or trained fraud classification. Screenshot phrases were manually transcribed;
spelling variants, regional dialects and OCR errors may not be covered. Validate lexicon, weights,
annotations and confidence calibration before publication.

Copyright: © Ramaguru Radhakrishnan - FAKE 2026
