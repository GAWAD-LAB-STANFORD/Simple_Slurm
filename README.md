# Guide to Simple_Slurm

- [Purpose](#purpose)
- [How To Run](#how-to-run)
- [TODO and Notes](#todo-and-notes)

## Purpose
- This is a collection of simple slurm scripts for specific tasks, not fully fledged pipelines
- The job scripts request the cgawad slurm partition on Sherlock. Most of them also load software with `ml` and read tools, reference files and libraries from hard-coded paths under `/oak/stanford/groups/cgawad/` and `/home/groups/cgawad/`.

## How To Run
- Submit all jobs by using the submit_job.sh script
    - For help, use the *-h* or *--help* option like:

    ```bash
    sh submit_job.sh --help
    ```

- Choose one program per call with its flag: `--scope_cnv`, `--conserting_sc_cnv`, `--ginkgo_cnv`, `--demultiplex`, `--vaf_filter`, `--monovar`, `--lorenz_curve`, `--circle_map`, `--sig_profiler`, `--tranche_filter`, `--scan2`, `--variant_class`, `--mosdepth`, `--bam_metrics` or `--down_sample`. The help prints the required and optional arguments and an example command for each program.
- `--scan2` runs SCAN2 on b37 only. `submit_job.sh` sets the genome version to b37 for `--scan2`, and `scripts/Scan2.sh` exits with code 1 for any other genome version.

- You can use ~ if your file or folder is in your home directory, but otherwise use absolute paths. A bare file name resolves against the results directory only for `--vcf` and `--tsv` with `--sig_profiler`, `--vcf` with `--tranche_filter`, and `--final_snps` and `--final_indels` with `--circle_map`.
- You can have '/' or nothing at the end of a directory path, either is fine:
    - --results_dir /path/to/results/
    - --results_dir /path/to/results
	
## TODO and Notes
- Add HGMD simple slurm