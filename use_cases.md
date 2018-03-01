# Tutorial

## Example collection

To run the examples, `cd` into the example directory in sling:

```bash
cd sling/example/
```

In this directory you will find a directory called `genomes` that has two GFF files and two FASTA files.

Note that the basenames of the corresponding GFF and FASTA files match. The descriptors in the first column of the GFF file match the FASTA contig descriptors. 

## Run

### Built-in collections

To run a complete search using one of the built-in HMM collections (`toxins`,`RND_pump`):

```bash
sling run ID1 genomes/ toxins toxins --cpu 20
```

`ID1` is the ID for this run. 

`genomes` is the input directory for the GFF and FASTA files. Note that if the FASTA files do not have  corresponding GFF files, sling will run the analysis only on the six-frame translated genomes.

`toxins` is the name of a built-in HMM collection and the name of a built-in requirement file. 

`--cpu` is an optional flag to allocate the number of CPUs for this run. We recommend supplying a sufficient number of CPUs to improve performance.

The [output directories](run#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag:

```bash
sling run ID1 genomes/ toxins toxins --cpu 20 -o /some/other/directory/
```

#### Overriding built-in requirements

If you would like to override the structural requirements for the built-in HMM collections, you can set these requirements by the flags detailed in [filter](filter#overriding-requirement-file).

For example, to modify the maximum overlap to 30 bp and maximum distance to 500 bp:

```bash
sling run ID1 genomes/ toxins toxins --cpu 20 -Mo 30 -Md 500
```

Alternatively, if you would like to override all requirements, you may provide a custom [requirement file](requirement_file) and provide it as the last argument in `run`:

```bash
sling run ID1 genomes/ toxins path/to/requirement_file --cpu 20
```

### Custom collections

To run a complete search using a custom HMM collection:

```bash
sling run ID2 genomes/ hmm_file req_file.txt --cpu 20
```

`ID2` is the ID for this run. 

`genomes` is the input directory for the GFF and FASTA files. Note that if the FASTA files do not have  corresponding GFF files, sling will run the analysis only on the six-frame translated genomes.

`hmm_file` is the path to a file containing the HMM profiles. In this example, the HMM profile of the _ACR_tran_ Pfam domain is provided in the file `hmm_file` in the `example` directory. The HMM file should be in standard HMMER3 format, as described in the [HMMER User Guide](http://eddylab.org/software/hmmer3/3.1b2/Userguide.pdf)

`req_file.txt` is the path to a requirements file containing all the structural parameters. In this example, the requirements are provided in the file `req_file.txt` in the `example` directory.

`--cpu` is an optional flag to allocate the number of CPUs for this run. We recommend supplying a sufficient number of CPUs to improve performance.

The [output directories](run#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag:

```bash
sling run ID2 genomes/ hmm_file req_file.txt  --cpu 20 -o /some/other/directory/
```

### Reporting discarded hits

To report discarded hits, ensure to add the `-u` flag:

```bash
sling run ID1 genomes/ toxins toxins --cpu 20 -u
```

or

```bash
sling run ID2 genomes/ hmm_file req_file.txt  --cpu 20 -u
```

### ITOL files

To generate files that can be loaded into ITOL, add the `-it` flag:

```bash
sling run ID1 genomes/ toxins toxins --cpu 20 -it
```

or

```bash
sling run ID2 genomes/ hmm_file req_file.txt  --cpu 20 -it
```

Below, more specific options are described per task. These options can also be called using the `run` task.

# Step by Step

## Prepare

To run only the preparation step on the input genomes:

```bash
sling prepare ID_prep genomes/ --cpu 20
```

`ID_prep` is the ID for this preparation step. 

`genomes` is the input directory for the GFF and FASTA files. Note that if the FASTA files do not have  corresponding GFF files, sling will run the analysis only on the six-frame translated genomes.

`--cpu` is an optional flag to allocate the number of CPUs for this run. We recommend supplying a sufficient number of CPUs to improve performance.

The [output directory](prepare#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag:

```bash
sling prepare ID_prep genomes/ --cpu 20 -o /some/other/directory/
```

### Using different file extensions or file locations

If the FASTA files or GFF files have a different extensions from the standard `.fasta` or `.gff`, you can modify the `-fs` (fasta_suffix) and `-gs` (gff_suffix) flags:

```bash
sling prepare ID_prep genomes/ --cpu 20 -fs .fna -gs .gff3
```

If the GFF files are in a different directory from the FASTA files, this can be modified using the `-gd` (gff_directory) flag:

```bash
sling prepare ID_prep genomes/ --cpu 20 -gd path/to/gff_files
```

### Parameters of the six-frame translation

By default, ORFs will be used for further analysis only if they are of length 20 aa or more. To modify this, set the `-mol` (min_orf_length) flag.

To modify the start codons that can be used, start codons should be given in hierarchical order, separated by a comma, using the `-sc` (start_codons) flag.

The codon table used by [BioPython](http://biopython.org/DIST/docs/tutorial/Tutorial.html#sec:translation) can be modified using the `-ct` (codon_table) flag.

In this example, the standard translation table will be used and only ORFs that are 50 aa long that start with "ATG" or "TTG" will be considered:

```bash
sling prepare ID_prep genomes/ --cpu 20 -mol 50 -sc atg,ttg -ct Standard
```


## Scan

To run only the scanning step:

```bash
sling scan ID_prep ID_toxins toxins --cpu 20
```

or

```bash
sling scan ID_prep ID_custom hmm_file --cpu 20
```

`ID_prep` is the ID for the previous preparation step. This scanning step will use ID3's outputs for scanning.

`ID_toxins` and `ID_custom` are the IDs for this scanning step. Note that the same preparation can be used for multiple scan runs. The unique IDs enable to run multiple scan simultaneously. 

`toxins` is the name of a built-in HMM collection

or

`hmm_file` is the path to a file containing the HMM profiles. In this example, the HMM profile of the _ACR_tran_ Pfam domain is provided in the file `hmm_file` in the `example` directory. The HMM file should be in standard HMMER3 format, as described in the [HMMER User Guide](http://eddylab.org/software/hmmer3/3.1b2/Userguide.pdf)

`--cpu` is an optional flag to allocate the number of CPUs for this run. We recommend supplying a sufficient number of CPUs to improve performance.

The [output directory](scan#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag.

**Important:** sling will search for the outputs of the preparation step (`ID_prep_PREPARE`) in the current working directory. If these are saved elsewhere, modify the `-o` flag accordingly. 

```bash
sling prepare ID_prep ID_toxins toxins --cpu 20 -o /directory/same/as/prepare/
```

or

```bash
sling prepare ID_prep ID_custom hmm_file --cpu 20 -o /directory/same/as/prepare/
``` 

## Filter

To run only the filtering step:

```bash
sling filter ID_prep ID_toxins ID_toxins_2 toxins
```

or

```bash
sling filter ID_prep ID_custom ID_custom_2 req_file.txt
```


`ID_prep` is the ID for the previous preparation step. This filtering step will use ID_preps's outputs for filtering.

`ID_toxins` or `ID_custom` is the ID used the previous scanning step. This filtering step will those outputs for filtering.

`ID_toxins_2` or `ID_custom_2` is the ID for this filtering step (for clarity, we use different IDs in each step, however, you may use the same ID for two consecutive steps).

`toxins` is the name of a built-in HMM collection

or

`req_file.txt` is the path to a requirements file containing all the structural parameters. In this example, the requirements are provided in the file `req_file.txt` in the `example` directory.

The [output directory](filter#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag.

**Important:** sling will search for the outputs of the preparation step and scanning step in the current working directory. If these are saved elsewhere, modify the `-o` flag accordingly. 

```bash
sling filter ID_prep ID_toxins ID_toxins_2 toxins -o /directory/same/as/prepare_and_scan/
```

or

```bash
sling filter ID_prep ID_custom ID_custom_2 req_file.txt -o /directory/same/as/prepare_and_scan/
```

### Reporting discarded hits

To report discarded hits, ensure to add the `-u` flag:

```bash
sling filter ID_prep ID_toxins ID_toxins_2u toxins -u
```

or

```bash
sling filter ID_prep ID_custom ID_custom_2u req_file.txt -u
```


### Overriding built-in requirements

If you would like to override the structural requirements for the built-in HMM collections or given in the [requirement file](requirement_file), you can set these requirements using the flags detailed in [filter](filter#overriding-requirement-file).

For example, to modify the maximum overlap to 30 bp and maximum distance to 500 bp and order to upstream:

```bash
sling filter ID_prep ID_toxins ID_toxins_2t toxins -Mo 30 -Md 500 -t upstream
```

or

```bash
sling filter ID_prep ID_custom ID_custom_2t req_file.txt -Mo 30 -Md 500 -t upstream
```


### Profile specific lengths

In some cases, the HMM collection used in [scan](scan) may include many different HMM profiles from different gene. You may want to apply an HMM profile specific length requirement. For example, the toxin profiles used in our example are very versatile in their average length in [TADB](https://www.ncbi.nlm.nih.gov/pubmed/20929871). Therefore, we provide a [file containing the expected length of each toxin](https://github.com/ghoresh11/sling/blob/master/sling/data/domains.txt). You can provide a custom file using the `-df` flag for profile specific length requirements.

To define the permitted difference between the profile specific length and a hit to be considered in sling, modify the `-Mda` flag.

**Example:** In the example directory, the file `profile_length` sets the average expected length of hits with the _ACR_tran_ domain at 1200 aa. By setting the `-Mda` flag to 250, we only accept ORFs which are between 950 and 1450 aa long:


```bash
sling filter ID_prep ID_custom ID_custom_2 req_file.txt -df profile_length -Mda 250
```

### Ignoring HMM profiles from scan step

If you have included many HMM profiles in the scanning step for thoroughness, and at this stage you do not wish to carry on with all the profiles for downstream analysis, you can provide sling with a plain text file of all the profiles to ignore separated by a new line with the `-di` flag.

```bash
sling filter ID_prep ID_toxins ID_toxins_2 toxins -di /path/to/file/profiles_to_ignore.txt
```

## Group

To run only the grouping step:

```bash
sling group ID_toxins_2 ID_toxins_3 toxins
```

or

```bash
sling group ID_custom_2 ID_custom_3 req_file.txt
```

`ID_toxins_2` or `ID_custom_2` is the ID for the previous filtering step. This grouping step will the previous filtering step's outputs for grouping.

`ID_toxins_3` or `ID_custom_3` is the ID for this grouping step (for clarity, we use different IDs in each step, however, you may use the same ID for two consecutive steps).

`toxins` is the name of a built-in HMM collection

or

`req_file.txt` is the path to a requirements file containing all the structural parameters. In this example, the requirements are provided in the file `req_file.txt` in the `example` directory.

The [output directory](group#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag.

**Important:** sling will search for the outputs of the filtering step in the current working directory. If these are saved elsewhere, modify the `-o` flag accordingly. 


```bash
sling group ID_toxins_2 ID_toxins_3 toxins -o /directory/same_as_filter/
```

or

```bash
sling group ID_custom_2 ID_custom_3 req_file.txt -o /directory/same_as_filter/
```

### Reporting discarded hits

To report discarded hits, ensure to add the `-u` flag. **Note** that you must have called `-u` in the filtering step to report the discarded hits in the grouping step.

```bash
sling group ID_toxins_2u ID_toxins_3u toxins -u
```

or

```bash
sling group ID_custom_2u ID_custom_3u req_file.txt -u
```

### ITOL files

To generate files that can be loaded into ITOL, add the `-it` flag:

```bash
sling group ID_toxins_2 ID_toxins_3 toxins -it
```

or

```bash
sling group ID_custom_2 ID_custom_3 req_file.txt -it
```

### Overriding built-in requirements

The filtering step only uses the `order` requirement in the analysis. If you would like to override this structural requirement for the built-in HMM collections or given in the [requirement file](requirement_file), you can set it using `-t` flag.

For example, in the case below a cognate antitoxin will only be considered to be `upstream` to the toxin, and not on `either` side which is the default setting. **Note** the `order` you use in the filtering step should be the same as that in the grouping step.

```bash
sling group ID_toxins_2t ID_toxins_3t toxins -t upstream
```
### BLAST output requirements

To change the minimum requirements for two ORF to be considered homologous from the BLAST outputs, you can change the `-mbe, --min_blast_evalue` flag to set the minimum E-value reported by BLAST, and the `-mi, --min_identity` flag for the minimum identity between two ORFs.

In this example, two ORFs with an alignment with an E-value of 0.001 or less and identity of 40% or more will have an edge between them in the sequence similarity network:

```bash
sling group ID_toxins_2 ID_toxins_3b toxins -mbe 0.001 -mi 40
```


