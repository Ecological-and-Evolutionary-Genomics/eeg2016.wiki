# Phylosift

"PhyloSift is a suite of software tools to conduct phylogenetic analysis of genomes and metagenomes. Using a reference database of protein sequences, PhyloSift can scan new sequences against that database for homologs and identify the phylogenetic relationship of the new sequence to the database sequences. During this procedure, high quality alignments of codon and amino acid sequence are generated."

We will use Phylosift on the metagenome sequences from Exercise 2 to explore the taxonomic diversity of the sample, similar to what we did with kraken. Kraken used exact 31-mer nucleotide matches against a known database to extract taxonomic diversity. Phylosift uses Hidden Markov Models to align unknown amino acid sequences against a database of highly conserved known sequences. The program pplacer is used to infer the phylogenetic position of the unknown sequence with respect to the known taxonomy.

        cd
        mkdir exercise6

        wget http://edhar.genomecenter.ucdavis.edu/~koadman/phylosift/releases/phylosift_v1.0.1.tar.bz2
        tar xvjf phylosift_v1.0.1.tar.bz2
                
        ln -s ./../exercise2/SRR1145846_S1_L001_R1_001.fastq ./
 
        # When Phylosift runs for the first time, it downloads a 739 Mb marker database containing 40 universally conserved genes
        # it searches for matches to these genes in your metagenome to make taxonomic identifications
        # it does this in four steps, which can all be run in sequence using the `all` flag
        # it may take several hours to download the files and run the analysis

        # search – execute the database searches and write candidate files
        # align – hmmalign + filtering of poorly aligned sequences
        # placer – run pplacer on the results from the align step
        # summary – run the taxonomy assignment steps        

       ./phylosift_v1.0.1/phylosift all SRR1145846_S1_L001_R1_001.fastq
        
the complete list of file outputs is here: <a href="https://phylosift.wordpress.com/tutorials/phylosift-outputs/">https://phylosift.wordpress.com/tutorials/phylosift-outputs/</a>

        # visualize the results using `guppy` and `Archaeopteryx`
        # this runs the program `guppy` which redraws the trees using the sub-program `fat`
        # and outputs them into the current directory with one xml file per marker gene

        ./phylosift_v1.0.1/bin/guppy fat PS_temp/SRR1145846_S1_L001_R1_001.fastq/treeDir/*.jplace

        # to visualize them, open `Archaeopteryx`
        archaeopteryx

        # Go to `File`->`Read tree from file` and select one of your xml files from `~/exercise6/`
        # then select `Colorize Branches` and `Use Branch Widths` to see the distribution of hits that Phylosift found in the metagenome

## Homework

Upload the `taxasummary.txt` result file to `/exercise6` under your name. Upload another file comparing the results from Phylosift to the two kraken experiments you ran in Exercise 5. How are the results similar or different? Are there any reads that were classified differently by the different methods?
      
        
        
