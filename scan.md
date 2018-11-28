# Task: scan

```scan``` uses HMMER to scan the ORFs from the preparation step for a collection of HMM profiles.

For more information on running `HMMER` manually please refer the the [HMMER User Guide](http://eddylab.org/software/hmmer3/3.1b2/Userguide.pdf). If you require changes to the `hmmscan` command in sling, please contact [Gal Horesh](gh11@sanger.ac.uk).

[[https://github.com/ghoresh11/sling/blob/master/figs/scan.png]]

## Usage

```bash
sling scan <prep_id> <scan_id> <hmm_db> [options]
```

```<prep_id>```: ID given by the user for the previous preparation step.

```<scan_id>```: ID given by the user for the this scanning step (can be the same as ```<prep_id>```).

```<hmm_db>``` : the name of an HMM collection built-in sling (```[toxins, RND_pump]```) OR a path to a custom file of HMMs. The HMM file should be in standard HMMER3 format, as described in the [HMMER User Guide](http://eddylab.org/software/hmmer3/3.1b2/Userguide.pdf)

To view all available built in collections and their parameters call:

```bash
sling view_dbs
```

To improve performance, ensure you modify the ```--cpu``` option (below) and that your executor is allocated a sufficient number of CPUs.

[Tutorial](use_cases#scan)

## Output

A directory ```<scan_id>_SCAN``` will be created in the working directory. The following outputs will be generated:
1. HMMER results file for the sixframe translation ORFs saved as `BASENAME.sixframe.result`) 
2. If annotation given in preparation step, HMMER results file for the annotation's ORFs saved as `BASENAME.annotated.result`) 
3. A log file, ```LOG```, with the parameters and files used for this scanning step.

## Options:

* ```-o, --out_dir PATH```: PATH to output directory. Default: working directory.
* ```-c, --cpu INT```: number of CPUs to use. Default: 2. **Increase to improve performance.**

* `--hmmsearch`:  hmmsearch executable for HMMER. Change here to `hmmscan` if wish to run scan instead of search. Beware that hmmscan is much slower than hmmsearch. [Default: `hmmsearch`]
* `--hmmpress`:  hmmpress executable for HMMER (required when running `hmmscan`). [Default: `hmmpress`].


#### Terminating this command

In order to terminate this job please use `Ctrl` + `Z`.

[Next](filter) 
