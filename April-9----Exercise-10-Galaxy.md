#Galaxy

https://usegalaxy.org/root

https://test.galaxyproject.org/

The goal of this exercise is to make a Galaxy workflow to find Thaumarchaeal proteins in a metagenomic sample from SRA using DIAMOND.

1. download metagenome 
  - NCBI-SRA
  - BaseSpace
  - MG-RAST
  - IMG/m

2. download archaeal genomes
  - NCBI-Genbank
  - Ensemblgenomes
  - BaseSpace
  - IMG/edu
  - RAST

3. find archaeal proteins in the metagenome using DIAMOND within Galaxy
  - ? if necessary, translate nucleic acid sequences to amino acid sequences
  - use makedb to make diamond database from archaeal genomes
  - use diamond alignment tool to search for archaeal proteins in metagenomic reads
  - parse output file to obtain list of unique archaeal protein accessions

