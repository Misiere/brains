---
id: attention
type: process
district: Data and Computation
source: models/data/city.json
mastery: unassessed
tags:
- city/comp
---

# Transformer attention

Each word looks at every other and takes a weighted mix; the core of large language models.

**kind**: process

**q**: Attention

**who**: Vaswani et al., 2017

**eq**: softmax(QKᵀ/√d_k) V

## Relationships from the original City

- [[30 Concepts/data-and-computation/rnn - recurrent-neural-networks|Recurrent neural networks]] → **replaced by** → [[30 Concepts/data-and-computation/attention - transformer-attention|Transformer attention]]. Attention lets every position see every other directly instead of passing state step by step.
- [[30 Concepts/data-and-computation/cosine - embeddings-and-cosine-similarity|Embeddings and cosine similarity]] → **core of** → [[30 Concepts/data-and-computation/attention - transformer-attention|Transformer attention]]. Attention scores are scaled dot products, a cousin of cosine similarity.
- [[30 Concepts/data-and-computation/attention - transformer-attention|Transformer attention]] → **named after** → [[30 Concepts/mind-and-society/memorysys - memory-systems|Memory systems]]. Machine attention borrows the idea of selecting what to process.

## Original atlas matches

- [[20 Atlas Items/math/math-4-015 - transformer-scaled-dot-product-attention-core-function-attention-q-k-v-s|math-4-015]]
- [[20 Atlas Items/neuropsych/neuropsych-8-014 - chapter-22-attention-mental-images-consciousness-posner-s-attentional-ne|neuropsych-8-014]]

## Active recall

State the mechanism, the relevant scale, and one condition under which this relation would fail. Check the source before marking mastery.
