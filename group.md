# Task: group

```group``` groups all hit and partner ORFs using sequence similarity networks.

[[https://github.com/ghoresh11/sling/blob/master/figs/group.png]]

## Usage

```bash
sling group <filter_id> <group_id> <hmm_db> [options]
```

```<filter_id>```: ID given by the user for previous filtering step.

```<group_id>```: ID given by the user for this grouping step (can be the same as ```<filter_id>```).

```<hmm_db>``` : the name of the built in use-cases `[toxins, RND_pump]` OR a path to a custom HMM library. 

To view all available built in collections and their parameters call:

```bash
sling view_dbs
```

[Tutorial](use_cases#group)

## Output

A directory ```<group_id>_GROUP``` will be created in the working directory. The following outputs will be generated.
1. `hits.csv`: count for each hit cluster in each of the genomes. Columns are hit clusters, rows are genomes.
2. `partners.csv` or `upstream.csv` or `downstream.csv`: count for each partner cluster in each of the genomes. Columns are partner clusters, rows are genomes.
3. `complete.csv`: count for each complete hit and partner combinations in each of the genomes. Columns are complete structures, rows are genomes.
4. If the `-u, --unfit` flag was called, `unfit.csv`: count for each unfit cluster in each of the genomes. Columns are hit clusters, rows are genomes. Unfit cluster names are mapped back to the hit clusters in brackets.

Additionally, detailed reports can be found on each cluster in the following directories:
1. `hit_clusters` ([output details](hit_clusters_output))
2. `partner_clusters` or `upstream_clusters` or `downstream_clusters` ([output details](partner_clusters_output))
3. `complete_clusters` ([output details](complete_clusters_output))
4. If the `-u, --unfit` flag was called, `unfit_clusters` ([output details](unfit_clusters_output))

Additionally, a log file, ```LOG```, with the parameters and files used for this filtering step will be generated.

### ITOL outputs

To generate files with hits that can be loaded directly into [ITOL](http://itol.embl.de/), you must call `group` with the `-it / --save_to_ITOL` flag. This will create the directory `<filter_id>_FILTER/ITOL` with files can be loaded into ITOL.

[[https://github.com/ghoresh11/sling/blob/master/figs/annotate.png]]

## Options

* `-u, --unfit`: call to report discarded hits.
* `-o, --out_dir PATH`:  path to output directory. Default: working directory.
* ```-c, --cpu INT```: number of CPUs to use. Default: 2.
* `-it, --save_to_ITOL`:  call to generate files that can be loaded into ITOL.
* `-mbe, --min_blast_evalue FLOAT`:  Minimum BLAST evalue to use for an edge in the sequence similarity network. Default: 0.01. 
* `-mi, --min_identity INT`:  Minimum BLAST identity to use for an edge in the sequence similarity network. Default: 30.
* `-s, --sep CHAR`: separator to use in the output file. Default: `,`
* `--makeblastdb`:  makeblastdb executable for BLAST+. [Default: `makeblastdb`].
* `--blastp`:  call to generate files that can be loaded into ITOL. [Default: `blastp`].


### Overriding default requirements: 

The following options can be used to override the default parameters:
* `-t, --order STR`: Order of partner genes relative to the hit.  Options: `[either, upstream, downstream, both]`. Default: either.

#### Changing Blast+ command

By default, sling will call Blast+ using the commands `makeblastdb` and `blastp`. If you use a different alias to these commands, change the CONFIG file in `sling/sling/CONFIG`

```
blastp     local_blastp_alias

makeblastdb     local_makeblastdb_alias
```

