---
type: atlas-section
source: study.html#tricks
subject: tricks
tags:
- atlas/subject/tricks
---

# Ways to solve a problem

## Ways to solve a problem

Techniques that recur across this atlas, each with one worked example. Open one to read it.

**Check the units.** Write the units of every term; the answer's units must come out right.

**When:** Any formula you half-remember, and any answer choice you want to rule out fast.

**Example:** Fick principle: cardiac output = O₂ uptake ÷ (arterial − venous O₂ content). With 250 mL O₂/min and 200 − 150 = 50 mL O₂ per litre of blood, (mL/min) ÷ (mL/L) = L/min, so output = 5 L/min.

**Watch out:** Units that cancel correctly do not prove the formula; a missing dimensionless factor (like 2 or π) passes the check.

**Push to the limits.** Set a variable to zero, one, or a very large value and see whether the answer behaves sensibly.

**When:** Equations with logs, ratios or exponentials, where intuition is weak.

**Example:** Henderson–Hasselbalch: pH = pKa + log([A⁻]/[HA]). At pH = pKa the log is 0, so the acid is half ionised. Aspirin (pKa about 3.5) in stomach acid at pH 1.5 gives [A⁻]/[HA] = 10⁻², so it is about 99% un-ionised and crosses membranes.

**Watch out:** Limits test the shape of a formula, not its constants.

**Scale, don't compute.** Ask how the answer changes when one quantity changes, using the exponent in the formula.

**When:** Questions that ask “what happens if…” rather than for a number.

**Example:** Poiseuille's law: flow ∝ r⁴. Halving a vessel's radius cuts flow to (½)⁴ = 1/16 at the same pressure difference, which is why small changes in arteriole radius control blood flow.

**Watch out:** Only valid when everything else in the formula really is held constant.

**Estimate first.** Get the order of magnitude before any arithmetic, then check the exact answer against it.

**When:** Long calculations, logs, and answer choices that differ by a factor of 10.

**Example:** Nernst potential for K⁺ at 37 °C: 61.5 mV × log₁₀(4/140). The ratio is about 1/35, so the log is about −1.5 and the answer about −92 mV; the exact value is −95 mV, near the resting potential.

**Watch out:** An estimate catches slips of a factor of 10, not sign errors in the setup.

**Find the bottleneck.** In a chain of steps, the slowest or saturated one sets the overall rate.

**When:** Enzyme kinetics, transport, pathways, and any question about what limits a process.

**Example:** Michaelis–Menten: v = Vmax[S]/(Km + [S]). At [S] = Km, v = Vmax/2. A competitive inhibitor raises the apparent Km but leaves Vmax unchanged, because enough substrate still outcompetes it.

**Watch out:** Saturation means adding more substrate no longer helps; it does not mean the enzyme is inhibited.

**Follow the path.** Trace the signal anatomically, step by step, and ask where each fibre crosses.

**When:** Lesion localisation and any “which side?” question.

**Example:** Brown-Séquard syndrome (cord hemisection): fine touch and motor loss are on the same side as the lesion, because those tracts cross in the medulla; pain and temperature loss are on the opposite side, because that tract crosses near where it enters the cord.

**Watch out:** Draw the crossing points; doing it in your head is where the side errors come from.

**Count real people.** Turn percentages into counts in a population of 1,000 or 10,000.

**When:** Screening tests, sensitivity and specificity, and positive predictive value.

**Example:** A test with 90% sensitivity and 90% specificity for a condition with 1% prevalence: per 1,000 people, 9 of 10 sick test positive and 99 of 990 healthy test positive, so only 9 of 108 positives (8%) are sick.

**Watch out:** Predictive values change with prevalence; sensitivity and specificity do not.

Further reading: [The Brain from Top to Bottom ↗](https://thebrain.lecerveau.ca/flash/pop/pop_plan/plan_a.html) · [MRIQuestions ↗](https://mriquestions.com/index.html) · [synaptic transmission in four steps ↗](https://web.williams.edu/imput/synapse/index.html) · [the Tricki (mathematical techniques) ↗](https://www.tricki.org/tricki/welcome) · [CASTEP: NMR shielding from first principles ↗](https://www.tcm.phy.cam.ac.uk/castep/documentation/WebHelp/content/modules/castep/thcastepnmr.htm), the chemistry behind [MRI chemical shift ↗](https://mriquestions.com/chemical-shift.html) · [Wei's neuroimaging menu ↗](https://neuroimage-book02.readthedocs.io/en/latest/FreeSurfer/Parallel_computing.html)
