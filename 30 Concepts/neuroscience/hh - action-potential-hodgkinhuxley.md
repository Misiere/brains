---
id: hh
type: law
district: Neuroscience
source: models/data/city.json
mastery: unassessed
tags:
- city/neur
---

# Action potential: Hodgkin–Huxley

Voltage-gated Na⁺ then K⁺ currents make an all-or-none spike.

**kind**: law

**q**: Action Potential

**who**: Hodgkin and Huxley, 1952

**eq**: C dV/dt = −Σ g(V − E) + I

## Relationships from the original City

- [[30 Concepts/physics/capacitor - capacitors|Capacitors]] → **membrane as** → [[30 Concepts/neuroscience/hh - action-potential-hodgkinhuxley|Action potential: Hodgkin–Huxley]]. The membrane is a capacitor in parallel with ion conductances.
- [[30 Concepts/physics/ohm - ohm-s-law-and-resistance|Ohm's law and resistance]] → **each current** → [[30 Concepts/neuroscience/hh - action-potential-hodgkinhuxley|Action potential: Hodgkin–Huxley]]. Each ionic current is conductance × (V − E_ion).
- [[30 Concepts/mathematics/odes - dynamical-systems|Dynamical systems]] → **written as** → [[30 Concepts/neuroscience/hh - action-potential-hodgkinhuxley|Action potential: Hodgkin–Huxley]]. Four coupled ODEs describe voltage and three gating variables.
- [[30 Concepts/neuroscience/ghk - goldmanhodgkinkatz-equation|Goldman–Hodgkin–Katz equation]] → **sets the start** → [[30 Concepts/neuroscience/hh - action-potential-hodgkinhuxley|Action potential: Hodgkin–Huxley]]. The resting potential is the baseline the spike departs from.
- [[30 Concepts/neuroscience/hh - action-potential-hodgkinhuxley|Action potential: Hodgkin–Huxley]] → **sped by** → [[30 Concepts/neuroscience/myelin - myelin-and-saltatory-conduction|Myelin and saltatory conduction]]. Myelin lowers capacitance so spikes jump between nodes.
- [[30 Concepts/neuroscience/hh - action-potential-hodgkinhuxley|Action potential: Hodgkin–Huxley]] → **triggers** → [[30 Concepts/neuroscience/synapse - synaptic-transmission-in-four-steps|Synaptic transmission in four steps]]. Spike-driven Ca²⁺ entry triggers vesicle fusion.
- [[30 Concepts/neuroscience/brownsequard - brown-sequard-syndrome|Brown-Séquard syndrome]] → **conduction** → [[30 Concepts/neuroscience/hh - action-potential-hodgkinhuxley|Action potential: Hodgkin–Huxley]]. Tracts carry spikes; where they cross decides which side loses what.


## Active recall

State the mechanism, the relevant scale, and one condition under which this relation would fail. Check the source before marking mastery.
