taf-arriba 2.5.1-r1

Arriba detects gene fusions and aberrant transcripts from STAR-aligned RNA-seq.
This app includes the caller, STAR/samtools, reference workflow, bundled filter
databases, PDF visualization, and upstream utility scripts.

Usage:
  taf-arriba [-h | --help]
  taf-arriba [-v | --version]
  taf-arriba [ARRIBA_OPTIONS...]
  taf-arriba -- [ARRIBA_OPTIONS...]
  taf-arriba COMMAND [ARGS...]
  taf-arriba --compile [ARGS...]

Wrapper options:
  -h, --help       Show this TAFFISH app help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Stop wrapper parsing and pass following args to arriba

Upstream help:
  taf-arriba -- -h

Required Arriba inputs:
  -x FILE          Main STAR SAM/BAM/CRAM alignment
  -g FILE          Gene annotation GTF matching the assembly
  -a FILE          Reference assembly FASTA matching the alignment

Common Arriba options:
  -c FILE          Separate chimeric SAM from deprecated STAR mode
  -b FILE          Blacklist ranges/fusions
  -k FILE          Known fusions for sensitive filtering
  -t FILE          Known-fusion tags for output annotation
  -p FILE          Protein-domain GFF3
  -d FILE          Structural-variant breakpoint evidence from WGS
  -o FILE          Accepted fusion TSV; default fusions.tsv
  -O FILE          Optional discarded-candidate TSV

Example using bundled hg38 filter/annotation files:
  taf-arriba -x Aligned.out.bam -g annotation.gtf -a assembly.fa \
    -b /opt/arriba/database/blacklist_hg38_GRCh38_v2.5.1.tsv.gz \
    -k /opt/arriba/database/known_fusions_hg38_GRCh38_v2.5.1.tsv.gz \
    -t /opt/arriba/database/known_fusions_hg38_GRCh38_v2.5.1.tsv.gz \
    -p /opt/arriba/database/protein_domains_hg38_GRCh38_v2.5.1.gff3 \
    -o fusions.tsv -O fusions.discarded.tsv

Packaged workflow and helper commands:
  run_arriba.sh
  download_references.sh
  draw_fusions.R
  run_arriba_on_prealigned_bam.sh
  convert_fusions_to_vcf.sh
  annotate_exon_numbers.sh
  extract_fusion-supporting_alignments.sh
  quantify_virus_expression.sh

Full FASTQ workflow:
  taf-arriba run_arriba.sh STAR_index annotation.gtf assembly.fa \
    blacklist.tsv.gz known_fusions.tsv.gz protein_domains.gff3 \
    8 reads_1.fastq.gz reads_2.fastq.gz

Static PDF visualization:
  taf-arriba draw_fusions.R --fusions=fusions.tsv \
    --annotation=annotation.gtf --output=fusions.pdf

Key outputs:
  fusions.tsv                 Accepted fusion predictions
  fusions.discarded.tsv       Optional filtered candidates
  Aligned.sortedByCoord.out.bam and .bai from run_arriba.sh
  fusions.pdf                 Static visualization from draw_fusions.R

Resources and boundaries:
  Bundled databases cover hg19/hs37d5/GRCh37, hg38/GRCh38, mm10/GRCm38,
  and mm39/GRCm39 under /opt/arriba/database. They do not include full genome
  FASTA, GTF, or STAR indices. download_references.sh requires network access
  and STAR index generation can need roughly 45 GB RAM. Inputs and databases
  must use compatible coordinates. run_arriba.sh is an upstream demonstration
  workflow, not a complete clinical pipeline.

Platform and visualization:
  Native platform is linux/amd64. Docker/Podman use amd64 emulation on arm64
  hosts, which can be slower. draw_fusions.R writes a static PDF; this app has
  no GUI or browser service. IGV is an external application and is not bundled.

License:
  TAFFISH packaging is Apache-2.0. Upstream Arriba code, executable, docs, and
  databases are MIT/Expat; draw_fusions.R is GPL-3.0-only.

Documentation: https://arriba.readthedocs.io/en/latest/
