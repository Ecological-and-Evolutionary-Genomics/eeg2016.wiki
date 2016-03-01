In this exercise you will use kraken to taxonomically identify metagenomic reads.

<a href="https://ccb.jhu.edu/software/kraken/MANUAL.html">kraken manual</a>

1. Download and install kraken

        #download from source
        wget https://ccb.jhu.edu/software/kraken/dl/kraken-0.10.5-beta.tgz
        tar xvzf kraken-0.10.5-beta.tgz

        #install kraken
        cd kraken-0.10.5-beta
        ./install-kraken.sh

2. Download some genome sequences

        # This command will download a bunch of complete genome sequences for bacteria from Ensembl
        # 'wget -r' does recursive searching
        # 'wget -nd' flattens the directory structure (doesn't make directories)
        # 'wget -A <extension>' only downloads those files that have the given <extension>  
        wget -r -nd -A dna.genome.fa.gz ftp://ftp.ensemblgenomes.org/pub/bacteria/current/fasta/bacteria_0_collection
        gunzip *.gz

3. Make a custom kraken database from your new genome sequences

        for file in *.fa
        do
           ./kraken-build --add-to-library $file --db eeg2016
        done

4. Run kraken against your custom database

5. Run kraken on BaseSpace against their database

6. Compare the results

