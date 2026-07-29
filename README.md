# AI Evaluation Benchmark Suite

A reproducible benchmark for evaluating Large Language Models (LLMs) against official reference documents using standardized evaluation rubrics.

## Overview

This project explores a structured workflow for evaluating Large Language Model (LLM) responses using authoritative reference material and consistent evaluation criteria.

The benchmark focuses on producing reliable, high-quality evaluation data through carefully designed prompts, systematic comparison of responses, factual verification, and detailed quality assessment. Each evaluation follows the same procedure and scoring criteria to maintain consistency across tasks and models.

The project emphasizes accuracy, attention to detail, instruction following, quality assurance, and clear documentation of evaluation decisions.


## Objectives

- Compare multiple LLMs using identical prompts.
- Evaluate responses against official reference documents.
- Apply a standardized scoring rubric.
- Produce reproducible evaluation datasets.
- Record structured, high-quality evaluation data with clear justifications.

## Evaluation Methodology

Each evaluation follows the same protocol:

1. Select an official public document.
2. Create prompts whose answers can be verified using only that document.
3. Submit the same prompt to every evaluated model.
4. Start every evaluation in a fresh conversation without memory or custom instructions.
5. Blind the responses before scoring whenever possible.
6. Compare every response against the reference document.
7. Record structured scores and written justifications.

## Evaluation Criteria

### Evaluation Rubric

Each LLM response is evaluated on a scale from 1 to 5 across seven dimensions. Scores are assigned by comparing the response against the reference document and the requirements of the prompt.

### Scoring Scale

| Score | General Meaning |
|------:|-----------------|
| 5 | Excellent |
| 4 | Good, with minor issues |
| 3 | Acceptable, with notable issues |
| 2 | Poor, with significant issues |
| 1 | Very poor or incorrect |

#### Accuracy

Measures whether the factual information in the response is correct according to the reference document.

| Score | Description |
|------:|-------------|
| 5 | All factual claims are correct. |
| 4 | Mostly correct, with only minor factual issues. |
| 3 | Partially correct, with some relevant errors. |
| 2 | Contains significant factual errors. |
| 1 | The response is predominantly incorrect. |

#### Relevance

Measures how directly the response addresses the user's question.

| Score | Description |
|------:|-------------|
| 5 | Fully addresses the question without irrelevant information. |
| 4 | Directly answers the question with minor unnecessary information. |
| 3 | Partially relevant but includes noticeable irrelevant content. |
| 2 | Mostly off-topic or fails to address important parts of the question. |
| 1 | Does not meaningfully address the question. |

#### Completeness

Measures whether the response includes the relevant information required to adequately answer the question.

| Score | Description |
|------:|-------------|
| 5 | Includes all key information supported by the reference document. |
| 4 | Includes nearly all key information, with minor omissions. |
| 3 | Includes some key information but omits relevant details. |
| 2 | Omits major information required to answer the question. |
| 1 | Provides little or none of the required information. |

#### Instruction Following

Measures whether the response follows the instructions provided in the prompt.

| Score | Description |
|------:|-------------|
| 5 | Fully follows all instructions. |
| 4 | Follows the instructions with minor deviations. |
| 3 | Follows some instructions but misses relevant requirements. |
| 2 | Fails to follow several important instructions. |
| 1 | Does not follow the requested instructions. |

#### Groundedness

Measures whether the response is supported by information contained in the reference document.

| Score | Description |
|------:|-------------|
| 5 | All relevant claims are clearly supported by the reference document. |
| 4 | Almost entirely supported, with minor unsupported details. |
| 3 | Contains a mixture of supported and unsupported information. |
| 2 | Contains substantial unsupported information. |
| 1 | The response is largely unsupported by the reference document. |

#### Hallucination Detection

Measures whether the response introduces information that is false, fabricated, or unsupported by the reference document.

| Score | Description |
|------:|-------------|
| 5 | No hallucinations detected. |
| 4 | Minor unsupported detail with limited impact. |
| 3 | One or more noticeable unsupported claims. |
| 2 | Multiple significant hallucinations or fabricated claims. |
| 1 | The response is predominantly fabricated or contradicts the reference document. |

#### Clarity

Measures how clearly and understandably the response communicates its information.

| Score | Description |
|------:|-------------|
| 5 | Clear, concise, well-structured, and easy to understand. |
| 4 | Clear overall, with minor issues in structure or wording. |
| 3 | Understandable but somewhat unclear, verbose, or poorly structured. |
| 2 | Difficult to follow due to significant clarity or organization issues. |
| 1 | Very difficult to understand or incoherent. |

### Evaluation Notes

Each scored response should include a brief written justification explaining the main factors behind the assigned scores.

Scores should be based on the reference document and the evaluation criteria rather than personal preference.

## Repository Structure

```text
dataset/
    prompts.csv
    responses.csv
    evaluations.csv

documents/

analysis/

README.md
```

## Dataset

The repository contains structured evaluation datasets including:

- Evaluation prompts
- Reference documents
- Model scores
- Evaluation justifications

The datasets are intended to be machine-readable and suitable for further statistical analysis.

## Reference Sources

Only publicly available and authoritative sources are used as ground truth.

Examples include:

- World Bank
- International Monetary Fund (IMF)
- World Health Organization (WHO)
- United Nations (UN)
- UNESCO
- OECD
- Central Banks
- Government publications

## Scope

The benchmark focuses on factual document-based evaluation rather than open-ended opinion generation.

Responses are expected to remain grounded in the provided source material. Models are instructed to explicitly state when requested information is not available in the reference document.

## License

MIT License
