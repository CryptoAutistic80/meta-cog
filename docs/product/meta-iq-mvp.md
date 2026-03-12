# Meta IQ MVP Product Brief

## Purpose
Meta IQ MVP provides a standardized, fixed-form cognitive self-assessment experience for learners and career-oriented users who want structured feedback on core cognitive subscales and practical learning insights.

## 1) Target Audience

### Primary segment
- **Age range:** 16–40 (initial focus on late high school, university, and early-to-mid career adults).
- **Language:** English-only in MVP (single locale with plain-language instructions).
- **Educational level:** Secondary-school completion or higher; reading comprehension assumed at approximately CEFR B2+.

### Exclusions in MVP targeting
- Children under 16.
- Users requiring multilingual localization.
- Users needing accessibility/localization accommodations not yet implemented in v1.

## 2) Primary User Jobs

1. **Self-assessment**
   - “Help me estimate my current cognitive profile across defined subscales using a consistent test format.”
2. **Progress tracking**
   - “Help me compare my own scores across test sessions to understand change over time.”
3. **Learning insights**
   - “Help me translate score patterns into practical study and skill-building recommendations.”

## 3) Explicit Non-Goals
- **No clinical or medical diagnosis.**
  - The product must not claim to diagnose cognitive disorders, neurodevelopmental conditions, or mental health conditions.
- **No hiring or selection use.**
  - The product is not validated or licensed for employment screening, admissions selection, or high-stakes gatekeeping decisions.
- No legal/forensic evaluation use.
- No claims of immutable intelligence ranking.

## 4) v1 Scope Boundaries
- **Assessment format:** Fixed-form test only (single or small set of equivalent static forms).
- **Scoring model:** Predefined scoring rules; no adaptive item routing in v1.
- **No CAT in v1:** Computerized Adaptive Testing is explicitly out of scope until item bank size, parameter stability, and exposure controls are production-ready.
- **Delivery:** MVP web flow with straightforward onboarding, test-taking, and score report.
- **Reporting:** Subscale scores, confidence indicators, and action-oriented learning insights.

## 5) Success Metrics

### Product and user-flow metrics
- **Completion rate**
  - Definition: % of users who start the assessment and submit all required items.
  - MVP target: **>= 75%** completion among qualified starts.
- **Median completion time**
  - Definition: Median end-to-end time from first item shown to final submission.
  - MVP target: **18–30 minutes** with no more than 10% of completes under a minimum quality-time threshold.

### Psychometric quality metrics
- **Internal consistency thresholds per subscale**
  - Cronbach’s alpha (or McDonald’s omega where appropriate) per reported subscale:
    - Core subscales: **>= 0.80**
    - Secondary/exploratory subscales: **>= 0.75**
- **Calibration metric stability**
  - Across rolling samples/waves, item parameter and score-linking drift should remain within predefined tolerance bands:
    - Item difficulty/parameter drift: absolute standardized shift below release threshold (see gates).
    - Form-to-form score linking error (if equivalent forms are used): below threshold for operational comparability.

## 6) Release Gates Tied to Psychometric Thresholds
A release to wider audience is blocked unless all gates below are met on pre-release validation data.

### Gate A: Reliability minimums (must pass)
- Each core subscale meets **>= 0.80** internal consistency.
- No subscale intended for user-facing interpretation is below **0.75**.

### Gate B: Calibration stability (must pass)
- Item parameter drift between calibration windows stays within predefined tolerance (e.g., |delta| <= 0.20 logits or equivalent standardized bound).
- No evidence of unstable score mapping that would alter user interpretation materially between adjacent releases.

### Gate C: Operational quality floor (must pass)
- Completion rate meets **>= 75%**.
- Median completion time remains within **18–30 minutes**.
- Data quality checks (straight-lining/rapid-guessing rates) remain below internal alert thresholds.

### Gate D: Governance and safety language (must pass)
- User-facing copy includes explicit non-diagnostic and non-selection disclaimers.
- Documentation confirms prohibited uses (hiring/admissions/high-stakes decisions).

## Notes for Post-v1
- Re-evaluate readiness for CAT only after sufficient item bank expansion, parameter invariance testing, and simulation-backed exposure controls.
- Expand language support and accessibility once psychometric equivalence workflows are in place.
