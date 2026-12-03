# QA Datasets and Benchmarks for Autonomous Driving

This page updates the repository’s previous dataset list against Table 3 of the supplied review. It adds a resource-type column because the manuscript’s table also includes methods, model/data resources, and QA-adjacent datasets. The scale values below follow the manuscript; their units are not interchangeable.

## Dataset and resource index

| Resource | Year / venue | Type | Source and modalities | Main task focus | Scale reported in the review | Paper and resource |
|---|---|---|---|---|---|---|
| SUTD-TrafficQA | 2021 / CVPR | QA dataset and benchmark | Real; video, text | VQA, counterfactual QA, prediction-focused QA | 10,080 videos; 62,535 QA pairs | [Paper](https://openaccess.thecvf.com/content/CVPR2021/html/Xu_SUTD-TrafficQA_A_Question_Answering_Benchmark_and_an_Efficient_Network_for_CVPR_2021_paper.html) · [Project](https://github.com/SUTDCV/SUTD-TrafficQA) |
| DRAMA | 2023 / WACV | QA-adjacent risk localization and captioning dataset | Real; video, text | Risk localization and captioning | 18K videos; 77K questions; 102K answers | [Paper](https://openaccess.thecvf.com/content/WACV2023/papers/Malla_DRAMA_Joint_Risk_Localization_and_Captioning_in_Driving_WACV_2023_paper.pdf) · [Dataset page](https://usa.honda-ri.com/drama) |
| DriveLM | 2024 / ECCV | QA dataset, benchmark, and baseline | Real and simulated; image, text, trajectory | Graph VQA; perception, prediction, planning | 4,871 frames; 443K QA pairs | [Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/06870.pdf) · [Project](https://github.com/OpenDriveLab/DriveLM) |
| LingoQA | 2024 / ECCV | Video QA dataset and benchmark | Real; video, text | VQA and spatial understanding QA | 28K scenarios; 419.9K QA pairs | [Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9911_ECCV_2024_paper.php) · [Project](https://github.com/wayveai/LingoQA) |
| nuScenes-QA | 2024 / AAAI | QA dataset and benchmark | Real; image, LiDAR, text | VQA | 34,149 scenes; 460K QA pairs | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/28253) · [Project](https://github.com/qiantianwen/NuScenes-QA) |
| NuScenes-MQA | 2024 / WACV Workshops | Captioning and QA dataset | Real; image, text | VQA, caption QA, reasoning | 34,149 scenes; 1.5M QA pairs | [Paper](https://openaccess.thecvf.com/content/WACV2024W/LLVM-AD/papers/Inoue_NuScenes-MQA_Integrated_Evaluation_of_Captions_and_QA_for_Autonomous_Driving_WACVW_2024_paper.pdf) · [Project](https://github.com/turingmotors/NuScenes-MQA) |
| VLAAD | 2024 / WACV Workshops | Dataset and assistant model | Real; video, text | QA, captioning, reasoning | 11K videos; 64K instruction pairs | [Paper](https://openaccess.thecvf.com/content/WACV2024W/LLVM-AD/papers/Park_VLAAD_Vision_and_Language_Assistant_for_Autonomous_Driving_WACVW_2024_paper.pdf) · [Project](https://github.com/sungyeonparkk/vision-assistant-for-driving) |
| Driving QA (Driving with LLMs) | 2024 / ICRA | QA data and LLM-based system | Simulated; image, text | VQA; perception and prediction | 160K QA pairs; 10K scenarios | [Paper](https://ieeexplore.ieee.org/document/10611018/) |
| MAPLM (listed as MAPLM-QA in the review table) | 2024 / CVPR | Vision-language benchmark and data resource | Real; image, LiDAR, map, text | Captioning and VQA | 2M frames; 161.6K QA pairs | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Cao_MAPLM_A_Real-World_Large-Scale_Vision-Language_Benchmark_for_Map_and_Traffic_Scene_Understanding_CVPR_2024_paper.html) · [Project](https://github.com/LLVM-AD/MAPLM) |
| DriveVLM | CoRL paper: 2025; Table 3: 2024 | Driving VLM system and video resource | Real; image, text, trajectory | Spatial understanding and planning | 1,000 video clips | [PMLR paper](https://proceedings.mlr.press/v270/tian25c.html) |
| TOKEN | 2024 / CoRL in the review table | Multimodal model and training QA resource | Real; video, map, text | VQA and planning QA | Approximately 150K perception-level QA examples | [Paper](https://arxiv.org/abs/2407.00959) |
| NuInstruct | 2024 / CVPR | QA dataset and BEV-injected MLLM | Real; image, text, trajectory | Captioning, planning QA, counterfactual QA | 850 videos; 91.4K QA pairs | [Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Ding_Holistic_Autonomous_Driving_Understanding_by_Birds-Eye-View_Injected_Multi-Modal_Large_Models_CVPR_2024_paper.pdf) · [Project and data](https://github.com/xmed-lab/NuInstruct) |
| OmniDrive | 2025 / CVPR | Dataset and model | Real; image, text, trajectory | Counterfactual QA, perception, planning, reasoning | Based on nuScenes | [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_OmniDrive_A_Holistic_Vision-Language_Dataset_for_Autonomous_Driving_with_Counterfactual_CVPR_2025_paper.html) · [Project](https://github.com/NVlabs/OmniDrive) |
| AutoDrive-QA | 2025 / NeurIPS UrbanAI workshop | Multiple-choice benchmark | Real and simulated; image, LiDAR, text, video | VQA; perception, prediction, planning | 15,400 multiple-choice questions | [arXiv paper](https://arxiv.org/abs/2503.15778) |
| NuPlanQA | 2025 / ICCV | Dataset, evaluation benchmark, and BEV-LLM baseline | Real; image, text | VQA, reasoning, perception, action | 1M training QA pairs; 8K evaluation QA pairs | [Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Park_NuPlanQA_A_Large-Scale_Dataset_and_Benchmark_for_Multi-View_Driving_Scene_ICCV_2025_paper.pdf) · [Project](https://github.com/sungyeonparkk/NuPlanQA) |
| DriveLMM-o1 | 2025 / IROS | Reasoning dataset and multimodal model | Real; image, LiDAR, text | VQA; perception, prediction, planning, reasoning | 1,962 scenes; 18,507 QA pairs | [Paper](https://arxiv.org/abs/2503.10621) · [Code and data](https://github.com/mbzuai-oryx/DriveLMM-o1) |
| NuScenes-SpatialQA | 2025 / ICCV Workshops | Spatial QA dataset and benchmark | Real; image, LiDAR, text | Spatial understanding and reasoning | 3.5M QA pairs | [CVF paper](https://openaccess.thecvf.com/content/ICCV2025W/WDFM-AD/papers/Tian_NuScenes-SpatialQA_A_Spatial_Understanding_and_Reasoning_Benchmark_for_Vision-Language_Models_ICCVW_2025_paper.pdf) · [Project](https://github.com/taco-group/NuScenes-SpatialQA) |
| Box-QAymo | 2025 / arXiv | Box-referring VQA dataset and benchmark | Real; image, text | Object-grounded VQA and reasoning | 101 scenes; 20,779 QA pairs | [Paper](https://arxiv.org/abs/2507.00525) · [Project](https://djamahl99.github.io/qaymo-pages/) |
| SURDS | 2025 / NeurIPS Datasets and Benchmarks Track | Spatial reasoning benchmark | Real; image, text | Spatial understanding and reasoning QA | 41,080 training and 9,250 evaluation entries in the review table | [NeurIPS paper](https://papers.nips.cc/paper_files/paper/2025/hash/b80285c98ad292e378e31ae18d0fcc1b-Abstract-Datasets_and_Benchmarks_Track.html) · [Project](https://github.com/XiandaGuo/Drive-MLLM) |
| V2V-QA | 2026 / ICRA | Cooperative QA dataset and benchmark | Real; LiDAR, text | VQA, reasoning, planning QA | 48K frames; 1.45M QA pairs | [V2V-LLM paper and project](https://research.nvidia.com/labs/twn/publication/icra_2026_v2vllm/) · [arXiv](https://arxiv.org/abs/2502.09980) |
| DriveXQA | 2026 / DriveX workshop at CVPR | Adverse-scene dataset and MLLM method | Simulated; image, depth, event camera, LiDAR, text | VQA, spatial QA, robustness | 7,885 frames; 102,505 QA pairs | [Paper](https://arxiv.org/abs/2603.11380) |
| NuRisk | 2026 / ICRA | Risk QA dataset and benchmark | Real and simulated; BEV, text | Risk QA, reasoning, prediction | 2.9K scenarios; 1.1M samples | [Paper](https://arxiv.org/abs/2509.25944) · [Code](https://github.com/TUM-AVS/NuRisk) |
| Automingo-VQA | 2026 / CVPR Workshops | Safety-oriented dataset and model | Real; image, text | VQA, safety-critical QA, reasoning | 5,792 QA pairs | [CVF paper](https://openaccess.thecvf.com/content/CVPR2026W/AUTOPILOT/html/Divis_Automingo_Seeing_the_Unseen_-_Vision-Language_Edge_Case_Dataset_for_CVPRW_2026_paper.html) |
| GoldenViewVQA | 2026 / arXiv | Multi-view evidence-grounding benchmark | Real; image, text | VQA, grounding, reasoning | 73 scenes; 122 QA pairs | [Paper](https://arxiv.org/abs/2606.09644) · [Dataset](https://huggingface.co/datasets/GoldenViewVQA/GoldenViewVQA) |
| AUTOPILOT-VQA | 2026 / arXiv | Incident-centric video QA benchmark | Real; video, text | VQA, safety-critical QA, reasoning | 600+ clips; 6K+ QA pairs | [Paper](https://arxiv.org/abs/2607.08745) |
| Inter-3D VQA | 2026 / EMNLP | Roadside multimodal dataset and benchmark | Real; image, LiDAR, text | VQA, spatial QA, reasoning, prediction | 407K QA pairs | [ACL Anthology paper](https://aclanthology.org/2026.emnlp-main.1518/) |
| WaymoQA | 2026 / Findings of EMNLP | Human-annotated multi-view QA dataset and benchmark | Real; image, video, text | Counterfactual QA, safety-critical QA, reasoning | 35K QA pairs | [ACL Anthology paper](https://aclanthology.org/2026.findings-emnlp.1028/) |

## Reading the metadata

### Modalities

- **I**: image; **V**: video; **T**: text; **L**: LiDAR; **M**: map; **Tra.**: trajectory; **D**: depth; **E**: event camera; **B**: bird’s-eye view (BEV).

### Task abbreviations from the review

- **VQA**: visual question answering; **CQA**: counterfactual QA; **Caption**: scene or image captioning; **Reas.**: causal, spatial, or temporal reasoning; **SU QA**: spatial-understanding QA; **GVQA**: graph visual question answering.
- **P1**: perception-level QA; **P2**: prediction-focused QA; **P3**: planning and behavior QA; **RQA**: risk QA; **SCQA**: safety-critical QA; **Rob.**: robustness; **Grd.**: grounding; **MCQ**: multiple-choice question.

### Resource-type distinctions

DRAMA is included as a QA-adjacent driving dataset because it centers on risk localization and captioning. DriveVLM is a driving model/system with a video resource, and TOKEN is a model with a perception-QA training resource; neither is presented here as a standalone QA benchmark. Several other papers contribute both a model and a dataset. These distinctions make the broad scope of the manuscript’s dataset table explicit.

## Bibliographic notes

- The manuscript’s Table 3 labels DriveVLM as 2024 / CoRL, while its bibliography cites the CoRL paper in PMLR volume 270 (2025). This page uses the proceedings year and flags the discrepancy for author review.
- The manuscript table spells the resource “Box-Qaymo”; the linked paper’s title uses **Box-QAymo**, which is used here.
- The table names MAPLM-QA; the linked CVPR paper is titled **MAPLM**. The manuscript name is retained parenthetically to preserve traceability.
- The scale figures are transcribed from the review. They may differ in detail or unit from a project page or a later data release; consult the linked source for the authoritative release description.

For model categories and the eight task definitions, see [Model Roadmap](./Model_Roadmap.md) and [QA Tasks](./QA_Tasks.md). For the review’s published benchmark comparisons, see [Benchmark Results](./Benchmark_Results.md).
