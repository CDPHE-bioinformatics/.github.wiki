# Style Guide


## GitHub

**Q: How do we name and format git repositories?**

A: Here are some general guidelines:

- Git repositories should use lower case letters (when able) and use dashes (“-”) for spaces.
- For public repos (e.g. these repos are synced with DockerHub) you should include “CDPHE” in the repo name.
- If including the organism in the repo use the organism name and not the project type. Eg. Use “SARS-CoV-2” instead of “cov” or “covwwt”. Use “influenza” instead of “flu” or “fluwwt”.  
- The name “sandbox” is reserved for temporary repos where projects may require sharing code between team members.

Examples: `CDPHE-influenza`, `CDPHE-SARS-CoV-2`, `sandbox-influenza-wastewater`

**Q: How should branches be named?**

A: Branches should be named as “{your-initials}-{description}”. The there should be a dash (“-”) between your initials and the description. Use underscores (“_”) in place of spaces in the description. The description can be whatever you want it to be. 

Examples: `mhr-add_nextclade`, `dlp-issue_27`

## WDL

**Q: How should tasks be named in WDLs?**

A: WDL tasks should be named as “{verb}_{software}”. Software can be omitted if there isn’t a specific piece of software being used in that task. For example if the task is using a python script. 

Examples: `align_reads_bwa`, `capture_version`, `calc_percent_coverage`, `calc_bam_stats_samtools`
