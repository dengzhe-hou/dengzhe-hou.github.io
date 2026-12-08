---
title: "CogJev: What System One Decision Models Can and Cannot Do on Cognitive Experiments"
collection: publications
category: preprints
permalink: /publication/2026-arxiv-cogjev
redirect_from:
  - /publication/2026-arxiv-s1cogbench
excerpt: 'A benchmark of System One decision models, which return one fast decision without text, on 24 established cognitive tasks.'
date: 2026-10-31
venue: 'arXiv preprint'
paperurl: 'https://arxiv.org/abs/2611.00911'
citation: 'Hou, D., &amp; Yamada, K. D. (2026). CogJev: What System One Decision Models Can and Cannot Do on Cognitive Experiments. <i>arXiv preprint arXiv:2611.00911</i>.'
---

Decision-making in humans and AI involves multiple cognitive abilities. System One decision models produce fast, structured choices. Their cognitive strengths and limitations, however, remain poorly understood. We introduce CogJev, a benchmark for evaluating System One decision models across 24 established cognitive tasks and 27 evaluation modes. We evaluate seven open models and Jev, with Claude Haiku 5.5 as a generative comparison on selected tasks. 

The benchmark combines human-response prediction, autonomous execution, and controlled task manipulations to reveal strengths and failures that aggregate scores miss. We find distinct behavioral profiles. Across these models, strong performance on some learning tasks coexists with failures to gather information or adapt to feedback, while high accuracy does not guarantee human-like responses to changing task demands. Shared readout controls show that model rankings depend partly on how choices are extracted. Separate latency comparisons with generative language models show that long responses are much slower than direct decisions, whereas matched one-token generation adds little overhead. To our knowledge, CogJev is the first benchmark of System One decision models on established cognitive experiments, and the first to evaluate them on sequential cognitive tasks that require using feedback from earlier trials. It provides a common empirical basis for identifying their capabilities and limitations before integrating them into automated decision systems.

This summary follows the third arXiv version (v3, December 2026).

**Code:** [github.com/dengzhe-hou/CogJev](https://github.com/dengzhe-hou/CogJev) · **Project page:** [dengzhe-hou.github.io/CogJev](https://dengzhe-hou.github.io/CogJev/) · **Data:** [Hugging Face](https://huggingface.co/datasets/dengzhe-hou/CogJev)
