# Longitudinal Affective State Trajectory Modeling

> **Status:** Early-stage research — pre-modeling, dataset exploration phase.
> Working title pending

## Co-Investigators
- **Morteza Lahijanian, PhD**: ARIA Systems Group (https://ariasystems.group)
- **Katya Arquilla, PhD**: Arquilla Group (https://ucboulder.github.io/arquillagroup.github.io)

---

## Overview

This project develops a data-driven model for **continuous affective state estimation
and longitudinal trajectory prediction** from passive physiological and self-report data.

Rather than predicting clinical endpoints (e.g., depression onset), the goal is to model
the full affective state space continuously, tracking where someone is emotionally
*and where they are heading*, using the **circumplex model of affect** (Russell, 1980)
as the state representation. This enables identification of both deteriorating trajectories
*and* high-resilience periods, which is critical in operational environments like long-duration
spaceflight where knowing someone's psychological capacity matters as much as knowing
when they are at risk.

The motivating application is astronaut psychological monitoring in analog and long-duration
mission environments, though the pipeline is designed to generalize.

---

## State Representation

Affective state is represented as a continuous 2D position in the **Russell circumplex**:

- **Valence axis** (pleasant ↔ unpleasant) — indexed primarily by HRV
- **Arousal axis** (activated ↔ deactivated) — indexed primarily by EDA

PANAS (Positive and Negative Affect Schedule) scores are mapped to circumplex position
via the PA/NA rotation:

```
valence ≈ (PA - NA) / √2
arousal ≈ (PA + NA) / √2
```

The rotation is approximate (~45°) and should be estimated empirically per dataset.
All scales are z-scored per participant before transformation.

---

## Data

### Development Dataset: LifeSnaps
> Yfantidou, S. et al. (2022). LifeSnaps, a 4-month multi-modal dataset capturing
> unobtrusive snapshots of our lives in the wild. *Scientific Data, 9*, 663.
> DOI: 10.1038/s41597-022-01764-x

- **N:** 71 participants, 4+ months, naturalistic daily life
- **Device:** Fitbit Sense smartwatch (passive, continuous)
- **Physiological:** EDA, HRV, HR, skin temperature, SpO2, activity, sleep
- **Surveys:** PANAS, STAI, Big Five (pre/post)
- **EMA:** Daily mood labels (happy, rested/relaxed, tense/anxious, tired, alert, sad)
- **Access:** Public — Zenodo https://doi.org/10.5281/zenodo.6826682

> The LifeSnaps data is **not included in this repository**.
> See [`data/README.md`](data/README.md) for download instructions.

---

## Acknowledgments
This research is conducted in the Ann and H.J. Smead Department of Aerospace
Engineering Sciences at the University of Colorado Boulder, supported by the
Department of Defense (DoD) SMART Scholarship-for-Service Program.

---

⚠️ *This repository is in active early-stage development. Content will change significantly.*
