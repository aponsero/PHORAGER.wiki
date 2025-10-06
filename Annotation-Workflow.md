# Phorager Annotation Workflow

The `phorager annotation` command performs comprehensive prophage annotation, quality assessment, structural gene filtering, and sequence clustering. This analysis can be run on prophage workflow output or standalone prophage sequence files.

## Overview

The annotation workflow performs:
1. **CheckV Quality Assessment** - Evaluates prophage completeness and contamination
2. **Functional Annotation** - Pharokka and PHOLD annotation (optional)
3. **Structural Gene Filtering** - Filters prophages based on structural gene content
4. **Sequence Clustering** - Groups similar prophages using ANI-based clustering
5. **Representative Selection** - Extracts cluster representative sequences

## Command Usage

### Run Annotation Workflow
Annotate and cluster prophage sequences:

```bash
phorager annotation --prophage INPUT [OPTIONS]
```

**Required Parameters:**
- `--prophage PATH` - Input prophage sequences (FASTA file, prophage workflow results, or 2.Prophage_detection/ subdirectory)

**Quality Filtering Parameters:**
- `--min-prophage-length INT` - Minimum prophage length in bp (500-50000, default: 5000)
- `--checkv-quality-levels STR` - Comma-separated CheckV quality levels (default: Complete,High-quality,Medium-quality)

**Annotation Control:**
- `--skip-detailed-annotation` - Skip Pharokka and PHOLD annotation, proceed directly to clustering

**Structural Filtering Parameters** (only valid if NOT skipping annotation):
- `--annotation-filter-mode [pharokka|phold|combined]` - Filtering mode (default: combined)
- `--pharokka-structural-perc FLOAT` - Minimum % structural genes from Pharokka (0-100, default: 10.0)
- `--pharokka-structural-total INT` - Minimum total structural genes from Pharokka (1-20, default: 3)
- `--phold-structural-perc FLOAT` - Minimum % structural genes from PHOLD (0-100, default: 10.0)
- `--phold-structural-total INT` - Minimum total structural genes from PHOLD (1-20, default: 3)

**Clustering Parameters:**
- `--clustering-min-ani FLOAT` - Minimum ANI for clustering (0-100, default: 95.0)
- `--clustering-min-coverage FLOAT` - Minimum coverage for clustering (0-100, default: 85.0)

**General Workflow Parameters:**
- `--outdir PATH` - Output directory (default: results/)
- `--threads INT` - Number of threads to use (default: auto-detected)

**Behavior Options:**
- `--resume` - Resume previous run
- `--dry-run` - Show command without executing

**Examples:**
```bash
# Basic usage with prophage workflow results
phorager annotation --prophage prophage_results/

# Single prophage file with custom output
phorager annotation --prophage prophages.fasta --outdir annotation_results/

# Rapid clustering without detailed annotation
phorager annotation --prophage prophages.fasta --skip-detailed-annotation

# Custom quality filtering
phorager annotation --prophage prophages.fasta \
  --min-prophage-length 10000 \
  --checkv-quality-levels "Complete,High-quality"

# Strict structural filtering with Pharokka only
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode pharokka \
  --pharokka-structural-perc 15.0 \
  --pharokka-structural-total 5

# Custom clustering parameters
phorager annotation --prophage prophages.fasta \
  --clustering-min-ani 98.0 \
  --clustering-min-coverage 90.0

# Specify threads and preview command
phorager annotation --prophage prophages.fasta --threads 8 --dry-run

# Resume interrupted analysis
phorager annotation --prophage prophages.fasta --resume
```

## Input Requirements

### Prophage Input Modes
The annotation workflow intelligently detects and handles three input types:

**Mode 1: Single FASTA File**
```bash
phorager annotation --prophage prophages.fasta
```
- Must have extension: `.fa`, `.fasta`, or `.fna`
- File must exist, be readable, and not empty
- Contains one or more prophage sequences
- Direct analysis of prophage collection

**Mode 2: Prophage Workflow Results**
```bash
phorager annotation --prophage /path/to/prophage_results/
```
- Automatically detects prophage workflow output structure
- Uses merged prophages from: `2.Prophage_detection/All_prophage_sequences.fasta`
- Seamless integration with prophage workflow
- No manual file location needed

**Mode 3: Direct Subdirectory**
```bash
phorager annotation --prophage /path/to/2.Prophage_detection/
```
- Points directly to prophage detection output directory
- Finds `All_prophage_sequences.fasta` within
- Alternative to specifying full workflow path

**Important:** The workflow expects a single merged FASTA file containing all prophage sequences. If you have multiple separate FASTA files, merge them first:
```bash
cat prophage1.fasta prophage2.fasta prophage3.fasta > all_prophages.fasta
phorager annotation --prophage all_prophages.fasta
```

### Prerequisites
Before running the annotation workflow, ensure you have:

1. **Configured backend and locations (optional):**
   ```bash
   phorager config set --backend conda --db-location /data/phorager
   ```

2. **Installed required tools:**
   ```bash
   phorager install --tools annotation
   # Or install individual tools
   phorager install --tools checkv,pharokka,phold
   ```

3. **Installed required databases:**
   ```bash
   # For full annotation
   phorager install --databases checkv,pharokka,phold
   
   # For rapid clustering only (skip annotation)
   phorager install --databases checkv
   ```

## Workflow Parameters

### Quality Filtering
Control which prophages pass initial quality checks:

**Minimum Length Threshold:**
```bash
# Default: 5000 bp
phorager annotation --prophage prophages.fasta

# More permissive (smaller prophages)
phorager annotation --prophage prophages.fasta --min-prophage-length 2000

# More stringent (larger prophages only)
phorager annotation --prophage prophages.fasta --min-prophage-length 10000
```

**CheckV Quality Levels:**
```bash
# Default: Complete, High-quality, Medium-quality
phorager annotation --prophage prophages.fasta

# Only high-confidence prophages
phorager annotation --prophage prophages.fasta \
  --checkv-quality-levels "Complete,High-quality"

# Only complete prophages
phorager annotation --prophage prophages.fasta \
  --checkv-quality-levels "Complete"

# All quality levels (most permissive)
phorager annotation --prophage prophages.fasta \
  --checkv-quality-levels "Complete,High-quality,Medium-quality,Low-quality"
```

**Valid Quality Levels:**
- `Complete` - Full-length prophages
- `High-quality` - >90% complete or circular
- `Medium-quality` - 50-90% complete
- `Low-quality` - <50% complete
- `Not-determined` - Quality could not be determined

### Annotation Control
Choose between full annotation or rapid clustering:

**Full Annotation Pipeline (default):**
```bash
phorager annotation --prophage prophages.fasta
# Runs: CheckV → Pharokka → PHOLD → Filtering → Clustering
```

**Rapid Clustering (skip annotation):**
```bash
phorager annotation --prophage prophages.fasta --skip-detailed-annotation
# Runs: CheckV → Clustering (bypasses Pharokka, PHOLD, and filtering)
```

**Use Cases:**
- **Full annotation**: When you need functional annotation and structural gene filtering
- **Rapid clustering**: When you only need sequence clustering, or already have annotations

### Structural Gene Filtering
Filter prophages based on structural gene content (only when annotation enabled):

**Filter Modes:**
- `pharokka` - Filter using only Pharokka results
- `phold` - Filter using only PHOLD results
- `combined` - Pass if either Pharokka OR PHOLD criteria met (most permissive, default)

**Examples:**
```bash
# Default: combined mode (most permissive)
phorager annotation --prophage prophages.fasta

# Pharokka-only filtering
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode pharokka \
  --pharokka-structural-perc 15.0 \
  --pharokka-structural-total 5

# PHOLD-only filtering
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode phold \
  --phold-structural-perc 12.0 \
  --phold-structural-total 4

# Combined filtering (pass if either tool's criteria met)
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode combined \
  --pharokka-structural-perc 10.0 \
  --pharokka-structural-total 3 \
  --phold-structural-perc 10.0 \
  --phold-structural-total 3
```

**Structural Gene Definition:**
Structural genes include:
- Head and packaging proteins
- Tail proteins
- Connector proteins

**Filtering Logic:**
- Must meet BOTH percentage AND total count thresholds
- `pharokka` mode: Must pass Pharokka thresholds
- `phold` mode: Must pass PHOLD thresholds
- `combined` mode: Must pass either Pharokka OR PHOLD thresholds

### Clustering Parameters
Control sequence clustering and representative selection:

**ANI Threshold (default: 95.0%):**
```bash
# Default clustering (95% ANI)
phorager annotation --prophage prophages.fasta

# More stringent clustering (higher ANI)
phorager annotation --prophage prophages.fasta --clustering-min-ani 98.0

# More permissive clustering (lower ANI)
phorager annotation --prophage prophages.fasta --clustering-min-ani 90.0
```

**Coverage Threshold (default: 85.0%):**
```bash
# Default coverage requirement
phorager annotation --prophage prophages.fasta

# More stringent coverage
phorager annotation --prophage prophages.fasta --clustering-min-coverage 95.0

# More permissive coverage
phorager annotation --prophage prophages.fasta --clustering-min-coverage 75.0
```

**Clustering Behavior:**
- Prophages with ≥ ANI threshold AND ≥ coverage threshold are clustered together
- One representative sequence selected per cluster
- Representatives are longest sequence in each cluster

### Resource Management
Control computational resources:

**Thread Allocation:**
```bash
# Auto-detect available CPUs (recommended)
phorager annotation --prophage prophages.fasta

# Specify thread count
phorager annotation --prophage prophages.fasta --threads 8

# Use all available cores
phorager annotation --prophage prophages.fasta --threads $(nproc)
```

## Output Structure

The annotation workflow creates organized output directories:

```
results/
└── 3.Annotation/
    ├── Anno1_CheckV/
    │   ├── checkv_output/
    │   │   ├── quality_summary.tsv
    │   │   ├── completeness.tsv
    │   │   ├── contamination.tsv
    │   │   ├── viruses.fna
    │   │   └── proviruses.fna
    │   ├── filtered_prophages.fasta
    │   └── filter_summary.txt
    ├── Anno2_SplitSequences/
    │   └── putative_prophage_sequences/
    │       └── [individual_sequence].fasta
    ├── Anno3_Pharokka/
    │   └── [sequence]_pharokka/
    │       ├── pharokka.gbk
    │       ├── pharokka.gff
    │       ├── pharokka.ffn
    │       └── pharokka_cds_functions.tsv
    ├── Anno4_PHOLD/
    │   └── [sequence]_phold/
    │       ├── phold.gbk
    │       ├── phold.gff
    │       └── phold_all_cds_functions.tsv
    ├── Anno5_FilteredResults/
    │   ├── filtered_annotation_output.tsv
    │   └── annotation_filtered_sequences/
    │       ├── filtered_phage_set.fasta
    │       └── [individual_sequence].fasta
    ├── Anno6_Clustering/
    │   ├── blast_db/
    │   ├── phage_blast.tsv
    │   ├── phage_ani.tsv
    │   ├── phage_clusters.tsv
    │   ├── cluster_representatives.tsv
    │   └── cluster_representative_sequences.fasta
    ├── Annotation_summary.log
    ├── Final_representatives.fasta
    └── Cluster_information.tsv
```

### Key Output Files

**CheckV Results (always present):**
- `checkv_output/` - Complete CheckV quality assessment
- `filtered_prophages.fasta` - Prophages passing quality filters
- `filter_summary.txt` - Quality filtering statistics

**Pharokka Results (if annotation enabled):**
- `*_pharokka/pharokka.gbk` - GenBank format with annotations
- `*_pharokka/pharokka_cds_functions.tsv` - CDS functional classifications

**PHOLD Results (if annotation enabled):**
- `*_phold/phold.gbk` - GenBank format with structure predictions
- `*_phold/phold_all_cds_functions.tsv` - CDS functional classifications

**Filtered Results (if annotation enabled):**
- `filtered_annotation_output.tsv` - Structural gene filtering results
- `annotation_filtered_sequences/` - Sequences passing structural filters

**Clustering Results (always present):**
- `phage_blast.tsv` - All-vs-all BLAST results
- `phage_ani.tsv` - Pairwise ANI calculations
- `phage_clusters.tsv` - Cluster assignments
- `cluster_representatives.tsv` - Representative sequence information
- `cluster_representative_sequences.fasta` - Representative sequences

**Summary Files:**
- `Final_representatives.fasta` - Final clustered representative sequences
- `Cluster_information.tsv` - Complete clustering information
- `Annotation_summary.log` - Workflow statistics and overview

## Workflow Logic

### Full Annotation Mode (default)

**Step 1: Quality Assessment (CheckV)**
```
Input: Prophage sequences
Tool: CheckV
Filters: Min length + quality levels
Output: High-quality prophages
```

**Step 2: Sequence Splitting**
```
Input: Filtered prophages
Process: Split into individual sequence files
Output: One FASTA per prophage
```

**Step 3: Functional Annotation (Pharokka)**
```
Input: Individual prophage sequences
Tool: Pharokka with database
Output: Functional annotations per sequence
```

**Step 4: Structure Prediction (PHOLD)**
```
Input: Pharokka GenBank files
Tool: PHOLD with AlphaFold predictions
Output: Structural annotations per sequence
```

**Step 5: Structural Filtering**
```
Input: Pharokka + PHOLD results
Filter: Structural gene thresholds
Output: Prophages with sufficient structural genes
```

**Step 6: Clustering**
```
Input: Filtered prophages
Process: BLAST → ANI calculation → Clustering
Output: Cluster representatives
```

### Rapid Clustering Mode (--skip-detailed-annotation)

**Step 1: Quality Assessment (CheckV)**
```
Input: Prophage sequences
Tool: CheckV
Filters: Min length + quality levels
Output: High-quality prophages
```

**Step 2: Clustering**
```
Input: CheckV-filtered prophages
Process: BLAST → ANI calculation → Clustering
Output: Cluster representatives
```

## Configuration Integration

### Backend Selection
The workflow uses your configured backend:

**Singularity (default):**
```bash
phorager config set --backend singularity
phorager annotation --prophage prophages.fasta
```

**Conda:**
```bash
phorager config set --backend conda
phorager annotation --prophage prophages.fasta
```

### Location Settings
Uses configured or default locations:

```bash
# Set custom locations
phorager config set --db-location /data/phorager --cache-location /tmp/cache

# Check current configuration
phorager config show

# Workflow uses these settings automatically
phorager annotation --prophage prophages.fasta
```

### Database Validation
Pre-flight checks ensure databases exist:

**Full Annotation Mode:**
```bash
# Requires: CheckV, Pharokka, PHOLD
# If databases missing, clear error message:
# Error: Missing required databases:
#   - CheckV: /data/phorager/checkv_database not found
#   - Pharokka: /data/phorager/pharokka_database not found
# Install missing databases with:
#   phorager install --databases checkv,pharokka,phold
```

**Rapid Clustering Mode:**
```bash
# Requires: CheckV only
# If database missing:
# Error: Missing required databases:
#   - CheckV: /data/phorager/checkv_database not found
# Install missing database with:
#   phorager install --databases checkv
```

### Parameter Precedence
Parameters are resolved in order:
1. **Command-line arguments** (highest priority)
2. **User configuration file**
3. **Nextflow pipeline defaults** (lowest priority)

## Dry-Run Functionality

Preview exactly what will be executed:

```bash
phorager annotation --prophage prophages.fasta --dry-run
```

**Example Dry-Run Output:**
```
Annotation Workflow - Dry Run
==============================

Input Detection:
  ✓ Single FASTA file detected
  Input: /path/to/prophages.fasta

Configuration:
  Backend: conda
  Database location: /data/phorager
  Cache location: /data/phorager/cache
  Output directory: results/
  Threads: 16 (auto-detected)

Quality Filtering (CheckV):
  Min prophage length: 5000 bp
  Quality levels: Complete, High-quality, Medium-quality

Annotation Pipeline:
  ✓ CheckV - Quality assessment
  ✓ Pharokka - Functional annotation
  ✓ PHOLD - Structure prediction
  ✓ Structural filtering (combined mode)
  ✓ ANI clustering

Structural Filtering:
  Mode: combined (pass if Pharokka OR PHOLD criteria met)
  Pharokka thresholds: ≥10.0% structural genes AND ≥3 total
  PHOLD thresholds: ≥10.0% structural genes AND ≥3 total

Clustering Parameters:
  Min ANI: 95.0%
  Min coverage: 85.0%

Databases Required:
  ✓ CheckV: /data/phorager/checkv_database
  ✓ Pharokka: /data/phorager/pharokka_database
  ✓ PHOLD: /data/phorager/phold_database

Nextflow Command:
  nextflow run main.nf --workflow annotation --prophage /path/to/prophages.fasta --outdir results/ --database_location /data/phorager --conda_cache_dir /data/phorager/cache --min_prophage_length 5000 --checkv_quality_levels Complete,High-quality,Medium-quality --annotation_filter_mode combined --pharokka_structural_perc 10.0 --pharokka_structural_total 3 --phold_structural_perc 10.0 --phold_structural_total 3 --clustering_min_ani 95.0 --clustering_min_coverage 85.0 --threads 16
```

**Example with --skip-detailed-annotation:**
```
Annotation Pipeline:
  ✓ CheckV - Quality assessment
  ✗ Pharokka - Skipped (--skip-detailed-annotation)
  ✗ PHOLD - Skipped (--skip-detailed-annotation)
  ✗ Structural filtering - Skipped (--skip-detailed-annotation)
  ✓ ANI clustering (CheckV-filtered sequences)

Databases Required:
  ✓ CheckV: /data/phorager/checkv_database
```

## Examples and Use Cases

### Basic Annotation and Clustering
```bash
# Standard full annotation
phorager annotation --prophage prophages.fasta
```

### Rapid Clustering Without Annotation
```bash
# Skip time-intensive annotation steps
phorager annotation --prophage prophages.fasta --skip-detailed-annotation
```

### Integration with Prophage Workflow
```bash
# Step 1: Detect prophages
phorager prophage --genome genomes/ --outdir prophage_results/

# Step 2: Annotate and cluster prophages
phorager annotation --prophage prophage_results/ --outdir annotation_results/
```

### Strict Quality Filtering
```bash
# Only complete, high-quality prophages
phorager annotation --prophage prophages.fasta \
  --min-prophage-length 10000 \
  --checkv-quality-levels "Complete,High-quality"
```

### Custom Structural Filtering
```bash
# Strict Pharokka-based filtering
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode pharokka \
  --pharokka-structural-perc 20.0 \
  --pharokka-structural-total 5

# Permissive combined filtering
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode combined \
  --pharokka-structural-perc 5.0 \
  --pharokka-structural-total 2 \
  --phold-structural-perc 5.0 \
  --phold-structural-total 2
```

### Fine-Tuned Clustering
```bash
# Species-level clustering (high ANI)
phorager annotation --prophage prophages.fasta \
  --clustering-min-ani 99.0 \
  --clustering-min-coverage 95.0

# Genus-level clustering (moderate ANI)
phorager annotation --prophage prophages.fasta \
  --clustering-min-ani 90.0 \
  --clustering-min-coverage 80.0
```

### Resource-Constrained Environment
```bash
# Limit thread usage on shared system
phorager annotation --prophage prophages.fasta \
  --skip-detailed-annotation \
  --threads 4
```

### Development and Testing
```bash
# Test parameters without execution
phorager annotation --prophage prophages.fasta \
  --min-prophage-length 10000 \
  --clustering-min-ani 98.0 \
  --dry-run
```

### Resume Interrupted Analysis
```bash
# Continue from where analysis stopped
phorager annotation --prophage prophages.fasta --resume
```

## Common Workflows

### First-Time Annotation Analysis
```bash
# 1. Check prerequisites
phorager config show
phorager install --list-available

# 2. Install if needed
phorager install --tools annotation --databases checkv,pharokka,phold

# 3. Preview analysis
phorager annotation --prophage prophages.fasta --dry-run

# 4. Run analysis
phorager annotation --prophage prophages.fasta
```

### Complete Bacterial-to-Annotation Pipeline
```bash
# Full pipeline from genomes to annotated, clustered prophages

# Step 1: Bacterial QC
phorager bacterial --genome raw_genomes/ \
  --completeness-threshold 95 \
  --contamination-threshold 5 \
  --outdir step1_bacterial/

# Step 2: Prophage detection on QC-passed genomes
phorager prophage --genome step1_bacterial/ \
  --genomad-preset conservative \
  --outdir step2_prophage/

# Step 3: Prophage annotation and clustering
phorager annotation --prophage step2_prophage/ \
  --outdir step3_annotation/
```

### Filter Mode Comparison
```bash
# Compare different filtering strategies

# Pharokka-only
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode pharokka \
  --outdir pharokka_filtered/

# PHOLD-only
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode phold \
  --outdir phold_filtered/

# Combined (most permissive)
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode combined \
  --outdir combined_filtered/
```

### Quality Level Comparison
```bash
# Strict quality filtering
phorager annotation --prophage prophages.fasta \
  --checkv-quality-levels "Complete" \
  --outdir complete_only/

# Moderate quality filtering
phorager annotation --prophage prophages.fasta \
  --checkv-quality-levels "Complete,High-quality" \
  --outdir high_quality/

# Permissive quality filtering
phorager annotation --prophage prophages.fasta \
  --checkv-quality-levels "Complete,High-quality,Medium-quality,Low-quality" \
  --outdir all_quality/
```

### Clustering Threshold Sweep
```bash
# Test different clustering stringencies
for ani in 90 95 99; do
  phorager annotation --prophage prophages.fasta \
    --clustering-min-ani $ani \
    --outdir clustering_ani${ani}/
done
```

## Input Validation

The annotation command validates all inputs before execution:

### Prophage Input Validation
```bash
# Valid single file
phorager annotation --prophage prophages.fasta ✓

# Valid prophage workflow results
phorager annotation --prophage prophage_results/ ✓

# Valid direct subdirectory
phorager annotation --prophage prophage_results/2.Prophage_detection/ ✓

# Invalid extension
phorager annotation --prophage prophages.txt ✗
# Error: Invalid file extension: .txt. Must be .fa, .fasta, or .fna

# Non-existent path
phorager annotation --prophage missing.fasta ✗
# Error: Input path does not exist: missing.fasta

# Empty file
phorager annotation --prophage empty.fasta ✗
# Error: Input file is empty: empty.fasta

# Directory with multiple FASTA files
phorager annotation --prophage multiple_files/ ✗
# Error: Directory contains multiple FASTA files (3 files found).
# Annotation workflow requires a single merged prophage file.
# Please use the prophage workflow output or merge sequences into a single file.
```

### Quality Parameter Validation
```bash
# Valid min-length
phorager annotation --prophage prophages.fasta --min-prophage-length 5000 ✓

# Min-length too small
phorager annotation --prophage prophages.fasta --min-prophage-length 100 ✗
# Error: Minimum prophage length must be at least 500 bp (got: 100)

# Min-length too large
phorager annotation --prophage prophages.fasta --min-prophage-length 100000 ✗
# Error: Minimum prophage length cannot exceed 50000 bp (got: 100000)

# Valid quality levels
phorager annotation --prophage prophages.fasta \
  --checkv-quality-levels "Complete,High-quality" ✓

# Invalid quality level
phorager annotation --prophage prophages.fasta \
  --checkv-quality-levels "Complete,Invalid" ✗
# Error: Invalid CheckV quality level: 'Invalid'.
# Valid levels are: Complete, High-quality, Medium-quality, Low-quality, Not-determined
```

### Annotation Parameter Validation
```bash
# Valid: skip annotation (no filtering parameters)
phorager annotation --prophage prophages.fasta --skip-detailed-annotation ✓

# Invalid: skip annotation + filter mode
phorager annotation --prophage prophages.fasta \
  --skip-detailed-annotation --annotation-filter-mode pharokka ✗
# Error: Cannot specify --annotation-filter-mode when using --skip-detailed-annotation.
# Structural filtering requires annotation.

# Invalid: skip annotation + structural parameters
phorager annotation --prophage prophages.fasta \
  --skip-detailed-annotation --pharokka-structural-perc 15.0 ✗
# Error: Cannot specify --pharokka-structural-perc when using --skip-detailed-annotation.
# Remove --skip-detailed-annotation or remove structural parameters.

# Invalid: pharokka mode + phold parameters
phorager annotation --prophage prophages.fasta \
  --annotation-filter-mode pharokka --phold-structural-perc 15.0 ✗
# Error: Cannot specify PHOLD structural parameters when filter mode is 'pharokka'.
# Change to 'phold' or 'combined', or remove PHOLD parameters.
```

### Clustering Parameter Validation
```bash
# Valid clustering parameters
phorager annotation --prophage prophages.fasta \
  --clustering-min-ani 95.0 --clustering-min-coverage 85.0 ✓

# Invalid ANI (too high)
phorager annotation --prophage prophages.fasta --clustering-min-ani 150.0 ✗
# Error: Clustering ANI must be between 0 and 100 (got: 150.0)

# Invalid coverage (negative)
phorager annotation --prophage prophages.fasta --clustering-min-coverage -10.0 ✗
# Error: Clustering coverage must be between 0 and 100 (got: -10.0)
```

## Troubleshooting

### Common Issues

**Missing prophage argument:**
```bash
phorager annotation
# Error: the following arguments are required: --prophage
```
Solution: Always specify `--prophage` parameter

**Invalid prophage input:**
```bash
phorager annotation --prophage data.txt
# Error: Invalid file extension: .txt
```
Solution: Use `.fa`, `.fasta`, or `.fna` files

**Directory with multiple files:**
```bash
phorager annotation --prophage multiple_fastas/
# Error: Directory contains multiple FASTA files.
# Annotation workflow requires a single merged prophage file.
```
Solution: Merge FASTA files or use prophage workflow output

**Missing tools/databases:**
```bash
phorager annotation --prophage prophages.fasta
# Error: Missing required databases:
#   - CheckV: /data/phorager/checkv_database not found
#   - Pharokka: /data/phorager/pharokka_database not found
#   - PHOLD: /data/phorager/phold_database not found
```
Solution: Install required databases:
```bash
phorager install --databases checkv,pharokka,phold
```

**Parameter conflicts:**
```bash
phorager annotation --prophage prophages.fasta \
  --skip-detailed-annotation --annotation-filter-mode pharokka
# Error: Cannot specify --annotation-filter-mode when using --skip-detailed-annotation
```
Solution: Remove conflicting parameters or enable annotation

**No prophages pass filtering:**
```bash
# If CheckV filters out all sequences:
# Check: filter_summary.txt in Anno1_CheckV/
# Solution: Lower min-prophage-length or add more quality levels

# If structural filtering removes all sequences:
# Check: filtered_annotation_output.tsv in Anno5_FilteredResults/
# Solution: Lower structural thresholds or use --skip-detailed-annotation
```

### Output Issues

**No representatives generated:**
```bash
# Check if sequences passed quality filtering
# Review: Anno1_CheckV/filter_summary.txt

# Check if sequences passed structural filtering
# Review: Anno5_FilteredResults/filtered_annotation_output.tsv

# Solution: Adjust filtering thresholds
```

**Incomplete results:**
```bash
# Use resume to continue from interruption
phorager annotation --prophage prophages.fasta --resume
```

## Tips and Best Practices

1. **Use dry-run first** - Always preview with `--dry-run` before execution
2. **Check prerequisites** - Verify tools and databases are installed
3. **Start with defaults** - Default parameters work well for most datasets
4. **Consider skip-annotation** - Use for rapid clustering of large datasets
5. **Integrate with prophage workflow** - Use workflow output for seamless processing
6. **Monitor quality filtering** - Review CheckV filter_summary.txt
7. **Adjust thresholds iteratively** - Start strict, relax if needed
8. **Use combined filter mode** - Most permissive, good default choice
9. **Resume interrupted runs** - Use `--resume` for long analyses
10. **Organize outputs** - Use descriptive output directory names

## Exit Codes

The annotation command returns standard exit codes:
- **0**: Success - workflow completed successfully
- **1**: Failure - validation error, execution failure, or user error

Check exit code with: `echo $?` after running the command.

## Integration with Other Workflows

The annotation workflow integrates seamlessly with other analyses:

### Upstream Integration (Prophage Workflow)
```bash
# Automatic detection of prophage results
phorager prophage --genome genomes/ --outdir prophage_results/
phorager annotation --prophage prophage_results/ --outdir annotation_results/
```

### Complete Pipeline Integration
```bash
# Full pipeline: bacterial QC → prophage detection → annotation
phorager bacterial --genome raw_genomes/ --outdir results/
phorager prophage --genome results/ --outdir results/
phorager annotation --prophage results/ --outdir results/
```

### Downstream Analysis
The annotation outputs can be used for:
- Phylogenetic analysis using representative sequences
- Comparative genomics using annotated prophages
- Host-virus interaction studies
- Prophage diversity assessment