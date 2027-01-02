# Arriba

Arriba detects gene fusions and other aberrant transcripts in RNA-seq alignments produced by STAR.

Arriba is developed by the [Arriba project](https://arriba.readthedocs.io/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `arriba` · `2.5.1-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/arriba/2.5.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/arriba) and [GHCR](https://github.com/taffish/arriba/pkgs/container/arriba).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Arriba 2.5.1 defaults to `arriba` for fusion calls from STAR alignments. The release includes STAR, samtools and scripts such as those listed below.

- `run_arriba.sh` and `run_arriba_on_prealigned_bam.sh` provide workflows for reads and existing alignments.
- `draw_fusions.R` produces PDF plots, `convert_fusions_to_vcf.sh` exports VCF and `annotate_exon_numbers.sh` adds exon numbers.
- `download_references.sh` downloads references and builds STAR indexes in the working directory. Filter and annotation databases are bundled. Genomes, GTF files and STAR indexes are separate.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install arriba 2.5.1-r1
```

## Data and Databases

<details>
<summary>Resources, Databases, and Platform</summary>

The image intentionally retains about 518 MB of upstream release databases.
They cover filters/annotations, not complete genomes, GTF files, or STAR
indices. `download_references.sh ASSEMBLY+ANNOTATION` can fetch and prepare
those missing resources, but it requires network access, writes into the
current directory, and invokes STAR genome indexing. Upstream documents roughly
45 GB RAM and eight cores for typical human reference generation.

Real RNA-seq alignment and genome indexing are much larger than smoke tests.
Allocate CPU, memory, and disk according to sample size and STAR requirements.
On arm64 hosts, the amd64 image runs through Docker/Podman emulation and can be
slower; there is no claim of native arm64 support.

</details>

## Quick Start

Use a STAR alignment `Aligned.out.bam`, `annotation.gtf` and `assembly.fa` that all match the bundled GRCh38 resources.

```sh
taf-arriba-v2.5.1-r1  -x Aligned.out.bam  -g annotation.gtf  -a assembly.fa  -b /opt/arriba/database/blacklist_hg38_GRCh38_v2.5.1.tsv.gz  -k /opt/arriba/database/known_fusions_hg38_GRCh38_v2.5.1.tsv.gz  -t /opt/arriba/database/known_fusions_hg38_GRCh38_v2.5.1.tsv.gz  -p /opt/arriba/database/protein_domains_hg38_GRCh38_v2.5.1.gff3  -o fusions.tsv -O fusions.discarded.tsv
```

Review `fusions.tsv` for accepted predictions and `fusions.discarded.tsv` for rejected candidates.

## Usage

Show TAFFISH wrapper metadata and upstream help:

```sh
taf-arriba --help
taf-arriba --version
taf-arriba -- -h
```

Call fusions from STAR alignments using bundled hg38 resources:

```sh
taf-arriba \
  -x Aligned.out.bam \
  -g annotation.gtf \
  -a assembly.fa \
  -b /opt/arriba/database/blacklist_hg38_GRCh38_v2.5.1.tsv.gz \
  -k /opt/arriba/database/known_fusions_hg38_GRCh38_v2.5.1.tsv.gz \
  -t /opt/arriba/database/known_fusions_hg38_GRCh38_v2.5.1.tsv.gz \
  -p /opt/arriba/database/protein_domains_hg38_GRCh38_v2.5.1.gff3 \
  -o fusions.tsv -O fusions.discarded.tsv
```

Run the upstream full demonstration workflow:

```sh
taf-arriba run_arriba.sh STAR_index annotation.gtf assembly.fa \
  blacklist.tsv.gz known_fusions.tsv.gz protein_domains.gff3 \
  8 reads_1.fastq.gz reads_2.fastq.gz
```

Generate a static PDF after sorting/indexing the alignment BAM:

```sh
taf-arriba draw_fusions.R \
  --fusions=fusions.tsv \
  --annotation=annotation.gtf \
  --alignments=Aligned.sortedByCoord.out.bam \
  --cytobands=/opt/arriba/database/cytobands_hg38_GRCh38_v2.5.1.tsv \
  --proteinDomains=/opt/arriba/database/protein_domains_hg38_GRCh38_v2.5.1.gff3 \
  --output=fusions.pdf
```

Other command-mode examples:

```sh
taf-arriba convert_fusions_to_vcf.sh assembly.fa fusions.tsv fusions.vcf
taf-arriba annotate_exon_numbers.sh fusions.tsv annotation.gtf fusions.exons.tsv
taf-arriba extract_fusion-supporting_alignments.sh fusions.tsv alignments.bam fusion
taf-arriba quantify_virus_expression.sh alignments.bam virus_expression.tsv
```

### Command Mode

The default upstream command is `arriba`. Option-leading Arriba calls can be
written directly as `taf-arriba -x ...`; `taf-arriba -- -h` explicitly ends
wrapper option parsing. A non-option first argument activates TAFFISH command
mode, so packaged helpers are invoked as `taf-arriba COMMAND ...`.

### TAFFISH help

```sh
taf-arriba-v2.5.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/arriba/2.5.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| `-x` | Main STAR alignment | SAM/BAM/CRAM; `--chimOutType WithinBAM` is the recommended STAR mode. |
| `-c` | Separate chimeric SAM | Optional deprecated STAR `SeparateSAMold` path. |
| `-g` | Gene annotation | GTF matching the assembly coordinates. |
| `-a` | Reference assembly | FASTA matching the alignments and annotation. |
| `-b`, `-k`, `-t`, `-p` | Filters and annotations | Optional, but upstream recommends matching bundled resources for supported assemblies. |
| `-d` | WGS structural variants | Optional tab-separated breakpoint evidence. |

The full workflow additionally requires a STAR genome index and one or two
gzipped FASTQ files. Never mix alignments, FASTA, GTF, STAR index, or bundled
database files from incompatible genome assemblies.

### Output Notes

`arriba -o` writes accepted fusion predictions and `-O` optionally writes
discarded candidates. The TSV includes genes, breakpoints, support counts,
confidence, reading frame, tags, retained domains, transcript sequence, peptide
sequence, filters, and supporting read identifiers.

`run_arriba.sh` writes `fusions.tsv`, `fusions.discarded.tsv`, STAR alignment
artifacts, and a coordinate-sorted/indexed BAM in the current directory.
Visualization writes a normal PDF file; VCF and the remaining helpers write the
explicit output paths given by the user.

## Technical Details

Release: [v2.5.1-r1](https://github.com/taffish/arriba/tree/v2.5.1-r1) · [Package manifest](https://github.com/taffish/arriba/blob/61c46896c971f0d9fe5077b4f2db4db59ee01a80/taffish.toml) · Image: `ghcr.io/taffish/arriba:2.5.1-r1`

<details>
<summary>Package overview</summary>

`arriba` packages [Arriba](https://github.com/suhrig/arriba) for TAFFISH.

Package identity:

- name: `arriba`
- command: `taf-arriba`
- kind: `tool`
- version: `2.5.1-r1`
- license: Apache-2.0 for the TAFFISH packaging
- upstream release: `v2.5.1`
- image: `ghcr.io/taffish/arriba:2.5.1-r1`
- native platform: `linux/amd64`

</details>

<details>
<summary>What This App Packages</summary>

Arriba detects gene fusions and other aberrant transcripts from STAR-generated
RNA-seq alignments. This app installs the official `v2.5.1` Linux release
binary, the upstream STAR-to-Arriba reference workflow, reference downloader,
PDF visualization script, utility scripts, documentation, tests, and the
release's human/mouse filter and annotation databases.

The official release asset and official upstream container are `linux/amd64`
only. The TAFFISH wrapper therefore declares one native platform and embeds
`--platform linux/amd64` for Docker and Podman so that arm64 hosts use backend
emulation rather than being mislabeled as native arm64 support.

</details>

<details>
<summary>Scope</summary>

This app supports:

- direct fusion calling from SAM, BAM, or CRAM alignments with `arriba`;
- the recommended FASTQ → STAR → Arriba demo path in `run_arriba.sh`;
- prealigned-BAM recovery, VCF conversion, exon annotation, supporting-read
  extraction, and viral-expression utility scripts;
- static fusion-diagram PDF generation with `draw_fusions.R`;
- the bundled hg19/hs37d5/GRCh37, hg38/GRCh38, mm10/GRCm38, and mm39/GRCm39
  blacklist, known-fusion, cytoband, and protein-domain files.

This app does not provide a clinical interpretation pipeline, a workflow
manager, a native arm64 binary, or a bundled genome/annotation/STAR index.

</details>

<details>
<summary>Container Contents</summary>

Primary commands include:

- `arriba`: default fusion caller.
- `run_arriba.sh`: upstream demonstration workflow from FASTQ through STAR,
  Arriba, and sorted/indexed BAM.
- `download_references.sh`: networked upstream reference/index downloader.
- `draw_fusions.R`: static PDF visualization.
- `run_arriba_on_prealigned_bam.sh`: selective realignment of clipped or
  unmapped reads before calling fusions.
- `convert_fusions_to_vcf.sh`, `annotate_exon_numbers.sh`,
  `extract_fusion-supporting_alignments.sh`, and
  `quantify_virus_expression.sh`: upstream post-processing helpers.

Runtime dependencies include STAR, samtools, R/Rscript, `circlize`,
`GenomicRanges`, `GenomicAlignments`, Bash, wget/curl, gzip, bzip2, xz, and the
standard text-processing commands used by the upstream scripts.

Upstream files are rooted at `/opt/arriba`; bundled release databases are in
`/opt/arriba/database` and provenance is in
`/opt/arriba/share/provenance/source.txt`.

The final runtime removes only the release tarball's embedded `.git` history
and compiler-only system headers/static-link objects pulled in transitively by
Debian R packages. Arriba data, source, documentation, examples, scripts,
licenses, dynamic libraries, R packages, and command-line functionality remain.

</details>

<details>
<summary>Boundaries</summary>

`run_arriba.sh` is upstream's deliberately simple demonstration workflow, not a
complete production pipeline for adapter trimming, sample QC, cohort handling,
or clinical reporting. Clinical use requires independent validation and local
quality/regulatory controls.

Arriba itself contains no GUI, browser UI, or long-running service.
`draw_fusions.R` creates a static PDF artifact. Upstream also recommends IGV for
manual alignment review, but IGV is an independent third-party desktop
application and is not bundled in this app; therefore TAFFISH GUI/noVNC rules do
not apply to this release.

</details>

<details>
<summary>Testing</summary>

Independent offline smoke modes check exact Arriba identity and provenance,
all four bundled database families and runtime dependencies, a tiny real SAM →
fusion-TSV invocation, static PDF generation from the upstream BCR–ABL1 fixture,
utility usage contracts, and real exon-number annotation. These checks verify
container integrity and representative execution. The utility smoke also runs
real tiny exon annotation, fusion-TSV-to-VCF conversion, and viral-expression
quantification paths, plus supporting-alignment extraction. These checks do not
establish scientific accuracy on a production RNA-seq cohort.

</details>

## Troubleshooting

- Empty or implausible results commonly indicate STAR was run without the
  recommended chimeric-alignment options or inputs use incompatible assemblies.
- `draw_fusions.R` needs an annotation whose gene/transcript IDs match the
  fusion TSV; BAM-backed coverage additionally requires a sorted/indexed BAM.
- Reference download/index creation is a networked, high-memory operation and
  is intentionally excluded from offline smoke testing.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT; draw_fusions.R is GPL-3.0-only.

TAFFISH app packaging is Apache-2.0. Upstream Arriba code, executable,
documentation, and databases are MIT/Expat; upstream `draw_fusions.R` is
GPL-3.0-only because it depends on GPL-licensed R packages. The upstream
`LICENSE` and database credits remain in `/opt/arriba`.

Cite Uhrig et al., “Accurate and efficient detection of gene fusions from RNA
sequencing data,” *Genome Research* 31:448–460 (2021), DOI
[`10.1101/gr.257246.119`](https://doi.org/10.1101/gr.257246.119), PMID
[`33441414`](https://pubmed.ncbi.nlm.nih.gov/33441414/).

Detailed upstream documentation: <https://arriba.readthedocs.io/en/latest/>.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
