<p align="center"><img src="assets/presentation/banner.png" alt="Genomics Notebook: concept notebook" width="900"></p>

# Genomics Notebook

A planning repository for reproducible personal-genomics workflows and their privacy implications.

**Status: concept only.** This repository is a project brief, not an available
product. Proposed components below are not implemented features.

![Proposed workflow and its unresolved design questions](assets/presentation/overview.png)

*Conceptual illustration. [Editable artwork and render instructions](scripts/artwork/README.md).*

## What is here

A project brief and artwork. There are no FASTQ, BAM or VCF files, individual
variant results, risk scores or executable analysis notebooks in the tracked
repository. This page does not establish that sequencing has been completed.

## Proposed workflow

The original brief considers read alignment, variant calling, annotation and
reproducible analysis notebooks. Those stages would require explicit reference
versions, quality checks, provenance and interpretation limits. They are not
implemented here.

## Privacy comes before publication

Genetic data can identify a person and reveal information about relatives.
Removing a name does not reliably anonymize a genome, and publishing data can
be difficult to reverse. Legal protections vary by jurisdiction and insurance
type; a short README cannot settle those questions.

No personal sequence data is being added as part of this presentation. Any
future data release needs a separate, informed decision. Public examples should
prefer synthetic or appropriately licensed reference data, clearly labeled.

## Useful feedback

Reproducibility requirements, privacy threat models and references to established
workflows are welcome. Do not put personal variants or sequence files in an
issue or pull request.

## License notes

The original brief specifies MIT for code and CC0 for data. There is currently
no sequence dataset to which a public-data release can be verified. Third-party
data and tools retain their own terms.
