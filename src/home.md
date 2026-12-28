# Biological Koans

> Koan and sequence. Is the fold the right answer?

____

A compact reference of **open-source protein language models (pLMs)** and their structure-conditioned companions — what they are, how they are trained, and how they tokenize sequences.

**Scope.** Only models with open code and/or open weights are listed. The focus is protein sequence representation and design; structure-conditioned and inverse-folding models are included where they are the natural companion of a pLM.

**As of:** December 2026 (papers, preprints and released weights up to this date).

## Pages

- [Protein language models](plms.md) — one row per model, grouped as unimodal (sequence only), bimodal (sequence + structure, inverse folding) and trimodal (sequence + structure + function).
- [Datasets](datasets.md) — one row per pretraining/training dataset referenced in plms.md: content, models that used it, and a link to the original source.
- [Tokenizers](tokenizers.md) — per-model tokenization details, plus a compact token matrix (one row per model, one column per token, `X` = present in the vocabulary).

This website is done with the help of mistral ai.
