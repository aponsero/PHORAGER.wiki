# QIB-specific setup

## Phorager installation on QIB HPC

The Phorager pipeline is already installed and made available on the QIB cluster at : 
`/qib/platforms/Informatics/transfer/outgoing/qib_pipelines/phorager`

## How do I use the pipeline on the QIB HPC?

### O. OPTIONAL: Remove the old phorage version from your scratch

```
OLD_PHO="/qib/scratch/users/$USERNAME/phorager_v0.3.1-beta" ## previous version used
rm -rf $OLD_PHO
```

### 1. Copy the latest phorager pipeline version to your home directory
```
PHO_HPC="/qib/platforms/Informatics/transfer/outgoing/qib_pipelines/phorager"
cp -r $PHO_HPC/phorager_v0.5.0-beta /qib/scratch/users/$USERNAME/phorager_v0.5.0-beta
```

### 2. Run phorager config with the pre-specified locations
```
export PATH="$PATH:/qib/scratch/users/$USERNAME/phorager_v0.5.0-beta"

phorager config set --backend singularity --db-location $PHO_HPC/databases --cache-location $PHO_HPC/singularity_cache
```

### 3. submit jobs example

```
#!/bin/bash -l
#SBATCH --job-name=PHORAGER
#SBATCH --output=errout_S/outputr%j.txt
#SBATCH --error=errout_S/errors_%j.txt
#SBATCH --partition=qib-long
#SBATCH --time=100:00:00
#SBATCH --ntasks=1
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH --mem-per-cpu=40G

source package /nbi/software/testing/bin/nextflow-22.10.7
export NXF_OFFLINE='true'

export PATH="$PATH:/qib/scratch/users/$USERNAME/phorager_v0.5.0-beta"
GENOME_DIR="/path/to/your/genomes"
RESULT_DIR="/path/to/your/phorager_results"

## optional: run phorager genome command

echo "phorager prophage started"; hostname; date
phorager prophage --genome $GENOME_DIR --outdir $RESULT_DIR --threads 10 --resume
echo "phorager prophage done"; date

echo "phorager prophage started"; hostname; date
phorager annotation --prophage $RESULT_DIR  --outdir $RESULT_DIR --threads 10 --resume
echo "phorager prophage done"; date

# Optional: run phorager summary -- Bacterial genome QC metrics with prophage counts
phorager  summarize --type bacterial_genome --bacterial-outdir $RESULT_DIR --annotation-outdir $RESULT_DIR --outdir $RESULT_DIR

# Optional: run phorager summary -- Per-prophage table with host, cluster, quality, and annotation
phorager  summarize --type prophage_table --annotation-outdir $RESULT_DIR --outdir $RESULT_DIR

```

## Warning !

Current known bug of the pipeline: Please note that running the pipeline onto your home directory does not work. Please make sure that your data and output folder is located on your scratch or in your research group folder.
