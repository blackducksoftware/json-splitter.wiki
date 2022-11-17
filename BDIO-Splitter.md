# BDIO Splitter 

BDIO Splitter allows to split BDIO files containing scan graph produced by Signature Scanner version 8.x

## Disclaimer

At the moment there are no convenient command-line processing (to be implemented soon)

# Usage

The process is as following:

uncompress original file into the source directory:
It should produce a dataset looking like following:

```
source-folder
|- bdio-header.jsonld
|- bdio-entry-00.jsonld
. . .
```

Set `datadir` variable to the source folder
Set `outdir` variable to the destination folder

Invoke as following:

```
python3 split_scan_graph_bdio.py
```

Once completed outdir will contain a set of folders
```
outdir
|- _part00
|- _part01
. . .
```

Each containing a set of **jsonld** files that will make a valid BDIO document

Compress them by executing the following command in the `outdir` folder:

```
for i in _* ; do echo $i ; (cd $i ; zip ../${i}.bdio bdio-header.jsonld bdio-entry-* ) ; done
```

this will produce a set of files as:

```
_part00.bdio
_part01.bdio
. . .
```

Each of them could be uploaded and processed individually

# TODO

* Add command line processing
* Add file size computation for bdio-entry-xx.jsonld files
* Add Project name and version override options