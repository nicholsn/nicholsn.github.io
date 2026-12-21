---
type: Post
title: Unlocking the Power of Knowledge Graphs and Large Language Models for Biotech R&D
date: 2023-09-06
category: Talks
venue: BiotechX USA — Session on Data Integration and FAIR
tags: [knowledge-graphs, llms, fair-data, biotech-rd]
description: >-
  How knowledge graphs and large language models can work together to scale
  FAIR data workflows in biotech R&D, from gene summaries to metadata curation.
status: stable
about:
  - https://www.nolan-nichols.com/roles/altos-labs-principal-data-architect
---

I presented this talk at BiotechX USA as [Principal Data Architect at Altos Labs](../roles/altos-labs-principal-data-architect.md).
I explored how knowledge graphs (KGs) and large language models (LLMs) can work
together to make biotech R&D data more findable, accessible, interoperable, and
reusable (FAIR).

## The biomedical data bottleneck

As resources such as UK Biobank and EMBL-EBI grow exponentially, preparing data
still takes substantial effort. The talk cited an estimate that data
professionals spend about 38% of their time preparing and cleaning data. The
long tail of keys used for `age` metadata in GEO showed how hard it can be to
normalize even a familiar field.

## What each approach contributes

Knowledge graphs can encode domain knowledge in structured, interpretable,
FAIR form, and building them takes substantial work. LLMs handle language and
generalize across tasks, but often struggle with rare domain facts and can
generate unsupported claims. I drew on [Sun et al.'s *Head-to-Tail* study](https://arxiv.org/abs/2308.10168)
and [Pan et al.'s roadmap](https://arxiv.org/abs/2306.08302) to frame those
trade-offs.

## Two examples

- **Gene knowledge summarization.** Inspired by [Google's KELM approach](https://research.google/blog/kelm-integrating-knowledge-graphs-with-language-model-pre-training-corpora/),
  I demonstrated how to turn Monarch Initiative graph triples about the
  *5-hydroxytryptamine receptor 1F* into coherent scientific prose.
- **AI-assisted FAIR curation.** A human-in-the-loop retrieval-augmented
  workflow used OCR to make papers searchable, indexed the text in a vector
  database, and used an LLM to extract `doi`, `assay`, `tissue`, and
  `species`. A curator reviewed and verified the extracted fields.

## Open questions

I discussed workflows where agents chain specialized graph and API queries,
FAIR summaries of research, and biotech-specific benchmarks for measuring
and reducing hallucinations. A practical question was when a task benefits
from an LLM and when a direct database lookup is enough.

Thanks to John Timm, Asif Jan, Bikash Sabata, Gaurav Rane, Ravi Pandya, and
Akshita Dutta.
