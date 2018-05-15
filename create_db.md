## create_db

If you have constructed your own HMM library and structural requirements, you may wish to add their implementation as built into SLING for ease of use and to share with other users.

To create a built in collection locally: 

```bash
sling create_db <name> <hmm_file> <options: structural_requirements>
```
Where: 

```<collection_name>```: Custom name for this collection

```<hmm_db>``` : File of HMM profiles. The HMM file should be in standard HMMER3 format, as described in the [HMMER User Guide](http://eddylab.org/software/hmmer3/3.1b2/Userguide.pdf)

```<structural requirements>```: List of specific structural requirements for this collection. If not given, default flexible requirements are used. For options please refer to [structural requirements](requirements).

After running this command, the new collection will be installed and available locally. You can check this by running:

```bash
sling view_dbs
```

You can now run SLING with the new built-in collection:

```bash
sling run id genomes <name> <options>
```

## Contributing to the git repository

If you would like to apply the changes to the local git repository, fork the repository and provide SLING with the path to the forked repository using the flag `--sling_dir`:

```bash
sling create_db <name> <hmm_file> --sling_dir <sling_dir> <options: structural_requirements>
```

You can then create a pull request to upload the modified files.


You may also share your contribution by creating a pull request to the SLING repository.
