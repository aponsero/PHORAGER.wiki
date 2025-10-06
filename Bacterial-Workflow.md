# Phorager Bacterial Workflow

The `phorager bacterial` command runs bacterial genome quality control analysis using CheckM2, filtering, and dRep dereplication. This is typically the first analysis step after installing the required tools and databases.

## Overview

The bacterial workflow performs three main steps:
1. **Quality Assessment** - CheckM2 evaluates genome completeness and contamination
2. **Filtering** - Removes low-quality genomes based on thresholds
3. **Dereplication** - dRep removes redundant genomes (if >1 genome passes filtering)

## Command Usage

### Run Bacterial Workflow
Analyze bacterial genomes for quality control:

```bash
phorager bacterial --genome INPUT [OPTIONS]
```

**Required Parameters:**
- `--genome PATH` - Input genome file or directory

**Optional Workflow Parameters:**
- `--completeness-threshold FLOAT` - CheckM2 completeness threshold (0-100, default: 95)
- `--contamination-threshold FLOAT` - CheckM2 contamination threshold (0-100, default: 5)
- `--drep-ani-threshold FLOAT` - dRep ANI threshold (0-1, default: 0.999)
- `--outdir PATH` - Output directory (default: results/)
- `--threads INT` - Number of threads to use (default: auto-detected)

**Behavior Options:**
- `--resume` - Resume previous run
- `--dry-run` - Show command without executing

**Examples:**
```bash
# Basic usage with genome directory
phorager bacterial --genome /path/to/genomes

# Single genome file with custom output directory
phorager bacterial --genome genome.fasta --outdir bacterial_results/

# Custom quality thresholds
phorager bacterial --genome genomes/ --completeness-threshold 90 --contamination-threshold 10

# Specify thread count and preview command
phorager bacterial --genome genomes/ --threads 8 --dry-run

# Resume interrupted analysis
phorager bacterial --genome genomes/ --resume
```

## Input Requirements

### Genome Input
The bacterial workflow accepts two types of input:

**Single Genome File:**
```bash
phorager bacterial --genome genome.fasta
```
- Must have extension: `.fa`, `.fasta`, or `.fna`
- File must exist and be readable

**Directory of Genomes:**
```bash
phorager bacterial --genome /path/to/genomes/
```
- Directory must contain files with extensions: `.fa`, `.fasta`, or `.fna`
- Can mix different extensions in same directory
- Empty directories are rejected

### Prerequisites
Before running the bacterial workflow, ensure you have:

1. **Configured backend and locations:**
   ```bash
   phorager config set --backend conda --db-location /data/phorager
   ```

2. **Installed required tools:**
   ```bash
   phorager install --tools genome
   ```

3. **Installed CheckM2 database:**
   ```bash
   phorager install --databases checkm2
   ```

## Workflow Parameters

### Quality Thresholds
Control which genomes are considered high-quality:

**Completeness Threshold (default: 95):**
- Range: 0-100 (percentage)
- Higher values = more stringent quality requirements
- Genomes below threshold are filtered out

**Contamination Threshold (default: 5):**
- Range: 0-100 (percentage)
- Lower values = more stringent quality requirements
- Genomes above threshold are filtered out

**Examples:**
```bash
# Relaxed quality requirements
phorager bacterial --genome genomes/ --completeness-threshold 80 --contamination-threshold 15

# Strict quality requirements
phorager bacterial --genome genomes/ --completeness-threshold 98 --contamination-threshold 2
```

### Dereplication Settings
Control how similar genomes are clustered:

**ANI Threshold (default: 0.999):**
- Range: 0-1 (decimal)
- Higher values = more similar genomes kept separate
- Lower values = more aggressive dereplication

**Examples:**
```bash
# More aggressive dereplication (remove more similar genomes)
phorager bacterial --genome genomes/ --drep-ani-threshold 0.95

# Conservative dereplication (keep more genomes)
phorager bacterial --genome genomes/ --drep-ani-threshold 0.999
```

### Resource Management
Control computational resources:

**Thread Allocation:**
```bash
# Let system auto-detect available CPUs (recommended)
phorager bacterial --genome genomes/

# Specify thread count
phorager bacterial --genome genomes/ --threads 8

# Use all available cores explicitly
phorager bacterial --genome genomes/ --threads $(nproc)
```

**Resource Behavior:**
- **Default**: Automatically detects available CPUs in execution environment
- **User Override**: Validates positive integers, no artificial limits
- **Tool Allocation**: CheckM2 and dRep use specified threads, utilities use 1 thread
- **Memory Management**: Tools manage their own memory requirements

## Output Structure

The bacterial workflow creates organized output directories:

```
results/
└── 1.Genome_preprocessing/
    ├── Bact1_CheckM2/
    │   ├── checkm2_output/
    │   └── quality_report.tsv
    ├── Bact2_FilteredGenomes/
    │   ├── passed_genomes.txt
    │   └── failed_genomes.txt
    ├── Bact3_dRep/
    │   └── drep_output/
    │       └── dereplicated_genomes/
    └── Bacterial_genome_QC.log
```

### Key Output Files

**Quality Assessment:**
- `quality_report.tsv` - CheckM2 completeness and contamination scores
- `checkm2_output/` - Full CheckM2 analysis results

**Filtering Results:**
- `passed_genomes.txt` - List of genomes meeting quality thresholds
- `failed_genomes.txt` - List of genomes failing quality thresholds

**Dereplication:**
- `dereplicated_genomes/` - Final set of non-redundant genomes
- `drep_output/` - Complete dRep analysis including comparisons and clustering

**Summary:**
- `Bacterial_genome_QC.log` - Comprehensive workflow summary with statistics

## Workflow Logic

### Step 1: Quality Assessment
CheckM2 evaluates each genome:
```
Input: All genome files
Tool: CheckM2 with specified threads
Output: Completeness and contamination percentages
```

### Step 2: Quality Filtering
Filter genomes based on thresholds:
```
Criteria: 
  - Completeness ≥ completeness_threshold
  - Contamination ≤ contamination_threshold
  
Results:
  - Passed genomes → proceed to dereplication
  - Failed genomes → excluded from analysis
```

### Step 3: Dereplication Logic
dRep behavior depends on filtering results:

**No genomes pass filtering:**
- dRep is skipped
- Summary reports 0 final genomes

**Exactly 1 genome passes:**
- dRep is skipped (no comparisons needed)
- Summary reports 1 final genome

**Multiple genomes pass (≥2):**
- dRep runs full analysis
- Clusters genomes by ANI threshold
- Keeps best representative from each cluster

## Configuration Integration

### Backend Selection
The workflow uses your configured backend:

**Singularity (default):**
```bash
phorager config set --backend singularity
phorager bacterial --genome genomes/
```

**Conda:**
```bash
phorager config set --backend conda
phorager bacterial --genome genomes/
```

### Location Settings
Uses configured or default locations:

```bash
# Set custom locations
phorager config set --db-location /data/phorager --cache-location /tmp/cache

# Check current configuration
phorager config show

# Workflow uses these settings automatically
phorager bacterial --genome genomes/
```

### Parameter Precedence
Parameters are resolved in order:
1. **Command-line arguments** (highest priority)
2. **User configuration file**
3. **Nextflow pipeline defaults** (lowest priority)

## Dry-Run Functionality

Preview exactly what will be executed:

```bash
phorager bacterial --genome /path/to/genomes --dry-run
```

**Example Dry-Run Output:**
```
Phorager Bacterial Workflow Plan
==================================

Configuration:
  Backend: conda
  Database location: /data/phorager/databases
  Cache location: (pipeline default)

Input:
  Genome directory: /path/to/genomes (5 files found)

Workflow Parameters:
  Completeness threshold: 95.0%
  Contamination threshold: 5.0%
  dRep ANI threshold: 0.999
  Output directory: results/
  Threads: (using Nextflow default - auto-detected)

Nextflow command that would be executed:
  nextflow run main.nf -profile conda --workflow bacterial --genome /path/to/genomes --outdir results/ --database_location /data/phorager/databases --completeness_threshold 95.0 --contamination_threshold 5.0 --drep_ani_threshold 0.999 --conda_cache_dir /tmp/cache

NOTE: This is a dry-run. Use without --dry-run to execute.
```

## Examples and Use Cases

### Basic Quality Control
```bash
# Standard quality control with defaults
phorager bacterial --genome genomes/
```

### Project-Specific Analysis
```bash
# Custom output directory and relaxed thresholds
phorager bacterial --genome project_genomes/ \
  --outdir project_results/ \
  --completeness-threshold 85 \
  --contamination-threshold 10
```

### High-Quality Dataset Preparation
```bash
# Strict quality requirements for publication
phorager bacterial --genome raw_genomes/ \
  --completeness-threshold 98 \
  --contamination-threshold 1 \
  --drep-ani-threshold 0.95
```

### Resource-Constrained Environment
```bash
# Limit thread usage on shared system
phorager bacterial --genome genomes/ --threads 4
```

### Development and Testing
```bash
# Test parameters without execution
phorager bacterial --genome test_genomes/ \
  --completeness-threshold 90 \
  --contamination-threshold 8 \
  --dry-run
```

### Resume Interrupted Analysis
```bash
# Continue from where analysis stopped
phorager bacterial --genome genomes/ --resume
```

## Common Workflows

### First-Time Analysis
```bash
# 1. Check prerequisites
phorager config show
phorager install --list-available

# 2. Install if needed
phorager install --tools genome --databases checkm2

# 3. Preview analysis
phorager bacterial --genome genomes/ --dry-run

# 4. Run analysis
phorager bacterial --genome genomes/
```

### Comparative Analysis
```bash
# Dataset A - strict quality
phorager bacterial --genome datasetA/ \
  --outdir results_strict/ \
  --completeness-threshold 95 \
  --contamination-threshold 5

# Dataset A - relaxed quality
phorager bacterial --genome datasetA/ \
  --outdir results_relaxed/ \
  --completeness-threshold 80 \
  --contamination-threshold 15
```

### Batch Processing
```bash
# Process multiple datasets
for dataset in dataset1 dataset2 dataset3; do
  phorager bacterial --genome $dataset/ --outdir results_$dataset/
done
```

### Different Dereplication Stringency
```bash
# Conservative dereplication (keep more genomes)
phorager bacterial --genome genomes/ \
  --outdir conservative_derep/ \
  --drep-ani-threshold 0.999

# Aggressive dereplication (remove more genomes)  
phorager bacterial --genome genomes/ \
  --outdir aggressive_derep/ \
  --drep-ani-threshold 0.95
```

## Input Validation

The bacterial command validates all inputs before execution:

### Genome Input Validation
```bash
# Valid single file
phorager bacterial --genome genome.fasta ✓

# Valid directory
phorager bacterial --genome genomes/ ✓

# Invalid extension
phorager bacterial --genome genome.txt ✗
# Error: Invalid genome file extension. Must end with .fa, .fasta, or .fna

# Non-existent path
phorager bacterial --genome missing/ ✗
# Error: Genome path does not exist: missing/

# Empty directory
phorager bacterial --genome empty_dir/ ✗
# Error: No genome files found in directory
```

### Parameter Validation
```bash
# Valid thresholds
phorager bacterial --genome genomes/ --completeness-threshold 85 ✓

# Invalid completeness threshold
phorager bacterial --genome genomes/ --completeness-threshold 150 ✗
# Error: Completeness threshold must be between 0 and 100, got 150.0

# Invalid ANI threshold
phorager bacterial --genome genomes/ --drep-ani-threshold 1.5 ✗
# Error: dRep ANI threshold must be between 0 and 1, got 1.5

# Invalid thread count
phorager bacterial --genome genomes/ --threads -5 ✗
# Error: Thread count must be a positive integer
```

## Troubleshooting

### Common Issues

**Missing genome argument:**
```bash
phorager bacterial
# Error: the following arguments are required: --genome
```
Solution: Always specify `--genome` parameter

**Invalid genome files:**
```bash
phorager bacterial --genome data.txt
# Error: Invalid genome file extension
```
Solution: Use `.fa`, `.fasta`, or `.fna` files

**Missing tools/databases:**
```bash
phorager bacterial --genome genomes/
# Nextflow error: CheckM2 not found
```
Solution: Install required components:
```bash
phorager install --tools genome --databases checkm2
```

**Resource errors:**
```bash
# Error: Process requirement exceeds available CPUs -- req: 16; avail: 4
```
Solution: Specify appropriate thread count:
```bash
phorager bacterial --genome genomes/ --threads 4
```

**Configuration issues:**
```bash
# Error: Database location does not exist
```
Solution: Check and fix configuration:
```bash
phorager config show
phorager config set --db-location /correct/path
```

### Output Directory Issues

**Permission denied:**
```bash
# Error: Could not create output directory
```
Solution: Use writable location:
```bash
phorager bacterial --genome genomes/ --outdir ~/results/
```

**Existing output directory:**
```bash
# Warning: Using existing output directory: results/
```
This is normal - the workflow will use the existing directory.

### Backend-Specific Issues

**Conda environment issues:**
```bash
# Switch to singularity if conda has problems
phorager config set --backend singularity
phorager bacterial --genome genomes/
```

**Singularity container issues:**
```bash
# Switch to conda if singularity has problems
phorager config set --backend conda
phorager bacterial --genome genomes/
```

### Performance Issues

**Slow CheckM2:**
- CheckM2 requires substantial memory for database loading
- Consider reducing thread count if memory is limited
- Ensure CheckM2 database is properly installed

**dRep memory usage:**
- dRep memory usage scales with number of genomes
- For large datasets (>100 genomes), monitor memory usage
- Consider running on high-memory systems for large datasets

## Tips and Best Practices

1. **Use dry-run first** - Always preview with `--dry-run` before execution
2. **Check prerequisites** - Verify tools and databases are installed
3. **Start with defaults** - Default parameters work well for most datasets
4. **Monitor resources** - Watch memory usage with large genome sets
5. **Validate inputs** - Ensure genome files have correct extensions
6. **Use appropriate thresholds** - Adjust quality thresholds based on your requirements
7. **Resume interrupted runs** - Use `--resume` for failed analyses
8. **Organize outputs** - Use descriptive output directory names
9. **Test with small datasets** - Validate parameters on subset before full analysis
10. **Check output summary** - Review `Bacterial_genome_QC.log` for results overview

## Exit Codes

The bacterial command returns standard exit codes:
- **0**: Success - workflow completed successfully
- **1**: Failure - validation error, execution failure, or user error

Check exit code with: `echo $?` after running the command.

## Integration with Other Workflows

The bacterial workflow output can be used as input for subsequent analyses:

**Prophage Detection:**
```bash
# Use dereplicated genomes for prophage analysis
phorager bacterial --genome raw_genomes/ --outdir bacterial_results/
# Next: phorager prophage --genome bacterial_results/1.Genome_preprocessing/Bact3_dRep/drep_output/dereplicated_genomes/
```
