# David Laibson's Quasi-Hyperbolic (beta-delta) Present Bias, Time Inconsistency and 401(k) Default Saving Behavior

> **Date:** 2026-12-11 23:15 (Asia/Shanghai)
> **Field:** Economics (Economic Sciences track)
> **Status:** Open — formal statement, NOT proved (open conjecture; placeholder only, proof not completed)
> **Repo:** `haibo18/doubao-nobel-laibson-present-bias-saving-econ-skill`

## 1. Background

The neoclassical intertemporal-choice model uses exponential discounting, requiring a constant per-period discount rate and time-consistent preferences: a saving plan made today should be carried out as planned when the future arrives. In reality, however, people often act on "enjoy now, save later": they resolve today to start aggressive saving next year, but when next year arrives they want to postpone the sacrifice once more. This **present bias** and **time inconsistency** are core phenomena of the behavioral-economics branch of intertemporal choice.

In "Golden Eggs and Hyperbolic Discounting" (*Quarterly Journal of Economics* 112(2), 1997, pp. 443–477), David Laibson introduced and formalized **quasi-hyperbolic discounting** (also called beta-delta preferences), an analytically tractable approximation: the utility weight at period t=0 is 1, and subsequent periods are weighted by beta-delta^t (0<beta<=1, delta the long-run discount factor). When beta<1, short-run discounting (between the present and the near future) is much stronger than long-run discounting, capturing present bias; beta=1 reduces to standard exponential discounting. The form draws on a similar discount setup used by Phelps and Pollak (1968) in an intergenerational-altruism problem, which Laibson developed into a consumption-saving theory.

The model yields testable implications: consumption tracks current income; different sources of wealth have different marginal propensities to consume; Ricardian equivalence fails; and financial innovation raises asset liquidity, weakening illiquid assets as a self-control commitment device, which may have contributed to the decline in the U.S. saving rate. Harris and Laibson (2001, *Econometrica* 69(4): 935–957) developed the dynamic-choice framework for hyperbolic consumers; Laibson, Repetto and Tobacman (2003) estimated the present-bias parameter beta at a benchmark of about 0.70 (standard error about 0.11) from household financial data using simulated method of moments (SMM).

On the empirical side, Brigitte Madrian and Dennis Shea (2001, *QJE* 116(4): 1149–1187), "The Power of Suggestion: Inertia in 401(k) Participation and Savings Behavior," analyzed employee behavior at a large U.S. corporation before and after its 401(k) plan switched from affirmative election to automatic enrollment with negative election to opt out: the plan's economic features (match, contribution range) were unchanged, yet participation rose markedly under the default, and a large share of auto-enrolled employees kept the default contribution rate and default fund allocation — driven both by participant **inertia** and by treating the employer default as investment advice. Choi, Laibson, Madrian and Metrick, in a series of papers ("For Better or Worse: Default Effects and 401(k) Savings Behavior," "Optimal Defaults and Active Decisions," "Benign Paternalism and Active Decisions"), systematized defaults, active decisions and optimal-default design, forming a representative body of evidence on behavioral public policy ("nudge") in retirement saving.

David Laibson is the Robert I. Goldman Professor of Economics at Harvard University, leads Harvard's Foundations of Human Behavior Initiative, and is an NBER research associate. This direction has not yet been awarded the Nobel Memorial Prize in Economic Sciences.

## 2. Open Problem

- Under beta-delta present bias, how do sophisticated versus naive consumers compare in welfare when facing liquidity constraints, illiquid commitment devices and retirement saving?
- Automatic enrollment and default contribution rates/portfolios sharply raise participation in the short run; how are long-run wealth effects and the reversal from pre-retirement distributions quantified?
- What are the design boundaries of commitment devices, active decisions and optimal defaults across heterogeneity in income, financial literacy and time preference?
- How can micro evidence on present bias be connected to the household-balance-sheet channels of macro saving rates, asset pricing and fiscal/monetary transmission (the Harris-Laibson continuous-time present-bias model)?

> Note: the `Topic.lean` in this repository provides only a placeholder stub (`def candidateStatement : Prop := True`; `theorem candidate : candidateStatement := by sorry`) and does not fully formalize the above problem into a provable theorem.

## 3. Expected Contribution

- A traceable factual backbone for the behavioral-economics intertemporal-choice literature: origin, form, parameter estimation of the beta-delta present-bias model and the field evidence on 401(k) defaults.
- Distinguishing this topic from the already-covered Fehr social preferences/altruistic punishment and Camerer behavioral game theory/neuroeconomics, and from the already-awarded Thaler (2017) behavioral economics, by focusing on the "intertemporal — saving — default design" subfield.
- Leaving a placeholder for later formalizing beta-delta discounting, time-inconsistent equilibria and default welfare analysis as Lean 4 propositions.

## 4. Limitations and Risks

- "Candidate" reflects a public-heat/influence topic judgment and is **not a prize prediction** nor original research; the Laibson direction has not yet been awarded the Nobel Memorial Prize in Economic Sciences.
- Estimates of the present-bias parameter beta depend strongly on identification assumptions and data sources and vary across studies; the long-run effect of automatic enrollment remains debated, including reversal via pre-retirement distributions.
- Behavioral public policy (nudge) raises ethical tensions between paternalism and individual autonomy.
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed, and `sorry` is not a completed proof.

## 5. References

1. David Laibson, "Golden Eggs and Hyperbolic Discounting," *Quarterly Journal of Economics* 112(2), 1997, pp. 443–477 (full-text PDF, DASH): https://dash.harvard.edu/bitstream/1/4481499/2/Laibson_GoldenEggs.pdf
2. Brigitte C. Madrian & Dennis F. Shea, "The Power of Suggestion: Inertia in 401(k) Participation and Savings Behavior," *Quarterly Journal of Economics* 116(4), 2001, pp. 1149–1187 (Oxford Academic): https://academic.oup.com/qje/article-abstract/116/4/1149/1903159 ; NBER Working Paper 7682: https://www.nber.org/papers/w7682.pdf
3. Harris & Laibson, "Dynamic Choices of Hyperbolic Consumers," *Econometrica* 69(4), 2001, pp. 935–957 (listed in Laibson 2024 CV): https://scholar.harvard.edu/sites/scholar.harvard.edu/files/laibson/files/cv_david_laibson_2024_11_01.pdf
4. NBER chapter "Passive Decisions and Potent Defaults" (including the Laibson–Repetto–Tobacman beta~0.70 estimate and the default model): https://www.nber.org/chapters/c10357.pdf
5. David Laibson Harvard homepage (research areas, appointments, affiliations): https://laibson.scholars.harvard.edu/
6. Choi, Laibson, Madrian & Metrick, "Optimal Defaults and Active Decisions" (Harvard Scholars draft): https://scholar.harvard.edu/sites/scholar.harvard.edu/files/laibson/files/optimaldefaults_draft.pdf

## 6. Repository Structure

```
doubao-nobel-laibson-present-bias-saving-econ-skill/
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md       # Section-aligned English abstract (this file)
├── Topic.lean         # Lean 4 open-problem stub (namespace NobelDaily, sorry placeholder)
├── lakefile.toml      # Lake config; lean_lib named NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # Ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md       # 0.1.0 initial entry (bilingual)
```

## 7. License

Repository content is released under the **Apache-2.0** license; it is for topic survey and formalization placeholder only and does not constitute investment, policy or legal advice.

## 8. Honesty Disclaimer

"Candidate" reflects a public-heat/influence topic judgment, not a prize prediction, and does not represent original research. The cloud has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed and `sorry` is not a completed proof. This repository organizes public literature on the economics of intertemporal choice and saving behavior; all facts are traceable to the References above.
