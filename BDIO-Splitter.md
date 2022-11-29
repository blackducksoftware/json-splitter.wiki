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

Invoke as following:

```
python3 split_scan_graph_bdio.py -in source-folder -out outdir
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

## Command line options:
```
options:
  -h, --help            show this help message and exit
  -in INPUT_DIR, --input-dir INPUT_DIR
                        Location for uncompressed source BDIO file
  -out OUTPUT_DIR, --output-dir OUTPUT_DIR
                        Lokation for generated BDIO filesets
  -mn MAX_FILE_ENTRIES, --max-file-entries MAX_FILE_ENTRIES
                        Maximum scan node entries per generated BDIO file
  -mcn MAX_CHUNK_NODES, --max-chunk-nodes MAX_CHUNK_NODES
                        Maximum scan node entries per single bdio-entry file
  -pn PROJECT_NAME, --project-name PROJECT_NAME
                        Change project name
  -pv PROJECT_VERSION, --project-version PROJECT_VERSION
                        Change project version
```

# TODO

* Add file size computation for bdio-entry-xx.jsonld files
