In this exercise you will use kraken to taxonomically identify metagenomic reads.

<a href="https://ccb.jhu.edu/software/kraken/MANUAL.html">kraken manual</a>

1. Download and install kraken

        #setup directory
        mkdir ~/exercise5
        cd ~/exercise5

        #downgrade jellyfish if necessary
        jf=`jellyfish --version | cut -f1 -d'.' | cut -f2 -d' '`
        if [ $jf -gt 1 ]; then 
          echo "jellyfish version 2 installed, need to downgrade";
          sudo apt-get install jellyfish=1.1.10-1 
        fi

        #download from source
        wget https://ccb.jhu.edu/software/kraken/dl/kraken-0.10.5-beta.tgz
        tar xvzf kraken-0.10.5-beta.tgz

        #install kraken
        cd kraken-0.10.5-beta
        ./install_kraken.sh ./
        cd ..

        # download and install the NCBI taxonomy (1.3 Gb) from within kraken
        ./kraken-0.10.5-beta/kraken-build --download-taxonomy --db eeg2016

2. Download some genome sequences. There are two major databases that for the most part contain the same stuff but often formatted in different ways. The US version (Genbank/NCBI) is often harder to deal with/less intuitive than the European version (EBI/EMBL), so it's usually good to check out both before deciding which one to incorporate into your analysis.

Here is an example of someone doing it another way: http://www.opiniomics.org/building-a-kraken-database-with-new-ftp-structure-and-no-gi-numbers/

        cd ~/exercise5  
        mkdir genomes
        cd genomes

        # download a bunch of complete genome sequences for bacteria from Genbank
        # Genbank has a database called RefSeq which includes quality-controlled complete genomes
        # the files are broken up into groups of ~100 bacteria to limit their size
        # here we download the first (of 533) sets of bacterial genomes

        wget ftp://ftp.ncbi.nlm.nih.gov/refseq/release/bacteria/bacteria.1.1.genomic.fna.gz

        # download a bunch of complete genome sequences for bacteria from Ensembl
        # Ensembl has their genomes separated by directory
        # let's download all the files in the first 'collection'
        # 'wget -r' does recursive searching
        # 'wget -nd' flattens the directory structure (doesn't make directories)
        # 'wget -A <extension>' only downloads those files that have the given <extension>  

        # NOTE: changed from '/current/' to '/release-30/' due to a change in format from GCA accessions to ASM accessions

        wget -r -nd -A dna.genome.fa.gz ftp://ftp.ensemblgenomes.org/pub/bacteria/release-30/fasta/bacteria_0_collection
        gunzip *.gz

        # kraken likes to have its FASTA files a certain way which includes the taxonomy id
        # genomes downloaded from NCBI already have this taxid built into the header line
        # but genomes downloaded from Ensembl do not, so we have to add them in
        # The way we'll do that is:
        # 1) download the metadata for each bacterial genome available in Ensembl
        # 2) cut out just the pieces we're interested in: the taxid and the accession (GCA_*)
        # 3) make a sed script to search and replace each accession with the taxid that kraken wants
        # 4) run the sed script on each genome to actually do the replacement

        # 1) download the metadata for each bacterial genome available in Ensembl

        wget ftp://ftp.ensemblgenomes.org/pub/bacteria/current/species_EnsemblBacteria.txt

        # 2) cut out just the pieces we're interested in: the taxid and the accession (GCA_*) for the genomes we have
        cut -f4,6 species_EnsemblBacteria.txt | tr '\t' '|' > gi.gca
        grep '>' *.fa | cut -f4 -d':' | sort | uniq > gca.list
        grep -f gca.list gi.gca > gi.list

        # 3) make a sed script to search and replace each accession with the taxid that kraken wants

        # fyi: for a variable $var, the following shortcuts allow you to split the variable based on a string in bash
        # ${var#*SubStr}  # will drop begin of string upto first occur of `SubStr`
        # ${var##*SubStr} # will drop begin of string upto last occur of `SubStr`
        # ${var%SubStr*}  # will drop part of string from last occur of `SubStr` to the end
        # ${var%%SubStr*} # will drop part of string from first occur of `SubStr` to the end

        # run this on the command line, outputs a script `sub_script.sed`

        rm sub_script.sed
        while read line; do 
          gca=${line#*|}
          gi=${line%|*}
          printf "s/${gca}/${gca}:gi|${gi}/g\n" >> sub_script.sed
        done < gi.list
        printf "s/ /_/g\n" >> sub_script.sed
        printf "s/:/|/g\n" >> sub_script.sed

        # 4) run the `sub_script.sed` script on each genome to actually do the replacement

        for fafile in *.fa; do
          sed -f sub_script.sed $fafile > $fafile.fna
        done;

3. Now we can make a custom kraken database from our new genome sequences

        cd ~/exercise5

        # add each genome to the genome library

        for file in genomes/*.fna
        do
           ./kraken-0.10.5-beta/kraken-build --add-to-library $file --db eeg2016
        done

        # now actually build the database -- at this step, the more RAM the better
        # IMPORTANT NOTE: you may need to raise the amount available to your biolinux virtual machine
        # by powering off the virtual machine then adjusting the settings under System->Base Memory

        # the '--jellyfish-hash-size' switch limits the amount of memory used
        # but it also limits the size of your final database by limiting the number of k-mers it will store
        # this will limit the resolution that you can get on your final taxonomy output
        # here we use a hash size of '10M' (10 million). The full kraken db has 6.9 billion hashes
        # the genome library we downloaded has 444 million k-mers with k=31
        # the '--max-db-size' switch limits the amount of RAM that the final database will use when running
        # in this case we're limiting it to 1 Gb. The full kraken db uses 75 Gb of RAM
        # the '--work-on-disk' switch limits the RAM usage by using the hard disk to store intermediate files
        # this can be a lot slower but is sometimes the only way to make it work
        # the '--minimizer-len' flag adjust the minimizer length, which changes the size requirements of the database
        # the minimum memory required scales as 8*4^M so M=13 needs >500 Mb, M=14 needs >2 Gb, M=15 needs >8 Gb
        # the minimizer serves to keep k-mers that are adjacent in query sequences close to each other in the database
        # which allows Kraken to exploit the CPU cache. Changing the value of M can significantly affect the speed
        # of Kraken, and neither increasing or decreasing M will guarantee faster or slower speed.

        # this example should (but apparently doesn't?) run with 2Gb RAM
        # it should take about 10 minutes to build

        # if more than 4Gb RAM
        ./kraken-0.10.5-beta/kraken-build --build --db eeg2016 --jellyfish-hash-size 10M --max-db-size 1 --work-on-disk --minimizer-len 13

        # if less than 4Gb RMA
        ./kraken-0.10.5-beta/kraken-build --build --db eeg2016 --jellyfish-hash-size 5M --max-db-size 0.5 --work-on-disk --minimizer-len 12
 


4. Run kraken against your custom database (finally!)

        ./kraken-0.10.5-beta/kraken --db eeg2016 ./../exercise2/SRR1145846_S1_L001_R1_001.fastq --output kraken_output.csv
        ./kraken-0.10.5-beta/kraken-translate --db eeg2016 kraken_output.csv > kraken_labels.csv

        # once you're sure it worked, you can delete the files associated with the database if you won't be needing them again
        # ./kraken-0.10.5-beta/kraken-build --clean
        # rm -rf eeg2016

5. Now run kraken on BaseSpace against the MiniKraken database

6. Compare the results... how many classified versus unclassified? How do the phylogenetic distributions compare? Make a chart comparing the diversity in the two outputs.