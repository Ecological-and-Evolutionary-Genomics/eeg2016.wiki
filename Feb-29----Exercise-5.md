In this exercise you will use kraken to taxonomically identify metagenomic reads.

<a href="https://ccb.jhu.edu/software/kraken/MANUAL.html">kraken manual</a>

1. Download and install kraken

        #setup directory
        cd
        mkdir exercise5
        cd exercise5

        #download from source
        wget https://ccb.jhu.edu/software/kraken/dl/kraken-0.10.5-beta.tgz
        tar xvzf kraken-0.10.5-beta.tgz

        #install kraken
        cd kraken-0.10.5-beta
        ./install-kraken.sh

2. Download some genome sequences. There are two major databases that for the most part contain the same stuff but often formatted in different ways. The US version (Genbank/NCBI) is often harder to deal with/less intuitive than the European version (EBI/EMBL), so it's usually good to check out both before deciding which one to incorporate into your analysis.

        cd ~/exercise5  
        mkdir genomes
        cd genomes

        # download a bunch of complete genome sequences for bacteria from Genbank
        # Genbank has a database called RefSeq which includes quality-controlled complete genomes
        # the files are broken up into groups of ~100 bacteria to limit their size
        # here we download the first (of 533) sets of bacterial genomes

        wget ftp://ftp.ncbi.nlm.nih.gov/refseq/release/bacteria/bacteria.1.1.genomic.fna.gz
        gunzip bacteria.1.1.genomics.fna.gz

        # download a bunch of complete genome sequences for bacteria from Ensembl
        # Ensembl has their genomes separated by directory
        # let's download all the files in the first 'collection'
        # 'wget -r' does recursive searching
        # 'wget -nd' flattens the directory structure (doesn't make directories)
        # 'wget -A <extension>' only downloads those files that have the given <extension>  

        wget -r -nd -A dna.genome.fa.gz ftp://ftp.ensemblgenomes.org/pub/bacteria/current/fasta/bacteria_0_collection
        gunzip *.gz

        # download the metadata for each bacterial genome available in Ensembl

        wget ftp://ftp.ensemblgenomes.org/pub/bacteria/current/species_EnsemblBacteria.txt

3. Make a custom kraken database from your new genome sequences

        cd ~/exercise5/

        # install the NCBI taxonomy (1.3Gb)
        ./kraken-0.10.5-beta/kraken-build --download-taxonomy --db eeg2016

        for file in genomes/*.fa
        do
           ./kraken-0.10.5-beta/kraken-build --add-to-library $file --db eeg2016
        done

4. Run kraken against your custom database

5. Run kraken on BaseSpace against their database

6. Compare the results