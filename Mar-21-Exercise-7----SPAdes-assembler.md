# Genome Assembly

###Terminology

1. Paired-end vs Mate-pair

<img src="http://www.illumina.com/content/dam/illumina-marketing/images/technology/mate-pair-sequencing-figure.gif">

<img src="http://image.slidesharecdn.com/131218assemblybeforeandafter-131220113549-phpapp02/95/assembly-before-and-after-12-638.jpg?cb=1401689658">


2. de Bruijn Graph

<img src="http://genome.cshlp.org/content/20/9/1165/F2.large.jpg">

<img src="http://www.homolog.us/blogs/wp-content/uploads/2011/08/de-bruijn2.png">

<img src="http://armbrustlab.ocean.washington.edu/files/metagenome.gif">

3. Repeat

<img src="http://image.slidesharecdn.com/120920pacbiolaunchseminar-120920085516-phpapp02/95/combining-pacbio-with-short-read-technology-for-improved-de-novo-genome-assembly-12-728.jpg?cb=1357998168">

<img src="http://image.slidesharecdn.com/120920pacbiolaunchseminar-120920085516-phpapp02/95/combining-pacbio-with-short-read-technology-for-improved-de-novo-genome-assembly-19-728.jpg?cb=1357998168">

<img src="http://www.nature.com/ng/journal/v44/n2/images_article/ng.1028-F1.jpg">

4. Contig vs Scaffold

<img src="http://image.slidesharecdn.com/bio153microbialgenomics2012-120115100931-phpapp01/95/bio153-microbial-genomics-2012-25-728.jpg?cb=1326624914">

<img src="http://image.slidesharecdn.com/bm405slides-151209133055-lva1-app6891/95/microbial-genomics-and-bioinformatics-bm405-2015-80-638.jpg?cb=1449668020">


### Exercise
The purpose of this exercise is to use the <a href="http://bioinf.spbau.ru/spades">SPAdes genome assembler</a> to de novo assemble a small bacterial genome.

1. Download and install SPAdes in BioLinux. There are often new versions so update often if you use it in your work.

        mkdir ~/exercise7
        cd ~/exercise7

        wget http://spades.bioinf.spbau.ru/release3.7.1/SPAdes-3.7.1-Linux.tar.gz
        tar -xzf SPAdes-3.7.1-Linux.tar.gz

2. From within BioLinux, download raw genome sequences from <a href="https://basespace.illumina.com/datacentral">BaseSpace</a>
    - Find the "MiSeq v3: Nextera Mate Pair (12 Bacterial Samples)" sample under Public Data
    - Click "<a href="https://basespace.illumina.com/s/BJ9ouO7TUv21">Import</a>" next to the "Project" row
    - Go to your own <a href="https://basespace.illumina.com/projects">Project Dashboard</a> and find <a href="https://basespace.illumina.com/projects/28192231">the project</a>
    - Click "<a href="https://basespace.illumina.com/projects/28192231/samples">Samples</a>
    - Click "<a href="https://basespace.illumina.com/sample/32889880/Hp1-lib2-70x">Hp1-lib2-70x</a>
    - Select both samples in the lower right and click "Download Selected" or click on each link and follow the link to "download the raw file"
    - The samples will probably be downloaded into `~/Downloads` so move them to your `exercise7` folder  

            mv ~/Downloads/Hp1*.gz ~/exercise7/

3. Start SPAdes

        # 'screen' is a program that allows you to easily connect and disconnect to different windows, some of which may be on remote computers. It is nice because even if your connection gets disconnected whatever is happening in the 'screen' does not get cancelled, unlike if you were working in a normal terminal window
        # the -L flag tells screen to write everything it sees to a log file
        # to disconnect from the screen type 'Ctrl-a' then 'd'
        # to reconnect type 'screen -r' at the terminal
        # if screen quits right when you launch it, something was probably wrong with your command. Trying running it without screen to fix the error.

        # SPAdes is a program written in python, we'll call it directly from the installation directory
        # '--careful' tells SPAdes to do error correction. From the manual: "Tries to reduce the number of mismatches and short indels. Also runs MismatchCorrector – a post processing tool, which uses BWA tool (comes with SPAdes)."
        # '--memory 8' tells SPAdes to use only 8Gb of memory. If you have less, set this lower. If you have more, set it higher.
        # '--pe1-1' and '--pe1-2' tell SPAdes that these two files belong to the same paired end library (#1) and that the first set of reads is in 'Hp1-lib2_S6_L001_R1_001.fastq.gz' and the second set is in 'Hp1-lib2_S6_L001_R2_001.fastq.gz'
        # '-o ./spades-run1' tells SPAdes to save the output to a folder in the current directory called 'spades-run1'

        screen -L ./SPAdes-3.7.1-Linux/bin/spades.py --careful --memory 8 --pe1-1 Hp1-lib2_S6_L001_R1_001.fastq.gz --pe1-2 Hp1-lib2_S6_L001_R2_001.fastq.gz -o ./spades-run1

4. Visualize the results with <a href="https://rrwick.github.io/Bandage/">Bandage</a>
    - Download Bandage  

            wget https://github.com/rrwick/Bandage/releases/download/v0.7.1/Bandage_Ubuntu_14.04_dynamic_v0.7.1.zip  
            unzip Bandage_Ubuntu_14.04_dynamic_v0.7.1.zip

    - Run Bandage  

            ./Bandage

    - open the example file, 'sample_LastGraph' and test out the program

5. Homework
    - when SPAdes has finished, load the file '~/exercise7/spades-run1/assembly_graph.fastg' into Bandage
    - you can zoom in and out by holding control and swiping up and down on the track pad (at least on mine)
    - notice that ideally we would have one circular genome but in reality we have a complex string of interconnections due to unresolved repeats

    - Go to 'Create/view BLAST search'
    - Click 'Build BLAST database'
    - go to your terminal and download the peptide sequences for the reference genome from NCBI  

            wget "ftp://ftp.ensemblgenomes.org/pub/bacteria/current/fasta/bacteria_0_collection/helicobacter_pylori_26695/pep/Helicobacter_pylori_26695.*.pep.all.fa.gz"  
            gunzip Helicobacter_pylori_26695.*.pep.all.fa.gz

    - Click 'Load from FASTA file' and select Helicobacter_pylori_26695.GCA_000008525.1.30.pep.all.fa
    - Click 'Run BLAST search' and wait several minutes while it BLASTs away
    - When it's done, click 'Close' and on the main screen under Graph Display select 'BLAST hits (solid)'
    - You should see every protein-coding gene on the genome

    - Find one of the contigs (nodes) that is a repeat -- it will have two links on either end
    - Click the contig and go to 'Output' -> 'Web BLAST selected nodes' to identify the node
    - Upload the FASTA sequence of the node and the best BLAST hit to GitHub under `exercise7`
