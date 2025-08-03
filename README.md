# Project: Somatic BRCA1 Variant Calling in a Matched Tumor-Normal Pair

## 1. Scientific Rationale

This project demonstrates a complete bioinformatics workflow for identifying somatic mutations in the *BRCA1* gene from a matched tumor-normal sequencing dataset. Somatic mutations in tumor suppressor genes like *BRCA1* can be key drivers of oncogenesis. This pipeline processes raw sequencing data, performs quality control, alignment, somatic variant calling, and annotation to produce a final, clinically-interpretable list of variants.

The dataset used is from TCGA sample **TCGA-05-4382**:
- **Normal Sample (Blood):** SRR3489371
- **Tumor Sample (Primary Solid Tumor):** SRR3489372

---

## 2. Bioinformatics Workflow

The analysis was performed using a series of best-practice bioinformatics tools:

1.  **Environment Setup:** A dedicated Conda environment () was created to ensure reproducibility.
2.  **Data Acquisition:** Raw data was downloaded from the SRA using . The GRCh38 reference for Chromosome 17 was downloaded from UCSC.
3.  **Quality Control (QC):**  and  were used to assess read quality.  was used to trim low-quality bases.
4.  **Alignment:** Cleaned reads were aligned to the reference using .
5.  **Pre-processing:**  was used to add read groups and mark PCR duplicates.  was used for sorting and indexing.
6.  **Somatic Variant Calling:**  was used in matched tumor-normal mode to call somatic variants in the *BRCA1* gene region.
7.  **Annotation:** Variants were filtered with  and annotated with  to predict their functional impact.

---

## 3. How to Reproduce

To reproduce this analysis, clone this repository and run the main analysis script. All required software can be installed via Conda.

```bash
# Example setup
conda create --name brca_analysis python=3.9
conda activate brca_analysis
conda install -c bioconda -c conda-forge sra-tools fastqc multiqc bwa samtools gatk4 snpeff trimmomatic
# Run the main script
bash scripts/run_analysis.sh
```

---

## 4. Results

The pipeline executed successfully. After annotation and filtering for high-impact mutations, the final analysis revealed **no high-impact or moderate-impact somatic variants** within the coding region of the *BRCA1* gene for this sample. This is a valid and conclusive negative finding. The final annotated VCF file is available in the  directory.

