# Model Families and Development Roadmap

The review groups foundation models relevant to driving QA into five families. The timeline below reproduces the selected milestones in Figure 3 of the included manuscript. It is illustrative rather than exhaustive; the paper’s reference list provides the citations for the entries.

![Timeline of selected model families](./Figures/03_Model_Roadmap.png)

*Figure: Selected LLM, VLM, MLLM, diffusion-model, and world-model milestones relevant to autonomous driving, as presented in the review.*

## Model families

| Family | Working scope in the review | Examples shown in the timeline |
|---|---|---|
| Large language models (LLMs) | Language models that reason over text or structured driving representations; raw visual or sensor inputs require additional components. | GPT-1 to GPT-4o, BERT, PaLM, LLaMA |
| Vision-language models (VLMs) | Models that connect visual information with language through alignment, fusion, understanding, or generation. An LLM backbone is not required. | ViLBERT, CLIP, Flamingo, BLIP-2 |
| Multimodal large language models (MLLMs) | LLM-centered systems extended to accept one or more non-text modalities, including visual or audio inputs and encoded driving representations. | LLaVA, GPT-4V, Qwen3-VL, Qwen3-Omni |
| Diffusion models (DMs) | Generative models that can support scene synthesis, reconstruction, or counterfactual visualization. | DDPM, latent diffusion, Imagen, diffusion planning |
| World models (WMs) | Models of environment dynamics that support prediction, planning, or hypothetical rollouts. | Dreamer, MuZero, WorldGPT, DriveWorld-VLA |

VLM and MLLM are overlapping descriptions rather than mutually exclusive labels. The review uses VLM when visual-language interaction is the defining property and MLLM when the architecture is centered on an LLM extended to additional modalities.

## Using the roadmap

The timeline records selected milestones, not a ranking of model quality or a complete publication history. Its year labels follow the convention described in the manuscript. Hybrid driving systems are assigned to the family that best reflects their primary role in the figure. For bibliographic details and paper links, see [Selected Studies](./Selected_Studies.md) and the bibliography in the [full review](./Large_Foundation_Models_for_Question_Answering_in_Autonomous_Driving_A_Review.pdf).
