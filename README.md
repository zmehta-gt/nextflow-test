# Tutorial

- Open [nf-core's website](https://nf-co.re/)
- Open [nextflow docs](https://www.nextflow.io/docs/latest/index.html)

```bash
# Create environment
mamba create -y -n nextflow_tutorial bioconda::nextflow bioconda::nf-core conda-forge::singularity # May use conda

# Test environment
nextflow info
nf-core --version
singularity --version

# Create GitHub Repo
## Create the repo in on GitHub.com
git clone <repo>
cd <repo>

# Create nf-core template
nf-core pipelines create # Do not create a GitHub repo to save time

# Move files over
mv <template>/* ./

# Commit changes
git add --all
git commit -m "feature: added nf-core template"
git push

# Add subworkflow / module
nf-core modules install quast
nf-core subworkflows install fastq_trim_fastp_fastqc

# Test the pipeline
nextflow run <pipeline_dir> --help
nextflow run <pipeline_dir> -profile test,singularity --outdir test

# Add new param to pipeline
nextflow pipelines schema build

# Lint the pipeline
nextflow pipelines schema lint # Should error out if added a new param without updating `nextflow.config`
nextflow pipelines lint
```

> Note: May want to set `NXF_SINGULARITY_CACHEDIR` and other [Nextflow environment variables](https://www.nextflow.io/docs/latest/reference/env-vars.html#environment-variables) to appropriate values (e.g. set cache to scratch storage)
> Use `stty erase ^H` to remove weird bug from running Nextflow

## Talking points

- Traditional pipeline vs dataflow programming model (e.g. re-entrancy, portability (package management), parallelization, etc.)
- Description of pipeline template
- Configuration
- Using examples for logic (e.g. [viralrecon](https://github.com/nf-core/viralrecon)
- Containerization
