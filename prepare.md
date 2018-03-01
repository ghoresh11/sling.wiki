# Task: prepare

```prepare``` preprocessess the input genomes (in FASTA format, and optionally GFF format) for use by the following tasks.

[[https://github.com/ghoresh11/sling/blob/master/figs/input.png]]

## Usage

```bash
sling prepare <prep_id> <input_dir> [options]
```

```<prep_id>```: ID given by the user for this preparation step.

```<input_dir>``` : path to the directory containing all the genomes to be processed. 

The basenames of the corresponding GFF and FASTA files must be the same. The descriptors in the first column of the GFF file must match the FASTA contig descriptors. Only CDSs will be taken from the GFF files. For details on GFF file format please refer to [GFF/GTF File Format](https://www.ensembl.org/info/website/upload/gff.html).

[Tutorial](use_cases#prepare)

## Output

A directory ```<prep_id>_PREPARE``` will be created in the working directory. The following outputs will be generated:
1. A protein FASTA file with all the open reading frames (ORF) using a six-frame translation for each genome (saved as `BASENAME.sixframe.fasta`) 
2. A BED file with all the locations of the ORFs of the six-frame translations for each genome (saved as `BASENAME.sixframe.bed`)
3. If annotation given, a protein FASTA file with all the open reading frames from the annotation for each genome (saved as `BASENAME.annotated.fasta`)
4. If annotation given, a BED file with all the open reading frames from the annotation for each genome (saved as `BASENAME.annotated.bed`)
5. A log file, ```LOG```, with the parameters and files used for this preparation step.

## Options:

* ```-o, --out_dir PATH```: PATH to output directory. Default: working directory.
* ```-c, --cpu INT```: number of CPUs to use. Default: 1. **Increase to improve performance.**
* ```-fs, --fasta_suffix STR ```: suffix of the FASTA files in ```<input_dir>```. Default: ".fasta"
* ```-gs, --gff_suffix STR```: suffix of the GFF files in the ```<input_dir>```. Default: ".gff"
* ```-gd, --gff_dir PATH```: path to the directory containing the annotated genomes in GFF format (if different from ```<input_dir>```. 
* ```-mol, --min_orf_length INT```: minimum length of an ORF to be kept for the six-frame translation in amino acids. Default: 20.
* ```-sc, --start_codons STR```: the start codons to be considered for an ORF in hierarchical order of use, separated by a comma. Default: `atg,gtg,ttg`. Example: All ORFs will be searched first and foremost for the longest reading frame starting with "atg". If one isn't found that is longer than `min_orf_length`, an ORF starting with "gtg" is searched for. Finally "ttg", is the last resort.
* ```-ct, --codon_table STR```: The codon table to be used by BioPython for translation of the nucleotide sequence (see [BioPython documentation](http://biopython.org/DIST/docs/api/Bio.Seq-module.html)). Default: Standard.


[Next](scan) 
