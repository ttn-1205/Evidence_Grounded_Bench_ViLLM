# Evidence-grounded benchmark for causal reasoning in Vietnamese large language models

A Vietnamese benchmark for answering **why-questions** from a supplied passage. It evaluates whether a model can extract a verbatim answer, identify the sentences that support it, and abstain when the passage does not support an answer.

The benchmark contains **720 manually annotated items**, split evenly between answerable and unanswerable questions. It includes **517 original items** selected from the UIT-ViQuAD 2.0 training split and **203 augmented items**.

## Dataset composition

| Label | Answerable | Original | Augmented | Total |
| --- | --- | ---: | ---: | ---: |
| `SINGLE_SENTENCE` | Yes | 120 | 0 | 120 |
| `PREFIX_CONTEXT` | Yes | 76 | 44 | 120 |
| `SUFFIX_CONTEXT` | Yes | 51 | 69 | 120 |
| `ENTITY_MISMATCH` | No | 120 | 0 | 120 |
| `SEMANTIC_MISMATCH` | No | 120 | 0 | 120 |
| `INSUFFICIENT_EVIDENCE` | No | 30 | 90 | 120 |
| **Total** | | **517** | **203** | **720** |

## Label definitions

| Label | What it means |
| --- | --- |
| `SINGLE_SENTENCE` | One sentence contains the answer span and all the evidence needed to answer. |
| `PREFIX_CONTEXT` | At least one necessary supporting sentence comes before the answer-bearing sentence. |
| `SUFFIX_CONTEXT` | At least one necessary supporting sentence comes after the answer-bearing sentence. |
| `ENTITY_MISMATCH` | An entity or identifying attribute in the question differs from the one described in the passage. |
| `SEMANTIC_MISMATCH` | The passage and question share relevant wording, but the relation or premise in the question differs from what the passage supports. |
| `INSUFFICIENT_EVIDENCE` | The passage does not establish the causal relation asked about. |

## What an item contains

The following describes the annotations conceptually. Field names for loading data should follow the files in this repository.

| Annotation | Meaning |
| --- | --- |
| Context | A Vietnamese passage with sentence IDs such as `S1` and `S2`. |
| Question | A Vietnamese question asking for a cause or reason. |
| Answer span | The minimal verbatim span from a single sentence for an answerable item. |
| Gold Evidence Sentence (GES) | The ID of the sentence that contains the gold answer span. |
| Supporting sentence set (OES) | The complete set of supporting sentence IDs, including GES. |
| Benchmark label | One of the six labels above. |

For unanswerable items, there is no gold answer span or GES, and the supporting sentence set is empty.

### Illustrative example
> **S1** Vị trí nằm trên vành đai núi lửa Thái Bình Dương, nằm ở điểm nối của ba vùng kiến tạo địa chất đã khiến Nhật Bản thường xuyên phải chịu các dư chấn động đất nhẹ cũng như các hoạt động của núi lửa.  
> **S2** Các cơn động đất có sức tàn phá, thường dẫn đến sóng thần, diễn ra vài lần trong một thế kỷ.  
> **Question** Nguyên nhân của việc Nhật Bản thường xuyên xảy ra thiên tai là gì?

The answer span is `vị trí nằm trên vành đai núi lửa Thái Bình Dương, nằm ở điểm nối của ba vùng kiến tạo địa chất`. The GES is `S2`, the supporting sentence set is `["S1"]`, and the label is `SINGLE_SENTENCE`.

## How the benchmark was built

The original items were selected from Vietnamese Wikipedia passages in UIT-ViQuAD 2.0. One annotator manually labeled the benchmark. GPT-4o-assisted augmentation supplied additional examples for three labels.

- For `PREFIX_CONTEXT` and `SUFFIX_CONTEXT`, each variant was linked to its source item. Sentence-wise paraphrasing kept the gold answer phrase fixed and preserved sentence order and the progression of the causal explanation.
- For `INSUFFICIENT_EVIDENCE`, augmented questions asked about causes the passage did not establish, such as the cause of a broader event or a cause involving an entity mentioned in the passage.

## Using the data

For answerable items, evaluate the extracted span and cited sentences separately. For unanswerable items, evaluate whether the model abstains. Report original and augmented results separately when comparing the two subsets. If you create train and test splits, keep source items and their augmented variants together in the same split.

The balanced label counts reflect the design of the benchmark. They do not estimate how often these labels occur in naturally occurring Vietnamese questions. All items were labeled by one annotator, so the dataset does not provide an estimate of inter-annotator agreement. The retained study code does not include the final scorer used to generate the manuscript's result tables.
