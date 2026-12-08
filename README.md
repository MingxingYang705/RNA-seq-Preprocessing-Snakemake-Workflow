This repository contains a Snakemake workflow for processing Illumina Paired-End RNA-seq sequencing data, performing quality control, adapter trimming, genome alignment (STAR), and read counting (featureCounts/Subread).

## Directory Structure

Before running the pipeline, organize your project directory as follows:

```text
Project_Name/
├── Snakefile                          # Snakemake workflow file
├── raw_data/                          # Place raw FASTQ files here (e.g., A5555_RNA_01_F20_S48_L007_R1_001.fastq.gz)
├── ref/
│   ├── STAR_INDEX/                    # Place pre-built STAR genome index files here
│   └── Homo_sapiens.GRCh38.100.gtf    # Reference GTF annotation file
├── logs/                              # Execution logs will be generated here
└── results/                           # Output files and read counts will be stored here
```

### Input Naming Convention
The workflow expects Illumina Paired-End sequencing files formatted as:
* `{Sample_Name}_L002_R1_001.fastq.gz`
* `{Sample_Name}_L002_R2_001.fastq.gz`

*(Note: Combine your fastq files if your sequencing data from different lanes before runing the Sankefile.)*

---

## Installation & Setup

### 1. Create a Conda Environment
Create and activate a dedicated Conda environment with Python 3:
```bash
conda create -n snakemake_env python=3
conda activate snakemake_env
```

### 2. Install Dependencies
Install Snakemake along with the required bioinformatics tools via Bioconda/Conda-forge:
```bash
conda install -y -c bioconda -c conda-forge snakemake fastqc cutadapt multiqc trim-galore star subread
```

---

## Usage

### 1. Prepare Input Data and Reference Files
* **Raw Data:** Place all your Illumina paired-end `.fastq.gz` files into the `raw_data/` folder.
* **Reference Genome:** Copy your pre-built STAR index files into `ref/STAR_INDEX/` and ensure `Homo_sapiens.GRCh38.100.gtf` is placed inside `ref/`.

### 2. Run the Workflow
Execute the Snakemake pipeline from the root directory (`Project_Name/`), adjusting `--cores` to match your available CPU resources:
```bash
snakemake --cores 12
```

---

## Outputs

Once the workflow completes successfully:
* **Logs:** Execution logs for each step are saved in the `logs/` directory.
* **Read Counts:** Final gene count matrices are generated in `results/counts/`.


