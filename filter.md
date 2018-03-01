# Task: filter

```filter``` summarises and filters the HMMER results to identify hits that meet the given structure requirements.

[[https://github.com/ghoresh11/sling/blob/master/figs/filter.png]]

## Usage

```bash
sling filter <prep_id> <scan_id> <filter_id> <req> [options]
```

```<prep_id>```: ID given by the user for the previous preparation step.

```<scan_id>```: ID given by the user for the previous scanning step.

```<filter_id>```: ID given by the user for the this filtering step (can be the same as previous IDs).

```<req>``` : the name of a built-in requirement file `[toxins, RND_pump]` OR a path to a requirement file for a custom search. For details refer to [requirement file](requirement_file).

[Tutorial](use_cases#filter)

## Output

A directory ```<filter_id>_FILTER``` will be created in the working directory. A result file will be generated for each genome, saved as `BASENAME.csv`. For details on output file format, refer to [filter output](filter_output).

Additionally, a log file, ```LOG```, with the parameters and files used for this filtering step will be generated.


### Unfit hits

To generate reports with hits that were discarded, you must call `filter` with the `-u / --unfit` flag (See **Options**). This will create the directory `<filter_id>_FILTER/UNFIT with a file per genome named `BASENAME.csv`. For details on output file format, refer to [unfit filter output](unfit_filter_output).


## Options:

* `-u, --unfit`: call to report discarded hits
* `-o, --out_dir PATH`:  path to output directory. Default: working directory.
* `-s, --sep CHAR`: separator to use in the output file. Default: `,`
* `-mhs, --min_hmmscan_score INT`: minimum HMMER score to use for significant hits . Default: 20 
* `-df, --domains_file FILE`: tab delimited file of HMMER profiles and the expected length of their hits ([example](https://github.com/ghoresh11/sling/blob/master/sling/data/domains.txt)). Names of profiles should match names in the original HMM profile collection.
* `-di, --domains_to_ignore FILE`: a file with a list of profiles in the original HMM library to ignore in this step.

### Overriding requirement file: 

The following options can be used to override the parameters in the [requirement file](requirement_file):
* `-t, --order STR`: Order of partner genes relative to the hit.  Options: `[either, upstream, downstream, both]` 
* `-Mo, --max_overlap INT`: Maximum overlap between a hit and its partner(s) in basepairs 
* `-Md, --max_distance INT`: Maximum distance between a hit and its partner(s) in basepairs 
* `-mhl, --min_hit_length INT`: Minimum length of a hit ORF in amino acids  
* `-Mhl, --max_hit_length INT`: Maximum length of a hit ORF in amino acids  
* `-mul, --min_upstream_length INT`: Minimum length of the upstream partner ORF in amino-acids 
* `-Mul, --max_upstream_length INT`: Maximum length of the upstream partner ORF in amino-acids 
* `-mdl, --min_downstream_length INT`: Minimum length of the downstream partner ORF in amino-acids
* `-Mdl, --max_downstream_length INT`: Maximum length of the downstream partner ORF in amino-acids 
* `-Mda, --max_diff_avg_length INT`: Maximum difference from expected length of a hit 


[Next](group)
