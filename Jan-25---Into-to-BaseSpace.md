* Go to [Basespace](http://www.basespace.com)
* Register for an account and login
* Go to `Public Data`
* Search for `Leptospira` and `Import` the project
* Go to `Projects` -> `MiSeq: Shotgun Metagenomics (Leptospira)`
* Go to `Samples` -> `SRR1145846-trimmed`
* Download `SRR1145846_S1_L001_R1_001.fastq.gz`

        cd ~/Downloads
        gunzip SRR1145846_S1_L001_R1_001.fastq.gz
        less SRR1145846_S1_L001_R1_001.fastq


* Exercise 2: revise your script from Exercise 1 to use FASTQ files instead of fake-FASTA files. The script should be able to sort the sequences in SRR1145846_S1_L001_R1_001.fastq by ID and count the number of unique sequences. Submit a pull request for your file, which should be named `exercise2/YourName.sh`.