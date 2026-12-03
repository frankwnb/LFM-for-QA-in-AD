# Challenges and Future Directions

This page condenses Sections 5 and 6 of the review. Each direction is framed as a research question or evaluation need, not as a capability already established by current systems.

## Challenges discussed in the review

| Section | Challenge | Evidence and issue highlighted in the review |
|---|---|---|
| 5.1 | Multimodal grounding and spatiotemporal reasoning | A plausible answer may not be grounded in the relevant object, camera view, or time point; temporal and causal relations also remain difficult. |
| 5.2 | Real-time constraints and deployment barriers | Offline analysis, passenger dialogue, and QA that informs planning have different latency and resource requirements. Efficient models and vehicle integrations do not by themselves establish predictable end-to-end performance. |
| 5.3 | Robustness to linguistic and visual perturbations | Equivalent paraphrases, false premises, text attacks, missing views, and visual corruption should be tested separately. |
| 5.4 | Communication-constrained cooperative QA | Cooperative answers depend on information provenance, freshness, communication delay, localization, and fleet scale. |
| 5.5 | Data coverage, annotation quality, and cost | A large number of QA pairs does not alone show scene coverage, question diversity, annotation reliability, or long-tail representation. |
| 5.6 | Evaluation validity and protocol comparability | Benchmarks use different tasks, metrics, inputs, and scoring rules. A single score may not reveal whether the answer is correct, grounded, or useful. |
| 5.7 | Safety, uncertainty, and answer verification | Reliability requirements depend on whether QA is used offline, in user interaction, or in a pipeline that may affect planning. |

## Future directions proposed in the review

| Section | Direction | Main research need |
|---|---|---|
| 6.1 | Grounded and generalizable driving QA | Test grounding and transfer across scenes, regions, sensors, and camera configurations. |
| 6.2 | Faithful explanations for driving decisions | Compare explanations with the actual plan, rules, evidence, and system state that produced the decision. |
| 6.3 | World-model-assisted counterfactual QA | Evaluate whether hypothetical scene changes and answers remain physically plausible and causally consistent. |
| 6.4 | Efficient and modular integration of driving QA | Measure latency, memory, reliability, and interfaces across the full connected system. |
| 6.5 | Communication-aware cooperative QA | Evaluate information age and provenance under delay, packet loss, localization error, and varying vehicle counts. |
| 6.6 | Context-aware dialogue and interactive clarification | Support multi-turn references and clarification while distinguishing information requests from driving instructions. |
| 6.7 | Scalable, quality-controlled QA data construction | Direct generation toward coverage gaps and report answer verification, duplication, and real-to-simulated data differences. |
| 6.8 | Evidence-based verification and uncertainty-aware QA | Link answers to views, objects, and time points; calibrate confidence and abstain when evidence is insufficient. |

## Related resources

The review connects these questions to examples such as [NuInstruct](https://openaccess.thecvf.com/content/CVPR2024/papers/Ding_Holistic_Autonomous_Driving_Understanding_by_Birds-Eye-View_Injected_Multi-Modal_Large_Models_CVPR_2024_paper.pdf), [DriveBench](https://arxiv.org/abs/2501.04003), [V2V-LLM](https://research.nvidia.com/labs/twn/publication/icra_2026_v2vllm/), [LingoQA](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9911_ECCV_2024_paper.php), and [AutoTrust](https://arxiv.org/abs/2412.15206). The complete discussion and citations are in [Sections 5 and 6 of the review](./Large_Foundation_Models_for_Question_Answering_in_Autonomous_Driving_A_Review.pdf).
