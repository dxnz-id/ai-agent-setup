---
name: "ux-laws"
description: "Use when designing or auditing a UI (screenshot, Figma or code) against the Laws of UX: navigation, forms, flows, actions, loading, layout, copy and errors."
---

# UX Laws

## Workflow

1. Pick the mode: **design** or **audit**.
2. Note what you have (screenshot, Figma, code, description). Do not judge what you cannot see: from a static image, mark response time and validation as "not verifiable".
3. Apply only the areas below that the work touches.
4. Report.

## Rules by area

**Navigation**: follow patterns users already know (Jakob, Mental Model). Favor the most used features (Pareto). Put key items first or last (Serial Position). With many options, group them or add search and filters (Hick, Choice Overload). There is no hard limit of 7 menu items.

**Forms**: keep labels visible and never make users recall values across screens (Working Memory). Group related fields (Chunking). Prefill what the system can know (Tesler). Accept varied formats and show the parsed value when ambiguous (Postel). Validate when the user leaves a field.

**Multi-step flows**: show progress (Goal-Gradient, Zeigarnik). One topic per step (Cognitive Load). State the expected time (Parkinson). End with a clear confirmation and next step (Peak-End).

**Actions**: one visually distinct primary action (Von Restorff). Large, easy to reach targets (Fitts). Keep destructive actions away from the primary one.

**Feedback**: respond visibly at once, ideally within 100 ms. Waits over 1 s need an indicator; over 10 s need progress and a way to cancel. The 400 ms Doherty threshold is only a historical benchmark.

**Layout**: tight spacing within groups, wider between them (Proximity). Add borders only when spacing is not enough (Common Region). Same function, same look (Similarity). Use connectors for sequences (Uniform Connectedness). Remove elements that do nothing (Occam, Pragnanz).

**Copy and onboarding**: use the users' words. Put requirements where the action happens, since people skip instructions (Paradox of the Active User). Do not style important information like an ad (Selective Attention).

**Errors and empty states**: show the error near its source, explain recovery and keep the input. Offer Undo for reversible actions and a specific confirmation for permanent ones.

## Evidence limits (do not overstate)

- Working memory holds about 4 chunks (Cowan 2001), not 7. This does not limit items visible on screen.
- Hick's law models simple reaction time; choice overload effects are inconsistent.
- Zeigarnik: weak evidence, never the only reason for a change.
- Aesthetic-Usability: good looks can hide problems, so still test.
- Touch targets: WCAG 2.2 AA minimum is 24x24 CSS px (with spacing exceptions); Apple recommends 44 pt; Material 48 dp.

## Audit format

| Severity | Location | Observed problem | Law | Concrete fix | Confidence |
|---|---|---|---|---|---|

- **Critical**: task fails, data is lost or an accessibility requirement is broken.
- **Moderate**: slows or confuses users.
- **Minor**: polish.

Sort by severity. Do not force a law onto a problem it does not fit. End with what could not be verified and what to test with users. The Laws of UX do not replace user testing or a full WCAG audit.