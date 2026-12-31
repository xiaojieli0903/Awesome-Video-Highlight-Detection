<a id="top"></a>
# Awesome Video Highlight Detection [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <img src="assets/milestones.png" width="96%" alt="VHD timeline from 2014 to 2026 across six research themes, including long-video and streaming VHD">
</p>
<p align="center"><sub><a href="assets/milestones.png">Open full-resolution timeline</a>.</sub></p>

This repository maintains a collection of papers and benchmark datasets accompanying our survey:

**Video Highlight Detection: A Survey of Criteria, Paradigms, and Evaluation**

Xiaojie Li<sup>1</sup>, Ye Liu<sup>1</sup>, Wei Liu<sup>2</sup>, Chang Wen Chen<sup>1</sup>  
<sup>1</sup>The Hong Kong Polytechnic University · <sup>2</sup>Harbin Institute of Technology, Shenzhen

## News

- [2026.12] We released the repository.

## Abstract

Video highlight detection (VHD) identifies and ranks high-priority temporal segments in untrimmed videos to support efficient browsing, previewing, and editing. Unlike video moment retrieval, which localizes query-matching intervals, and video summarization, which emphasizes content coverage, VHD estimates relative viewing priority under a target selection criterion. Depending on the application, this criterion reflects domain conventions, aggregate audience interest, individual preferences, or natural language requests. Recent advances have expanded VHD from specialized multimodal networks to vision–language models and multimodal large language models (MLLMs), while efficient pipelines have extended deployment to multi-hour videos and live streams. However, existing surveys on video summarization, temporal grounding, and multimodal video understanding rarely examine how selection criteria govern supervision, modeling paradigms, and evaluation protocols. This paper presents a comprehensive survey of VHD organized around criteria, paradigms, and evaluation. We formalize four VHD settings, clarify their boundaries with related video tasks, and examine how manual annotations, selected clips, behavioral logs, video metadata, pseudo-labels, and self-supervision supply learning targets of varying reliability. Across modeling paradigms, we trace the progression from task-specific multimodal networks to knowledge transfer, training-free scoring, end-to-end MLLM prediction, post-training adaptation, and multi-stage workflows, together with segment filtering, visual token compression, and online streaming scoring for long videos and live streams. Analyzing 19 benchmark datasets, evaluation protocols, single- and cross-benchmark results, and within-study ablations further shows how feature encoders, evaluation metrics, and extra pretraining shift or reverse model rankings across criteria. Finally, we discuss open research challenges in interactive preference modeling, evidence-grounded highlight comparison, long-video context management, and highlight video editing.

## Menu

- [Overview and Taxonomy](#overview-and-taxonomy)
- [Benchmark Datasets](#benchmark-datasets)
    - [Related Tools and Benchmarks](#related-tools-and-benchmarks)
- [Supervision Paradigms](#supervision-paradigms)
    - [Manual Human Supervision](#manual-human-supervision)
    - [Selected-Clip Supervision](#selected-clip-supervision)
    - [Behavioral and Metadata Supervision](#behavioral-and-metadata-supervision)
    - [Pseudo-Label and Self-Supervision](#pseudo-label-and-self-supervision)
- [Task-Specific Highlight Modeling](#task-specific-highlight-modeling)
    - [Input Representations](#input-representations)
    - [Clip Scoring Architectures](#clip-scoring-architectures)
    - [Joint MR–HD Modeling](#joint-mrhd-modeling)
    - [Learning Objectives](#learning-objectives)
    - [Model Generalization](#model-generalization)
- [Foundation-Model Prediction](#foundation-model-prediction)
    - [Knowledge Transfer](#knowledge-transfer)
    - [Training-Free Clip Scoring](#training-free-clip-scoring)
    - [End-to-End MLLM Prediction](#end-to-end-mllm-prediction)
    - [Post-Training Adaptation](#post-training-adaptation)
    - [Complete Highlight Workflows](#complete-highlight-workflows)
- [Long-Video and Streaming VHD](#long-video-and-streaming-vhd)
    - [Segment Filtering and Merging](#segment-filtering-and-merging)
    - [Visual Token Compression](#visual-token-compression)
    - [Online Streaming Scoring](#online-streaming-scoring)
    - [Deployment Requirements](#deployment-requirements)
- [Open Challenges and Future Directions](#open-challenges-and-future-directions)
    - [Interactive Preference Modeling](#interactive-preference-modeling)
    - [Evidence-Grounded Highlight Comparison](#evidence-grounded-highlight-comparison)
    - [Long-Video Context Management](#long-video-context-management)
    - [Highlight Video Editing](#highlight-video-editing)
- [Related Surveys](#related-surveys)
- [Contact](#contact)
- [Citation](#citation)

## Overview and Taxonomy

We organize the literature by highlight selection criteria, supervision signals, and modeling paradigms. Alongside methods evaluated directly on VHD benchmarks, we include work from video summarization, temporal grounding, video question answering, and editing that introduces techniques such as segment filtering, visual token compression, and clip assembly.

| Task Setting | Highlight Criterion | Representative Scenarios |
| :--- | :--- | :--- |
| **Domain-Specific VHD** | Activity- or category-specific conventions | Sports plays, food live streams, full-length movies, game matches |
| **Population-Level VHD** | Aggregate interest across a general audience | Multi-rater importance grades, summary selections, user-shared GIFs, replay curves |
| **Personalized VHD** | Preferences of an individual viewer | Highlight choices conditioned on personal GIF selections or watch histories |
| **Language-Conditioned VHD** | Explicit natural language request | Prioritizing query-relevant candidate moments in untrimmed videos |

A benchmark can score the same clip under several criteria, as in TRINITY. A personalized system can also use both a viewer’s history and a text query.

<details>
<summary><b>Expand the five-dimensional VHD taxonomy</b></summary>
<br>
<p align="center">
  <img src="assets/taxonomy.png" width="78%" alt="VHD taxonomy covering task settings, supervision, task-specific models, foundation models, and long-video and streaming VHD">
</p>
<p align="center"><sub>Taxonomy of VHD research across five dimensions, showing representative benchmarks, models, and training stages (<a href="assets/taxonomy.png">open full-resolution image</a>).</sub></p>
</details>

## Benchmark Datasets

Representative VHD benchmark datasets across task settings. *Len.*: duration, V: visual, A: audio, ASR: speech transcripts. ∅ denotes no explicit condition, *Condition* lists auxiliary context or prompts associated with each benchmark, and *Date* indicates the conference or journal issue month.

| Dataset | Venue | Date | Setting | Collection Size | Len. (min) | Mod. | Condition | Annotation Protocol | Resources |
| :--- | :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| [YouTube Highlights](https://doi.org/10.1007/978-3-319-10590-1_51) | ECCV 2014 | 2014.09 | Domain-Specific | 712 videos | 2.0 | V+A | Activity domain | Raw–edited video pairs for training and human-marked test intervals. | [Code](https://github.com/aliensunmin/DomainSpecificHighlight) |
| [MovieLights](https://doi.org/10.1109/CVPR52729.2023.01812) | CVPR 2023 | 2023.06 | Domain-Specific | 174 films (144 train / 30 test) | 130.9 | V+A | ∅ | Trailer-aligned training scenes and human-labeled test intervals. | [arXiv](https://arxiv.org/abs/2303.14768) · [Project](https://github.com/TencentYoutuResearch/HighlightDetection-CLC) |
| [LiveFood](https://doi.org/10.1609/aaai.v38i9.28880) | AAAI 2024 | 2024.02 | Domain-Specific | 5,189 videos | 2.3 | V | Food subdomain | Human-marked intervals in four food subdomains introduced in stages. | [arXiv](https://arxiv.org/abs/2209.05166) · [Repo](https://github.com/ForeverPs/IncrementalVHD_GPE) |
| [SoccerHigh](https://doi.org/10.1145/3728423.3759410) | ACM MMSports 2025 | 2025.10 | Domain-Specific | 237 soccer matches | - | V | ∅ | Shot-level highlight labels aligned with official match recaps. | [arXiv](https://arxiv.org/abs/2509.01439) · [Project](https://ipcv.github.io/SoccerHigh/) |
| [TVHighlights](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_TVHighlights_LLM-Guided_Human-Free_Collaborative_Training_for_Video_Highlight_Detection_in_CVPR_2026_paper.pdf) | CVPR 2026 | 2026.06 | Domain-Specific | 1,721 short videos | 1.1 | V+A | ∅ | Frequently reused training clips and majority votes on 2-s test clips. | - |
| [SVHighlights](https://doi.org/10.1145/3770855.3817564) | KDD 2026 | 2026.08 | Domain-Specific | 320 sports broadcasts | 120.0 | V+A+ASR | ∅ | Binary labels on 2-s clips aligned with official recaps. | [arXiv](https://arxiv.org/abs/2606.06926) · [Code](https://github.com/leedongkyu2019/SVHighlights) · [Project](https://leedongkyu2019.github.io/SVHighlights/) |
| [LOGA](https://doi.org/10.1016/j.inffus.2026.104837) | Inf. Fusion 2027 | 2027.03 | Domain-Specific | 4,200 game videos | ~13.0 | V+A | ∅ | Multiple highlight intervals per video at 1-s boundary resolution. | - |
| [SumMe](https://doi.org/10.1007/978-3-319-10584-0_33) | ECCV 2014 | 2014.09 | Population-Level | 25 videos | 2.7 | V | ∅ | Human-selected summaries with a 5%–15% duration budget. | - |
| [TVSum](https://openaccess.thecvf.com/content_cvpr_2015/papers/Song_TVSum_Summarizing_Web_2015_CVPR_paper.pdf) | CVPR 2015 | 2015.06 | Population-Level | 50 videos | 4.2 | V+A | Video title | Scores of 1–5 from 20 raters on muted 2-s clips. | [Code](https://github.com/yalesong/tvsum) |
| [First-Person Sports](https://openaccess.thecvf.com/content_cvpr_2016/papers/Yao_Highlight_Detection_With_CVPR_2016_paper.pdf) | CVPR 2016 | 2016.06 | Population-Level | ~600 egocentric videos | ~10.0 | V | ∅ | Three-rater importance grades on 5-s egocentric clips. | - |
| [Video2GIF](https://doi.org/10.1109/cvpr.2016.114) | CVPR 2016 | 2016.06 | Population-Level | 84,754 source videos | 5.2 | V | ∅ | User-created GIF intervals aligned with source videos. | [arXiv](https://arxiv.org/abs/1605.04850) · [Data](https://github.com/gyglim/video2gif_dataset) |
| [Mr. HiSum](https://proceedings.neurips.cc/paper_files/paper/2023/file/7f880e3a325b06e3601af1384a653038-Paper-Datasets_and_Benchmarks.pdf) | NeurIPS 2023 | 2023.12 | Population-Level | 31,892 videos | 3.4 | V | ∅ | Audience replay scores in 100 equal-duration bins. | [Code](https://github.com/MRHiSum/MR.HiSum) |
| [Rhapsody](https://openreview.net/forum?id=oKdVFxngy1) | COLM 2025 | 2025.10 | Population-Level | 13,364 podcast videos | 27.2 | A+ASR | Video title | Binary labels from replay peaks. | [arXiv](https://arxiv.org/abs/2505.19429) · [Code](https://github.com/younghanstark/rhapsody) |
| [MoSu](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c609304322aa5ae1cbb40a9097aec9e6-Abstract-Conference.html) | ICLR 2026 | 2026.04 | Population-Level | 52,678 videos | 4.5 | V+A+ASR | ∅ | Continuous highlight scores from YouTube replay statistics. | [arXiv](https://arxiv.org/abs/2603.01169) · [Code](https://github.com/smkim37/TripleSumm) |
| [PHD-GIFs](https://doi.org/10.1145/3240508.3240599) | ACM MM 2018 | 2018.10 | Personalized | 119,938 videos | - | V | User history | GIF intervals selected by each user. | [arXiv](https://arxiv.org/abs/1804.06604) · [Data](https://github.com/gyglim/personalized-highlights-dataset) |
| [HIPPO-Video](https://arxiv.org/abs/2507.16873) | COLM 2025 | 2025.10 | Personalized | 2,040 simulated, 40 real histories | 13.9 | V+ASR | User history | LLM-simulated histories and clip ratings (HIPPO-Video), real histories and human ratings (HIPPO-Video+). | [Dataset](https://huggingface.co/datasets/jeongeunnn/HIPPO-video) · [Simulator Code](https://github.com/jeongeunnn-e/HIPPO-Video) |
| [QVHighlights](https://proceedings.neurips.cc/paper_files/paper/2021/hash/62e0973455fd26eb03e91d5741a4a3bb-Abstract.html) | NeurIPS 2021 | 2021.12 | Language-Conditioned | 10,148 segments (10,310 queries) | 2.5 | V+A+ASR | Text query | Query-relevant intervals and 0–4 saliency grades from 3 raters per relevant 2-s clip. | [arXiv](https://arxiv.org/abs/2107.09609) · [Code](https://github.com/jayleicn/moment_detr) |
| [QB-Highlights](https://neurips.cc/virtual/2026/loc/sydney/poster/154472) | NeurIPS 2026 | 2026.12 | Language-Conditioned | 50,000 videos | ~1.3 | V | Text query | MLLM-assisted training labels and human quality ratings on 2-s test clips. | [Code & Annotations](https://github.com/gclonghorn/QB-Highlights) |
| [TRINITY](https://link.springer.com/chapter/10.1007/978-3-032-37038-9_28) | ECCV 2026 | 2026.09 | Multi-Criteria | 59,642 video–criterion pairs | - | V | ∅ | Replay, facial expression, and scenery labels (all three for 78 videos). | [arXiv](https://arxiv.org/abs/2608.29577) · [Code](https://github.com/vanilladucky/TRINITY) · [Data](https://huggingface.co/datasets/vanilladucky/TRINITY) |

### Related Tools and Benchmarks

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **TimeLens** — [TimeLens: Rethinking Video Temporal Grounding with Multimodal LLMs](https://arxiv.org/abs/2512.14698) | CVPR 2026 | [Code](https://github.com/TencentARC/TimeLens) |
| **Moment of Untruth** — [Moment of Untruth: Dealing with Negative Queries in Video Moment Retrieval](https://arxiv.org/abs/2502.08544) | WACV 2025 | [Code](https://github.com/keflanagan/MomentofUntruth) |
| **E.T. Bench** — [E.T. Bench: Towards Open-Ended Event-Level Video-Language Understanding](https://arxiv.org/abs/2409.18111) | NeurIPS 2024 | [Code](https://github.com/PolyU-ChenLab/ETBench) |
| **Lighthouse** — [Lighthouse: A User-Friendly Library for Reproducible Video Moment Retrieval and Highlight Detection](https://aclanthology.org/2024.emnlp-demo.6/) | EMNLP 2024 Demo | [Code](https://github.com/line/lighthouse) |

---

## Supervision Paradigms

### Manual Human Supervision

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **SummDiff** — [SummDiff: Generative modeling of video summarization with diffusion](https://openaccess.thecvf.com/content/ICCV2025/html/Kim_SummDiff_Generative_Modeling_of_Video_Summarization_with_Diffusion_ICCV_2025_paper.html) | ICCV 2025 | [Code](https://github.com/Kwanseok-K/SummDiff) |
| **Moment-DETR** — [QVHighlights: Detecting Moments and Highlights in Videos via Natural Language Queries](https://proceedings.neurips.cc/paper_files/paper/2021/hash/62e0973455fd26eb03e91d5741a4a3bb-Abstract.html) | NeurIPS 2021 | [Code](https://github.com/jayleicn/moment_detr) |
| **Pairwise Deep Ranking (First-Person Sports)** — [Highlight Detection with Pairwise Deep Ranking for First-Person Video Summarization](https://openaccess.thecvf.com/content_cvpr_2016/papers/Yao_Highlight_Detection_With_CVPR_2016_paper.pdf) | CVPR 2016 | - |
| **TVSum** — [TVSum: Summarizing Web Videos Using Titles](https://openaccess.thecvf.com/content_cvpr_2015/papers/Song_TVSum_Summarizing_Web_2015_CVPR_paper.pdf) | CVPR 2015 | [Code](https://github.com/yalesong/tvsum) |
| **SumMe** — [Creating Summaries from User Videos](https://doi.org/10.1007/978-3-319-10584-0_33) | ECCV 2014 | - |

### Selected-Clip Supervision

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **LTV-HD** — [TVHighlights: LLM-Guided Human-Free Collaborative Training for Video Highlight Detection in Movies and TV Dramas](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_TVHighlights_LLM-Guided_Human-Free_Collaborative_Training_for_Video_Highlight_Detection_in_CVPR_2026_paper.pdf) | CVPR 2026 | - |
| **TF-SELECTOR** — [SVHighlights: Towards Extremely Long Sport Video Highlight Detection](https://doi.org/10.1145/3770855.3817564) | KDD 2026 | [Code](https://github.com/leedongkyu2019/SVHighlights) · [Project](https://leedongkyu2019.github.io/SVHighlights/) |
| **SoccerHigh** — [SoccerHigh: A Benchmark Dataset for Automatic Soccer Video Summarization](https://doi.org/10.1145/3728423.3759410) | ACM MMSports 2025 | [Project](https://ipcv.github.io/SoccerHigh/) |
| **MovieLights / CLC** — [Collaborative Noisy Label Cleaner: Learning Scene-aware Trailers for Multi-modal Highlight Detection in Movies](https://doi.org/10.1109/CVPR52729.2023.01812) | CVPR 2023 | [Project](https://github.com/TencentYoutuResearch/HighlightDetection-CLC) |
| **CCANet (Trailer Moments)** — [Learning Trailer Moments in Full-Length Movies with Co-Contrastive Attention](https://doi.org/10.1007/978-3-030-58523-5_18) | ECCV 2020 | - |
| **PHD-GIFs** — [PHD-GIFs: Personalized Highlight Detection for Automatic GIF Creation](https://doi.org/10.1145/3240508.3240599) | ACM MM 2018 | [Data](https://github.com/gyglim/personalized-highlights-dataset) |
| **Video2GIF** — [Video2GIF: Automatic Generation of Animated GIFs from Video](https://doi.org/10.1109/cvpr.2016.114) | CVPR 2016 | [Data](https://github.com/gyglim/video2gif_dataset) |
| **RRAE** — [Unsupervised Extraction of Video Highlights via Robust Recurrent Auto-Encoders](https://doi.org/10.1109/ICCV.2015.526) | ICCV 2015 | - |
| **YouTube Highlights** — [Ranking Domain-Specific Highlights by Analyzing Edited Videos](https://doi.org/10.1007/978-3-319-10590-1_51) | ECCV 2014 | [Code](https://github.com/aliensunmin/DomainSpecificHighlight) |

### Behavioral and Metadata Supervision

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **MoSu** — [TripleSumm: Adaptive Triple-Modality Fusion for Video Summarization](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c609304322aa5ae1cbb40a9097aec9e6-Abstract-Conference.html) | ICLR 2026 | [Code](https://github.com/smkim37/TripleSumm) |
| **Rhapsody** — [Rhapsody: A Dataset for Highlight Detection in Podcasts](https://openreview.net/forum?id=oKdVFxngy1) | COLM 2025 | [Code](https://github.com/younghanstark/rhapsody) |
| **CCM** — [Weakly-Supervised Video Highlight Detection by Characteristic and Commonality Modeling](https://doi.org/10.1109/ICASSP49660.2025.10888111) | ICASSP 2025 | - |
| **KuaiHL** — [A Multimodal Transformer for Live Streaming Highlight Prediction](https://doi.org/10.1109/ICME57554.2024.10687664) | IEEE ICME 2024 | - |
| **Mr. HiSum** — [Mr. HiSum: A Large-scale Dataset for Video Highlight Detection and Summarization](https://proceedings.neurips.cc/paper_files/paper/2023/file/7f880e3a325b06e3601af1384a653038-Paper-Datasets_and_Benchmarks.pdf) | NeurIPS 2023 | [Code](https://github.com/MRHiSum/MR.HiSum) |
| **TCG** — [Temporal Cue Guided Video Highlight Detection with Low-Rank Audio-Visual Fusion](https://openaccess.thecvf.com/content/ICCV2021/papers/Ye_Temporal_Cue_Guided_Video_Highlight_Detection_With_Low-Rank_Audio-Visual_Fusion_ICCV_2021_paper.pdf) | ICCV 2021 | - |
| **MINI-Net** — [MINI-Net: Multiple Instance Ranking Network for Video Highlight Detection](https://doi.org/10.1007/978-3-030-58601-0_21) | ECCV 2020 | - |
| **LIM-S** — [Less Is More: Learning Highlight Detection From Video Duration](https://doi.org/10.1109/CVPR.2019.00135) | CVPR 2019 | - |

### Pseudo-Label and Self-Supervision

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **TRINITY** — [TRINITY: A Multi-perspective Benchmark for Personal-Style Video Highlight Detection](https://link.springer.com/chapter/10.1007/978-3-032-37038-9_28) | ECCV 2026 | [Code](https://github.com/vanilladucky/TRINITY) · [Data](https://huggingface.co/datasets/vanilladucky/TRINITY) |
| **LTV-HD** — [TVHighlights: LLM-Guided Human-Free Collaborative Training for Video Highlight Detection in Movies and TV Dramas](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_TVHighlights_LLM-Guided_Human-Free_Collaborative_Training_for_Video_Highlight_Detection_in_CVPR_2026_paper.pdf) | CVPR 2026 | - |
| **SG-DETR** — [Saliency-Guided DETR for Moment Retrieval and Highlight Detection](https://doi.org/10.1109/WACV61042.2026.00095) | WACV 2026 | [Code](https://github.com/ai-forever/sg-detr) · [Project](https://gracikk-ds.github.io/sg-detr/) |
| **HiPHer** — [HIPPO-Video: Simulating Watch Histories with Large Language Models for History-Driven Video Highlighting](https://arxiv.org/abs/2507.16873) | COLM 2025 | [Dataset](https://huggingface.co/datasets/jeongeunnn/HIPPO-video) · [Simulator Code](https://github.com/jeongeunnn-e/HIPPO-Video) |
| **UAVR** — [Unsupervised Video Highlight Detection by Learning from Audio and Visual Recurrence](https://doi.org/10.1109/wacv61041.2025.00843) | WACV 2025 | - |
| **VideoLights** — [VideoLights: Feature Refinement and Cross-Task Alignment Transformer for Joint Video Highlight Detection and Moment Retrieval](https://arxiv.org/abs/2412.01558) | arXiv 2024 | [Code](https://github.com/dpaul06/VideoLights) |
| **RASL** — [Unsupervised Modality-Transferable Video Highlight Detection With Representation Activation Sequence Learning](https://doi.org/10.1109/TIP.2024.3372469) | IEEE TIP 2024 | - |
| **UniVTG** — [UniVTG: Towards Unified Video-Language Temporal Grounding](https://doi.org/10.1109/iccv51070.2023.00262) | ICCV 2023 | [Code](https://github.com/showlab/UniVTG) |
| **CHD** — [Contrastive Learning for Unsupervised Video Highlight Detection](https://openaccess.thecvf.com/content/CVPR2022/papers/Badamdorj_Contrastive_Learning_for_Unsupervised_Video_Highlight_Detection_CVPR_2022_paper.pdf) | CVPR 2022 | - |

[↑ Back to Top](#top)

## Task-Specific Highlight Modeling

### Input Representations

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| [Audio for Sports Highlight Detection: A Comparative Empirical Study](https://doi.org/10.1145/3841455.3841533) | ACM MMSports 2026 | - |
| **SCVTG** — [SuperClip Pyramid for Video Temporal Grounding](https://arxiv.org/abs/2610.26925) | arXiv 2026 | - |
| **DAViHD** — [Sounding Highlights: Dual-Pathway Audio Encoders for Audio-Visual Video Highlight Detection](https://doi.org/10.1109/ICASSP55912.2026.11463975) | ICASSP 2026 | [Code](https://github.com/seohyj/sounding-hd) · [Project](https://seohyj.github.io/soundhd.github.io/) |
| **CoSTL** — [CoSTL: Comprehensive Spatial-Temporal Representation Learning for Moment Retrieval and Highlight Detection](https://arxiv.org/abs/2606.01149) | arXiv 2026 | - |
| **MS-DETR** — [MS-DETR: Towards Effective Video Moment Retrieval and Highlight Detection by Joint Motion-Semantic Learning](https://doi.org/10.1145/3746027.3755484) | ACM MM 2025 | - |
| **CO-AV** — [Probing Visual-Audio Representation for Video Highlight Detection via Hard-Pairs Guided Contrastive Learning](https://pdf-files.bmvc2022.org/0709.pdf) | BMVC 2022 | - |
| **PLD-VHD** — [Learning Pixel-Level Distinctions for Video Highlight Detection](https://doi.org/10.1109/CVPR52688.2022.00308) | CVPR 2022 | - |
| **Joint-VA** — [Joint Visual and Audio Learning for Video Highlight Detection](https://openaccess.thecvf.com/content/ICCV2021/papers/Badamdorj_Joint_Visual_and_Audio_Learning_for_Video_Highlight_Detection_ICCV_2021_paper.pdf) | ICCV 2021 | - |
| **High-Five (H5)** — [Automatic Curation of Sports Highlights Using Multimodal Excitement Features](https://doi.org/10.1109/TMM.2018.2876046) | IEEE TMM 2019 | - |

### Clip Scoring Architectures

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **HiLoc** — [LOGA: A multimodal benchmark and audio-visual fusion baseline for long-form mobile game highlight localization](https://doi.org/10.1016/j.inffus.2026.104837) | Inf. Fusion 2027 | - |
| **TripleSumm** — [TripleSumm: Adaptive Triple-Modality Fusion for Video Summarization](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c609304322aa5ae1cbb40a9097aec9e6-Abstract-Conference.html) | ICLR 2026 | [Code](https://github.com/smkim37/TripleSumm) |
| **SE-DETR(+)** — [SE-DETR: Explicit Semantic Exploration for Generalizability and Distinguishability in Video Temporal Grounding](https://doi.org/10.1007/978-3-032-37324-3_9) | ECCV 2026 | - |
| **SpikeMba** — [SpikeMba: Multi-Modal Spiking Saliency Mamba for TVG](https://doi.org/10.1360/SSI-2026-0170) | Scientia Sinica Informationis 2026 | - |
| **MomentMamba** — [MomentMamba: Efficient collaborative state space modeling for joint video moment retrieval and highlight detection](https://doi.org/10.1016/j.bdr.2026.100621) | Big Data Research 2026 | - |
| **CVA** — [CVA: Context-aware video-text alignment for video temporal grounding](https://openaccess.thecvf.com/content/CVPR2026/html/Moon_CVA_Context-aware_Video-text_Alignment_for_Video_Temporal_Grounding_CVPR_2026_paper.html) | CVPR 2026 | [Project](https://byeol3325.github.io/projects/CVA/) |
| **VABooster** — [Learning Visual-Audio Dissonance for Moment Retrieval and Highlight Detection](https://doi.org/10.1109/TMM.2026.3685800) | IEEE TMM 2026 | [Code](https://github.com/EdenGabriel/VABooster) |
| **CG-DETR** — [Correlation-guided calibration of query dependency for video temporal grounding](https://doi.org/10.1016/j.patcog.2025.112984) | Pattern Recognition 2026 | [Code](https://github.com/wjun0830/CGDETR) |
| **Keyword-DETR** — [Watch Video, Catch Keyword: Context-aware Keyword Attention for Moment Retrieval and Highlight Detection](https://doi.org/10.1609/aaai.v39i7.32804) | AAAI 2025 | [Repo](https://github.com/VisualAIKHU/Keyword-DETR) |
| **MCT-VHD** — [MCT-VHD: Multi-modal contrastive transformer for video highlight detection](https://doi.org/10.1016/j.jvcir.2024.104162) | JVCIR 2024 | - |
| **A2Summ** — [Align and Attend: Multimodal Summarization with Dual Contrastive Losses](https://openaccess.thecvf.com/content/CVPR2023/papers/He_Align_and_Attend_Multimodal_Summarization_With_Dual_Contrastive_Losses_CVPR_2023_paper.pdf) | CVPR 2023 | [Code](https://github.com/boheumd/A2Summ) |
| **QD-DETR** — [Query-Dependent Video Representation for Moment Retrieval and Highlight Detection](https://doi.org/10.1109/cvpr52729.2023.02205) | CVPR 2023 | [Code](https://github.com/wjun0830/QD-DETR) |
| **PAC-Net** — [PAC-Net: Highlight Your Video via History Preference Modeling](https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136940602.pdf) | ECCV 2022 | - |
| **MHA+Fusion** — [Show Me What I Like: Detecting User-Specific Video Highlights Using Content-Based Multi-Head Attention](https://doi.org/10.1145/3503161.3547843) | ACM MM 2022 | - |
| **TCG** — [Temporal Cue Guided Video Highlight Detection with Low-Rank Audio-Visual Fusion](https://openaccess.thecvf.com/content/ICCV2021/papers/Ye_Temporal_Cue_Guided_Video_Highlight_Detection_With_Low-Rank_Audio-Visual_Fusion_ICCV_2021_paper.pdf) | ICCV 2021 | - |
| **PR-Net** — [PR-Net: Preference Reasoning for Personalized Video Highlight Detection](https://doi.org/10.1109/iccv48922.2021.00788) | ICCV 2021 | - |
| **SL-Module (DL-VHD)** — [Cross-category Video Highlight Detection via Set-based Learning](https://doi.org/10.1109/iccv48922.2021.00787) | ICCV 2021 | [Code](https://github.com/ChrisAllenMing/Cross_Category_Video_Highlight) |
| **Adaptive-H-FCSN** — [Adaptive Video Highlight Detection by Learning from User History](https://doi.org/10.1007/978-3-030-58589-1_16) | ECCV 2020 | - |
| **RRAE** — [Unsupervised Extraction of Video Highlights via Robust Recurrent Auto-Encoders](https://doi.org/10.1109/ICCV.2015.526) | ICCV 2015 | - |

### Joint MR–HD Modeling

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **EviDETR** — [EviDETR: Preserving Query-Relevant Temporal Evidence for Moment Retrieval and Highlight Detection](https://arxiv.org/abs/2609.30724) | arXiv 2026 | - |
| **DE²TR** — [DE²TR: Dual Evidence Detection Transformer for Video Temporal Grounding](https://eccv.ecva.net/virtual/2026/poster/5412) | ECCV 2026 | [Project](https://ivanz106.github.io/DE2TR-page/) |
| **ConfDiff** — [ConfDiff: Confidence-guided representation diffusion for video moment retrieval](https://openaccess.thecvf.com/content/CVPR2026F/html/Zhao_ConfDiff_Confidence-Guided_Representation_Diffusion_for_Video_Moment_Retrieval_CVPRF_2026_paper.html) | CVPR Findings 2026 | - |
| **MS-DETR** — [MS-DETR: Towards Effective Video Moment Retrieval and Highlight Detection by Joint Motion-Semantic Learning](https://doi.org/10.1145/3746027.3755484) | ACM MM 2025 | - |
| **MQVTG** — [Moment quantization for video temporal grounding](https://openaccess.thecvf.com/content/ICCV2025/papers/Sun_Moment_Quantization_for_Video_Temporal_Grounding_ICCV_2025_paper.pdf) | ICCV 2025 | - |
| **UVCOM** — [Bridging the Gap: A Unified Video Comprehension Framework for Moment Retrieval and Highlight Detection](https://doi.org/10.1109/cvpr52733.2024.01770) | CVPR 2024 | [Code](https://github.com/EasonXiao-888/UVCOM) |
| **TaskWeave** — [Task-Driven Exploration: Decoupling and Inter-Task Feedback for Joint Moment Retrieval and Highlight Detection](https://doi.org/10.1109/cvpr52733.2024.01733) | CVPR 2024 | [Code](https://github.com/EdenGabriel/TaskWeave) |
| **MH-DETR** — [MH-DETR: Video Moment and Highlight Detection with Cross-modal Transformer](https://doi.org/10.1109/IJCNN60899.2024.10650814) | IJCNN 2024 | [Code](https://github.com/YoucanBaby/MH-DETR) |
| **TR-DETR** — [TR-DETR: Task-Reciprocal Transformer for Joint Moment Retrieval and Highlight Detection](https://doi.org/10.1609/aaai.v38i5.28304) | AAAI 2024 | [Code](https://github.com/mingyao1120/TR-DETR) |
| **MomentDiff** — [MomentDiff: Generative Video Moment Retrieval from Random to Real](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d01bda31bbcd780774ff15b534e03c40-Abstract-Conference.html) | NeurIPS 2023 | [Code](https://github.com/IMCCretrieval/MomentDiff) |
| **EaTR** — [Knowing Where to Focus: Event-aware Transformer for Video Grounding](https://doi.org/10.1109/ICCV51070.2023.01273) | ICCV 2023 | [Code](https://github.com/jinhyunj/EaTR) |
| **UMT** — [UMT: Unified Multi-modal Transformers for Joint Video Moment Retrieval and Highlight Detection](https://doi.org/10.1109/cvpr52688.2022.00305) | CVPR 2022 | [Code](https://github.com/TencentARC/UMT) |
| **Moment-DETR** — [QVHighlights: Detecting Moments and Highlights in Videos via Natural Language Queries](https://proceedings.neurips.cc/paper_files/paper/2021/hash/62e0973455fd26eb03e91d5741a4a3bb-Abstract.html) | NeurIPS 2021 | [Code](https://github.com/jayleicn/moment_detr) |

### Learning Objectives

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **SGWIB** — [SGWIB: Sliced Gromov–Wasserstein information bottleneck for Video Highlight Detection](https://arxiv.org/abs/2609.13966) | arXiv 2026 | - |
| **SummDiff** — [SummDiff: Generative modeling of video summarization with diffusion](https://openaccess.thecvf.com/content/ICCV2025/html/Kim_SummDiff_Generative_Modeling_of_Video_Summarization_with_Diffusion_ICCV_2025_paper.html) | ICCV 2025 | [Code](https://github.com/Kwanseok-K/SummDiff) |
| **SL-Module (DL-VHD)** — [Cross-category Video Highlight Detection via Set-based Learning](https://doi.org/10.1109/iccv48922.2021.00787) | ICCV 2021 | [Code](https://github.com/ChrisAllenMing/Cross_Category_Video_Highlight) |
| **MINI-Net** — [MINI-Net: Multiple Instance Ranking Network for Video Highlight Detection](https://doi.org/10.1007/978-3-030-58601-0_21) | ECCV 2020 | - |
| **Pairwise Deep Ranking (First-Person Sports)** — [Highlight Detection with Pairwise Deep Ranking for First-Person Video Summarization](https://openaccess.thecvf.com/content_cvpr_2016/papers/Yao_Highlight_Detection_With_CVPR_2016_paper.pdf) | CVPR 2016 | - |
| **Video2GIF** — [Video2GIF: Automatic Generation of Animated GIFs from Video](https://doi.org/10.1109/cvpr.2016.114) | CVPR 2016 | [Data](https://github.com/gyglim/video2gif_dataset) |

### Model Generalization

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **TSMD** — [TSMD: Temporal-Stream Modality Dropout for Robust Video Highlight Detection](https://arxiv.org/abs/2609.39051) | arXiv 2026 | [Code](https://github.com/boyuan-ch/TSMD) |
| **Highlight-TTA** — [Test-Time Adaptation for Video Highlight Detection Using Meta-Auxiliary Learning and Cross-Modality Hallucinations](https://openaccess.thecvf.com/content/WACV2026/papers/Islam_Test-Time_Adaptation_for_Video_Highlight_Detection_Using_Meta-Auxiliary_Learning_and_WACV_2026_paper.pdf) | WACV 2026 | - |
| **GPE** — [Exploring Domain Incremental Video Highlights Detection with the LiveFood Benchmark](https://doi.org/10.1609/aaai.v38i9.28880) | AAAI 2024 | [Repo](https://github.com/ForeverPs/IncrementalVHD_GPE) |
| **FDMA** — [Cross-Category Highlight Detection via Feature Decomposition and Modality Alignment](https://doi.org/10.1609/aaai.v37i3.25462) | AAAI 2023 | - |
| **SL-Module (DL-VHD)** — [Cross-category Video Highlight Detection via Set-based Learning](https://doi.org/10.1109/iccv48922.2021.00787) | ICCV 2021 | [Code](https://github.com/ChrisAllenMing/Cross_Category_Video_Highlight) |

[↑ Back to Top](#top)

## Foundation-Model Prediction

### Knowledge Transfer

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **TRINITY** — [TRINITY: A Multi-perspective Benchmark for Personal-Style Video Highlight Detection](https://link.springer.com/chapter/10.1007/978-3-032-37038-9_28) | ECCV 2026 | [Code](https://github.com/vanilladucky/TRINITY) · [Data](https://huggingface.co/datasets/vanilladucky/TRINITY) |
| **CoSTL** — [CoSTL: Comprehensive Spatial-Temporal Representation Learning for Moment Retrieval and Highlight Detection](https://arxiv.org/abs/2606.01149) | arXiv 2026 | - |
| **SG-DETR** — [Saliency-Guided DETR for Moment Retrieval and Highlight Detection](https://doi.org/10.1109/WACV61042.2026.00095) | WACV 2026 | [Code](https://github.com/ai-forever/sg-detr) · [Project](https://gracikk-ds.github.io/sg-detr/) |
| **ActPrompt** — [ActPrompt: In-Domain Feature Adaptation via Action Cues for Video Temporal Grounding](https://doi.org/10.1109/TIP.2026.3671609) | IEEE TIP 2026 | - |
| **SRF** — [See, Rank, and Filter: Important Word-Aware Clip Filtering via Scene Understanding for Moment Retrieval and Highlight Detection](https://doi.org/10.1609/aaai.v40i8.37516) | AAAI 2026 | [Code](https://github.com/VisualAIKHU/SRF) |
| **DualGround** — [Empower Words: DualGround for Structured Phrase and Sentence-Level Temporal Grounding](https://doi.org/10.52202/085713-3094) | NeurIPS 2025 | - |
| **HiPHer** — [HIPPO-Video: Simulating Watch Histories with Large Language Models for History-Driven Video Highlighting](https://arxiv.org/abs/2507.16873) | COLM 2025 | [Dataset](https://huggingface.co/datasets/jeongeunnn/HIPPO-video) · [Simulator Code](https://github.com/jeongeunnn-e/HIPPO-Video) |
| **SDST** — [Sparse-Dense Side-Tuner for Efficient Video Temporal Grounding](https://doi.org/10.1109/iccv51701.2025.01998) | ICCV 2025 | [Code](https://github.com/davidpujol/SDST) |
| **FlashVTG** — [FlashVTG: Feature Layering and Adaptive Score Handling Network for Video Temporal Grounding](https://doi.org/10.1109/wacv61041.2025.00894) | WACV 2025 | [Code](https://github.com/Zhuo-Cao/FlashVTG) |
| **VideoLights** — [VideoLights: Feature Refinement and Cross-Task Alignment Transformer for Joint Video Highlight Detection and Moment Retrieval](https://arxiv.org/abs/2412.01558) | arXiv 2024 | [Code](https://github.com/dpaul06/VideoLights) |
| **LLMEPET** — [Prior Knowledge Integration via LLM Encoding and Pseudo Event Regulation for Video Moment Retrieval](https://doi.org/10.1145/3664647.3681115) | ACM MM 2024 | [Code](https://github.com/fletcherjiang/LLMEPET) |
| **R²-Tuning** — [R²-Tuning: Efficient Image-to-Video Transfer Learning for Video Temporal Grounding](https://doi.org/10.1007/978-3-031-72940-9_24) | ECCV 2024 | [Code](https://github.com/yeliudev/R2-Tuning) |
| **HL-CLIP** — [Unleash the Potential of CLIP for Video Highlight Detection](https://arxiv.org/abs/2404.01745) | CVPRW 2024 | - |
| **UniVTG** — [UniVTG: Towards Unified Video-Language Temporal Grounding](https://doi.org/10.1109/iccv51070.2023.00262) | ICCV 2023 | [Code](https://github.com/showlab/UniVTG) |

### Training-Free Clip Scoring

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **ZS-VHD** — [Zero-shot video highlight detection based on text descriptions and synthetic images](https://arxiv.org/abs/2609.14790) | arXiv 2026 | - |
| **TF-SELECTOR** — [SVHighlights: Towards Extremely Long Sport Video Highlight Detection](https://doi.org/10.1145/3770855.3817564) | KDD 2026 | [Code](https://github.com/leedongkyu2019/SVHighlights) · [Project](https://leedongkyu2019.github.io/SVHighlights/) |
| **REZE** — [REZE: Recognition-Based Zero-Shot Extraction for Video Temporal Grounding](https://arxiv.org/abs/2608.04480) | arXiv 2026 | - |
| **CLIP** — [Learning Transferable Visual Models From Natural Language Supervision](https://proceedings.mlr.press/v139/radford21a.html) | ICML 2021 | [Code](https://github.com/openai/CLIP) |

### End-to-End MLLM Prediction

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **GroundVTS** — [GroundVTS: Visual token sampling in multimodal large language models for video temporal grounding](https://openaccess.thecvf.com/content/CVPR2026/html/Fan_GroundVTS_Visual_Token_Sampling_in_Multimodal_Large_Language_Models_for_CVPR_2026_paper.html) | CVPR 2026 | [Code](https://github.com/Florence365/GroundVTS) |
| **MeCo** — [Measure Twice, Cut Once: A Semantic-Oriented Approach to Video Temporal Localization with Video LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cc00f5428c68244edde498d94b7a7ccb-Abstract-Conference.html) | ICLR 2026 | [Code](https://github.com/pangzss/MeCo) |
| **VideoExpert** — [VideoExpert: Augmented LLM for Temporal-Sensitive Video Understanding](https://doi.org/10.1109/TCSVT.2026.3653742) | IEEE TCSVT 2026 | [Code](https://github.com/coffeecolamind/VideoExpert) |
| **TemporalVLM** — [TemporalVLM: Video LLMs for Temporal Reasoning in Long Videos](https://aclanthology.org/2026.findings-acl.70/) | ACL Findings 2026 | - |
| **MMDuet** — [VideoLLM Knows When to Speak: Enhancing Time-Sensitive Video Comprehension with Video-Text Duet Interaction Format](https://aclanthology.org/2025.findings-emnlp.336/) | EMNLP Findings 2025 | [Code](https://github.com/yellow-binary-tree/MMDuet) |
| **Time-IC** — [Time-IC: Empowering MLLM with Interleaved Context for Temporal-Sensitive Video Understanding](https://doi.org/10.1145/3743093.3771066) | ACM MM Asia 2025 | - |
| **TimeExpert** — [TimeExpert: An expert-guided video LLM for video temporal grounding](https://openaccess.thecvf.com/content/ICCV2025/html/Yang_TimeExpert_An_Expert-Guided_Video_LLM_for_Video_Temporal_Grounding_ICCV_2025_paper.html) | ICCV 2025 | - |
| **NumPro** — [Number It: Temporal Grounding Videos like Flipping Manga](https://openaccess.thecvf.com/content/CVPR2025/papers/Wu_Number_it_Temporal_Grounding_Videos_like_Flipping_Manga_CVPR_2025_paper.pdf) | CVPR 2025 | [Code](https://github.com/yongliang-wu/NumPro) |
| **VTG-LLM** — [VTG-LLM: Integrating Timestamp Knowledge into Video LLMs for Enhanced Video Temporal Grounding](https://doi.org/10.1609/aaai.v39i3.32341) | AAAI 2025 | [Code](https://github.com/gyxxyg/VTG-LLM) |
| **TRACE** — [TRACE: Temporal Grounding Video LLM via Causal Event Modeling](https://proceedings.iclr.cc/paper_files/paper/2025/hash/df027cf11469e746ef94d583f9f5537f-Abstract-Conference.html) | ICLR 2025 | [Code](https://github.com/gyxxyg/TRACE) |
| **VideoChat-T** — [TimeSuite: Improving MLLMs for Long Video Understanding via Grounded Tuning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5e8309c9ca683e11672e3dbcd4b87776-Abstract-Conference.html) | ICLR 2025 | [Code](https://github.com/OpenGVLab/TimeSuite) |
| **TimeChat** — [TimeChat: A Time-sensitive Multimodal Large Language Model for Long Video Understanding](https://doi.org/10.1109/cvpr52733.2024.01357) | CVPR 2024 | [Code](https://github.com/RenShuhuai-Andy/TimeChat) |
| **VTimeLLM** — [VTimeLLM: Empower LLM to Grasp Video Moments](https://openaccess.thecvf.com/content/CVPR2024/papers/Huang_VTimeLLM_Empower_LLM_to_Grasp_Video_Moments_CVPR_2024_paper.pdf) | CVPR 2024 | [Code](https://github.com/huangb23/VTimeLLM) |
| **LITA** — [LITA: Language Instructed Temporal-Localization Assistant](https://arxiv.org/abs/2403.19046) | ECCV 2024 | [Code](https://github.com/NVlabs/LITA) |

### Post-Training Adaptation

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **QCR** — [QB-Highlights: Quality-Guided Budgeted Highlight Detection in Videos with Dense Query-Relevant Moments](https://neurips.cc/virtual/2026/loc/sydney/poster/154472) | NeurIPS 2026 | [Code](https://github.com/gclonghorn/QB-Highlights) |
| **TEMPURA** — [TEMPURA: Temporal Event Masked Prediction and Understanding for Reasoning in Action](https://openreview.net/forum?id=8GwVxWwPQr) | COLM 2026 | [Code](https://github.com/Andy-Cheng/TEMPURA) |
| **TempSamp-R1** — [TempSamp-R1: Effective Temporal Sampling with Reinforcement Fine-Tuning for Video LLMs](https://doi.org/10.52202/085713-1358) | NeurIPS 2025 | [Code](https://github.com/HVision-NKU/TempSamp-R1) |
| **Time-R1** — [Time-R1: Post-Training Large Vision Language Model for Temporal Video Grounding](https://arxiv.org/abs/2503.13377) | NeurIPS 2025 | [Code](https://github.com/xiaomi-research/time-r1) |
| **VideoChat-TPO** — [Task preference optimization: Improving multimodal large language models with vision task alignment](https://openaccess.thecvf.com/content/CVPR2025/html/Yan_Task_Preference_Optimization_Improving_Multimodal_Large_Language_Models_with_Vision_CVPR_2025_paper.html) | CVPR 2025 | [Code](https://github.com/OpenGVLab/TPO) |

### Complete Highlight Workflows

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **TF-SELECTOR** — [SVHighlights: Towards Extremely Long Sport Video Highlight Detection](https://doi.org/10.1145/3770855.3817564) | KDD 2026 | [Code](https://github.com/leedongkyu2019/SVHighlights) · [Project](https://leedongkyu2019.github.io/SVHighlights/) |
| **SD-MVSum** — [SD-MVSum: Script-Driven Multimodal Video Summarization Method and Datasets](https://doi.org/10.1109/ACCESS.2026.3746362) | IEEE Access 2026 | [Code](https://github.com/IDT-ITI/SD-MVSum) |
| **AgenticVS** — [Agentic video summarization via self-reflecting multimodal understanding](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_Agentic_Video_Summarization_via_Self-Reflecting_Multimodal_Understanding_CVPR_2026_paper.html) | CVPR 2026 | - |
| **HiVid** — [HiVid: LLM-Guided Video Saliency For Content-Aware VOD And Live Streaming](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e594b91de5d009d34a62e8206d93cee0-Abstract-Conference.html) | ICLR 2026 | - |
| **Rhapsody** — [Rhapsody: A Dataset for Highlight Detection in Podcasts](https://openreview.net/forum?id=oKdVFxngy1) | COLM 2025 | [Code](https://github.com/younghanstark/rhapsody) |
| **Time-IC** — [Time-IC: Empowering MLLM with Interleaved Context for Temporal-Sensitive Video Understanding](https://doi.org/10.1145/3743093.3771066) | ACM MM Asia 2025 | - |
| [Generating Highlight Videos of a User-Specified Length using Most Replayed Data](https://doi.org/10.1145/3706598.3713880) | ACM CHI 2025 | [Project](https://w-dlee.github.io/highlights) |
| **Qwen2.5-Omni** — [Qwen2.5-Omni Technical Report](https://arxiv.org/abs/2503.20215) | arXiv 2025 | [Code](https://github.com/QwenLM/Qwen2.5-Omni) |
| **AVT** — [Agent-based Video Trimming](https://arxiv.org/abs/2412.09513) | arXiv 2024 | - |

[↑ Back to Top](#top)

## Long-Video and Streaming VHD

### Segment Filtering and Merging

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **TF-SELECTOR** — [SVHighlights: Towards Extremely Long Sport Video Highlight Detection](https://doi.org/10.1145/3770855.3817564) | KDD 2026 | [Code](https://github.com/leedongkyu2019/SVHighlights) · [Project](https://leedongkyu2019.github.io/SVHighlights/) |
| **VideoMind** — [VideoMind: A Chain-of-LoRA Agent for Temporal-Grounded Video Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5e84e4413268b713f0d4a1b23a9dae57-Abstract-Conference.html) | ICLR 2026 | [Project](https://videomind.github.io/) |
| **SeViLA** — [Self-Chained Image-Language Model for Video Localization and Question Answering](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f22a9af8dbb348952b08bd58d4734b50-Abstract-Conference.html) | NeurIPS 2023 | [Code](https://github.com/Yui010206/SeViLA) |
| **High-Five (H5)** — [Automatic Curation of Sports Highlights Using Multimodal Excitement Features](https://doi.org/10.1109/TMM.2018.2876046) | IEEE TMM 2019 | - |

### Visual Token Compression

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **GroundVTS** — [GroundVTS: Visual token sampling in multimodal large language models for video temporal grounding](https://openaccess.thecvf.com/content/CVPR2026/html/Fan_GroundVTS_Visual_Token_Sampling_in_Multimodal_Large_Language_Models_for_CVPR_2026_paper.html) | CVPR 2026 | [Code](https://github.com/Florence365/GroundVTS) |
| **LGTTP** — [Language-Guided Temporal Token Pruning for Efficient VideoLLM Processing](https://aclanthology.org/2025.emnlp-main.451/) | EMNLP 2025 | - |
| **LongVU** — [LongVU: Spatiotemporal Adaptive Compression for Long Video-Language Understanding](https://proceedings.mlr.press/v267/shen25j.html) | ICML 2025 | [Code](https://github.com/Vision-CAIR/LongVU) |
| **VideoChat-T** — [TimeSuite: Improving MLLMs for Long Video Understanding via Grounded Tuning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5e8309c9ca683e11672e3dbcd4b87776-Abstract-Conference.html) | ICLR 2025 | [Code](https://github.com/OpenGVLab/TimeSuite) |
| **VTG-LLM** — [VTG-LLM: Integrating Timestamp Knowledge into Video LLMs for Enhanced Video Temporal Grounding](https://doi.org/10.1609/aaai.v39i3.32341) | AAAI 2025 | [Code](https://github.com/gyxxyg/VTG-LLM) |
| **MovieChat** — [MovieChat: From Dense Token to Sparse Memory for Long Video Understanding](https://openaccess.thecvf.com/content/CVPR2024/papers/Song_MovieChat_From_Dense_Token_to_Sparse_Memory_for_Long_Video_CVPR_2024_paper.pdf) | CVPR 2024 | [Code](https://github.com/wenhaochai/MovieChat) |

### Online Streaming Scoring

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **AHA** — [AHA - Predicting What Matters Next: Online Highlight Detection Without Looking Ahead](https://proceedings.neurips.cc/paper_files/paper/2025/file/0bd7c1a579459520e4d731a14b7bda7d-Paper-Conference.pdf) | NeurIPS 2025 | [Code](https://github.com/aiden200/Aha-) |
| **Flash-VStream** — [Flash-VStream: Efficient Real-Time Understanding for Long Video Streams](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhang_Flash-VStream_Efficient_Real-Time_Understanding_for_Long_Video_Streams_ICCV_2025_paper.pdf) | ICCV 2025 | [Code](https://github.com/IVGSZ/Flash-VStream) |
| **MMDuet** — [VideoLLM Knows When to Speak: Enhancing Time-Sensitive Video Comprehension with Video-Text Duet Interaction Format](https://aclanthology.org/2025.findings-emnlp.336/) | EMNLP Findings 2025 | [Code](https://github.com/yellow-binary-tree/MMDuet) |
| **VideoLLM-Online** — [VideoLLM-Online: Online Video Large Language Model for Streaming Video](https://openaccess.thecvf.com/content/CVPR2024/papers/Chen_VideoLLM-online_Online_Video_Large_Language_Model_for_Streaming_Video_CVPR_2024_paper.pdf) | CVPR 2024 | [Code](https://github.com/showlab/videollm-online) |
| **Context-Based HD** — [Summarizing While Recording: Context-Based Highlight Detection for Egocentric Videos](https://www.cv-foundation.org/openaccess/content_iccv_2015_workshops/w12/papers/Lin_Summarizing_While_Recording_ICCV_2015_paper.pdf) | ICCVW 2015 | - |

### Deployment Requirements

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **FrontierCutBench** — [FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](https://arxiv.org/abs/2612.29424) | arXiv 2026 | [Project](https://lab.einsia.ai/frontiercutbench/) |
| **SoccerHigh** — [SoccerHigh: A Benchmark Dataset for Automatic Soccer Video Summarization](https://doi.org/10.1145/3728423.3759410) | ACM MMSports 2025 | [Project](https://ipcv.github.io/SoccerHigh/) |
| **KuaiHL** — [A Multimodal Transformer for Live Streaming Highlight Prediction](https://doi.org/10.1109/ICME57554.2024.10687664) | IEEE ICME 2024 | - |
| **AntPivot** — [AntPivot: Livestream Highlight Detection via Hierarchical Attention Mechanism](https://arxiv.org/abs/2206.04888) | arXiv 2022 | - |
| **HighlightMe** — [HighlightMe: Detecting Highlights from Human-Centric Videos](https://doi.org/10.1109/iccv48922.2021.00805) | ICCV 2021 | - |
| **Deep Ranking 360°** — [A Deep Ranking Model for Spatio-Temporal Highlight Detection From a 360° Video](https://doi.org/10.1609/aaai.v32i1.12335) | AAAI 2018 | - |
| [Video Highlight Prediction Using Audience Chat Reactions](https://aclanthology.org/D17-1102/) | EMNLP 2017 | - |

[↑ Back to Top](#top)

## Open Challenges and Future Directions

### Interactive Preference Modeling

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **HiPHer** — [HIPPO-Video: Simulating Watch Histories with Large Language Models for History-Driven Video Highlighting](https://arxiv.org/abs/2507.16873) | COLM 2025 | [Dataset](https://huggingface.co/datasets/jeongeunnn/HIPPO-video) · [Simulator Code](https://github.com/jeongeunnn-e/HIPPO-Video) |
| **IntentVizor** — [IntentVizor: Towards Generic Query Guided Interactive Video Summarization](https://openaccess.thecvf.com/content/CVPR2022/papers/Wu_IntentVizor_Towards_Generic_Query_Guided_Interactive_Video_Summarization_CVPR_2022_paper.pdf) | CVPR 2022 | [Code](https://github.com/jnzs1836/intent-vizor) |
| **PR-Net** — [PR-Net: Preference Reasoning for Personalized Video Highlight Detection](https://doi.org/10.1109/iccv48922.2021.00788) | ICCV 2021 | - |

### Evidence-Grounded Highlight Comparison

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **HiVid** — [HiVid: LLM-Guided Video Saliency For Content-Aware VOD And Live Streaming](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e594b91de5d009d34a62e8206d93cee0-Abstract-Conference.html) | ICLR 2026 | - |
| **PLD-VHD** — [Learning Pixel-Level Distinctions for Video Highlight Detection](https://doi.org/10.1109/CVPR52688.2022.00308) | CVPR 2022 | - |
| **Joint-VA** — [Joint Visual and Audio Learning for Video Highlight Detection](https://openaccess.thecvf.com/content/ICCV2021/papers/Badamdorj_Joint_Visual_and_Audio_Learning_for_Video_Highlight_Detection_ICCV_2021_paper.pdf) | ICCV 2021 | - |

### Long-Video Context Management

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **LensWalk** — [LensWalk: Agentic Video Understanding by Planning How You See in Videos](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_LensWalk_Agentic_Video_Understanding_by_Planning_How_You_See_in_CVPR_2026_paper.pdf) | CVPR 2026 | [Code](https://github.com/likanchuan09171/LensWalk) |
| **Flash-VStream** — [Flash-VStream: Efficient Real-Time Understanding for Long Video Streams](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhang_Flash-VStream_Efficient_Real-Time_Understanding_for_Long_Video_Streams_ICCV_2025_paper.pdf) | ICCV 2025 | [Code](https://github.com/IVGSZ/Flash-VStream) |
| **MovieChat** — [MovieChat: From Dense Token to Sparse Memory for Long Video Understanding](https://openaccess.thecvf.com/content/CVPR2024/papers/Song_MovieChat_From_Dense_Token_to_Sparse_Memory_for_Long_Video_CVPR_2024_paper.pdf) | CVPR 2024 | [Code](https://github.com/wenhaochai/MovieChat) |

### Highlight Video Editing

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| **AdShot** — [AdShot: Benchmarking Multimodal Large Language Models for Video Advertisement Clipping](https://arxiv.org/abs/2610.33377) | NeurIPS 2026 | [Code](https://github.com/ostadabbas/AdShot) · [Data](https://huggingface.co/datasets/omrastogi/adshot_benchmark) |
| **FrontierCutBench** — [FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](https://arxiv.org/abs/2612.29424) | arXiv 2026 | [Project](https://lab.einsia.ai/frontiercutbench/) |
| **HIVE** — [From Long Videos to Engaging Clips: A Human-Inspired Video Editing Framework with Multimodal Narrative Understanding](https://aclanthology.org/2025.emnlp-industry.185/) | EMNLP Industry 2025 | - |
| **Repurpose-10K** — [Video Repurposing from User Generated Content: A Large-scale Dataset and Benchmark](https://doi.org/10.1609/aaai.v39i8.32916) | AAAI 2025 | [Code](https://github.com/yongliang-wu/Repurpose) |

[↑ Back to Top](#top)

## Related Surveys

| Paper | Venue | Code/Project |
| :--- | :---: | :---: |
| [A Survey on Video Temporal Grounding With Multimodal Large Language Model](https://doi.org/10.1109/TPAMI.2025.3615586) | IEEE TPAMI 2026 | [Reading List](https://github.com/iLearn-Lab/TPAMI26-Awesome-MLLMs-for-Video-Temporal-Grounding) |
| [A Comprehensive Survey on Video Summarization: Challenges and Advances](https://doi.org/10.1109/TCSVT.2025.3596006) | IEEE TCSVT 2026 | - |
| [Video Understanding With Large Language Models: A Survey](https://doi.org/10.1109/TCSVT.2025.3566695) | IEEE TCSVT 2026 | [Reading List](https://github.com/yoloytang/Awesome-LLMs-for-Video-Understanding) |
| [Temporal Sentence Grounding in Videos: A Survey and Future Directions](https://doi.org/10.1109/TPAMI.2023.3258628) | IEEE TPAMI 2023 | - |
| [Video Summarization Overview](https://doi.org/10.1561/0600000099) | Found. Trends CGV 2022 | - |
| [Video Summarization Using Deep Neural Networks: A Survey](https://doi.org/10.1109/jproc.2021.3117472) | Proc. IEEE 2021 | - |

## Contact

For questions, paper additions, or corrections, please open an issue or contact Xiaojie Li (`xiaojieli0903@gmail.com`).

## Citation

If you find this survey or repository useful in your research, please consider citing:

```bibtex
@unpublished{li2026vhd_survey,
  title  = {Video Highlight Detection: A Survey of Criteria, Paradigms, and Evaluation},
  author = {Li, Xiaojie and Liu, Ye and Liu, Wei and Chen, Chang Wen},
  note   = {Manuscript},
  year   = {2026}
}
```
