# Open-Source Genome

**My personal genome — publicly available, annotated, and analyzed**

I've sequenced my genome and I'm putting it online. Raw data, variant calls, annotations, and analysis pipelines — all open source. Because your genetic data shouldn't belong to 23andMe.

## What's Here (planned)

- **Raw sequencing data** — FASTQ files from whole-genome sequencing
- **Aligned reads** — BAM files aligned to GRCh38
- **Variant calls** — VCF with SNPs, indels, structural variants
- **Annotations** — ClinVar, dbSNP, gnomAD population frequencies
- **Polygenic risk scores** — calculated for relevant traits
- **Pharmacogenomics** — drug metabolism variants (CYP450, etc.)
- **Analysis notebooks** — Jupyter notebooks reproducing every calculation

## Privacy Considerations

Yes, I know what I'm doing. Benefits of open-sourcing:
- Contribute to population genomics research
- Enable independent analysis and verification
- Normalize genetic data ownership
- Practical demonstration of genomic privacy realities

## Planned Features

- **Interactive genome browser** — explore variants by gene, trait, or chromosome
- **Automated re-analysis** — CI pipeline that re-annotates when databases update
- **Trait reports** — auto-generated reports on known genotype-phenotype associations
- **API** — programmatic access to variant data

## Tech Stack (planned)

- Python (bioinformatics pipeline)
- Nextflow or Snakemake (workflow orchestration)
- Jupyter notebooks (analysis)
- IGV.js (genome browser)
- AWS S3 or similar for raw data hosting

## Status

🚧 Sequencing ordered. Pipeline development in progress.

## Required Reading

Before you open your own genome:
- Understand GINA protections (and their limits)
- Consider implications for family members who share your variants
- Read about the history of genetic discrimination
- Make an informed choice — this isn't for everyone

## License

Data: CC0 (public domain dedication)
Code: MIT