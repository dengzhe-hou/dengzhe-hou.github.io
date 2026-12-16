---
permalink: /ja/
title: "侯 登哲"
description: "東北大学大学院情報科学研究科 助教。研究テーマは AI4Cog、Cog4AI、AI4Brain、Brain4AI の四つです。"
lang: ja
profile: true

selected_research:
  - image_path: research-eegjev.png
    strip_path: research-eegjev-strip.webp
    alt: "EEGJev のアーキテクチャ。EEG エンコーダとテキストエンコーダを別々に持ち、回答候補のスコアを共通のヘッドで計算する"
    title: "EEGJev: System One EEG Question Answering"
    excerpt: "EEGJev は、EEG 記録と質問から、提示された回答候補にスコアを付けます。EEGJev-Bench では、19 の公開 EEG データソースにまたがる 6 種類の質問を検証します。"
    url: "/publication/2026-arxiv-eegjev"
    btn_label: "詳しく見る"
  - image_path: research-rsi-healthcare.jpg
    strip_path: research-rsi-healthcare-strip.webp
    alt: "2024〜2026 年の医療エージェント研究から選んだ研究の年表。記憶と経験、スキル、ツールとワークフロー、パラメータと学習データの生成器のうち、何を更新するかで分類"
    title: "A Survey on Recursive Self-Improvement in Healthcare AI Agents"
    excerpt: "85 の医療エージェント研究を、記憶やスキルから学習データの生成器まで、それぞれが何を変えるかで整理しました。現在の証拠が主に支持するのは構成要素の更新と一部の生成器による改善で、改善手順そのものを改訂する方式はまだ検証されていません。"
    url: "/publication/2026-preprints-self-evolving"
    btn_label: "詳しく見る"
  - image_path: research-cogjev.jpg
    strip_path: research-cogjev-strip.webp
    alt: "CogJev の概要。24 の認知課題のうち 6 つの例と、オープンモデルと API の意思決定モデルを、人間の選択の予測、自身の行動の実行、確率の報告で評価する流れ"
    title: "CogJev: System One Decision Models on Cognitive Experiments"
    excerpt: "推論過程を出力せず、即座に一つの判断を返す System One 型意思決定モデルを、24 の認知課題で検証しました。速く形式の整った判断が出ても、モデルが証拠を使ったとは限りません。また、集計スコアでは課題条件に応じた判断の変化が見えなくなります。"
    url: "/publication/2026-arxiv-cogjev"
    btn_label: "詳しく見る"
  - image_path: research-cogbattery.jpg
    strip_path: research-cogbattery-strip.webp
    alt: "CogBattery の概要。54 の言語モデルを 13 のテキスト版認知パラダイムで測定し、課題スコアの構造、未学習のモデルファミリーの予測、人間の参照データとの条件ごとの比較を行う"
    title: "CogBattery: Human-Referenced LLM Evaluation"
    excerpt: "54 のオープンウェイト言語モデルを、13 の認知パラダイムで人間のデータと比較しました。モデルは人間の効果の向きを再現しても誤り方が異なることがあり、効果の向きが一致するだけでは人間らしい行動とは言えません。"
    url: "/publication/2026-arxiv-cogbattery"
    btn_label: "詳しく見る"
  - image_path: research-wmip.jpg
    strip_path: research-wmip-strip.webp
    alt: "WMIP の概要。人間のワーキングメモリ更新課題を LLM 用のプローブに対応づけ、18 のモデルの正答率が更新回数 3 から 100 にかけて下がる様子"
    title: "WMIP: Probing Cumulative State Tracking in LLMs"
    excerpt: "一つのプロンプトの中で言語モデルが更新をどう追跡するかを調べる、プログラム可能なプローブです。18 の LLM で、1 ステップの算術では正答率 84.9% ですが、3〜7 回の更新後には 31.7% に下がります。出力形式の指示によっても、測定される正答率は大きく変わります。"
    url: "/publication/2026-arxiv-wmip"
    btn_label: "詳しく見る"
---

<div class="profile-intro" markdown="1">

[東北大学](https://www.tohoku.ac.jp/japanese/)大学院情報科学研究科 **助教**

研究テーマは互いに関連する次の四つです。**AI4Cog**（認知科学のための AI）、**Cog4AI**（AI のための認知科学）、**AI4Brain**（脳科学のための AI）、**Brain4AI**（AI のための脳科学）です。

**いずれのテーマでも共同研究を歓迎します。** [メールはこちら](mailto:dengzhe.hou.a5@tohoku.ac.jp?subject=%E5%85%B1%E5%90%8C%E7%A0%94%E7%A9%B6)

<details id="background" class="profile-background" markdown="1">
<summary>経歴</summary>

[大学院情報科学研究科](https://www.is.tohoku.ac.jp/jp/)では[山田研究室](https://yamada-lab.gr.jp/ja/index.html)と[情報科学国際交流推進室（ILO）](https://www.is.tohoku.ac.jp/introduction/ilo/)に所属し、[未踏スケールデータアナリティクスセンター（UDAC）](https://udac.tohoku.ac.jp/)ソーシャルインテグレーション研究部門を兼務しています。

[塩入 諭 教授](https://scholar.google.com/citations?user=I9qDcUsAAAAJ&hl=ja)の[研究室](https://sites.google.com/view/shioiri-satoshi/)（Visual Cognition and Systems Laboratory）で博士号を取得しました。在学中、**ハーバード大学医学大学院／マサチューセッツ総合病院**の Sydney Cash Lab に Visiting PhD Scholar として滞在しました。

[CV（英語）](/cv/)

</details>
</div>

## 主な研究

{% include selected-research.html %}

## ニュース

<div class="news-list" markdown="1">

| **2026年12月** | [MSP](/publication/2026-arxiv-msp)（基盤モデルの勾配なし修復に向けたモデル空間プログラミング）のプレプリントを arXiv で公開。[プロジェクトページ](/Model-Space-Programming/)、[コード](https://github.com/dengzhe-hou/Model-Space-Programming)、[MSP-Bench v1 データ](https://huggingface.co/datasets/dengzhe-hou/Model-Space-Programming)も公開 |
| **2026年12月** | [マレーシア工科大学（UTM）](https://www.utm.my/)の Ali Selamat 副学長（研究・イノベーション担当）一行が東北大学を訪問した際、"Research in Cognitive and AI Sciences" と題して研究を紹介 |
| **2026年12月** | [CogJev](/publication/2026-arxiv-cogjev)（旧称 S1CogBench）の改訂版プレプリント（v3）を arXiv で公開。Horizon、WCST、Mouselab などの逐次課題で Claude Haiku 5.5 との比較を追加し、[リーダーボード](https://dengzhe-hou.github.io/CogJev/)も更新 |
| **2026年12月** | [HumanDec](/publication/2026-arxiv-humandec) を arXiv で公開。[プロジェクトページ](/HumanDec/)に評価結果とコードを掲載 |
| **2026年11月** | arXiv にプレプリント [EEGJev](/publication/2026-arxiv-eegjev) を公開。モデル、ベンチマーク、比較結果をまとめた[プロジェクトページ](/EEGJev/)も公開 |
| **2026年11月** | [CogJev](/publication/2026-arxiv-cogjev) の改訂版プレプリント（v2）を arXiv で公開。7 つのオープンモデルと API モデル Jev を評価対象とし、[コミュニティ・リーダーボード](https://dengzhe-hou.github.io/CogJev/)と新しい課題を追加できる拡張トラックを用意 |
| **2026年11月** | サーベイを改訂し、[A Survey on Recursive Self-Improvement in Healthcare AI Agents](/publication/2026-preprints-self-evolving)（旧 Self-Evolving Agent Engineering for Healthcare）に改題。[alphaXiv](https://www.alphaxiv.org/abs/2611.recursive-self-improvement-healthcare-agents) で公開し、85 の研究をまとめた[インタラクティブなエビデンスマップ](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/)も公開 |
| **2026年10月** | arXiv に新しいプレプリント [CogJev](/publication/2026-arxiv-cogjev) を公開。推論過程を出力せず、即座に一つの判断を返す System One 型意思決定モデルを、24 の認知実験で検証 |
| **2026年10月** | プレプリントを大幅に改訂し、[WMIP](/publication/2026-arxiv-wmip)（旧 WMF-AM）に改題。18 の LLM で新たに実験し、1 ステップの算術では正答率 84.9% だが、3〜7 回の更新後には 31.7% に下がる |
| **2026年10月** | プレプリントを改訂し、[CogBattery](/publication/2026-arxiv-cogbattery)（旧 CogArena）に改題。54 のオープンウェイト言語モデルを 13 の認知パラダイムで人間のデータと比較し、効果の向きが一致するだけでは人間らしい行動とは言えないことを示した |
| **2026年10月** | [カールスルーエ工科大学（KIT）](https://www.kit.edu/english/)の Jan S. Hesthaven 学長が東北大学を訪問した際、AI・脳科学・認知科学に関する研究を紹介 |
| **2026年9月** | [RSJ2026 オープンフォーラム OF7](https://ac.rsj-web.org/2026/openforum/#of7)「テクノロジーの質的進化と組織統制」（第44回日本ロボット学会学術講演会、金沢）で**招待講演**。Michael Zielewski とともにニューロテクノロジーについて話題提供 |

<details class="news-archive" markdown="1">
<summary>以前のニュース</summary>

| **2026年8月** | 共著の発表が[日本マーケティング・サイエンス学会（JIMS）研究大会](http://www.jims.gr.jp/%e7%a0%94%e7%a9%b6%e5%a4%a7%e4%bc%9a/)（早稲田大学、2026年11月14–15日）に採択。「生成AI活用事例における社会倫理的リスクと炎上要因の定量分析」 |
| **2026年8月** | 論文 [Subject-Specific Analysis of Self-Initiated Attention Shifts from EEG](/publication/2026-arxiv-subject-specific) が **IEEE SMC 2026**（米国ベルビュー）に採択 |
| **2026年8月** | [TimePre](/publication/2026-tmlr-timepre) が **Transactions on Machine Learning Research (TMLR)** に採択 |
| **2026年8月** | 東北大学[情報科学研究科](https://www.is.tohoku.ac.jp/jp/)の**研究助成**（代表、Interdisciplinary Research Project Development Support）に採択。「認知科学実験パラダイムに基づくAIシステム認知能力評価プラットフォームの開拓」 |
| **2026年8月** | arXiv に新しいプレプリント [Control-Diverse Reinforcement Fine-Tuning](/publication/2026-arxiv-cd-rft) を公開。RL による事後学習では、活性が多様に見えても、*制御*はタスク間で共有される一部の要素に集中する。このボトルネックを緩めるとマルチタスク性能が向上する |
| **2026年8月** | [第12回 CWRU–東北大学 Data Science in Engineering and Life Sciences シンポジウム](https://sites.google.com/case.edu/2026-cwru-tohoku-symposium/event-program)（米国クリーブランド）で**招待講演**。"From Preprocessing Choices to LLM Agents: Automated and Verifiable Cognitive EEG Analysis" |
| **2026年8月** | [**科研費 研究活動スタート支援**](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-26K25566/)（代表、26K25566）に採択。「注意テンプレートの表象形式：計算モデル階層・脳波・視線追跡による解明」 |
| **2026年8月** | [Kaggle](https://www.kaggle.com/monkeydz) [ROGII - Wellbore Geology Prediction](https://www.kaggle.com/competitions/rogii-wellbore-geology-prediction) で**銀メダル**（6125チーム中89位） |
| **2026年7月** | [KANMixer](/publication/2026-scirep-kanmixer) が ***Scientific Reports*** に掲載。長期予測のためのコンパクトな KAN 中心のミキサーを提案し、KAN が実際に役立つ条件を検討 |
| **2026年7月** | arXiv に新しいプレプリント2本を公開。[CogEEGAgent](/publication/2026-arxiv-cogeegagent)（認知脳波解析を自律的に行うエージェント）と [CogBattery](/publication/2026-arxiv-cogbattery)（初版の名称は CogArena。LLM の認知課題成績を人間のデータを参照して評価） |
| **2026年7月** | 東北大学[総合知インフォマティクス研究センター](https://www.aisogochi.tohoku.ac.jp/)の**研究助成**（代表）に採択 |
| **2026年7月** | [*Interdisciplinary Information Sciences*](https://www.is.tohoku.ac.jp/en/iis/)（東北大学大学院情報科学研究科）の**編集委員**に就任 |
| **2026年6月** | PVIR の[ポスター](/publication/2026-cvpr-pvir)を **CVPR 2026 Workshop VGBE**（米国コロラド州デンバー）で発表 |
| **2026年5月** | 東北大学 UDAC の [TechGov](https://techgov.udac.tohoku.ac.jp/ja/index.html#home) に参加。6月からは東北大学と **NTTデータグループ** のテクノロジーガバナンス共同研究に研究員として参加 |
| **2026年5月** | arXiv に新しいプレプリント [Subject-Specific Analysis of Self-Initiated Attention Shifts from EEG](https://arxiv.org/abs/2605.18251) を公開。SHAP を用いた被験者内デコーディングによる自発的注意の解析 |
| **2026年5月** | arXiv に新しいプレプリント [Same Brain, Different Prediction](https://arxiv.org/abs/2605.07212) を公開。前処理パイプラインの違いで脳波デコーディングの予測が最大42%反転することを示し、診断法と正則化による対策を提案 |
| **2026年5月** | プレプリントを更新。[WMF-AM v2](https://arxiv.org/abs/2603.27343) では LLM プローブをワーキングメモリの深さを軸に組み直し、累積的な状態追跡が主なボトルネックであることを切り分けた |
| **2026年4月** | 共同研究者として参加したプレプリント [Vibe Medicine: Redefining Biomedical Research Through Human-AI Co-Work](https://arxiv.org/abs/2604.23674) を公開 |
| **2026年4月** | 東北大学大学院情報科学研究科の**助教**に着任（山田研究室、情報科学国際交流推進室）。[UDAC](https://udac.tohoku.ac.jp/) ソーシャルインテグレーション研究部門を兼務 |
| **2026年4月** | 東北大学大学院情報科学研究科で [Machine Learning Basics](https://gp-ds.tohoku.ac.jp/ja/index.html) を担当 |
| **2026年3月** | 論文 Physics-Aware Video Instance Removal Benchmark が **CVPR 2026 Workshop VGBE** に採択 |
| **2026年3月** | LLM のワーキングメモリプローブの初版を arXiv に公開。当時の題名は [Beyond Completion: Probing Cumulative State Tracking to Predict LLM Agent Performance](https://arxiv.org/abs/2603.27343)（のちに改訂し WMF-AM に改題） |
| **2026年2月** | [**クオリア構造** 領域会議](https://en.qualia-structure.jp/news/detail/7202)に参加 |
| **2026年2月** | [Journal Club: *The Proliferation of Consciousness Theories: What can we do next?*](https://www.youtube.com/watch?v=QqUq6q1EMXI)（Neural basis of Consciousness & Qualia Structure）に出演 |
| **2025年12月** | *Frontiers in Human Neuroscience* に論文が掲載。[前頭正中線シータ波の漸増が自発的注意シフトの指標になることを示した](https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2025.1708257/full) |
| **2025年4月** | [日本学術振興会 特別研究員 DC2](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-25KJ0641) に採用 |
| **2025年1月** | ハーバード大学医学大学院／MGH での客員研究（Sydney Cash Lab、指導 [Dr. Jing (Jill) Cai](https://scholar.google.co.jp/citations?user=ggUF_nIAAAAJ&hl=ja)）を終えて帰国 |
| **2024年12月** | [第32回博士後期課程学生発表会 ベストプレゼンテーション賞](https://www.is.tohoku.ac.jp/jp/activity/award/detail---id-1555.html)（東北大学大学院情報科学研究科）を受賞 |
| **2024年10月** | **Society for Neuroscience 2024** でポスター発表2件 |
| **2024年7月** | **APCV 2024**（第16回 Asia Pacific Conference on Vision）で2件発表 |
| **2023年8月** | **ECVP 2023**（キプロス、パフォス）で口頭発表。ECVP Student Travel Award を受賞 |

</details>
</div>

## 学生募集

東北大学大学院情報科学研究科の[山田研究室](https://yamada-lab.gr.jp/ja/index.html)で、私と一緒に研究する修士課程・博士課程の学生を募集しています。正式な指導教員は[山田 和範 教授](https://yamada-lab.gr.jp/ja/team.html)で、私は共同で指導にあたり、次のようなテーマで日々の研究を指導します。

- **AI4Cog**（認知科学のための AI）では、計算モデルや言語モデルを使って人間の注意と意思決定を説明し、人間のデータと比べます。
- **Cog4AI**（AI のための認知科学）では、ワーキングメモリのプローブから人間のデータを参照する課題バッテリーまで、確立された認知実験で言語モデルや意思決定モデルを検証します。
- **AI4Brain**（脳科学のための AI）では、信頼性が高く自動化された脳波解析を目指します。前処理やモデルの選択が結果をどう変えるかの測定から、認知脳波解析を実行して検証する LLM エージェントまでを扱い、脳波と視線の同時計測による注意研究も行います。
- **Brain4AI**（AI のための脳科学）では、脳信号（EEG、fMRI）と言語モデルや視覚言語モデルの表現とを対応づけます。

入学するには、研究室の[学生募集](https://yamada-lab.gr.jp/ja/join.html)ページにあるとおり、情報科学研究科の入学試験に出願してください。これらのテーマに興味があれば、**件名に「Prospective student」と書き、次の3点を[メール](mailto:dengzhe.hou.a5@tohoku.ac.jp?subject=Prospective%20student)で送ってください。**

1. **CV**
2. **代表的な論文またはプロジェクト1件（リンク付き）**
3. **研究計画**

## 学歴

<div class="cv-entries" markdown="1">

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>博士（情報科学）</h3>
<span class="cv-entry__date">2023年4月 – 2026年3月</span>
</div>

東北大学大学院情報科学研究科

<details markdown="1">
<summary>博士論文、指導教員、プログラム</summary>

- 博士論文 *Exploring Brain Mechanisms of Self-Initiated Attention Shift: Simultaneous Recording of EEG and Eye Movements*
- 指導教員 [塩入 諭 教授](https://scholar.google.com/citations?user=I9qDcUsAAAAJ&hl=ja)、[坂本 修一 教授](https://scholar.google.com/citations?user=h7ymzUgAAAAJ&hl=ja)、[曾 加蕙 教授](https://scholar.google.com/citations?hl=ja&user=g00AZTcAAAAJ)
- Visual Cognition and Systems Lab、[データ科学国際共同大学院（GP-DS）](https://gp-ds.tohoku.ac.jp/ja/index.html)
- [JST 次世代研究者挑戦的研究プログラム](https://pgd.tohoku.ac.jp/rpc/next_generation.html)

</details>
</section>

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>修士（情報科学）</h3>
<span class="cv-entry__date">2021年4月 – 2023年3月</span>
</div>

東北大学大学院情報科学研究科

<details markdown="1">
<summary>指導教員とプログラム</summary>

- 指導教員 [塩入 諭 教授](https://scholar.google.com/citations?user=I9qDcUsAAAAJ&hl=ja)、[曾 加蕙 教授](https://scholar.google.com/citations?hl=ja&user=g00AZTcAAAAJ)
- Visual Cognition and Systems Lab、[GP-DS](https://gp-ds.tohoku.ac.jp/ja/index.html)（2022年4月から）

</details>
</section>

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>学士（工学）電子情報工学</h3>
<span class="cv-entry__date">2016年9月 – 2020年7月</span>
</div>

同済大学 自動化専攻

<details markdown="1">
<summary>指導教員と成績</summary>

- 指導教員 [趙 霞 准教授](https://see.tongji.edu.cn/info/1388/10495.htm)
- GPA 4.15 / 5.0

</details>
</section>

</div>

## 教育

東北大学大学院情報科学研究科 **担当教員**

<div class="cv-entries" markdown="1">

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>Machine Learning Basics</h3>
<span class="cv-entry__date">2026年4月 – 現在</span>
</div>

東北大学大学院情報科学研究科、[GP-DS](https://gp-ds.tohoku.ac.jp/ja/index.html)。講義資料は [Samy Baladram 准教授](https://www.samybaladram.com/)の教材をもとにしています。

</section>

<section class="cv-entry" markdown="1">
<div class="cv-entry__heading">
<h3>Data Science Training II & Data Science Challenge</h3>
<span class="cv-entry__date">2026年6月 – 2026年7月</span>
</div>

東北大学大学院情報科学研究科

</section>

</div>

<details class="news-archive" markdown="1">
<summary>以前の教育（ティーチング・アシスタント、2022–2025）</summary>

東北大学大学院情報科学研究科 **ティーチング・アシスタント**（2022–2025）

担当教員は[山田 和範 教授](https://yamada-lab.gr.jp/ja/index.html)と [Samy Baladram 准教授](https://www.samybaladram.com/)です。

- **2024年 春学期** Machine Learning Basics、Data Science Programming Basics、Data Engineering、Data Science Training I & II
- **2023年 秋学期** Data Science Basics
- **2022年 春学期** Data Science Training I、Data Science Skill Up Exercise

</details>

## 研究費・フェローシップ・受賞

| **2026–2027** | **[科研費 研究活動スタート支援](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-26K25566/)**（代表、26K25566）「注意テンプレートの表象形式：計算モデル階層・脳波・視線追跡による解明」（260万円） |
| **2026** | [Kaggle](https://www.kaggle.com/monkeydz) **銀メダル**、[ROGII - Wellbore Geology Prediction](https://www.kaggle.com/competitions/rogii-wellbore-geology-prediction)（6125チーム中89位）、[証明書](/images/kaggle-rogii-silver-2026.png) |
| **2026** | 東北大学[総合知インフォマティクス研究センター](https://www.aisogochi.tohoku.ac.jp/) **研究助成（代表）**「脳波基盤モデルにおける非脳源アーティファクト依存性の体系的検証」（40万円） |
| **2026–** | 東北大学 × NTTデータグループ テクノロジーガバナンス共同研究（[TechGov](https://techgov.udac.tohoku.ac.jp/ja/index.html#home)、UDAC）研究員（個人配分100万円、総額4,000万円） |
| **2026** | 東北大学大学院情報科学研究科 Interdisciplinary Research Project Development Support **研究助成（代表）**「認知科学実験パラダイムに基づくAIシステム認知能力評価プラットフォームの開拓」（50万円） |

<details class="news-archive" markdown="1">
<summary>以前の研究費・受賞</summary>

| **2026** | [Kaggle Expert](https://www.kaggle.com/monkeydz)、[CSIRO Image2Biomass Prediction](https://www.kaggle.com/competitions/csiro-biomass) 銅メダル（3805チーム中355位） |
| **2025–2026** | **[日本学術振興会 特別研究員 DC2](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-25KJ0641)**（採用期間終了） |
| **2025** | [Kaggle](https://www.kaggle.com/monkeydz) [Santa 2024: The Perplexity Permutation Puzzle](https://www.kaggle.com/competitions/santa-2024) 銅メダル（1514チーム中148位） |
| **2024–2028** | [科研費 基盤研究(A)](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-24H00700/)「自発的脳機能の神経基盤理解」（代表 塩入 諭 教授） |
| **2024** | 東北大学大学院情報科学研究科 [第32回博士後期課程学生発表会 ベストプレゼンテーション賞](https://www.is.tohoku.ac.jp/jp/activity/award/detail---id-1555.html) |
| **2023** | ECVP Student Travel Award |
| **2023–2025** | [JST 次世代研究者挑戦的研究プログラム](https://pgd.tohoku.ac.jp/rpc/next_generation.html) |
| **2022–2026** | 東北大学 [GP-DS](https://gp-ds.tohoku.ac.jp/ja/index.html) リサーチ・アシスタント |
| **2021–2023** | [公益財団法人亀井記念財団](https://kmfo.or.jp/) 外国人留学生奨学金 |
| **2016** | 同済大学 学部入学奨学金 |

</details>

## 学術活動

- *[Interdisciplinary Information Sciences](https://www.is.tohoku.ac.jp/en/iis/)*（東北大学大学院情報科学研究科）**編集委員**、2026年–現在
- **査読**
  - *npj Science of Learning*
  - *Cognitive Neurodynamics*
  - *Journal of NeuroEngineering and Rehabilitation*
  - *Scientific Reports*

<details class="news-archive" markdown="1">
<summary>その他の査読（4 件）</summary>

- *Discover Neuroscience*
- *Frontiers in Artificial Intelligence*
- European Conference on Machine Learning and Principles and Practice of Knowledge Discovery in Databases (ECML PKDD 2026)
- International Joint Conference on Neural Networks (IJCNN)

</details>

## リンク

- [情報科学国際交流推進室（ILO）](https://www.is.tohoku.ac.jp/introduction/ilo/)
- [データ科学国際共同大学院（GP-DS）](https://gp-ds.tohoku.ac.jp/ja/index.html)
- [山田研究室](https://yamada-lab.gr.jp/ja/index.html)
- [TOHOKU AI GROUP](https://tai.udac.tohoku.ac.jp/ja/index.html)、東北大学の人工知能研究グループ
- [東北大学大学院情報科学研究科（GSIS）](https://www.is.tohoku.ac.jp/jp/)
- [未踏スケールデータアナリティクスセンター（UDAC）](https://udac.tohoku.ac.jp/)、ソーシャルインテグレーション研究部門
- [テクノロジーガバナンス共同研究部門（TechGov）](https://techgov.udac.tohoku.ac.jp/ja/index.html)、東北大学 × NTTデータグループ
