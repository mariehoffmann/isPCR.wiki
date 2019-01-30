# Welcome to isPCR :fallen_leaf:

isPCR is an *in silico* PCR tool, that allows to explore the efficiency of a primer pair on an arbitrary taxonomic branch. You can either explore the results visually or create a dump file listing for each lineages below the user-given root node coverage and resolution statistics w.r.t. species and genus levels.

## Usage

  * *isPCR* provides some common primer sequences. To see a list and run an *in silico* PCR with one of them, type:
```
python isPCR.py --list_primers
python isPCR.py --taxid 12345 --primer DIV4
```  
  * or define your own sequences:
```
python isPCR.py --taxid 12345 --primer_fwd <sequence> --primer_rev <sequence>
```

## Getting Started
In order to run the *in silico* PCR tool on the latest reference dataset provided by e.g. NCBI on their [downlad page](ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/), you have to setup two databases: one that allows efficient parsing in the taxonomic tree, and one that allows search for sequence matches via BLAST. From hereon I assume, you use PostgreSQL, the taxonomy files and the *nt* dataset provided by NCBI, but you can use any reference sequence file following the same format, i.e. fasta format and NCBI nomenclatura for accession numbers. In case you use the `setup.sh` script, the following directories will be created:

  * `~/isPCR/tmp` for temporary files
  * `~/isPCR/taxDB` for the taxonomy database
  * `~/isPCR/blastDB` for the reference database   

### Prerequisites

  * Python 3.2 to 3.7 and [psycopg2](http://initd.org/psycopg/docs/install.html#prerequisites)
  * PostgreSQL 7.4 to 11
  * Free space depending on the size of your reference data set. The complete `nt(.fasta)` data set is about 210 GB large.

### Step 1: Clone isPCR
In your git directory:
```
cd ~/git
git clone https://github.com/mariehoffmann/isPCR.git
cd isPCR
```

### Step 2: Build Taxonomy Database
Launch the `setup` routine which will
  * create a directory for the taxonomy database (`~/isPCR/taxDB`)
  * downloads the latest taxonomy with md5 hash check
  * builds the taxonomy database
  
```
python setup.py --taxonomy
```
If you wish to separate download and building you can do
```
python setup.py --taxonomy --download
python setup.py --taxonomy --build
```  
As shown in Figure X, the taxonomy database has four tables. Three tables are a subset of the tables provided by NCBI when downloading the taxonomy package, whereas *Accessions* contains a pre-computed list of available accessions given a taxonomic identifier (taxid).

### Step 3: Build Reference Database
Launch the `setup` with the `reference` flag which will
  * create a directory for the reference database (`~/isPCR/refDB`)
  * downloads the latest `nt` data set from NCBI with md5 hash check
  * builds the reference database with indexed by accession numbers
  
```
python setup.py --reference
```
If you wish to separate download and building you can do
```
python setup.py --reference --download
python setup.py --reference --build
```  


Create a data directory, e.g.`src_dir`, and place there these unpacked files
     * reference data set: *nt.gz* and *nt.gz.md5* from ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/
     * taxonomy: *new_taxdump* from ftp://ftp.ncbi.nih.gov/pub/taxonomy
  3. Change into the cloned git repository and start building the taxonomy database. `src_dir` refers to the path of your downloads and `db_dir` to the directory (will be created) where the PostgreSQL database will be built.. 
     * `cd ~/git/isPCR`
     * `python isPCR.py --init tax_db --src_dir <src_dir> --db_dir <db_dir>`

#### Update

Taxonomies change over time and should be updated regularly. If you have already setup everything, but just wish to update the taxonomies:
  * `python isPCR.py --update tax_db --src_dir <src_dir> --db_dir <db_dir>`

