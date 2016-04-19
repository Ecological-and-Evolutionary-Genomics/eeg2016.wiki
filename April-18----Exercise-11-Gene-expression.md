## Gene Expression  

- e.g. transcriptomics, RNA-Seq, metatranscriptomics

- references:  
  - Advancing RNA-Seq analysis, Brian J Haas and Michael C Zody, <http://www.nature.com/nbt/journal/v28/n5/full/nbt0510-421.html>

  - Next-generation transcriptome assembly, Jeffrey A. Martin and Zhong Wang, <http://www.nature.com/nrg/journal/v12/n10/full/nrg3068.html>


![](http://www.nature.com/nbt/journal/v28/n5/images/nbt0510-421-F1.gif)

![](http://www.nature.com/nrg/journal/v12/n10/images/nrg3068-f1.jpg)

![](http://www.nature.com/nrg/journal/v12/n10/images/nrg3068-f2.jpg)


### Goal

The goal of this exercise is to align sequences from a metatranscriptomics experiment against a bacterial reference genome to identify and visualize expressed genes. We will use BioLinux as a base.

### Data
#### Get Metatranscriptome sequences
- download metatranscriptomic data from MG-RAST
  - from the `Browse Metagenomes` page, filter for `Sequencing Type` -> `MT` (for metatranscriptome)
  - click the `...` to open the `show/hide columns` box, and check `Sequencing Method`, then filter on `Sequencing Method` -> `Illumina`
  - select a metatranscriptomics project to analyze, e.g. [NEON soils](http://metagenomics.anl.gov/?page=MetagenomeProject&project=3546) or [oil-contaminated forest soils](http://metagenomics.anl.gov/metagenomics.cgi?page=MetagenomeProject&project=3266)
  - select a sample within the project to work on, e.g. [4514486.3](http://metagenomics.anl.gov/?page=MetagenomeOverview&metagenome=4514486.3) or [http://metagenomics.anl.gov/metagenomics.cgi?page=MetagenomeOverview&metagenome=4512569.3](4512569.3)
  - scroll down to the `Taxonomic Hits Distribution` section, and make note of one of the more common genera found in the sample (you'll use this below)
  - click the `Download` link and find the file under the `Screening` header and download the file by clicking the `DNA` box amd save it to your `exercise11` folder

#### Get reference genome
  - download the genome sequence of a representative member of your noted genus to your `exercise11` folder

  - ~~you can do this by finding the genome sequence in NCBI Refseq, going to `Send` -> `Complete Record` -> `FASTA` -> `Create File`~~ --> changed instructions to FTP site so we can also download the GFF file at the same time

  - go to the NCBI RefSeq ftp site: <ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/>
  - find your organism of interest, e.g. [Candidatus_Solibacter_usitatus](ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Candidatus_Solibacter_usitatus)
  - if there is a `representative` folder, go to it, e.g. [representative](ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Candidatus_Solibacter_usitatus/representative/)
  - click the link to the representative assembly, e.g. [GCF_000014905.1_ASM1490v1](ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Candidatus_Solibacter_usitatus/representative/GCF_000014905.1_ASM1490v1)

  - download the FASTA nucleotide file, e.g. [GCF_000014905.1_ASM1490v1_genomic.fna.gz](ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Candidatus_Solibacter_usitatus/representative/GCF_000014905.1_ASM1490v1/GCF_000014905.1_ASM1490v1_genomic.fna.gz)  
  - gunzip it:  `gunzip GCF_000014905.1_ASM1490v1_genomic.fna.gz`

  - download the GFF3 file, which contains the annotations e.g. [GCF_000014905.1_ASM1490v1_genomic.gff.gz](ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Candidatus_Solibacter_usitatus/representative/GCF_000014905.1_ASM1490v1/GCF_000014905.1_ASM1490v1_genomic.gff.gz)  
  - gunzip it: `gunzip GCF_000014905.1_ASM1490v1_genomic.gff.gz`
  - rename it so IGV will understand it: `mv GCF_000014905.1_ASM1490v1_genomic.gff GCF_000014905.1_ASM1490v1_genomic.gff3`

### Bowtie2

- first, make an index file for your genome sequence

        # make soft links from your original files so we can keep the filenames consistent
        # 'GCF_000014905.1_ASM1490v1_genomic.fna' is the FASTA nucleotide file for my reference genome
        # 'mgm4514486.3.299.screen.passed.fastq' is the FASTQ file for my metatranscriptome

        ln -s GCF_000014905.1_ASM1490v1_genomic.fna sequence.fasta
        ln -s mgm4514486.3.299.screen.passed.fastq metatranscriptome.fastq

        # now build the Burrows-Wheeler Transform index file using bowtie
        # 'reference_genome' is the name of the index file to output

        bowtie2-build sequence.fasta reference_genome
        bowtie2-build  reference_genome

- then run bowtie2

        # '-t' shows the timing of the analysis
        # '--very-sensitive-local' allows local alignment and gaps to occur between reference and reads
        # '-x reference_genome' tells bowtie2 where the reference index file is at
        # '-U metatranscriptome.fastq' tells bowtie2 that I'm giving it an Unpaired fastq file containing the reads to map
        # '-S output.sam' specifies the output file in SAM format

        bowtie2 -t --very-sensitive-local -x reference_genome -U metatranscriptome.fastq -S output.sam

- post-process the sam file using samtools

        # convert the SAM to a BAM using `samtools view`
        # option '-b' tells it to output BAM file
        # option '-S' tells it the input is a SAM file

        samtools view -b -S output.sam > output.bam

        # IGV wants a sorted BAM file, so we sort it

        samtools sort output.bam output.sorted

        # IGV wants an indexed sorted BAM file, so we index it

        samtools index output.sorted.bam

### IGV

- register to use Integrative Genomics Viewer from the Broad Institute: <https://www.broadinstitute.org/igv/?q=registration>
- download or launch the program from the web page using Java Web Start <http://data.broadinstitute.org/igv/projects/current/igv.jnlp>

- go to `Genomes` -> `Create .genome file`
- select your FASTA .fna file (e.g. GCF_000014905.1_ASM1490v1_genomic.fna) and give it a name and unique identifier
- select your .gff3 file (e.g. GCF_000014905.1_ASM1490v1_genomic.gff3) under `Gene file` and click `OK`
- IGV will load your genome sequence
    - if you decide to run bowtie against another reference sequence, you may need to delete the *.fai file that IGV creates when it loads the first time
- load your sorted BAM file `output.sorted.bam` under `File` -> `Load from file`
- scroll through the genome and find locations where many reads map to the same region
- identify the genes by clicking on the `Gene` track at the bottom
- do `head -n 1000 output.sam > YourName.sam` and upload `YourName.sam` to GitHub under `Exercise11` 