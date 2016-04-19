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
  - for the common genus found above, go to NCBI RefSeq and download the FASTA-formatted genome sequence of a representative member of that genus to your `exercise11` folder
  - you can do this by finding the genome sequence, going to `Send` -> `Complete Record` -> `FASTA` -> `Create File`
 
### Bowtie2

- first, make an index file for your genome sequence

        # where 'sequence.fasta' is the FASTA nucleotide file for your reference genome
        # and 'reference_genome' is the name of the index file to output

        bowtie2-build sequence.fasta reference_genome

- then run bowtie2

        # '-t' shows the timing of the analysis
        # '--very-sensitive-local' allows local alignment and gaps to occur between reference and reads
        # '-x reference_genome' tells bowtie2 where the reference index file is at
        # '-U mgm4514486.3.299.screen.passed.fastq' tells bowtie2 that I'm giving it an Unpaired fastq file containing the reads to map
        # '-S output.sam' specifies the output file in SAM format

        bowtie2 -t --very-sensitive-local -x reference_genome -U mgm4514486.3.299.screen.passed.fastq -S output.sam

- post-process the sam file

        samtools view -b -S output.sam > output.bam
        samtools sort output.bam output.sorted
        samtools index output.sorted.bam

### IGV

- register to use Integrative Genomics Viewer from the Broad Institute: <https://www.broadinstitute.org/igv/?q=registration>
- download or launch the program from the web page using Java Web Start <http://data.broadinstitute.org/igv/projects/current/igv.jnlp>
- load your genome sequence `sequence.fasta`
- load your sorted BAM file `output.sorted.bam`
- scroll through the genome and find locations where many reads map to the same region
- identify the genes
