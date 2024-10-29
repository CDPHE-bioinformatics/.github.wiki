# Style Guide

Conforming to team coding conventions is sometimes a challenge, but it improves collaboration and development speed. These conventions are based conversations we have had as a team.

## Python

For Python, the go to resource is PEP-8. A Python Enhancement Proposal (PEP) is a design document providing information to the Python community, or describing a new feature for Python or its processes or environment.  The following conventions are highlights from PEP-8, insights from other documentation, or rules our team has found useful:

Variable names:

- single letter variable names should nearly always be avoided
- avoid abbreviations and acronyms where possible
- prefer lowercase with underscores

See also:

- <https://peps.python.org/pep-0008/>
- <https://yiluheihei.github.io/good-practice-bioinformatics/python-style-guide.html>

## GitHub

**Q: How do we name and format git repositories?**

A: Here are some general guidelines:

- Git repositories should use lower case letters (when able) and use dashes (“-”) for spaces.
- For public repos (e.g. these repos are synced with DockerHub) you should include “CDPHE” in the repo name.
- If including the organism in the repo use the organism name and not the project type. Eg. Use “SARS-CoV-2” instead of “cov” or “covwwt”. Use “influenza” instead of “flu” or “fluwwt”.  
- The name “sandbox” is reserved for temporary repos where projects may require sharing code between team members.

Examples: `CDPHE-influenza`, `CDPHE-SARS-CoV-2`, `sandbox-influenza-wastewater`

**Q: How should branches be named?**

A: Branches should be named as `{your-initials}-{description}`. The there should be a dash (`-`) between your initials and the description. Use underscores (`_`) in place of spaces in the description. The description can be whatever you want it to be.

Examples: `mhr-add_nextclade`, `dlp-issue_27`

## WDL

**Q: How should tasks be named in WDLs?**

A: WDL tasks should be named as `{verb}_{software}`. Software can be omitted if there isn’t a specific piece of software being used in that task. For example if the task is using a python script.

Examples: `align_reads_bwa`, `capture_version`, `calc_percent_coverage`, `calc_bam_stats_samtools`

## Terra

Workspace data  keys should be formatted as {organism}_description_{file_type}
and should not include spaces. Examples include “covid_genome_fa” which refers
to covid reference genome that is formatted as a fasta file,
“covid_concat_assembly_software_ont_py” which refers to a python script that
concatenates the ONT assembly software used for covid assembly.

See also:

- <https://theiagen.notion.site/Style-Guide-WDL-Workflow-Development-bb456f34322d4f4db699d4029050481c>

## Versioning

The goal is to implement [Semantic Versioning](https://semver.org/) practices for recording and standardizing version history of workflows and github repositories. This will ensure all changes to workflows and code, both major and minor, are tracked appropriately. This will also have important consequences for properly managing data from pipeline result files.
