# PHIL-ARCH 401 — Aletheia–Techne v0.2.0
Curriculum concept and framework: Kara Faith Sypen. AI-assisted revision, 2026-12-09.

## Learning objectives
Distinguish knowledge, opinion, reasoning, policy and authorization; calculate a normalized diagnostic; identify why a high score does not establish truth or permission.

## Reading and discussion
Greek: Plato, Republic V (knowledge and opinion); Aristotle, Nicomachean Ethics VI (episteme, techne, phronesis); Greek aletheia, logos, ethos, nomos and dokimasia.
Hebrew: emet (truth/reliability), e.g. Exodus 34:6.
Indic: dharma, e.g. Bhagavad Gita 3.35. Meanings vary by text and tradition.
These are reading leads, not evidence that ancient cultures designed computational systems. Students should check translations, context and historical claims independently.

## Practical lab
E = grounding, L = coherence, D = distortion, each 0–100.
A = 0.45E + 0.45L + 0.10(100-D).
Release requires E and L >=95, D <=5, A >=95, policy pass and authenticated authorization. These are provisional engineering choices.
Calculate A for (100,100,54): 94.6, blocked. For (95,95,5): 95, eligible only if other gates pass.
Compare the original formula 0.45E + 0.45L - 0.10D (maximum 90).
Unknown evidence is not necessarily false; signatures establish authorization, not truth.

## Fact-check and critique
Submit a review or issue with claim, primary source or reproducible procedure, counterevidence, uncertainty, proposed correction and reviewer attribution. Distinguish historical facts, analogies, architectural hypotheses and synthetic results. No claim of consciousness, planetary causation or empirical validity follows from the lab.

Canonical implementation and tests belong in Observer Intelligence: https://github.com/karafaith96317/observer-intelligence (proposed v0.2.0 branch; not merged). Follow its docs/aletheia-techne-v0.2.0.md for test instructions. No duplicate production engine is maintained here. Existing repository license remains unchanged.
