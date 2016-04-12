#Galaxy

https://usegalaxy.org/root

https://test.galaxyproject.org/

The goal of this exercise is to make a Galaxy workflow to find Archaeal proteins in a metagenomic sample using ~~DIAMOND~~ VSEARCH. (sigh, diamond is currently broken within Galaxy)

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

3. find archaeal proteins in the metagenome using ~~DIAMOND~~ VSEARCH within Galaxy
  - upload genomes and metagenome to Galaxy
  - ? if necessary, convert from FASTQ to FASTA (there are 2 converters, but only 1 seems to work)
  - ? if necessary, translate nucleic acid sequences to amino acid sequences  
  ~~- use makedb to make diamond database from archaeal genomes~~
  - use ~~diamond~~ vsearch alignment tool to search for archaeal proteins in metagenomic reads
  - parse output file to obtain list of unique archaeal protein accessions

4. once you've verified these commands work individually, put them together in a Workflow.
  - tutorial on basic editing of a workflow: https://wiki.galaxyproject.org/Learn/AdvancedWorkflow/BasicEditing
  - short version:
    - go to Workflow -> Create New Workflow
    - clicking a tool on the left will make a box in the canvas
    - start by inputting data using Inputs
    - the tools are particular about what file formats they take, make sure the uploads, inputs, and outputs match
    - to connect two boxes, drag from the output arrow of one to the input arrow of the next step
    - click the cog in the upper right to save and run the workflow
    - for future workflows, you can 'Extract a Workflow' from your Galaxy history automatically