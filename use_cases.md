# Quick start


For a quick-start to search for a built-in collections call:

```bash
sling run id genomes/ toxins -u --itol
```

or if using a custom collection of HMMs:

```bash
sling run id genomes/ hmm_file -u --itol
```

Where genomes is a directory containing either:

1. Genomes in FASTA format only.

2. Genomes in GFF format only, with the FASTA sequence appended at the end of the file (for example, output of running [PROKKA](https://github.com/tseemann/prokka)).

3. Genomes in FASTA format and GFF format separately. In this case the basenames of the corresponding GFF and FASTA files must be the same. The descriptors in the first column of the GFF file must match the FASTA contig descriptors.

The `-u` flag states that discarded hits should be reported.

The `--itol` flag states that files should be created to load into ITOL.

The [output directories](run#output) will be created in the current working directory. To change the this set the `-o` flag.


## Built-in collections

To view the list of available built in collections and the parameters used in their search call the command:

```bash
sling view_dbs
```

## Pre-setting a built-in collection

By default, the structural requirements used will be flexible. If using your own HMM profiles, and wanting to create a built-in collection with a set of structural requirements, call the command [create_db](#create_db) command. For instance, to create a collection from `hmm_file` called `example` with minimum hit length of 400aa and a maximum hit length of 1400aa call:

```bash
 sling create_db example hmm_file --min_hit_length 400 --max_hit_length 1400
```

All structural requirements are detailed in [here](#requirements). Any requirement that isn't set will use the default.

You can view the collection you've created using the command:

``` bash
sling view_dbs
```

## Overriding built-in requirements

If you would like to override the structural requirements for any built-in HMM collections, you can set these requirements by the flags detailed in [filter](filter#overriding-requirement-file).

For example, to modify the maximum overlap to 30 bp and maximum distance to 500 bp:

```bash
sling run id genomes/ toxins -Mo 30 -Md 500  -u --itol
```

## Changing BLAST+ or HMMER executables

Make sure to change the `blast` or `HMMER` executables if their default is different on your server. The versions used are detailed in the `LOG` file for the SCAN and GROUP step.


```bash
sling run id genomes/ toxins --hmmsearch hmmsearch3 --blastp blastp3.7 --makeblastdb makeblastdb3.7  -u --itol
```

If you with to run `hmmscan` instead of `hmmsearch`, simply set the `--hmmsearch` executable to `hmmscan` (this is much slower...).

```bash
sling run id genomes/ toxins --hmmsearch hmmscan  -u --itol
```


# Step by Step

Below, more specific options are described per task. These options can also be called using the `run` task.

## Prepare

To run only the preparation step on the input genomes:

```bash
sling prepare ID_prep genomes
```

`ID_prep` is the ID for this preparation step.

`genomes` is the input directory (as detailed above)


The [output directory](prepare#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag:


### Using different file extensions or file locations

If the FASTA files or GFF files have a different extensions from the standard `.fasta` or `.gff`, you can modify the `-fs` (fasta_suffix) and `-gs` (gff_suffix) flags:

```bash
sling prepare ID genomes/ -fs .fna -gs .gff3
```

If the GFF files are in a different directory from the FASTA files, this can be modified using the `-gd` (gff_directory) flag:

```bash
sling prepare ID_prep genomes/ -gd path/to/gff_files
```

### Parameters of the six-frame translation

By default, ORFs will be used for further analysis only if they are of length 20 aa or more. To modify this, set the `-mol` (min_orf_length) flag.

To modify the start codons that can be used, start codons should be given in hierarchical order, separated by a comma, using the `-sc` (start_codons) flag.

The codon table used by [BioPython](http://biopython.org/DIST/docs/tutorial/Tutorial.html#sec:translation) can be modified using the `-ct` (codon_table) flag.

In this example, the standard translation table will be used and only ORFs that are 50 aa long that start with "ATG" or "TTG" will be considered:

```bash
sling prepare ID_prep genomes -mol 50 -sc atg,ttg -ct Standard
```

## Scan

To run only the scanning step on a built-in collection:

```bash
sling scan ID toxins
```

or on a custom collection of HMM files:

```bash
sling scan ID hmm_file
```

If using a different ID in this step from the preparation step, you can provide SLING with the ID of the preparation step:

```bash
sling scan ID2 toxins --prep_id ID
```


`toxins` is the name of a built-in HMM collection

or

`hmm_file` is the path to a file containing the HMM profiles. The HMM file should be in standard HMMER3 format, as described in the [HMMER User Guide](http://eddylab.org/software/hmmer3/3.1b2/Userguide.pdf)


The [output directory](scan#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag.

**Important:** sling will search for the outputs of the preparation step (`ID_PREPARE`) in the current working directory. If these are saved elsewhere, modify the `-o` flag accordingly.



## Filter

To run only the filtering step:

```bash
sling filter ID toxins
```

or

```bash
sling filter ID hmm_file
```

If the ID of the preparation and scan step are different:

```bash
sling filter ID3 toxins --prep_id ID --scan_id ID2
```

`toxins` is the name of a built-in HMM collection

or

`hmm_file` is the path to a custom made HMM library file.

The [output directory](filter#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag.

**Important:** sling will search for the outputs of the preparation step and scanning step in the current working directory. If these are saved elsewhere, modify the `-o` flag accordingly.


### Reporting discarded hits

To report discarded hits, ensure to add the `-u` flag:

```bash
sling filter ID toxins -u
```

or

```bash
sling filter ID hmm_file -u
```

### Overriding built-in requirements

If you would like to override the default structural requirements, you can set these requirements using the flags detailed in [filter](filter#overriding-requirement-file).

For example, to modify the maximum overlap to 30 bp and maximum distance to 500 bp and order to upstream:

```bash
sling filter ID toxins -Mo 30 -Md 500 -t upstream
```


### Profile specific lengths

In some cases, the HMM collection used in [scan](scan) may include many different HMM profiles for different genes. You may want to apply an HMM profile specific length requirement. For example, the toxin profiles used in our example are very versatile in their average length in [TADB](https://www.ncbi.nlm.nih.gov/pubmed/20929871). Therefore, we provide a [file containing the expected length of each toxin](https://github.com/ghoresh11/sling/blob/master/sling/data/domains.txt). You can provide a custom file using the `-df` flag for profile specific length requirements.

To define the permitted difference between the profile specific length and a hit to be considered in sling, modify the `-Mda` flag.


### Ignoring HMM profiles from scan step

If you have included many HMM profiles in the scanning step for thoroughness, and at this stage you do not wish to carry on with all the profiles for downstream analysis, you can provide sling with a plain text file of all the profiles to ignore separated by a new line with the `-di` flag.

```bash
sling filter ID toxins -di /path/to/file/profiles_to_ignore.txt
```

## Group

To run only the grouping step:

```bash
sling group ID toxins
```

or

```bash
sling group ID hmm_file
```

If using a different ID from the filtering step, you can set the flag:

```bash
sling group ID toxins --filter_id ID3
```


`toxins` is the name of a built-in HMM collection

or

`hmm_file` is the path to a custom made HMM library file.

The [output directory](group#output) will be created in the current directory. If you would like to save the outputs to a different directory, set the `-o` flag.

**Important:** sling will search for the outputs of the filtering step in the current working directory. If these are saved elsewhere, modify the `-o` flag accordingly.


### Reporting discarded hits

To report discarded hits, ensure to add the `-u` flag. **Note** that you must have called `-u` in the filtering step to report the discarded hits in the grouping step.

```bash
sling group ID toxins -u
```

### ITOL files

To generate files that can be loaded into ITOL, add the `--itol` flag:

```bash
sling group ID toxins --itol
```


### Overriding built-in requirements

The filtering step only uses the `order` requirement in the analysis. If you would like to override this structural requirement for the built-in HMM collections or given in the [requirement file](requirement_file), you can set it using `-t` flag.

For example, in the case below a cognate antitoxin will only be considered to be `upstream` to the toxin, and not on `either` side which is the default setting. **Note** the `order` you use in the filtering step should be the same as that in the grouping step.

```bash
sling group ID toxins -t upstream
```
### BLAST output requirements

To change the minimum requirements for two ORF to be considered homologous from the BLAST outputs, you can change the `-mbe, --min_blast_evalue` flag to set the minimum E-value reported by BLAST, the `-mi, --min_identity` flag for the minimum identity between two ORFs and the `-lc, --length_coverage` flag for setting the coverage of the BLAST alignment.

In this example, two ORFs with an alignment with an E-value of 0.001 or less, identity of 80% that covers 0.8 of the query length or more will have an edge between them in the sequence similarity network:

```bash
sling group ID_toxins_2 ID_toxins_3b toxins -mbe 0.001 -mi 80 -lc 0.8
```
