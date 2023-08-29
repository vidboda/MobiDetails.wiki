**Work in progress...**

## Warning:

This document describes local installation of MobiDetails. If you just want to **use** MobiDetails, go [there](https://mobidetails.iurc.montp.inserm.fr/MD/).


## Installation requirements:

* postgresql
* the SQL scheme available upon request
* python 3
* libsas12-dev and gcc are required ofr the python-ldap package
* it is strongly recommended to use a WSGI server instaed of the built-in Flask server when the app is successfully deployed.

Many js libraries: 

* jquery
* jquery-ui
* dataTables
* buttons.dataTables
* pdfmake
* jszip
* chart
* igv
* sweetalert2

Many bioinformatics resources files:


* AbSplice (precomputed dataset)
* CADD (precomputed indels and SNVs datasets)
* SPiP (cloned from git + folder to store the results)
* VariantValidator folder to store VV json gene files
* clingen folder to stores clingen jsons
* clinpred (precomputed dataset)
* clinvar folder to store ClinVar VCFs
* dbMTS
* dbNSFP
* dbscSNV custom usable with tabix
* dbsnp custom usable with tabix
* episign custom VCF
* reference genomes (2bit format and compressed fasta + fai and gzi indexes)
* gnomad v2 & v3 (from ANNOVAR)
* hgnc (hgnc_complete_set.txt)
* lovd: a text file describing LOVD instances available upon request and a JSON file for LOVD export available upon request
* mane (MANE.GRCh38.v1.0.refseq.bb)
* maxentscan (perl scripts)
* metadome folder to store json files
* mistic (precomputed GRCh37 and GRCh38)
* oncokb (cancerGeneList_20221213.tsv)
* revel (revel_hg19_1.3.txt.gz and revel_hg19_1.3.txt.gz)
* spliceai (precomputed datasets + folder to store results)
* uniprot (gff files for human proteins)
