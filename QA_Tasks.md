# Question-Answering Tasks in Autonomous Driving

The review organizes driving QA by the function being queried and the reasoning scope involved. The categories overlap in practice: a single dataset or system can support more than one task.

| Section | Task category | Scope |
|---|---|---|
| 3.1 | Perception-Level QA | Questions about objects, attributes, counts, spatial relations, and observed events in a driving scene. |
| 3.2 | Prediction-Focused QA | Questions about future behavior, intent, trajectories, and interactions of road users. |
| 3.3 | Decision QA | Questions about selected actions, applicable rules, right-of-way, and decision consistency with goals or constraints. |
| 3.4 | Planning and Explanation QA | Questions about candidate routes, maneuvers, planner outputs, and explanations associated with a plan. |
| 3.5 | End-to-End and Behavior QA | Questions or language outputs associated with integrated driving behavior, including systems that connect perception and action. |
| 3.6 | Human-AI Interaction QA | Exchanges in which a driver or passenger asks about a scene, requests an explanation, or gives a language instruction. Command following is adjacent to QA and should be identified as such. |
| 3.7 | Multi-Agent and Cooperative QA | Questions that require information shared across vehicles, infrastructure, or other agents. |
| 3.8 | Counterfactual and Safety-Critical QA | Questions about hazards, causal factors, interventions, alternative outcomes, and safety-relevant judgments. |

## How to interpret the categories

The taxonomy is functional, not a claim that each task has a separate model architecture. For example, DriveLM connects perception, prediction, and planning questions in a graph, while V2V-QA addresses questions using observations shared across vehicles. Some cited work is a dataset, benchmark, or planning system adjacent to QA rather than a direct QA method; the [Selected Studies](./Selected_Studies.md) and [Datasets](./Datasets.md) pages label these distinctions.

For the supporting literature and the paper’s detailed discussion, consult [Sections 3.1–3.8 in the full review](./Large_Foundation_Models_for_Question_Answering_in_Autonomous_Driving_A_Review.pdf).
