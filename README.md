# test-seqera-catalog

How each pipeline runs at Sage, revision by revision, and the Seqera workspaces it runs in, for [sage-seqera-harness](https://github.com/Sage-Bionetworks-Workflows/sage-seqera-harness). A project pins a tag of this repository in its `project.yml`, so a change to an entry is a new tag.

- `pipelines/<name>.yml`: one file per pipeline. A run names it as `<name>@<revision>`, the name being the file's with `/` read as `-`: `nf-core/rnaseq@3.26.0` is `pipelines/nf-core-rnaseq.yml`, and `nf-sra2fastq@v0.2.0` is `pipelines/nf-sra2fastq.yml`. Each revision gives the Nextflow version and variables it needs, its samplesheet schema, the presets it offers, and where it publishes its metrics.
- `workspaces/<name>.yml`: one file per Seqera workspace.
- `catalog.yml`: the oldest harness version that reads this catalog.

What each field means is in the harness's [requirements](https://github.com/Sage-Bionetworks-Workflows/sage-seqera-harness/blob/main/docs/requirements.md). CI validates every file with `harness catalog check`.
