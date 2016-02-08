## Setup
* Download the FASTQ Toolkit subsampled data from the [[BaseSpace Apps|Feb-1---BaseSpace-Apps]] exercise into a new folder e.g. `mkdir ~/exercise3`  

* Update mothur (default sudo password is 'manager')

        wget https://github.com/mothur/mothur/releases/download/v1.36.1/Mothur.linux_64.zip
        unzip Mothur.linux_64.zip
        cd mothur
        sudo cp mothur /usr/bin/mothur
        sudo cp uchime /usr/bin/uchime
        cp mothur ~/exercise3/
        cd ~/exercise3

* Download Schloss Lab data
        wget http://www.mothur.org/w/images/d/d6/MiSeqSOPData.zip
        unzip MiSeqSOPData.zip

* Download SILVA bacterial database
        wget http://www.mothur.org/w/images/9/98/Silva.bacteria.zip
        unzip Silva.bacteria.zip

* Download RDP training set formatted for mothur
        wget http://www.mothur.org/w/images/5/59/Trainset9_032012.pds.zip
        unzip Trainset9_032012.pds.zip


## Phylotyping
**Identifying reads by comparing them to a database of known sequences**

- make a new file called `exercise3.files` to hold the names of our fastq files.  
        ex3       Alum-Rock-Cave_S3_L001_R1_001.fastq     Alum-Rock-Cave_S3_L001_R2_001.fastq

- run the mothur command line interface `./mothur`
- reduce error by creating contigs from your forward and reverse reads. the more they overlap the better
        make.contigs(file=ex3.files)


    make.contigs(file=stability.files, processors=8)

