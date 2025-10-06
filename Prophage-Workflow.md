# Phorager Prophage Workflow

The `phorager prophage` command detects integrated prophages (proviruses) in bacterial genomes using GenoMAD and VIBRANT. This analysis can be run on raw genomes or integrated seamlessly with bacterial workflow output.

## Overview

The prophage workflow performs comprehensive prophage detection:
1. **GenoMAD Detection** - Machine learning-based virus and prophage identification
2. **VIBRANT Detection** - HMM-based prophage detection using protein profiles
3. **Result Consolidation** - Merges overlapping predictions from both tools
4. **Sequence Extraction** - Extracts prophage sequences based on predicted coordinates

## Command Usage

### Run Prophage Detection
Detect prophages in bacterial genomes:

```bash
phorager prophage --genome INPUT [OPTIONS]
```

**Required Parameters:**
- `--genome PATH` - Input genome file, directory, or bacterial workflow results

**Tool Selection:**
- `--skip-genomad` - Disable GenoMAD prophage detection
- `--skip-vibrant` - Disable VIBRANT prophage detection
- Note: At least one tool must remain enabled

**Tool-Specific Parameters:**
- `--genomad-preset [default|conservative|relaxed]` - GenoMAD sensitivity preset
- `--vibrant-min-length INT` - VIBRANT minimum scaffold length (500-50000 bp)

**General Workflow Parameters:**
- `--outdir PATH` - Output directory (default: results/)
- `--threads INT` - Number of threads to use (default: auto-detected)

**Behavior Options:**
- `--resume` - Resume previous run
- `--dry-run` - Show command without executing

**Examples:**
```bash
# Basic usage with genome directory
phorager prophage --genome /path/to/genomes

# Single genome file with custom output
phorager prophage --genome genome.fasta --outdir prophage_results/

# Use only GenoMAD with conservative preset
phorager prophage --genome genomes/ --skip-vibrant --genomad-preset conservative

# Use only VIBRANT with custom min-length
phorager prophage --genome genomes/ --skip-genomad --vibrant-min-length 2000

# Specify threads and preview command
phorager prophage --genome genomes/ --threads 8 --dry-run

# Resume interrupted analysis
phorager prophage --genome genomes/ --resume
```

## Input Requirements

### Genome Input Modes
The prophage workflow intelligently detects and handles three input types:

**Mode 1: Single Genome File**
```bash
phorager prophage --genome genome.fasta
```
- Must have extension: `.fa`, `.fasta`, or `.fna`
- File must exist and be readable
- Direct analysis of single genome

**Mode 2: Directory of Genomes**
```bash
phorager prophage --genome /path/to/genomes/
```
- Directory must contain files with extensions: `.fa`, `.fasta`, or `.fna`
- Can mix different extensions in same directory
- Analyzes all genomes in directory

**Mode 3: Bacterial Workflow Results**
```bash
phorager prophage --genome /path/to/bacterial_results/
```
- Automatically detects bacterial workflow output structure
- Uses dereplicated genomes from: `1.Genome_preprocessing/Bact3_dRep/drep_output/dereplicated_genomes/`
- Seamless integration with bacterial workflow

### Prerequisites
Before running the prophage workflow, ensure you have:

1. **Configured backend and locations (optional):**
   ```bash
   phorager config set --backend conda --db-location /data/phorager
   ```

2. **Installed required tools:**
   ```bash
   phorager install --tools prophage
   # Or install individual tools
   phorager install --tools genomad,vibrant
   ```

3. **Installed required databases:**
   ```bash
   phorager install --databases genomad,vibrant
   # Or install individual databases
   phorager install --databases genomad  # GenoMAD only
   phorager install --databases vibrant  # VIBRANT only
   ```

## Workflow Parameters

### Tool Selection
Control which prophage detection tools run:

**Default Behavior (both tools enabled):**
```bash
phorager prophage --genome genomes/
# Runs both GenoMAD and VIBRANT
```

**GenoMAD Only:**
```bash
phorager prophage --genome genomes/ --skip-vibrant
```

**VIBRANT Only:**
```bash
phorager prophage --genome genomes/ --skip-genomad
```

**Validation:**
- At least one tool must remain enabled
- Cannot skip both tools simultaneously
- Tool-specific parameters require tool to be enabled

### GenoMAD Parameters
Control GenoMAD detection sensitivity:

**Sensitivity Presets:**
- `default` - Balanced sensitivity and specificity (recommended)
- `conservative` - Higher confidence, may miss some prophages
- `relaxed` - More sensitive, may include false positives

**Examples:**
```bash
# Default preset (recommended for most cases)
phorager prophage --genome genomes/ --genomad-preset default

# Conservative preset (high-confidence predictions)
phorager prophage --genome genomes/ --genomad-preset conservative

# Relaxed preset (maximum sensitivity)
phorager prophage --genome genomes/ --genomad-preset relaxed
```

### VIBRANT Parameters
Control VIBRANT detection parameters:

**Minimum Scaffold Length (default: 1000 bp):**
- Range: 500-50000 bp
- Shorter scaffolds may produce unreliable predictions
- Longer minimum reduces false positives

**Examples:**
```bash
# Default length (1000 bp)
phorager prophage --genome genomes/

# Analyze shorter scaffolds
phorager prophage --genome genomes/ --vibrant-min-length 500

# More stringent filtering
phorager prophage --genome genomes/ --vibrant-min-length 5000
```

### Resource Management
Control computational resources:

**Thread Allocation:**
```bash
# Auto-detect available CPUs (recommended)
phorager prophage --genome genomes/

# Specify thread count
phorager prophage --genome genomes/ --threads 8

# Use all available cores
phorager prophage --genome genomes/ --threads $(nproc)
```

## Output Structure

The prophage workflow creates organized output directories:

```
results/
└── 2.Prophage_detection/
    ├── Proph1_geNomad/
    │   └── [genome_name]/
    │       ├── genomad_output/
    │       └── [genome]_genomad_coordinates.tsv
    ├── Proph2_VIBRANT/
    │   └── [genome_name]/
    │       ├── vibrant_output/
    │       └── [genome]_vibrant_coordinates.tsv
    ├── Proph3_Comparison/
    │   └── [genome_name]/
    │       ├── [genome]_consolidated_coordinates.tsv
    │       ├── [genome]_prophage_sequences.fasta
    │       └── [genome]_comparison_summary.txt
    ├── All_prophage_sequences.fasta
    ├── All_prophage_coordinates.tsv
    └── Prophage_detection_summary.log
```

### Key Output Files

**GenoMAD Results (if enabled):**
- `genomad_output/` - Full GenoMAD analysis results
- `*_genomad_coordinates.tsv` - Parsed prophage coordinates from GenoMAD

**VIBRANT Results (if enabled):**
- `vibrant_output/` - Complete VIBRANT analysis results
- `*_vibrant_coordinates.tsv` - Parsed prophage coordinates from VIBRANT

**Consolidated Results:**
- `*_consolidated_coordinates.tsv` - Merged prophage coordinates from all tools
- `*_prophage_sequences.fasta` - Extracted prophage sequences
- `*_comparison_summary.txt` - Per-genome statistics and tool comparison

**Summary Files:**
- `All_prophage_sequences.fasta` - Combined prophage sequences from all genomes
- `All_prophage_coordinates.tsv` - Complete coordinate dataset
- `Prophage_detection_summary.log` - Pipeline statistics and overview

## Workflow Logic

### Step 1: Tool Execution
Tools run independently based on selection:

**GenoMAD (if enabled):**
```
Input: Genome files
Tool: GenoMAD with specified preset
Output: Virus and prophage predictions with coordinates
```

**VIBRANT (if enabled):**
```
Input: Genome files (≥ min-length threshold)
Tool: VIBRANT with HMM-based detection
Output: Prophage predictions with coordinates
```

### Step 2: Coordinate Parsing
Standardize tool outputs:
```
GenoMAD → Extract coordinates from *_virus_summary.tsv
VIBRANT → Extract coordinates from .phages_combined.fna

Result: Standardized coordinate format (genome, contig, start, end, tool)
```

### Step 3: Result Consolidation
Merge overlapping predictions:

**Single Tool Scenario:**
- Use coordinates directly from that tool
- No merging needed

**Both Tools Scenario:**
- Group predictions by genome and contig
- Merge overlapping coordinate ranges
- Resolve conflicts (use merged coordinates)
- Extract sequences based on consolidated coordinates

### Step 4: Sequence Extraction
Generate prophage sequences:
```
Input: Consolidated coordinates + original genomes
Process: Extract sequences using coordinate ranges
Output: FASTA files with prophage sequences
```

## Configuration Integration

### Backend Selection
The workflow uses your configured backend:

**Singularity (default):**
```bash
phorager config set --backend singularity
phorager prophage --genome genomes/
```

**Conda:**
```bash
phorager config set --backend conda
phorager prophage --genome genomes/
```

### Location Settings
Uses configured or default locations:

```bash
# Set custom locations
phorager config set --db-location /data/phorager --cache-location /tmp/cache

# Check current configuration
phorager config show

# Workflow uses these settings automatically
phorager prophage --genome genomes/
```

### Database Validation
Pre-flight checks ensure databases exist:

```bash
# If databases missing, clear error message:
# Error: Missing required databases:
#   - GenoMAD: /data/phorager/genomad_database not found
# Install missing databases with:
#   phorager install --databases genomad
```

### Parameter Precedence
Parameters are resolved in order:
1. **Command-line arguments** (highest priority)
2. **User configuration file**
3. **Nextflow pipeline defaults** (lowest priority)

## Dry-Run Functionality

Preview exactly what will be executed:

```bash
phorager prophage --genome /path/to/genomes --dry-run
```

**Example Dry-Run Output:**
```
=== Prophage Detection Dry Run ===

Input Configuration:
  Mode: directory
  Path: /path/to/genomes

Tool Configuration:
  GenoMAD: enabled
    Preset: default (Nextflow default)
  VIBRANT: enabled
    Min Length: 1000 bp (Nextflow default)

Database Configuration:
  Location: /data/phorager
  GenoMAD DB: /data/phorager/genomad_database ✓
  VIBRANT DB: /data/phorager/vibrant_database ✓

Output Configuration:
  Directory: results/
  Threads: auto-detect (Nextflow default)

Nextflow Command:
  nextflow run main.nf -profile conda --workflow prophage --genome /path/to/genomes --outdir results/ --database_location /data/phorager --conda_cache_dir /tmp/cache

Notes:
  - Resume: not enabled (add --resume to resume previous run)
  - Cleanup: check nextflow.config (cleanup disables resume)
```

## Examples and Use Cases

### Basic Prophage Detection
```bash
# Standard detection with both tools
phorager prophage --genome genomes/
```

### Single Tool Analysis
```bash
# GenoMAD only with conservative preset
phorager prophage --genome genomes/ --skip-vibrant --genomad-preset conservative

# VIBRANT only with custom min-length
phorager prophage --genome genomes/ --skip-genomad --vibrant-min-length 2000
```

### Integration with Bacterial Workflow
```bash
# Step 1: Quality control and dereplication
phorager bacterial --genome raw_genomes/ --outdir bacterial_results/

# Step 2: Prophage detection on high-quality genomes
phorager prophage --genome bacterial_results/ --outdir prophage_results/
```

### Sensitivity Comparison
```bash
# Conservative analysis
phorager prophage --genome genome.fasta \
  --outdir conservative/ \
  --genomad-preset conservative \
  --vibrant-min-length 3000

# Sensitive analysis
phorager prophage --genome genome.fasta \
  --outdir sensitive/ \
  --genomad-preset relaxed \
  --vibrant-min-length 500
```

### Resource-Constrained Environment
```bash
# Limit thread usage on shared system
phorager prophage --genome genomes/ --threads 4
```

### Development and Testing
```bash
# Test parameters without execution
phorager prophage --genome test_genomes/ \
  --skip-vibrant \
  --genomad-preset conservative \
  --dry-run
```

### Resume Interrupted Analysis
```bash
# Continue from where analysis stopped
phorager prophage --genome genomes/ --resume
```

## Common Workflows

### First-Time Prophage Analysis
```bash
# 1. Check prerequisites
phorager config show
phorager install --list-available

# 2. Install if needed
phorager install --tools prophage --databases genomad,vibrant

# 3. Preview analysis
phorager prophage --genome genomes/ --dry-run

# 4. Run analysis
phorager prophage --genome genomes/
```

### Tool Comparison Study
```bash
# GenoMAD predictions
phorager prophage --genome genomes/ \
  --skip-vibrant \
  --outdir genomad_only/

# VIBRANT predictions
phorager prophage --genome genomes/ \
  --skip-genomad \
  --outdir vibrant_only/

# Combined predictions
phorager prophage --genome genomes/ \
  --outdir both_tools/
```

### Bacterial-to-Prophage Pipeline
```bash
# Complete quality control and prophage detection pipeline

# Step 1: Bacterial QC
phorager bacterial --genome raw_genomes/ \
  --completeness-threshold 95 \
  --contamination-threshold 5 \
  --outdir step1_bacterial/

# Step 2: Prophage detection on QC-passed genomes
phorager prophage --genome step1_bacterial/ \
  --genomad-preset conservative \
  --outdir step2_prophage/
```

### Batch Processing Multiple Datasets
```bash
# Process multiple genome sets
for dataset in dataset1 dataset2 dataset3; do
  phorager prophage --genome $dataset/ --outdir prophage_$dataset/
done
```

### Sensitivity Parameter Sweep
```bash
# Test different GenoMAD presets
for preset in default conservative relaxed; do
  phorager prophage --genome genome.fasta \
    --skip-vibrant \
    --genomad-preset $preset \
    --outdir genomad_$preset/
done
```

## Input Validation

The prophage command validates all inputs before execution:

### Genome Input Validation
```bash
# Valid single file
phorager prophage --genome genome.fasta ✓

# Valid directory
phorager prophage --genome genomes/ ✓

# Valid bacterial workflow results
phorager prophage --genome bacterial_results/ ✓

# Invalid extension
phorager prophage --genome genome.txt ✗
# Error: Invalid file extension: .txt. Must be .fa, .fasta, or .fna

# Non-existent path
phorager prophage --genome missing/ ✗
# Error: Path does not exist: missing/

# Empty directory
phorager prophage --genome empty_dir/ ✗
# Error: Directory contains no .fa, .fasta, or .fna files
```

### Tool Selection Validation
```bash
# Valid tool selection
phorager prophage --genome genomes/ --skip-vibrant ✓

# Cannot skip both tools
phorager prophage --genome genomes/ --skip-genomad --skip-vibrant ✗
# Error: Cannot skip all tools. At least one prophage detection tool must run.

# Cannot set preset when tool skipped
phorager prophage --genome genomes/ --skip-genomad --genomad-preset conservative ✗
# Error: Cannot set --genomad-preset when --skip-genomad is enabled
```

### Parameter Validation
```bash
# Valid GenoMAD preset
phorager prophage --genome genomes/ --genomad-preset conservative ✓

# Invalid preset
phorager prophage --genome genomes/ --genomad-preset invalid ✗
# Error: Invalid GenoMAD preset: 'invalid'. Must be one of: default, conservative, relaxed

# Valid VIBRANT min-length
phorager prophage --genome genomes/ --vibrant-min-length 2000 ✓

# Min-length too small
phorager prophage --genome genomes/ --vibrant-min-length 100 ✗
# Error: VIBRANT min length too small: 100 bp. Must be at least 500 bp

# Min-length too large
phorager prophage --genome genomes/ --vibrant-min-length 100000 ✗
# Error: VIBRANT min length too large: 100000 bp. Must be at most 50000 bp
```

## Troubleshooting

### Common Issues

**Missing genome argument:**
```bash
phorager prophage
# Error: the following arguments are required: --genome
```
Solution: Always specify `--genome` parameter

**Invalid genome input:**
```bash
phorager prophage --genome data.txt
# Error: Invalid file extension: .txt
```
Solution: Use `.fa`, `.fasta`, or `.fna` files

**Missing tools/databases:**
```bash
phorager prophage --genome genomes/
# Error: Missing required databases:
#   - GenoMAD: /data/phorager/genomad_database not found
#   - VIBRANT: /data/phorager/vibrant_database not found
```
Solution: Install required databases:
```bash
phorager install --databases genomad,vibrant
```

**Tool selection errors:**
```bash
phorager prophage --genome genomes/ --skip-genomad --skip-vibrant
# Error: Cannot skip all tools
```
Solution: Enable at least one tool

**Parameter conflicts:**
```bash
phorager prophage --genome genomes/ --skip-genomad --genomad-preset conservative
# Error: Cannot set --genomad-preset when --skip-genomad is enabled
```
Solution: Remove conflicting parameters or enable the tool

**Bacterial workflow not detected:**
```bash
phorager prophage --genome bacterial_results/
# Error: Bacterial workflow directory structure found but no genome files in:
#   bacterial_results/1.Genome_preprocessing/Bact3_dRep/drep_output/dereplicated_genomes
```
Solution: Ensure bacterial workflow completed successfully and produced dereplicated genomes

### Backend-Specific Issues

**Conda environment issues:**
```bash
# Switch to singularity if conda has problems
phorager config set --backend singularity
phorager prophage --genome genomes/
```

**Singularity container issues:**
```bash
# Switch to conda if singularity has problems
phorager config set --backend conda
phorager prophage --genome genomes/
```

### Performance Issues

**Slow GenoMAD:**
- GenoMAD requires substantial memory for database
- Consider reducing thread count if memory is limited
- Typical runtime: 5-15 minutes per genome

**VIBRANT memory usage:**
- VIBRANT uses large HMM databases
- Memory usage scales with genome size
- Typical runtime: 10-30 minutes per genome

**Large genome sets:**
- Tools run in parallel on all genomes
- Monitor memory usage with >20 genomes
- Consider batching very large datasets

### Output Issues

**No prophages found:**
```bash
# Check if this is expected or parameter issue
# Try relaxed preset for more sensitivity
phorager prophage --genome genome.fasta --genomad-preset relaxed
```

**Incomplete results:**
```bash
# Use resume to continue from interruption
phorager prophage --genome genomes/ --resume
```

## Tips and Best Practices

1. **Use dry-run first** - Always preview with `--dry-run` before execution
2. **Check prerequisites** - Verify tools and databases are installed
3. **Start with defaults** - Default parameters work well for most datasets
4. **Use both tools** - Combined analysis provides comprehensive results
5. **Integrate with bacterial workflow** - Use QC-passed genomes for prophage detection
6. **Monitor resources** - Watch memory usage with large genome sets
7. **Compare presets** - Test different GenoMAD presets for sensitivity vs specificity
8. **Validate results** - Review summary files and statistics
9. **Resume interrupted runs** - Use `--resume` for failed analyses
10. **Organize outputs** - Use descriptive output directory names

## Exit Codes

The prophage command returns standard exit codes:
- **0**: Success - workflow completed successfully
- **1**: Failure - validation error, execution failure, or user error

Check exit code with: `echo $?` after running the command.

## Integration with Other Workflows

The prophage workflow integrates seamlessly with other analyses:

### Upstream Integration (Bacterial Workflow)
```bash
# Automatic detection of bacterial results
phorager bacterial --genome raw_genomes/ --outdir bacterial_qc/
phorager prophage --genome bacterial_qc/ --outdir prophage_detection/
```

### Downstream Integration (Annotation Workflow)
```bash
# Use prophage sequences for annotation
phorager prophage --genome genomes/ --outdir prophage_results/
# Next: Annotate prophages using results/2.Prophage_detection/All_prophage_sequences.fasta
```
