# Task: run

```run``` runs the complete search strategy.

[[https://github.com/ghoresh11/sling/blob/master/figs/fig1.png]]

## Usage

```bash
sling run <run_id> <input_dir> <hmm_db> [options]
```

```<run_id>```: ID given by the user for this run.

```<input_dir>``` : path to the directory containing all the genomes to be processed. The basenames of the corresponding GFF and FASTA files must be the same. The descriptors in the first column of the GFF file must match the FASTA contig descriptors. Only CDSs will be taken from the GFF files. For details on GFF file format please refer to [GFF/GTF File Format](https://www.ensembl.org/info/website/upload/gff.html).

```<hmm_db>``` : the name of an HMM collection built-in sling (```[toxins, RND_pump]```) OR a path to a custom file of HMMs. The HMM file should be in standard HMMER3 format, as described in the [HMMER User Guide](http://eddylab.org/software/hmmer3/3.1b2/Userguide.pdf)

To view all available built in collections and their parameters call:

```bash
sling view_dbs
```

[Tutorial](use_cases#run)

## Output

Four directories will be created in the working directory, for each step of the search. For details on the output files generated, please click on the link.
1. `<run_id>_PREPARE` ([details](prepare#output))
2. `<run_id>_SCAN` ([details](scan#output))
3. `<run_id>_FILTER` ([details](filter#output))
4. `<run_id>_GROUP` ([details](group#output))


## Options:

### General options
* ```-o, --out_dir PATH```: PATH to output directory. Default: working directory.
* ```-c, --cpu INT```: number of CPUs to use. Default: 1. **Increase to improve performance.**
* `-u, --unfit`: call to report discarded hits
* `-s, --sep CHAR`: separator to use in the output file. Default: `,`
* `-it, --save_to_ITOL`:  call to generate files that can be loaded into ITOL.

### Executables

* `--hmmsearch`:  hmmsearch executable for HMMER. Change here to `hmmscan` if wish to run scan instead of search. Beware that hmmscan is much slower than hmmsearch. [Default: hmmsearch]
* `--hmmpress`:  hmmpress executable for HMMER (required when running `hmmscan`). [Default: hmmpress].
* `--makeblastdb`:  makeblastdb executable for BLAST+. [Default: makeblastdb].
* `--blastp`:  call to generate files that can be loaded into ITOL. [Default: blastp].


### Preparation step options
* ```-fs, --fasta_suffix STR ```: suffix of the FASTA files in ```<input_dir>```. Default: ".fasta"
* ```-gs, --gff_suffix STR```: suffix of the GFF files in the ```<input_dir>```. Default: ".gff"
* ```-gd, --gff_dir PATH```: path to the directory containing the annotated genomes in GFF format (if different from ```<input_dir>```. 
* ```-mol, --min_orf_length INT```: minimum length of an ORF to be kept for the six-frame translation in amino acids. Default: 20.
* ```-sc, --start_codons STR```: the start codons to be considered for an ORF in hierarchical order of use, separated by a comma. Default: `atg,gtg,ttg`. Example: All ORFs will be searched first and foremost for the longest reading frame starting with "atg". If one isn't found that is longer than `min_orf_length`, an ORF starting with "gtg" is searched for. Finally "ttg", is the last resort.
* ```-ct, --codon_table STR```: The codon table to be used by BioPython for translation of the nucleotide sequence (see [BioPython documentation](http://biopython.org/DIST/docs/api/Bio.Seq-module.html)). Default: Standard.

### Filtering step options
* `-mhs, --min_hmmscan_score INT`: minimum HMMER score to use for significant hits . Default: 20 
* `-df, --domains_file FILE`: tab delimited file of HMMER profiles and the expected length of their hits ([example](https://github.com/ghoresh11/sling/blob/master/sling/data/domains.txt)). Names of profiles should match names in the original HMM profile collection.
* `-di, --domains_to_ignore FILE`: a file with a list of profiles in the original HMM library to ignore in this step.

### Grouping step options
* `-mbe, --min_blast_evalue FLOAT`:  Minimum BLAST evalue to use for an edge in the sequence similarity network. Default: 0.01. 
* `-mi, --min_identity INT`:  Minimum BLAST identity to use for an edge in the sequence similarity network. Default: 30.

### Overriding default requirements: 


The following options can be used to override the default [structural requirements](requirements):
* `-t, --order STR`: Order of partner genes relative to the hit.  Options: `[either, upstream, downstream, both]`. Default: either. 
* `-Mo, --max_overlap INT`: Maximum overlap between a hit and its partner(s) in basepairs. Default: 300
* `-Md, --max_distance INT`: Maximum distance between a hit and its partner(s) in basepairs. Default: 10000000
* `-mhl, --min_hit_length INT`: Minimum length of a hit ORF in amino acids. Default: 1
* `-Mhl, --max_hit_length INT`: Maximum length of a hit ORF in amino acids. Default: 10000000
* `-mul, --min_upstream_length INT`: Minimum length of the upstream partner ORF in amino-acids. Default: 1
* `-Mul, --max_upstream_length INT`: Maximum length of the upstream partner ORF in amino-acids. Default: 10000000
* `-mdl, --min_downstream_length INT`: Minimum length of the downstream partner ORF in amino-acids. Default: 1
* `-Mdl, --max_downstream_length INT`: Maximum length of the downstream partner ORF in amino-acids. Default: 10000000
* `-Mda, --max_diff_avg_length INT`: Maximum difference from expected length of a hit. Default: 10000000


