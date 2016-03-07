
        cd
        mkdir exercise6

        wget http://edhar.genomecenter.ucdavis.edu/~koadman/phylosift/releases/phylosift_v1.0.1.tar.bz2
        tar xvjf phylosift_v1.0.1.tar.bz2
                
        ln -s ./../exercise2/SRR1145846_S1_L001_R1_001.fastq ./
 
        # When Phylosift runs for the first time, it downloads a 739 Mb marker database containing 40 universally conserved genes
        # it searches for matches to these genes in your metagenome to make taxonomic identifications
        # it does this in four steps, which can all be run in sequence using the `all` flag

        # search – execute the database searches and write candidate files
        # align – hmmalign + filtering of poorly aligned sequences
        # placer – run pplacer on the results from the align step
        # summary – run the taxonomy assignment steps        

       ./phylosift_v1.0.1/phylosift all SRR1145846_S1_L001_R1_001.fastq
        
        
        
        
        
        
