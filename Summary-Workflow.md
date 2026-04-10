# Summary Workflow

The `phorager summarize` command generates structured summary tables from completed Phorager workflow outputs. It runs as a Nextflow process inside the same `parsing_env` environment used by the rest of the pipeline, so no additional installation is required.

---

## Prerequisites

The summary workflow reads from the output directories of previously completed runs. At minimum you need:

| Summary type | Required prior workflows |
|---|---|
| `bacterial_genome` | `phorager bacterial` (+ optionally `phorager annotation` for prophage counts) |
| `prophage_table` | `phorager annotation` |

---

## Usage

### List available summary types

```bash
phorager summarize --list
```

```
Available summary types:
------------------------------------------------------------
  bacterial_genome               Per-genome QC metrics (CheckM2) with prophage counts
  prophage_table                 Per-prophage table: host, cluster, CheckV quality, length, CDS count
```

### Generate a bacterial genome summary

```bash
phorager summarize \
    --type bacterial_genome \
    --bacterial-outdir /path/to/results \
    --annotation-outdir /path/to/results \
    --outdir /path/to/results
```

If your bacterial and annotation workflows shared the same `--outdir`, all three flags can point to the same directory. If they ran into separate directories, pass them individually.

### Generate a prophage table

```bash
phorager summarize \
    --type prophage_table \
    --annotation-outdir /path/to/results \
    --outdir /path/to/results
```

### Preview without running

```bash
phorager summarize \
    --type bacterial_genome \
    --bacterial-outdir /path/to/results \
    --annotation-outdir /path/to/results \
    --outdir /path/to/results \
    --dry-run
```

This prints the exact `nextflow run` command and expected output path without executing anything.

### CSV output

```bash
phorager summarize \
    --type prophage_table \
    --annotation-outdir /path/to/results \
    --outdir /path/to/results \
    --format csv
```

---

## Output

Summaries are written to `{outdir}/4.Summaries/` following the numbered subdirectory convention of the other workflows.

| Summary type | Output file |
|---|---|
| `bacterial_genome` | `4.Summaries/bacterial_genome.tsv` |
| `prophage_table` | `4.Summaries/prophage_table.tsv` |

---

## Column reference

### `bacterial_genome`

| Column | Source | Notes |
|---|---|---|
| `Genome_name` | CheckM2 `quality_report.tsv` | Genome basename |
| `Completeness` | CheckM2 `quality_report.tsv` | % completeness |
| `Contamination` | CheckM2 `quality_report.tsv` | % contamination |
| `Genome_size` | CheckM2 `quality_report.tsv` | Total assembly size (bp) |
| `GC_content` | CheckM2 `quality_report.tsv` | GC fraction (0–1) |
| `Contig_N50` | CheckM2 `quality_report.tsv` | N50 (bp) |
| `Coding_sequences` | CheckM2 `quality_report.tsv` | Total predicted CDS |
| `Prophage_count` | `filtered_phage_set.fasta` headers | Count of prophages attributed to this genome that passed all annotation filters. `0` if annotation output was not provided |

> **Note**: `Prophage_count` reflects sequences that passed both CheckV quality filtering and structural gene annotation filtering. Sequences that were detected but filtered out are not counted.

### `prophage_table`

| Column | Source | Notes |
|---|---|---|
| `Prophage_name` | `filtered_phage_set.fasta` | Sequence ID |
| `Bacterial_host` | Derived from prophage name | Genome basename extracted before the first `_ctg` separator |
| `Cluster_representative` | `Cluster_information.tsv` | Representative sequence for this prophage's ANI cluster. Equal to `Prophage_name` for singletons and cluster representatives |
| `CheckV_quality` | `quality_summary.tsv` | Quality tier: `Complete`, `High-quality`, `Medium-quality`, `Low-quality`, or `Not-determined` |
| `Phage_length` | `quality_summary.tsv` | Proviral length (bp) when CheckV has trimmed bacterial contamination; otherwise contig length |
| `CDS_number` | `filtered_annotation_output.tsv` | CDS count from Pharokka annotation. `NA` if `--skip-detailed-annotation` was used |

---

## What inputs are read

The workflow reads directly from the published output directories of previous runs. No intermediate files or Nextflow work directories are required.

| File | Location |
|---|---|
| CheckM2 quality report | `{bacterial_outdir}/1.Genome_preprocessing/Bact1_CheckM2/quality_report.tsv` |
| Filtered phage sequences | `{annotation_outdir}/3.Annotation/Anno5_FilteredResults/annotation_filtered_sequences/filtered_phage_set.fasta` |
| CheckV quality summary | `{annotation_outdir}/3.Annotation/Anno1_CheckV/checkv_output/quality_summary.tsv` |
| Cluster information | `{annotation_outdir}/3.Annotation/Cluster_information.tsv` |
| Filtered annotation output | `{annotation_outdir}/3.Annotation/Anno5_FilteredResults/filtered_annotation_output.tsv` *(optional)* |

---

## Behaviour when optional inputs are absent

| Situation | Behaviour |
|---|---|
| `--annotation-outdir` not provided to `bacterial_genome` | `Prophage_count` is `0` for all genomes; a warning is printed |
| `filtered_annotation_output.tsv` absent (e.g. `--skip-detailed-annotation` was used) | `CDS_number` is `NA` for all prophages; a warning is printed |
| A prophage is not found in `Cluster_information.tsv` | `Cluster_representative` is `Not_in_clusters` |
| A prophage is not found in `quality_summary.tsv` | `CheckV_quality` and `Phage_length` are `NA`; a warning is printed |

---

## All options

```
phorager summarize --help

options:
  --type, -t      Summary type to generate. Use --list to see available types.
  --list, -l      List all available summary types with descriptions.
  --outdir        Main results directory (default: results/).
                  Output is written to {outdir}/4.Summaries/{type}.{format}.
  --bacterial-outdir   Directory containing bacterial workflow output.
  --annotation-outdir  Directory containing annotation workflow output.
  --format, -f    Output format: tsv (default) or csv.
  --resume        Resume a previous Nextflow run.
  --dry-run       Print the Nextflow command that would be run without executing it.
```
