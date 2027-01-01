---
id: backprop
type: process
district: Data and Computation
source: models/data/city.json
mastery: unassessed
tags:
- city/comp
---

# Backpropagation

Sends the error backwards through a network to find how each weight should change.

**kind**: process

**q**: None

**who**: Rumelhart, Hinton and Williams, 1986

**eq**: ∂L/∂w via the chain rule

## Relationships from the original City

- [[30 Concepts/data-and-computation/graddescent - gradient-descent|Gradient descent]] → **fed by** → [[30 Concepts/data-and-computation/backprop - backpropagation|Backpropagation]]. Backpropagation supplies the gradients that descent needs.
- [[30 Concepts/mathematics/derivative - derivatives-and-rates-of-change|Derivatives and rates of change]] → **uses** → [[30 Concepts/data-and-computation/backprop - backpropagation|Backpropagation]]. Backpropagation is the chain rule applied layer by layer.
- [[30 Concepts/data-and-computation/backprop - backpropagation|Backpropagation]] → **trains** → [[30 Concepts/data-and-computation/rnn - recurrent-neural-networks|Recurrent neural networks]]. Unrolled through time, a recurrent network is trained by backpropagation.


## Active recall

State the mechanism, the relevant scale, and one condition under which this relation would fail. Check the source before marking mastery.
