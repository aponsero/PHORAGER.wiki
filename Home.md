# Welcome to Phorager

Phorager is a comprehensive bioinformatics pipeline for bacterial genome quality control, prophage detection, and phage genome annotation, built on Nextflow.

> **Beta Release**: Phorager is currently in active development. We welcome feedback and bug reports through our [issue tracker](../../issues).

## What Does Phorager Do?

**Bacterial Genome Quality Control** - Assess genome completeness and contamination with CheckM2, filter based on quality thresholds, and dereplicate redundant genomes with dRep.

**Prophage Detection** - Identify integrated prophages using GenoMAD and VIBRANT, consolidate predictions, and extract prophage sequences.

**Phage Annotation** - Assess viral genome quality with CheckV, annotate phage genomes using Pharokka, predict protein functions with Phold, and cluster similar sequences.

## Documentation

### Getting Started

- **[[Quick Start]]** - Get up and running quickly with minimal setup
- **[[QIB users]]** - Specific installation tutorial for QIB users

### Command Reference

Complete documentation for each Phorager command:

- **[[Configuration]]** - Set backend preferences and locations
- **[[Installation]]** - Install tools and databases
- **[[Bacterial Workflow]]** - Genome quality control and dereplication
- **[[Prophage Workflow]]** - Integrated prophage detection
- **[[Annotation Workflow]]** - Prophage annotation and clustering
- **[[Summary Workflow]]** - Summary tables

### Datasets created using PHORAGER

- **[[Datasets created with Phorager]]** - List of our PHORAGING efforts

### Support

- **[[SLURM Execution]]** - Setting up Phorager on a slurm HPC system
- **[[Troubleshooting]]** - Common errors and solutions

## Three-Step Workflow

1. **Configure** - Set your backend and database locations
2. **Install** - Install required tools and databases
3. **Analyze** - Run workflows on your data

See the individual command pages for detailed usage information.

## System Requirements

- Linux or macOS
- Nextflow ≥ 21.04.0
- Conda/Mamba or Singularity
- 8+ GB RAM (16+ GB recommended)
- ~40 GB storage for all databases

## Getting Help

- Browse the command reference pages for detailed usage
- Check troubleshooting for common issues
- Use `phorager --help` or `phorager [command] --help` for command-line help
- Report issues or request features [here](../../issues)

## Citation

If you use Phorager in your research, please cite the underlying tools (CheckM2, dRep, GenoMAD, VIBRANT, CheckV, Pharokka, Phold) used in your analysis.

[Phorager citation to be added]