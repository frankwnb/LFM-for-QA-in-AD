# Quantitative Results on Representative QA Benchmarks

The review summarizes published outcomes on four benchmarks: [nuScenes-QA](https://ojs.aaai.org/index.php/AAAI/article/view/28253), [DriveLM](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/06870.pdf), [LingoQA](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9911_ECCV_2024_paper.php), and [DriveBench](https://arxiv.org/abs/2501.04003). Scores below are transcribed from Tables 4–7 of the review and the cited studies. The experiments were **not independently reproduced** by the review authors.

The benchmarks use different tasks, inputs, metrics, model settings, and scoring protocols. Interpret scores within the corresponding benchmark and, where relevant, within comparable settings. Do not read the tables as a unified cross-benchmark ranking.

## nuScenes-QA: perception-level QA

Top-1 accuracy (%). The ground-truth-assisted row is a reference and is not a model comparison baseline.

| Model | Input | Head | Existence | Counting | Object | Status | Comparison | Overall |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Q-Only | Text | — | 79.6 | 17.2 | 42.0 | 51.3 | 66.9 | 53.4 |
| BEVDet | Image | MCAN | 84.2 | 20.4 | 51.2 | 54.7 | 67.4 | 57.9 |
| CenterPoint | LiDAR | MCAN | 84.8 | 20.8 | 52.3 | 59.8 | 70.0 | 59.5 |
| MSMDFusion | Image + LiDAR | BUTD | 85.1 | **23.2** | 52.3 | 59.5 | 68.5 | 59.8 |
| MSMDFusion | Image + LiDAR | MCAN | **85.4** | 22.2 | **54.3** | **60.6** | **69.7** | **60.4** |
| GT-based reference | Ground truth | MCAN | 97.4 | 46.2 | 88.2 | 96.8 | 91.0 | 84.3 |

The strongest non-oracle overall score listed is 60.4%. Counting remains comparatively difficult in this set of results. The GT-based reference uses ground-truth information and should not be treated as directly comparable to ordinary model inputs.

## DriveLM: spatial and language metrics

The following results are reported in the MPDrive comparison. “—” means that the metric was not reported.

| Model | Spatial match | QA accuracy | BLEU-4 | ROUGE-L | CIDEr | METEOR |
|---|---:|---:|---:|---:|---:|---:|
| DriveLM-Agent | — | — | **53.09** | 66.79 | 2.79 | 36.19 |
| EM-VLM4AD | — | — | 45.36 | 71.98 | 3.20 | 34.49 |
| MiniDrive | — | — | 50.20 | 73.50 | 3.32 | 37.40 |
| InternVL-2 | 7.59 | 82.54 | 51.42 | **77.08** | 3.53 | 37.12 |
| MPDrive | **13.43** | **85.18** | 52.71 | 76.98 | **3.56** | **38.31** |

Metric leaders differ: MPDrive has the highest reported spatial match, QA accuracy, CIDEr, and METEOR; DriveLM-Agent leads BLEU-4, and InternVL-2 leads ROUGE-L. Training and inference settings may differ across studies.

## LingoQA: open-ended video QA

Lingo-Judge is shown as a percentage. FT = fine-tuned; ZS = zero-shot; Fr. = input frames.

| Model | Setting | Frames | Lingo-Judge | BLEU | METEOR | CIDEr |
|---|---|---:|---:|---:|---:|---:|
| LingoQA Base | FT | 5 | **60.8** | **15.00** | **18.56** | **65.62** |
| LingoQA Base | FT | 1 | 57.0 | 14.21 | 18.40 | 59.46 |
| LLaVA | FT | 1 | 59.0 | 12.50 | 18.50 | 57.00 |
| BLIP-2 | FT | 1 | 52.2 | 13.00 | 17.40 | 60.10 |
| Vicuna-7B | FT | 0 | 38.8 | 10.10 | 15.20 | 51.00 |
| GPT-4V | ZS | 5 | 59.6 | 6.30 | 12.35 | 42.82 |
| LLaVA | ZS | 1 | 49.4 | 4.23 | 8.38 | 38.39 |
| FUYU | ZS | 1 | 45.4 | 1.90 | 13.00 | 12.04 |
| Human reference | — | 5 | 96.6 | 81.04 | 52.92 | 361.77 |

The table mixes fine-tuned and zero-shot settings, frame counts, and a human reference. These conditions should be considered when interpreting the scores.

## DriveBench: clean and corrupted visual inputs

Scores use DriveBench’s GPT-based evaluation and are **not classification accuracy**. Gen. = general-purpose VLM; Spec. = driving-specialized VLM; Corr. = corrupted input.

### Perception and prediction

| Model | Type | Perception clean | Perception corrupted | Prediction clean | Prediction corrupted |
|---|---|---:|---:|---:|---:|
| GPT-4o | Gen. | 35.37 | 35.25 | 51.30 | 49.94 |
| LLaVA-NeXT | Gen. | 24.15 | 19.62 | 35.07 | 35.89 |
| InternVL2 | Gen. | 32.36 | 32.68 | 45.52 | 37.93 |
| Qwen2-VL | Gen. | 28.99 | 27.85 | 37.89 | 39.55 |
| DriveLMM-o1 | Spec. | 16.85 | 16.00 | 44.33 | 39.71 |
| Dolphins | Spec. | 9.59 | 10.84 | 32.66 | 29.88 |

### Planning and behavior

| Model | Type | Planning clean | Planning corrupted | Behavior clean | Behavior corrupted |
|---|---|---:|---:|---:|---:|
| GPT-4o | Gen. | 75.75 | 75.36 | 45.40 | 44.33 |
| LLaVA-NeXT | Gen. | 45.27 | 44.36 | 48.16 | 39.44 |
| InternVL2 | Gen. | 53.27 | 55.25 | 54.58 | 40.78 |
| Qwen2-VL | Gen. | 57.04 | 54.78 | 49.07 | 47.68 |
| DriveLMM-o1 | Spec. | 68.71 | 67.60 | 42.78 | 40.37 |
| Dolphins | Spec. | 52.91 | 53.77 | 8.81 | 8.25 |

The effect of corruption varies by model and task. These aggregate scores alone do not establish whether a response is grounded in the relevant image evidence.

## Source and interpretation

The values are from the review’s published-outcome synthesis, not a new experimental run. See Section 4.4 and Tables 4–7 of the [full paper](./Large_Foundation_Models_for_Question_Answering_in_Autonomous_Driving_A_Review.pdf). For dataset definitions and scale, see [Datasets.md](./Datasets.md).
