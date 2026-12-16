---
permalink: /
title: "Dengzhe Hou"
profile: true
redirect_from:
  - /about/
  - /about.html

selected_research:
  - image_path: research-eegjev.png
    strip_path: research-eegjev-strip.webp
    alt: "EEGJev architecture using separate EEG and text encoders and a shared candidate-scoring head"
    title: "EEGJev: System One EEG Question Answering"
    excerpt: "EEGJev scores offered answers from an EEG recording and a question. EEGJev-Bench tests six question types across 19 public EEG sources."
    url: "/publication/2026-arxiv-eegjev"
    btn_label: "Read more"
    btn_class: "btn--primary"
  - image_path: research-rsi-healthcare.jpg
    strip_path: research-rsi-healthcare-strip.webp
    alt: "Timeline of selected healthcare-agent studies from 2024 to 2026, grouped by what each one updates: memory and experience, skills, tools and workflows, or parameters and training generators"
    title: "A Survey on Recursive Self-Improvement in Healthcare AI Agents"
    excerpt: "We map 85 healthcare-agent studies by what each one changes, from memory and skills to training generators. Current evidence mainly supports component updates and selected generator gains, while revised improvement procedures remain untested."
    url: "/publication/2026-preprints-self-evolving"
    btn_label: "Read more"
    btn_class: "btn--primary"
  - image_path: research-cogjev.jpg
    strip_path: research-cogjev-strip.webp
    alt: "CogJev overview: six example tasks among the 24 cognitive tasks, and how open and API decision models are evaluated on predicting human choices, executing their own actions and reporting probabilities"
    title: "CogJev: System One Decision Models on Cognitive Experiments"
    excerpt: "We test System One decision models, which return one fast decision and no text, on 24 cognitive tasks. A fast, well-formed decision does not show that the model used the evidence, and aggregate scores hide how decisions respond to task conditions."
    url: "/publication/2026-arxiv-cogjev"
    btn_label: "Read more"
    btn_class: "btn--primary"
  - image_path: research-cogbattery.jpg
    strip_path: research-cogbattery-strip.webp
    alt: "Overview of CogBattery: 54 language models measured on 13 text-adapted cognitive paradigms, task-score structure and held-out family prediction, and condition-level comparison with human reference data"
    title: "CogBattery: Human-Referenced LLM Evaluation"
    excerpt: "We compare 54 open-weight language models with human data on 13 cognitive paradigms. Models can match the direction of a human effect while making different errors, so matching effect directions does not establish human-like behavior."
    url: "/publication/2026-arxiv-cogbattery"
    btn_label: "Read more"
    btn_class: "btn--primary"
  - image_path: research-wmip.jpg
    strip_path: research-wmip-strip.webp
    alt: "WMIP: a human working-memory updating task mapped onto an LLM probe, and accuracy across 18 models falling as updates accumulate from 3 to 100"
    title: "WMIP: Probing Cumulative State Tracking in LLMs"
    excerpt: "A programmable probe of how language models track updates within one prompt. Across 18 LLMs, accuracy is 84.9% on single-step arithmetic but 31.7% after three to seven updates, and output instructions substantially change measured accuracy."
    url: "/publication/2026-arxiv-wmip"
    btn_label: "Read more"
    btn_class: "btn--primary"
  # Set aside for now; uncomment to show them again
  # - image_path: research-same-brain.jpg
  #   alt: "Overview of the preprocessing multiverse: one EEG trial expanded into 128 pipeline variants, prediction flips, and the NA-PGI mitigation"
  #   title: "Same Brain, Different Prediction"
  #   excerpt: "Changing only the preprocessing pipeline can flip up to 42% of EEG predictions. We measure this instability and introduce a method to reduce it."
  #   url: "/publication/2026-arxiv-same-brain"
  #   btn_label: "Read more"
  #   btn_class: "btn--primary"
  # - image_path: research-fmt-theta.jpg
  #   alt: "Frontal-midline theta power ramping up in the two seconds before a self-initiated attention shift, separated by shift type"
  #   title: "Frontal-Midline Theta Ramping"
  #   excerpt: "EEG and eye tracking reveal frontal-midline theta ramping before self-initiated attention shifts, providing a neural marker of voluntary attentional preparation."
  #   url: "/publication/2025-frontiers-hum-neuro"
  #   btn_label: "Read more"
  #   btn_class: "btn--primary"
---

<div class="profile-intro" markdown="1">

I am an **Assistant Professor** at [Tohoku University](https://www.tohoku.ac.jp/en/), Japan.

My research spans four connected directions, **AI4Cog** (AI for cognitive science), **Cog4AI** (cognitive science for AI), **AI4Brain** (AI for brain science) and **Brain4AI** (brain science for AI).

**I am looking for collaborators in all four directions.** [Email me](mailto:dengzhe.hou.a5@tohoku.ac.jp?subject=Collaboration)

<details id="background" class="profile-background" markdown="1">
<summary>Background</summary>

At the [Graduate School of Information Sciences (GSIS)](https://www.is.tohoku.ac.jp/en/), I am affiliated with the [Yamada Laboratory](https://yamada-lab.gr.jp/en/index.html) and the [International Liaison Office (ILO)](https://www.is.tohoku.ac.jp/introduction/ilo/), with a concurrent appointment in the Social Integration Research Division of the [Unprecedented-scale Data Analytics Center (UDAC)](https://udac.tohoku.ac.jp/).

I received my Ph.D. under [Prof. Satoshi Shioiri](https://scholar.google.com/citations?user=I9qDcUsAAAAJ&hl=en) at the [Visual Cognition and Systems Laboratory](https://sites.google.com/view/shioiri-satoshi/), and was a Visiting PhD Scholar in the Sydney Cash Lab at **Harvard Medical School / Massachusetts General Hospital**.

[Full CV](/cv/)

</details>
</div>

## Selected Research

{% include selected-research.html %}

## News

<div class="news-list" markdown="1">

| **Dec 2026** | [MSP](/publication/2026-arxiv-msp) preprint on arXiv (Model-Space Programming for zero-gradient repair of foundation models), with a [project page](/Model-Space-Programming/), [code](https://github.com/dengzhe-hou/Model-Space-Programming), and [MSP-Bench v1 data](https://huggingface.co/datasets/dengzhe-hou/Model-Space-Programming) |
| **Dec 2026** | Presented "Research in Cognitive and AI Sciences" to a [Universiti Teknologi Malaysia (UTM)](https://www.utm.my/) delegation led by Prof. Ali Selamat, Deputy Vice-Chancellor (Research & Innovation), during their visit to Tohoku University |
| **Dec 2026** | Revised preprint of [CogJev](/publication/2026-arxiv-cogjev) on arXiv (v3), formerly S1CogBench, now with Claude Haiku 5.5 compared on sequential tasks such as Horizon, WCST and Mouselab, and the [leaderboard](https://dengzhe-hou.github.io/CogJev/) updated to match |
| **Dec 2026** | [HumanDec](/publication/2026-arxiv-humandec) preprint on arXiv, with a [project page](/HumanDec/) for results and evaluation code |
| **Nov 2026** | [EEGJev](/publication/2026-arxiv-eegjev) preprint on arXiv, with a [project page](/EEGJev/) for the model, benchmark and comparisons |
| **Nov 2026** | Revised preprint of [CogJev](/publication/2026-arxiv-cogjev) on arXiv (v2), now with seven open models and the API model Jev, a [community leaderboard](https://dengzhe-hou.github.io/CogJev/) and an extension track for new tasks |
| **Nov 2026** | Revised survey, now titled [A Survey on Recursive Self-Improvement in Healthcare AI Agents](/publication/2026-preprints-self-evolving) (formerly Self-Evolving Agent Engineering for Healthcare), now on [alphaXiv](https://www.alphaxiv.org/abs/2611.recursive-self-improvement-healthcare-agents) with an [interactive evidence map](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/) of 85 studies |
| **Oct 2026** | New preprint on arXiv, [CogJev](/publication/2026-arxiv-cogjev): System One decision models, which return one fast decision without text, tested on 24 cognitive experiments |
| **Oct 2026** | Substantially revised preprint, now titled [WMIP](/publication/2026-arxiv-wmip) (formerly WMF-AM), with new experiments on 18 LLMs. Accuracy is 84.9% on single-step arithmetic but 31.7% after three to seven updates |
| **Oct 2026** | Revised preprint, renamed [CogBattery](/publication/2026-arxiv-cogbattery) (formerly CogArena). We compare 54 open-weight language models with human data on 13 cognitive paradigms and find that matching the direction of a human effect does not establish human-like behavior |
| **Oct 2026** | Presented research on AI, brain science and cognitive science to KIT President Prof. Jan S. Hesthaven during the [Karlsruhe Institute of Technology (KIT)](https://www.kit.edu/english/) President's visit to Tohoku University |
| **Sep 2026** | **Invited talk** at [RSJ2026 Open Forum OF7](https://ac.rsj-web.org/2026/openforum/#of7), "テクノロジーの質的進化と組織統制", 44th Annual Conference of the Robotics Society of Japan, Kanazawa. Speaking on neurotechnology with Michael Zielewski |

<details class="news-archive" markdown="1">
<summary>Earlier news</summary>

| **Aug 2026** | Co-authored presentation accepted at the [Japan Institute of Marketing Science (JIMS) Research Conference](http://www.jims.gr.jp/%e7%a0%94%e7%a9%b6%e5%a4%a7%e4%bc%9a/), Waseda University, 14–15 Nov 2026: “生成AI活用事例における社会倫理的リスクと炎上要因の定量分析” |
| **Aug 2026** | Paper accepted at **IEEE SMC 2026** (Bellevue, USA), [Subject-Specific Analysis of Self-Initiated Attention Shifts from EEG](/publication/2026-arxiv-subject-specific) |
| **Aug 2026** | [TimePre](/publication/2026-tmlr-timepre) accepted at **Transactions on Machine Learning Research (TMLR)** |
| **Aug 2026** | Awarded a **research grant** (PI) from [GSIS](https://www.is.tohoku.ac.jp/en/), Tohoku University, under Interdisciplinary Research Project Development Support: 認知科学実験パラダイムに基づくAIシステム認知能力評価プラットフォームの開拓 |
| **Aug 2026** | New preprint on arXiv, [Control-Diverse Reinforcement Fine-Tuning](/publication/2026-arxiv-cd-rft). RL post-training concentrates *control* on a shared set of components across tasks, even where activations look diverse; relieving that bottleneck improves multi-task performance |
| **Aug 2026** | **Invited talk** at the [12th Annual CWRU-Tohoku Data Science in Engineering and Life Sciences Symposium](https://sites.google.com/case.edu/2026-cwru-tohoku-symposium/event-program), Cleveland, USA: "From Preprocessing Choices to LLM Agents: Automated and Verifiable Cognitive EEG Analysis" |
| **Aug 2026** | Awarded [**KAKENHI Grant-in-Aid for Research Activity Start-up**](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-26K25566/) (PI, 26K25566): the representational format of attentional templates, probed with computational model hierarchies, EEG and eye tracking |
| **Aug 2026** | [Kaggle](https://www.kaggle.com/monkeydz) **Silver Medal** in [ROGII - Wellbore Geology Prediction](https://www.kaggle.com/competitions/rogii-wellbore-geology-prediction) (89/6125) |
| **Jul 2026** | [KANMixer](/publication/2026-scirep-kanmixer) published in ***Scientific Reports***: a compact KAN-centered mixer for long-term forecasting, and an analysis of when KANs help |
| **Jul 2026** | Two new preprints on arXiv: [CogEEGAgent](/publication/2026-arxiv-cogeegagent) (autonomous cognitive EEG analysis) and [CogBattery](/publication/2026-arxiv-cogbattery) (first released as CogArena; human-referenced evaluation of cognitive tasks in LLMs) |
| **Jul 2026** | Awarded a **research grant** (PI) from the [Center for So-Go-Chi (Convergence Knowledge) Informatics](https://www.aisogochi.tohoku.ac.jp/), Tohoku University |
| **Jul 2026** | Appointed to the **Editorial Board** of [*Interdisciplinary Information Sciences*](https://www.is.tohoku.ac.jp/en/iis/) (Tohoku University GSIS) |
| **Jun 2026** | PVIR [poster](/publication/2026-cvpr-pvir) presented at **CVPR 2026 Workshop VGBE**, Denver, Colorado |
| **May 2026** | Joined the [TechGov](https://techgov.udac.tohoku.ac.jp/ja/index.html#home) initiative at UDAC, Tohoku University, and from June the Tohoku University × **NTT DATA Group** joint research on technology governance as a research member |
| **May 2026** | New preprint on arXiv, [Subject-Specific Analysis of Self-Initiated Attention Shifts from EEG](https://arxiv.org/abs/2605.18251). SHAP-based within-subject decoding of self-initiated attention |
| **May 2026** | New preprint on arXiv, [Same Brain, Different Prediction](https://arxiv.org/abs/2605.07212). Preprocessing pipelines flip up to 42% of EEG decoding predictions, and we introduce a diagnostic and a regularization fix |
| **May 2026** | Updated preprint. [WMF-AM v2](https://arxiv.org/abs/2603.27343) reframes our LLM probe around working-memory depth and isolates cumulative state tracking as the dominant bottleneck |
| **Apr 2026** | Collaborator on new preprint, [Vibe Medicine: Redefining Biomedical Research Through Human-AI Co-Work](https://arxiv.org/abs/2604.23674) |
| **Apr 2026** | Started as **Assistant Professor** at GSIS, Tohoku University (Yamada Lab, ILO) with concurrent appointment at [UDAC](https://udac.tohoku.ac.jp/) Social Integration Research Division |
| **Apr 2026** | Teaching [Machine Learning Basics](https://gp-ds.tohoku.ac.jp/ja/index.html) at GSIS, Tohoku University |
| **Mar 2026** | Paper accepted at **CVPR 2026 Workshop VGBE**, Physics-Aware Video Instance Removal Benchmark |
| **Mar 2026** | First version of the LLM working-memory probe on arXiv, then titled [Beyond Completion: Probing Cumulative State Tracking to Predict LLM Agent Performance](https://arxiv.org/abs/2603.27343) (later revised and retitled WMF-AM) |
| **Feb 2026** | Participated in [**Qualia Structure** Grant Meeting](https://en.qualia-structure.jp/news/detail/7202) |
| **Feb 2026** | Appeared in [Journal Club: *The Proliferation of Consciousness Theories: What can we do next?*](https://www.youtube.com/watch?v=QqUq6q1EMXI) (Neural basis of Consciousness & Qualia Structure) |
| **Dec 2025** | Paper published in *Frontiers in Human Neuroscience*, [frontal-midline theta ramping indexes self-initiated attention shifts](https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2025.1708257/full) |
| **Apr 2025** | Awarded [JSPS DC2 Research Fellowship](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-25KJ0641) |
| **Jan 2025** | Returned from visiting scholar position at Harvard Medical School / MGH (Sydney Cash Lab, supervised by [Dr. Jing (Jill) Cai](https://scholar.google.co.jp/citations?user=ggUF_nIAAAAJ&hl=ja)) |
| **Dec 2024** | [Best Presentation Award, 32nd Doctoral Student Presentation, Tohoku University](https://www.is.tohoku.ac.jp/jp/activity/award/detail---id-1555.html) |
| **Oct 2024** | Presented two posters at **Society for Neuroscience 2024** |
| **Jul 2024** | Two presentations at **APCV 2024** (The 16th Asia Pacific Conference on Vision) |
| **Aug 2023** | Oral presentation at **ECVP 2023**, Paphos, Cyprus; awarded ECVP Student Travel Award |

</details>
</div>

## Prospective Students

I am looking for master's and PhD students who want to work with me in the [Yamada Laboratory](https://yamada-lab.gr.jp/en/index.html) at the Graduate School of Information Sciences, Tohoku University. Prof. [Kazunori Yamada](https://yamada-lab.gr.jp/en/team.html) is the formal supervisor, and I co-advise students and guide their day-to-day research on projects such as these.

- **AI4Cog**, AI for cognitive science, using computational models and language models to explain human attention and decision-making and comparing them with human data
- **Cog4AI**, cognitive science for AI, testing language and decision models with established cognitive experiments, from working-memory probes to human-referenced task batteries
- **AI4Brain**, AI for brain science, making EEG analysis reliable and automated, from measuring how preprocessing and modeling choices change results to LLM agents that run and check cognitive EEG analyses, and studying attention with simultaneous EEG and eye tracking
- **Brain4AI**, brain science for AI, aligning brain signals (EEG, fMRI) with representations in language and vision-language models

To join, apply through the GSIS entrance examination as described on the lab's [How to Join](https://yamada-lab.gr.jp/en/join.html) page. If one of these topics interests you, **[email me](mailto:dengzhe.hou.a5@tohoku.ac.jp?subject=Prospective%20student) the following, with "Prospective student" in the subject line.**

1. **Your CV**
2. **Your best paper or project with links**
3. **Your research plan**

## Education

<div class="cv-entries" markdown="1">

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>Ph.D. · Information Sciences</h3>
<span class="cv-entry__date">Apr 2023 – Mar 2026</span>
</div>

Graduate School of Information Sciences, Tohoku University

<details markdown="1">
<summary>Thesis, advisors & programs</summary>

- Thesis: *Exploring Brain Mechanisms of Self-Initiated Attention Shift: Simultaneous Recording of EEG and Eye Movements*
- Advisors: [Prof. Satoshi Shioiri](https://scholar.google.com/citations?user=I9qDcUsAAAAJ&hl=en), [Prof. Shuichi Sakamoto](https://scholar.google.com/citations?user=h7ymzUgAAAAJ&hl=en), [Prof. Chia-huei Tseng](https://scholar.google.com/citations?hl=en&user=g00AZTcAAAAJ)
- Visual Cognition and Systems Lab · [Graduate Program in Data Science (GP-DS)](https://gp-ds.tohoku.ac.jp/ja/index.html)
- [JST Next Generation Researcher Challenging Research Program](https://pgd.tohoku.ac.jp/rpc/next_generation.html)

</details>
</section>

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>M.S. · Information Sciences</h3>
<span class="cv-entry__date">Apr 2021 – Mar 2023</span>
</div>

Graduate School of Information Sciences, Tohoku University

<details markdown="1">
<summary>Advisors & program</summary>

- Advisors: [Prof. Satoshi Shioiri](https://scholar.google.com/citations?user=I9qDcUsAAAAJ&hl=en), [Prof. Chia-huei Tseng](https://scholar.google.com/citations?hl=en&user=g00AZTcAAAAJ)
- Visual Cognition and Systems Lab · [GP-DS](https://gp-ds.tohoku.ac.jp/ja/index.html) (joined Apr 2022)

</details>
</section>

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>B.Eng. · Electronic and Information Engineering</h3>
<span class="cv-entry__date">Sep 2016 – Jul 2020</span>
</div>

Tongji University · Automation

<details markdown="1">
<summary>Advisor & academic record</summary>

- Advisor: [Assoc. Prof. Xia Zhao](https://see.tongji.edu.cn/info/1388/10495.htm)
- GPA 4.15 / 5.0

</details>
</section>

</div>

## Teaching

**Instructor**, Graduate School of Information Sciences, Tohoku University

<div class="cv-entries" markdown="1">

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>Machine Learning Basics</h3>
<span class="cv-entry__date">Apr 2026 – present</span>
</div>

GSIS, Tohoku University · [GP-DS](https://gp-ds.tohoku.ac.jp/ja/index.html). Course materials adapted from those by Assoc. Prof. [Samy Baladram](https://www.samybaladram.com/).

</section>

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>Data Science Training II & Data Science Challenge</h3>
<span class="cv-entry__date">Jun 2026 – Jul 2026</span>
</div>

GSIS, Tohoku University

</section>

</div>

<details class="news-archive" markdown="1">
<summary>Earlier teaching (Teaching Assistant, 2022–2025)</summary>

**Teaching Assistant**, Graduate School of Information Sciences, Tohoku University (2022–2025)

Supervisors: Prof. [Kazunori Yamada](https://yamada-lab.gr.jp/en/index.html), Assoc. Prof. [Samy Baladram](https://www.samybaladram.com/)

- **Spring 2024**: Machine Learning Basics, Data Science Programming Basics, Data Engineering, Data Science Training I & II
- **Fall 2023**: Data Science Basics
- **Spring 2022**: Data Science Training I, Data Science Skill Up Exercise

</details>

## Grants, Fellowships & Awards

| **2026–2027** | **[KAKENHI Grant-in-Aid for Research Activity Start-up](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-26K25566/)** (PI, 26K25566): 注意テンプレートの表象形式：計算モデル階層・脳波・視線追跡による解明 (¥2,600,000) |
| **2026** | [Kaggle](https://www.kaggle.com/monkeydz) **Silver Medal**, [ROGII - Wellbore Geology Prediction](https://www.kaggle.com/competitions/rogii-wellbore-geology-prediction) (89/6125), [certificate](/images/kaggle-rogii-silver-2026.png) |
| **2026** | **Research Grant (PI)**, [Center for So-Go-Chi (Convergence Knowledge) Informatics](https://www.aisogochi.tohoku.ac.jp/), Tohoku University, "Systematic evaluation of non-brain artifact dependence in EEG foundation models" (¥400,000) |
| **2026–** | Research Member, Tohoku University × NTT DATA Group Joint Research on Technology Governance ([TechGov](https://techgov.udac.tohoku.ac.jp/ja/index.html#home), UDAC) (¥1,000,000 individual allocation, of ¥40,000,000 total project) |
| **2026** | **Research Grant (PI)**, Interdisciplinary Research Project Development Support, Graduate School of Information Sciences (GSIS), Tohoku University: 認知科学実験パラダイムに基づくAIシステム認知能力評価プラットフォームの開拓 (¥500,000) |

<details class="news-archive" markdown="1">
<summary>Earlier grants and awards</summary>

| **2026** | [Kaggle Expert](https://www.kaggle.com/monkeydz) – Bronze Medal, [CSIRO Image2Biomass Prediction](https://www.kaggle.com/competitions/csiro-biomass) (355/3805) |
| **2025–2026** | **[JSPS DC2 Research Fellowship](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-25KJ0641)** (completed) |
| **2025** | [Kaggle](https://www.kaggle.com/monkeydz) Bronze Medal, [Santa 2024: The Perplexity Permutation Puzzle](https://www.kaggle.com/competitions/santa-2024) (148/1514) |
| **2024–2028** | [KAKENHI Grant-in-Aid for Scientific Research (A)](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-24H00700/): 自発的脳機能の神経基盤理解 (PI: Prof. Satoshi Shioiri) |
| **2024** | [Best Presentation Award](https://www.is.tohoku.ac.jp/jp/activity/award/detail---id-1555.html), 32nd Doctoral Student Presentation, Tohoku University |
| **2023** | ECVP Student Travel Award |
| **2023–2025** | [JST Next Generation Researcher Challenging Research Program](https://pgd.tohoku.ac.jp/rpc/next_generation.html) |
| **2022–2026** | Tohoku University [GP-DS](https://gp-ds.tohoku.ac.jp/ja/index.html) Research Assistant |
| **2021–2023** | [Kamei Memorial Foundation](https://kmfo.or.jp/) Scholarship for International Students (公益財団法人亀井記念財団) |
| **2016** | Tongji University Undergraduate Entrance Scholarship |

</details>

## Service

- **Editorial Board Member**, *[Interdisciplinary Information Sciences](https://www.is.tohoku.ac.jp/en/iis/)* (Tohoku University GSIS), 2026–present
- **Reviewer**
  - *npj Science of Learning*
  - *Cognitive Neurodynamics*
  - *Journal of NeuroEngineering and Rehabilitation*
  - *Scientific Reports*

<details class="news-archive" markdown="1">
<summary>More reviewing (4 venues)</summary>

- *Discover Neuroscience*
- *Frontiers in Artificial Intelligence*
- European Conference on Machine Learning and Principles and Practice of Knowledge Discovery in Databases (ECML PKDD 2026)
- International Joint Conference on Neural Networks (IJCNN)

</details>

## Links

- [International Liaison Office (ILO)](https://www.is.tohoku.ac.jp/introduction/ilo/)
- [Graduate Program in Data Science (GP-DS)](https://gp-ds.tohoku.ac.jp/ja/index.html)
- [Yamada Laboratory](https://yamada-lab.gr.jp/en/index.html)
- [TOHOKU AI GROUP](https://tai.udac.tohoku.ac.jp/ja/index.html), Artificial Intelligence Research Group at Tohoku University
- [Graduate School of Information Sciences (GSIS)](https://www.is.tohoku.ac.jp/en/), Tohoku University
- [Unprecedented-scale Data Analytics Center (UDAC)](https://udac.tohoku.ac.jp/), Social Integration Research Division
- [Collaborative Research Laboratory for Technology Governance (TechGov)](https://techgov.udac.tohoku.ac.jp/ja/index.html), Tohoku University × NTT DATA Group
