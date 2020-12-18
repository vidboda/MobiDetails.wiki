This wiki will describe how to use the batch variants creation capabilities of MobiDetails via [MDUtils](https://github.com/beboche/MDUtils).


****WARNING: if you downloaded the script before 2020-12-18, please redownload it as it was buggy. ****


# Step-by-step

Briefly, MDUtils is a set of python scripts.

The one of interest here is called:

create_vars_batch.py

## Install python 3

https://www.python.org/

## Install MDUtils

see [Installation instructions](https://github.com/beboche/MDUtils/blob/master/README.md#installation)

## Prepare your variants file

It is able to handle a text file containing variants to create in MobiDetails, one variant per line, format:

``NM_206933.2:c.2276G>T``

``RefSeq_accession_number.version:hgvs_cDNA_nomenclature``

Or

``NC_000001.11:g.40817273T>G;KCNQ4``

``NCBI_chromosome:g.hgvs_genomic_nomenclature;hgnc_gene_name``

The latter format type MUST use hg38 coordinates.

Only one type of format per file can be used.

The RefSeq accession number and versions must match those in MobiDetails.

## Get your API key

Create yourself an account at [MobiDetails](https://mobidetails.iurc.montp.inserm.fr/MD/). Once logged in, you will be able to copy your API key. Beware, this key is your identification to the MobiDetails API, therefore it is personal. The variants you create with are linked to your account.

## Run the batch variant creation script

You can also choose the server to which the request is being done, in case you have an running instance of MobiDetails (Default: https://mobidetails.iurc.montp.inserm.fr/MD/).

Please use the format option if you submit a file using genomic nomenclature.

```bash

python3 create_vars_batch.py -l </path/to/variants/list/variants.txt> -k <api_key> [ -u <https://your.mobidetails.instance/>  -f <genomic> ]

```
