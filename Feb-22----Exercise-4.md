##GOAL
The goal of this exercise is to use the command-line BLAST and DIAMOND programs to do similarity searching in order to identify a set of unknown sequences. As inputs you will use the metagenome sequences you downloaded from BaseSpace in Exercise 2. The reference database is a collection of 550,000 manually curated protein sequences known as Swiss-Prot. Each program will search for the best matches in Swiss-Prot for each of the 105,000 input sequences in the metagenome. One of them finishes quickly, the other does not.


##SWISS-PROT

"<a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC102476/">SWISS-PROT</a> is a curated protein sequence database which strives to provide a high level of annotation (such as the description of the function of a protein, its domains structure, post-translational modifications, variants, etc.), a minimal level of redundancy and high level of integration with other databases."



###Questions:

1. What are alternative databases that could be used?  

2. What are the pros and cons of using Swiss-Prot?

        # download the Swiss-Prot database by ftp, about 70Mb  
        wget ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.fasta.gz  

        # unzip the file  
        gunzip uniprot_sprot.fasta.gz  

###BLAST

The Basic Local Alignment Search Tool (BLAST, which is among <a href="http://www.nature.com/news/the-top-100-papers-1.16224">the most highly cited papers of all time</a>) is a workhorse amongst biologists because of its usefulness and ease of use. For a few queries, you can use the web interface at <a href="https://blast.ncbi.nlm.nih.gov/Blast.cgi">NCBI-BLAST</a> but for a larger number of sequences it is necessary to search against a local database downloaded to your computer.

There are several different varieties of BLAST for different types of searches:  
1. BLASTN: searches a nucleotide sequence against a nucleotide database  
2. BLASTP: searches a protein sequence against a protein database  
3. BLASTX: translates a nucleotide sequence into all 6 frames of reference and searches against a protein database  
4. TBLASTX: translates a nucleotide sequence into all 6 frames of reference and searches against a nucleotide database that has been translated in all 6 frames of reference  

    # make BLAST database, should take less than a minute
    # the -parse_seqids flag is necessary if you later want to search the database by sequence identifier (you do)
    makeblastdb -in uniprot_sprot.fasta -out uniprot_sprot -dbtype prot -hash_index -parse_seqids  

    # BLAST only takes FASTA input so use your FASTQ to FASTA converter from exercise2
    # or here is an awk 1-liner:
    # awk 'BEGIN{P=1}{if(P==1||P==2){gsub(/^[@]/,">");print}; if(P==4)P=0; P++}' input.fastq > output.fasta

    # This command runs blastX
    # in BLAST parlance, the 'query' is the sequence you want to identify
    # while 'subject' is a sequence in the reference database
    # the ampersand (&) at the end of the line tells bash to put the command into the background, 
    # the same as doing Ctrl-Z and typing 'bg'. To bring it back into the foreground type 'fg'
    blastx -query SRR1145846_S1_L001_R1_001.fasta -db uniprot_sprot -out blastx_output.csv -outfmt 6 &    

    # BLAST can output its results in many different formats
    # output format #6 is a tab-separated table with the following flags by default:
    # qseqid, sseqid, pident, length, mismatch, gapopen, qstart, qend, sstart, send, evalue, bitscore

    # Which translate into the following parameters
    # Query Seq-id, Subject Seq-id, Percentage of identical matches, Alignment length, Number of mismatches, ...
    # Number of gap openings, Start of alignment in query, End of alignment in query, Start of alignment in subject, ...
    # End of alignment in subject, Expect value, Bit score

    # Here's an example:
    # SN100_1_B02LVACXX_1_1101_5714_4288_1_N_0_1      sp|Q9QU30|CAPSD_TTVB1   51.11   45      22      0       149     15      423	467     3e-09   55.5


DIAMOND

#make DIAMOND database, should take a minute or two
diamond makedb --in uniprot_sprot.fasta -d uniprot_sprot

#should finish within a couple of minutes
diamond blastx -d uniprot_sprot -q SRR1145846_S1_L001_R1_001.fastq -a diamond_output &
diamond view -a diamond_output.daa -o diamond_output.csv

USE BLAST TO GET SEQUENCES

cut -f2 diamond_output.csv > diamond_acc.txt
blastdbcmd -db uniprot_sprot -entry_batch diamond_acc.txt -out diamond_output.txt -outfmt '%t'