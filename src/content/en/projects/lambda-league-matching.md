---
title: Candidate matching and scoring for a recruiting startup
slug: candidate-scoring
summary: Worked on the scoring that ranked candidates for each open role, and trained its two machine-learning models, one for how well a role fits a candidate's career and one for how likely they are to change jobs. Both ran in production for almost a year.
company: Lambda League
role: Software Engineer
period: 2025–2026
order: 1
tags: [Python, LightGBM, Statistics, Claude Code]
---

Lambda League is a recruiting startup founded by my former manager from GoHealth, who had spent years sourcing candidates for technical roles. I joined as a remote contractor, and the two of us built the data platform, the apps and the scoring behind his work.

The goal was to find, for a given role at a given company, the candidates who fit best and might be willing to join. Each candidate's score combined several sub-scores, from machine-learning models to various compatibility metrics. The sub-scores had different scales, so a normalization layer put them on a common one. In Portal, the startup's app for scoring candidates and selecting whom to contact, the recruiter chose which sub-scores to use for each role and with what weights.

I trained two of these sub-scores, both LightGBM classifiers, on hundreds of thousands of career histories. They started as proofs of concept and ran in production for almost a year:

- **Role fit:** how well a role matches a candidate's career so far, learned from real career histories.
- **Job change likelihood:** how likely a candidate is to move on soon, modeled as a survival problem over time in the current position. Since the recruiter needed to know whom to contact first, we evaluated it by ranking quality, with AUC and lift.
