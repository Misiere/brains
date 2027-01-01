---
id: rnn
type: structure
district: Data and Computation
source: models/data/city.json
mastery: unassessed
tags:
- city/comp
---

# Recurrent neural networks

A network with memory: each step's state feeds the next.

**kind**: structure

**q**: Recurrent Neural Network

**who**: Elman 1990; LSTM 1997

**eq**: h_t = σ(W_h h_(t−1) + W_x x_t + b)

## Relationships from the original City

- [[30 Concepts/data-and-computation/backprop - backpropagation|Backpropagation]] → **trains** → [[30 Concepts/data-and-computation/rnn - recurrent-neural-networks|Recurrent neural networks]]. Unrolled through time, a recurrent network is trained by backpropagation.
- [[30 Concepts/data-and-computation/rnn - recurrent-neural-networks|Recurrent neural networks]] → **replaced by** → [[30 Concepts/data-and-computation/attention - transformer-attention|Transformer attention]]. Attention lets every position see every other directly instead of passing state step by step.

## Original atlas matches

- [[20 Atlas Items/math/math-4-002 - recurrent-neural-network-state-mutation-update-h-t-w-hh-t1-w-xx-t-b|math-4-002]]

## Active recall

State the mechanism, the relevant scale, and one condition under which this relation would fail. Check the source before marking mastery.
