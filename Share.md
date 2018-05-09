# Share your HMM library and structural requirements

If you have constucted your own HMM library collection and structural requirements, these can be added into SLING so that other users may easily apply the same search on other datasets.

You may share your collections via email or by uploading directly to git.

## email

Please email the HMM library and structural requirements to [gh11@sanger.ac.uk](gh11@sanger.ac.uk).

## Contribute to git rep

### Fork the SLING repository
1. Go to the sling [git repository](https://github.com/ghoresh11/sling)
2. Click on "Fork" on the top right corner.
3. Open a shell/terminal
4. Clone your forked repository locally:

```bash
git clone https://github.com/your_git_username/sling.git
```

Note to add your username to the link

5. Go into the repository

```bash 
cd sling
```

6. Add connection to original repository:

```bash
git remote add ghoresh11 git@github.com:ghoresh11/sling.git
```

### Make changes

1. Go into the directory:
``` cd sling/```
2. Add the name of your database to the ```utils.py``` file:
```python
databases = ["toxins", "RND_pump","new_collection"]
```

Where ```new_collection``` is a descriptive name of your choice.

3. Go into the data directory ```cd data/```.

4. Add the the HMM library files (including outputs of hmmpress) to the data folder with the same name ```new_collection``` and a requirement file named ```new_collection.txt```.

(Please copy the template from ```toxins.txt``` or ```default.txt```.)

### Upload your changes

1. Go back to the sling home:

```bash
cd  ../../
```

2. Add the files you've changed:

```bash
git add sling/
```

3. Commit the changes:

```bash
git commit -m "username added HMM library and requirement files for new_collection"
```

4. Push your changes:

```bash
git push
```





