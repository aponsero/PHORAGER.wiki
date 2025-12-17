# Quick Start Guide

This guide walks you through installing Phorager and running your first analysis, from setup to results.

## Prerequisites

Before starting, ensure you have:

- Linux or macOS operating system
- [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html) (≥ 21.04.0) installed
- Either [Conda/Mamba](https://docs.conda.io/en/latest/) or [Singularity](https://sylabs.io/singularity/) installed
- At least 8 GB RAM (16+ GB recommended)
- Sufficient disk space for databases (~40 GB for all databases)

## Step 1: Get Phorager

Clone the repository:

```bash
git clone https://github.com/aponsero/phorager.git
cd phorager
```

Add Phorager to your PATH:

```bash
# Add to your ~/.bashrc or ~/.bash_profile
export PATH="/path/to/phorager:$PATH"

# Reload your shell configuration
source ~/.bashrc
```

Verify installation:

```bash
phorager --help
```

## Step 2: Configure Phorager

Set your preferred backend and locations:

```bash
# Choose your backend (conda or singularity)
phorager config set --backend conda

# Set database location (adjust path as needed)
phorager config set --db-location /data/phorager/databases

# Set cache location for conda environments or singularity containers
phorager config set --cache-location /data/phorager/cache
```

Verify your configuration:

```bash
phorager config show
```

## Step 3: Install Tools and Databases

Install tools and databases by workflow. You can install all at once or in chunks.

### Option A: Install Everything at Once

```bash
phorager install --tools all --databases all
```

This will install all tools and download all databases (~40 GB total).

### Option B: Install by Sub-Pipeline

**For Bacterial Genome Quality Control:**

```bash
phorager install --tools genome --databases checkm2
```

- Tools: CheckM2, dRep, parsing environment
- Database: CheckM2 (~2.9 GB)

**For Prophage Detection:**

```bash
phorager install --tools prophage --databases genomad,vibrant
```

- Tools: GenoMAD, VIBRANT, parsing environment
- Databases: GenoMAD (~1.4 GB), VIBRANT (~11 GB)

**For Phage Annotation:**

```bash
phorager install --tools annotation --databases checkv,pharokka,phold
```

- Tools: CheckV, Pharokka, Phold, parsing environment
- Databases: CheckV (~6.4 GB), Pharokka (~1.9 GB), Phold (~15 GB)

## Test Your Installation (Optional)

Before running Phorager on your own data, you can validate your installation using the provided test dataset in: 

`PHORAGER/test_set`

The test set contains 6 bacterial genomes selected to check all pipeline components.

### Run the Test Pipeline

Create and run this test script:
```bash
#!/bin/bash

# Set paths
GENOME_DIR="/PATH/to/PHORAGER/test_set"
RESULT_DIR="./phorager_test_results"

# Run bacterial workflow
echo "=== Starting bacterial workflow ==="
phorager bacterial --genome $GENOME_DIR --outdir $RESULT_DIR
echo "Bacterial workflow complete"

# Run prophage workflow
echo "=== Starting prophage workflow ==="
phorager prophage --genome $RESULT_DIR --outdir $RESULT_DIR
echo "Prophage workflow complete"

# Run annotation workflow
echo "=== Starting annotation workflow ==="
phorager annotation --prophage $RESULT_DIR --outdir $RESULT_DIR
echo "Annotation workflow complete"

echo "=== All workflows complete! ==="
```

Save as `test_phorager.sh`, make it executable, and run:
```bash
chmod +x test_phorager.sh
./test_phorager.sh
```

**Key outputs to check:**

1. **Bacterial workflow** (`phorager_test_results/1.Genome_preprocessing/`):
   - `Bacterial_genome_QC.log` - Genome statistics

<img width="343" height="662" alt="genome_test" src="https://github.com/user-attachments/assets/a0284184-7919-4bac-94f4-8301cf58520c" />

2. **Prophage workflow** (`phorager_test_results/2.Prophage_detection/`):
   - `Prophage_detection_summary.log` - prophage detection log

<img width="388" height="290" alt="prophage_test" src="https://github.com/user-attachments/assets/60d53646-a8f9-4f34-92ae-04000a0722f5" />

3. **Annotation workflow** (`phorager_test_results/3.Annotation/`):
   - `Annotation_summary.log` - Annotation log

<img width="444" height="583" alt="Annotation_test" src="https://github.com/user-attachments/assets/a9982074-4367-4c5a-87ac-0b205fd5bef8" />

If your results match the expected outputs, your installation is working correctly! If you encounter discrepancies, check the [Troubleshooting](/aponsero/PHORAGER/wiki/Troubleshooting) page or open a ticket!

## Step 4: Run Your First Analysis

### Prepare Your Data

Organize your bacterial genome files in a directory:

```bash
genomes/
├── genome1.fasta
├── genome2.fasta
└── genome3.fasta
```

Accepted file extensions: `.fa`, `.fasta`, `.fna`

### Run Bacterial Quality Control

Assess genome quality and dereplicate:

```bash
phorager bacterial --genome genomes/ --outdir results
```

This will:
- Evaluate genome completeness and contamination with CheckM2
- Filter genomes (≥95% complete, ≤5% contamination by default)
- Dereplicate redundant genomes with dRep

### Run Prophage Detection

Detect integrated prophages in the high-quality genomes:

```bash
phorager prophage --genome results/ --outdir results/
```

This will:
- Automatically use dereplicated genomes from bacterial workflow
- Detect prophages using GenoMAD and VIBRANT
- Consolidate predictions and extract prophage sequences

### Run Phage Annotation

Annotate and cluster the detected prophages:

```bash
phorager annotation --prophage results/ --outdir results/
```

This will:
- Automatically use prophages from prophage workflow
- Assess quality with CheckV
- Annotate with Pharokka and Phold
- Filter based on structural gene content
- Cluster similar sequences

## Common Customizations

### Adjust Quality Thresholds

```bash
# More stringent bacterial QC
phorager bacterial --genome genomes/ \
  --completeness-threshold 98 \
  --contamination-threshold 2 \
  --outdir bacterial_strict/
```

### Use Only One Prophage Detection Tool

```bash
# GenoMAD only
phorager prophage --genome genomes/ \
  --skip-vibrant \
  --outdir prophage_genomad_only/
```

### Skip Annotation for Rapid Clustering

```bash
# Fast clustering without detailed annotation
phorager annotation --prophage prophages.fasta \
  --skip-detailed-annotation \
  --outdir annotation_fast/
```

### Preview Commands Before Running

```bash
# See what will be executed without running
phorager bacterial --genome genomes/ --dry-run
```

### Specify Thread Count

```bash
# Use 8 threads
phorager bacterial --genome genomes/ --threads 8
```

## Next Steps

Now that you've completed your first analysis, explore:

- **[[Configuration]]** - Advanced configuration options
- **[[Installation]]** - Details on tool and database management
- **[[Bacterial Workflow]]** - In-depth bacterial QC documentation
- **[[Prophage Workflow]]** - Prophage detection parameters
- **[[Annotation Workflow]]** - Annotation and clustering options
- **[[Troubleshooting]]** - Common issues and solutions

## Getting Help

- Use `phorager [command] --help` for command-line help
- Check the command reference pages for detailed parameter information
- Report issues at: `../../issues`
