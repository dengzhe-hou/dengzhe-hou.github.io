---
title: "How Tasks Share Control: Diagnosis and Control-Diverse Regularization in Multi-Task RL Post-Training of LLMs"
collection: publications
category: preprints
permalink: /publication/2026-arxiv-cd-rft
excerpt: 'RL post-training is usually explained by which circuits it activates. We separate activation from control, and find that control concentrates on a shared set of components across tasks even when activations look diverse.'
date: 2026-08-08
venue: 'arXiv preprint'
paperurl: 'https://arxiv.org/abs/2608.08224'
citation: 'Tan, B., Wang, J., Hou, D., Jiang, L., Wu, Z., Shen, Y., Lin, F., Yamada, K., &amp; Koike, A. (2026). How Tasks Share Control: Diagnosis and Control-Diverse Regularization in Multi-Task RL Post-Training of LLMs. <i>arXiv preprint arXiv:2608.08224</i>.'
---

Accounts of why reinforcement learning post-training works usually appeal to circuit activation: the model learns to switch on the right internal machinery. That conflates two different things. A component can be active without being the thing that drives the reward improvement.

We separate the two by introducing the Post-training Control Coefficient, which quantifies how much a given component actually controls reward gains rather than merely lighting up. Measured this way, a pattern appears that activation-based analysis hides: control concentrates on a shared set of components across otherwise unrelated tasks, even where activation patterns look diverse. We call this the Shared Control Bottleneck.

Control-Diverse Reinforcement Fine-Tuning (CD-RFT) regularizes training to relieve that bottleneck. A first-order proxy avoids second-order gradients and needs only one parameter backward pass, so it works with FlashAttention. On Qwen2.5-7B it improves accuracy and coverage over matched GRPO across mathematics, code and logic, and a single-run check on Llama-3.2-3B shows a similar trend.
