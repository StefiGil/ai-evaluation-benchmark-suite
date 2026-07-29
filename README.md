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

Each response is evaluated using the following dimensions:

- Accuracy
- Relevance
- Completeness
- Instruction Following
- Groundedness
- Hallucination Detection
- Clarity
- Comments

Each criterion follows a standardized scoring rubric to improve consistency and reproducibility.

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
