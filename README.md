# LLM Prompting for HPSS: Word-Level Analysis of *Air*

This repository accompanies the LLM for HPSS contribution. It provides the original prompt and responses from two large language model (LLM) assistants for a word-level case study in historical scientific language.

The case study explores how the scientific use and conceptualisation of the English lexeme *air* might have changed between 1750 and 1799 in the context of the transition from phlogiston theory to oxygen theory.

## Research question

How was the transition between the two chemical theories reflected in scientific language, particularly in descriptions and uses of the lexeme *air* across the second half of the eighteenth century?

The prompt uses the discovery of oxygen in 1774 as a historical reference point and asks the models to provide a detailed, periodised account of the terminology and conceptual changes associated with *air*.

## Prompting design

| Component | Description |
| --- | --- |
| Target lexeme | *air* |
| Time span | 1750–1799 |
| Domain | Historical scientific language, particularly chemistry |
| Prompting approach | One open-ended historical-linguistic question |
| Assistants | ChatGPT and Grok |
| Output | Qualitative, periodised textual explanations |

Both responses are preserved together with the original prompt in the accompanying document.

## Repository contents

| File | Description |
| --- | --- |
| [AI_Responses.docx](AI_Responses.docx) | Original prompt followed by the recorded ChatGPT and Grok responses. |
| README.md | Context, scope, usage and methodological limitations. |

## Comparing the responses

The assistants propose different boundaries for the historical subperiods:

| Proposed phase | ChatGPT | Grok |
| --- | --- | --- |
| Before the discovery | 1750–1773 | 1750–1773 |
| Transition | 1774–1783 | 1774–1785 |
| Consolidation | 1783–1799 | 1786–1799 |

These are the periodisations **proposed by the models**, not independently established historical boundaries. The overlap in ChatGPT's reported intervals is retained as recorded.

The responses discuss themes such as:

- The changing conceptualisation of *air* as a substance or a mixture of gases.
- The relationship between chemical nomenclature and scientific conceptual change.
- Modifiers and expressions such as *fixed air*, *dephlogisticated air* and *common air*.
- The relationship between the terms *air* and *gas*.
- The periodisation of the transition between competing scientific explanations.

These themes can be used as starting points for qualitative comparison, hypothesis generation and subsequent corpus-based investigation.

## Using the materials

1. Open [AI_Responses.docx](AI_Responses.docx) in a Word-compatible application.
2. Read the original prompt and the two responses.
3. Compare their proposed historical phases, linguistic explanations, terminology and supporting examples.
4. Independently validate the historical and linguistic claims against primary sources or historical corpora before using them as research evidence.

This is a research-materials repository rather than a software package. No installation, API credentials or executable scripts are required to inspect the recorded responses.

## Reproducibility and limitations

- The repository contains one prompt and two recorded responses. It is not a systematic evaluation of the models or a representative benchmark of LLM performance.
- Exact model versions, prompting dates, generation settings and repeat runs are not documented in the supplied materials. Repeating the prompt may produce different results.
- The prompt presupposes a historical paradigm shift and explicitly requests a periodised explanation, which may influence the structure and content of the answers.
- The responses are model-generated accounts, not corpus observations. Their proposed period boundaries, interpretations, historical assertions, citations and attributed quotations require independent verification.
- No corpus data, quantitative linguistic analysis or independent assessment of response accuracy is included in this repository.

The materials should therefore be treated as qualitative evidence of how the assistants responded to the given prompt, rather than as evidence of historical language change itself.
