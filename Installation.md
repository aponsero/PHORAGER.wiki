# Phorager Installation Management

The `phorager install` command handles installation of tools and databases for the Phorager pipeline. This is the second step in the three-step workflow after configuring your preferences.

## Overview

Phorager uses a three-step workflow:
1. **Configure** - Set your preferences (backend, locations)
2. **Install** - Install tools and databases
3. **Analyze** - Run workflows (bacterial, prophage, annotation)

## Installation Commands

### Install Tools and Databases
Install specific tools and databases:

```bash
phorager install [OPTIONS]
```

**Selection Options:**
- `--tools LIST` - Comma-separated list of tools, groups, or "all"
- `--databases LIST` - Comma-separated list of databases or "all"

**Behavior Options:**
- `--dry-run` - Show what would be installed without executing

**Information Options:**
- `--list-available` - List all available tools and databases

**Examples:**
```bash
# Install specific tools and databases
phorager install --tools checkm2,drep --databases checkm2

# Install tool groups
phorager install --tools genome --databases checkm2

# Install everything
phorager install --tools all --databases all

# Preview what would be installed
phorager install --tools genome --databases checkm2 --dry-run
```

### List Available Options
Display all available tools and databases:

```bash
phorager install --list-available
```

**Example Output:**
```
Available tools:
==================================================
  checkm2         - Genome quality (requires database)
  drep            - Genome dereplication
  parsing_env     - Python parsing environment for data processing
  genomad         - Prophage and virus detection in genomes (requires database)
  vibrant         - Prophage detection in bacterial genomes (requires database)
  checkv          - Virus genome quality assessment (requires database)
  pharokka        - Phage genome annotation (requires database)
  phold           - Protein function prediction (requires database)

Tool groups:
==================================================
  annotation      - checkv, pharokka, phold, parsing_env
  genome          - checkm2, drep, parsing_env
  prophage        - genomad, vibrant, parsing_env

Available databases:
==================================================
  checkm2         - Genome quality (~2.9GB)
  checkv          - Virus genome quality assessment (~6.4GB)
  genomad         - Prophage and virus detection in genomes (~1.4GB)
  pharokka        - Phage genome annotation (~1.9GB)
  phold           - Protein function prediction (~15.0GB)
  vibrant         - Prophage detection in bacterial genomes (~11.0GB)

Special values:
==================================================
  all             - All available tools/databases
```

## Available Tools and Databases

### Bacterial Genome Tools (genome group)
- **checkm2** - Genome quality assessment (requires database: ~2.9GB)
- **drep** - Genome dereplication (no database needed)
- **parsing_env** - Python parsing environment (no database needed)

### Prophage Detection Tools (prophage group)
- **genomad** - Prophage and virus detection (requires database: ~1.4GB)
- **vibrant** - Prophage detection in bacterial genomes (requires database: ~11.0GB)
- **parsing_env** - Python parsing environment (shared across workflows)

### Annotation Tools (annotation group)
- **checkv** - Virus genome quality assessment (requires database: ~6.4GB)
- **pharokka** - Phage genome annotation (requires database: ~1.9GB)
- **phold** - Protein function prediction (requires database: ~15.0GB)
- **parsing_env** - Python parsing environment (shared across workflows)

### Tool Groups
- **genome** - Bacterial genome tools (checkm2, drep, parsing_env)
- **prophage** - Prophage detection tools (genomad, vibrant, parsing_env)
- **annotation** - Annotation tools (checkv, pharokka, phold, parsing_env)

**Note**: The `parsing_env` tool is shared across all workflows and will only be installed once even if you install multiple groups.

### Databases
All databases are optional and only needed if you plan to use the corresponding tool:
- **checkm2** (~2.9GB)
- **genomad** (~1.4GB)
- **vibrant** (~11.0GB)
- **checkv** (~6.4GB)
- **pharokka** (~1.9GB)
- **phold** (~15.0GB)

**Total if installing all databases**: ~38.6GB

### Special Values
- **all** - Install all available tools or databases

## Installation Details

### Tool Selection
You can specify tools in multiple ways:

```bash
# Individual tools
phorager install --tools checkm2,drep

# Tool groups
phorager install --tools genome

# Multiple groups (parsing_env installed only once)
phorager install --tools genome,prophage

# Special value
phorager install --tools all

# Mixed (individual + group)
phorager install --tools checkm2,prophage
```

### Database Selection
Databases must be specified separately from tools:

```bash
# Install tool without database
phorager install --tools checkm2

# Install tool with database
phorager install --tools checkm2 --databases checkm2

# Install only database (if tool already exists)
phorager install --databases checkm2

# Install multiple databases
phorager install --databases checkm2,genomad,vibrant
```

### Backend Integration
The install command automatically uses your configured backend:

**Singularity (default):**
- Downloads pre-built containers
- No dependency conflicts
- Good for HPC environments

**Conda:**
- Creates conda environments
- Faster installation on some systems
- Good for local machines

Change backend with: `phorager config set --backend conda`

### Installation Locations
Uses your configured locations or pipeline defaults:

- **Database location**: Set with `phorager config set --db-location PATH`
- **Cache location**: Set with `phorager config set --cache-location PATH`
  - For conda: stores conda environments
  - For singularity: stores container files

## Installation Examples

### Basic Installation
```bash
# First-time setup
phorager config set --backend conda --db-location /data/phorager
phorager install --tools genome --databases checkm2
```

### Installing Multiple Workflows
```bash
# Install tools for bacterial genome analysis
phorager install --tools genome --databases checkm2

# Add prophage detection tools
phorager install --tools prophage --databases genomad,vibrant

# Add annotation tools
phorager install --tools annotation --databases checkv,pharokka,phold
```

### Project-Specific Installation
```bash
# Set up for specific project
phorager config set --db-location /projects/project1/databases
phorager install --tools checkm2,genomad --databases checkm2,genomad
```

### Troubleshooting Installation
```bash
# Check what would be installed
phorager install --tools genome --dry-run

# Check available options
phorager install --list-available

# Verify configuration
phorager config show
```

### Development Workflow
```bash
# Install minimal set for testing
phorager install --tools drep

# Install everything for full analysis
phorager install --tools all --databases all
```

## Behavior Flags

### Dry Run (--dry-run)
Shows exactly what would be installed without executing:
```bash
phorager install --tools genome --databases checkm2 --dry-run
```

**Example Dry-Run Output:**
```
Phorager Installation Plan
==================================================

Configuration:
  Backend: conda
  Database location: /data/phorager/databases
  Cache location: /data/phorager/cache

Tools to install (3):
  - checkm2         (Genome quality)
  - drep            (Genome dereplication)
  - parsing_env     (Python parsing environment for data processing)

Databases to install (1):
  - checkm2         (~2.9GB) - Genome quality

Total estimated download: ~2.9GB

Nextflow command that would be executed:
  nextflow run main.nf -profile conda --workflow install --tools checkm2,drep,parsing_env --databases checkm2 --database_location /data/phorager/databases --conda_cache_dir /data/phorager/cache

NOTE: This is a dry-run. Use without --dry-run to execute.
      To automatically clean work directories after successful
      installation, add 'cleanup = true' to your nextflow.config
```

## Common Workflows

### First Installation
```bash
# Check available options
phorager install --list-available

# Install bacterial genome tools
phorager install --tools genome --databases checkm2

# Verify installation completed
echo $?  # Should return 0 for success
```

### Adding Tools Later
```bash
# Install additional tools
phorager install --tools genomad --databases genomad

# Install tool group
phorager install --tools prophage --databases genomad,vibrant
```

### Different Environments
```bash
# Local development (conda)
phorager config set --backend conda
phorager install --tools genome

# HPC cluster (singularity)
phorager config set --backend singularity
phorager install --tools genome
```

## Advanced Configuration

### Automatic Cleanup
To automatically clean work directories after successful installation, add to your `nextflow.config`:

```groovy
cleanup = true
```

**Important**: Cleanup deletes temporary work files but prevents resume from working. This is generally fine for installations since they typically run once per tool.

**Note**: The install command does not have a `--resume` flag. If an installation is interrupted, simply re-run the same command - Nextflow will skip already-installed components.

### Cache Location
The cache location stores different files depending on your backend:
- **Conda**: Stores conda environment files
- **Singularity**: Stores container (.sif) files

Both can use the same cache location - the wrapper automatically passes the correct parameter to Nextflow based on your backend setting.

## Tips

1. **Use dry-run first** - Always check what will be installed with `--dry-run`
2. **Check database sizes** - Plan disk space accordingly (total: ~38.6GB for all databases)
3. **Use tool groups** - `--tools genome` is easier than listing individual tools
4. **Configure before installing** - Set backend and locations first with `phorager config set`
5. **Check available options** - Use `--list-available` to see all tools and databases
6. **Install incrementally** - You don't need to install everything at once
7. **parsing_env is shared** - It's automatically deduplicated across workflow groups

## Troubleshooting

### No tools specified error
```bash
# ERROR: Must specify what to install
phorager install

# Fix: Specify tools and/or databases
phorager install --tools checkm2
phorager install --databases checkm2
```

### Invalid tool names
```bash
# Check available tools
phorager install --list-available

# Use correct names (case-sensitive)
phorager install --tools checkm2  # Not 'CheckM2' or 'checkm'
```

### Installation failures
```bash
# Check configuration
phorager config show

# Try different backend
phorager config set --backend conda

# Check with dry-run
phorager install --tools checkm2 --dry-run
```

### Backend not working
- **Conda**: Ensure conda/mamba is installed and in PATH
- **Singularity**: Ensure singularity is installed and accessible
- Check with: `which conda` or `which singularity`

### Permission errors
- Check database and cache location permissions
- Use `phorager config set --db-location ~/phorager` for user directory
- Ensure you have write access to the configured paths

### Database download failures
- Check internet connection
- Verify sufficient disk space (databases can be several GB)
- Check `--list-available` for expected database sizes
- Some databases (especially phold at 15GB) may take significant time to download

### Nextflow not found
- Ensure Nextflow is installed: https://www.nextflow.io/docs/latest/getstarted.html
- Ensure Nextflow is in your PATH: `which nextflow`
- Activate appropriate environment if using conda/mamba

## Exit Codes

The install command returns standard exit codes:
- **0**: Success - all tools/databases installed successfully
- **1**: Failure - validation error, installation failure, or user error

Check exit code with: `echo $?` after running the command.

## Next Steps

After installation, you can run analysis workflows:

```bash
# Run bacterial genome quality control
phorager bacterial --genome /path/to/genomes

# Run prophage detection (future)
phorager prophage --genome /path/to/genomes

# Run annotation (future)
phorager annotation --sequences /path/to/sequences
```

See the respective workflow documentation for details on running analyses.