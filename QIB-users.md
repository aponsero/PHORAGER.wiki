# QIB-specific setup

## Phorager installation on QIB HPC

The Phorager pipeline is already installed and made available on the QIB cluster at : 
`/qib/platforms/Informatics/transfer/outgoing/qib_pipelines/phorager`

## How do I use the pipeline on the QIB HPC?

### 1. Copy the latest phorager pipeline version to your home directory
```
PHO_HPC="/qib/platforms/Informatics/transfer/outgoing/qib_pipelines/phorager"
cp -r $PHO_HPC/phorager_v0.3.0-beta /qib/scratch/users/$USERNAME/phorager_v0.3.0-beta
```

### 2. Run phorager config with the pre-specified locations
```
export PATH="$PATH:/qib/scratch/users/$USERNAME/phorager_v0.3.0-beta

phorager config set --backend singularity --db-location $PHO_HPC/databases --cache-location $PHO_HPC/singularity_cache
```