# SLURM Execution

Configure PHORAGER to submit jobs to SLURM on HPC clusters.

## Quick Setup

1. **Find your partition:**
```bash
sinfo -s
```

2. **Edit `configs/profiles.config`:**

**For Singularity backend (standard profile):**
```groovy
profiles {
    standard {
        conda.enabled = false
        
        executor {
            name = 'slurm'
            queueSize = 50
            submitRateLimit = '10 sec'
        }
        
        process {
            executor = 'slurm'
            queue = 'your_partition'  // CHANGE THIS
            memory = '16.GB'
            cpus = 4
            time = '24.h'
            maxForks = 20
        }
        
        singularity {
            enabled = true
            autoMounts = true
        }
    }
}
```

**For Conda backend (conda profile):**
```groovy
profiles {
    conda {
        conda.enabled = true
        
        executor {
            name = 'slurm'
            queueSize = 50
            submitRateLimit = '10 sec'
        }
        
        process {
            executor = 'slurm'
            queue = 'your_partition'  // CHANGE THIS
            memory = '16.GB'
            cpus = 4
            time = '24.h'
            maxForks = 20
        }
    }
}
```

3. **Run normally:**
```bash
# Singularity
phorager prophage --genome genomes/

# Conda
phorager prophage --genome genomes/ -profile conda
```

## Limit Concurrent Jobs

```groovy
executor.queueSize = 50     // Max total jobs
process.maxForks = 20       // Max per process

// Process-specific
withName: 'CHECKM2' {
    maxForks = 5
    memory = '64.GB'
}
```

## Optional Settings

```groovy
process {
    clusterOptions = '--account=myaccount'      // If needed
    beforeScript = 'module load singularity'    // If needed
}
```

## Monitoring

```bash
squeue -u $USER                    # Watch queue
cat work/*/.command.err            # Check errors
phorager prophage ... -with-trace  # Enable monitoring
```

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Jobs fail immediately | Check partition: `sinfo -s` |
| Jobs pending | Reduce `memory`/`cpus` |