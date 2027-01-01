---
id: kalman
type: process
district: Data and Computation
source: models/data/city.json
mastery: unassessed
tags:
- city/comp
---

# Kalman filter

Best estimate of a changing hidden state from noisy measurements, updated one observation at a time.

**kind**: process

**q**: None

**who**: Rudolf Kálmán, 1960

**eq**: predict, then correct by the gain K

## Relationships from the original City

- [[30 Concepts/data-and-computation/bayes - bayes-theorem|Bayes' theorem]] → **special case** → [[30 Concepts/data-and-computation/kalman - kalman-filter|Kalman filter]]. The Kalman filter is Bayesian updating for linear systems with Gaussian noise.
- [[30 Concepts/data-and-computation/feedback - negative-feedback-and-control|Negative feedback and control]] → **combined in** → [[30 Concepts/data-and-computation/kalman - kalman-filter|Kalman filter]]. Modern controllers estimate state with a Kalman filter and feed it back.


## Active recall

State the mechanism, the relevant scale, and one condition under which this relation would fail. Check the source before marking mastery.
