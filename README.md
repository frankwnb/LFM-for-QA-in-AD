# Large Foundation Models for Question Answering in Autonomous Driving

This repository accompanies the review **“Large Foundation Models for Question Answering in Autonomous Driving: A Review.”** It organizes selected models, driving question-answering (QA) tasks, datasets, benchmarks, and research directions discussed in the supplied manuscript.

The content in this snapshot follows the manuscript’s literature cutoff of **November 27, 2026**. The included PDF is the source manuscript supplied for this repository. No public GitHub URL is claimed here.

## Review at a glance

The review examines how large language models, vision-language models, multimodal large language models, diffusion models, and world models relate to QA in autonomous driving. Its task taxonomy covers eight functional areas, from scene perception and prediction to interaction, cooperation, and counterfactual reasoning.

![Organization of the review](./Figures/01_Framework.png)

*Figure: Organization of the review. The full resolution figure is also available as [`01_Framework.pdf`](./01_Framework.pdf).*

## Browse the repository

| Page | Contents |
|---|---|
| [Model roadmap](./Model_Roadmap.md) | The five model families and the selected timeline shown in the review. |
| [QA task taxonomy](./QA_Tasks.md) | The eight task categories and their scope. |
| [Selected studies](./Selected_Studies.md) | A compact, consistently formatted index of representative methods, datasets, and benchmarks cited in the paper. |
| [Datasets and benchmarks](./Datasets.md) | The resources summarized in the manuscript’s dataset table, with their type, modalities, task focus, scale, and source links. |
| [Quantitative benchmark results](./Benchmark_Results.md) | Published results reported for NuScenes-QA, DriveLM, LingoQA, and DriveBench. |
| [Challenges and future directions](./Challenges_and_Future_Directions.md) | A concise map of the paper’s open challenges and proposed research directions. |
| [Audit notes](./AUDIT_NOTES.md) | Bibliographic inconsistencies and items to confirm before public upload. |

## Figures and paper

- [Full review PDF](./Large_Foundation_Models_for_Question_Answering_in_Autonomous_Driving_A_Review.pdf)
- [Graphical abstract](./Figures/0_Graphical_Abstract.png) ([PDF](./0_Graphical_Abstract.pdf))
- [Review framework](./Figures/01_Framework.png) ([PDF](./01_Framework.pdf))
- [Review theme word cloud](./Figures/02_Wordcloud.png) ([PDF](./02_Wordcloud.pdf))
- [Model development timeline](./Figures/03_Model_Roadmap.png), cropped from Figure 3 of the included manuscript PDF

## Reading the tables

Dataset counts are transcribed from the review and may refer to different units, such as scenes, clips, frames, samples, or QA pairs. They should not be compared as if they measured the same quantity. Resource types are stated explicitly where a paper contributes a model or a QA-adjacent dataset rather than a standalone QA dataset.

The benchmark page summarizes results reported by the cited papers and comparative studies. The authors did not independently reproduce those experiments. Scores are interpreted within each benchmark and its evaluation setting, not as a single ranking across benchmarks.

## Scope and contributions

Corrections and additions are welcome through issues or pull requests. Please include the original paper or official project source when proposing a new entry, and distinguish peer-reviewed publications, workshop papers, preprints, datasets, methods, and benchmarks.

