##Running the commands

All aligners require the reference sequence to be indexed -- this is a process that creates additional files that describe the reference file, such as where each chromosome is located in the file. Knowing this information speeds up alignment. Each aligner indexes in a particular way. 

Run the following commands to index the references for aligners.

**BWA**:

**Command to type:**

    $ bwa index /home/ubuntu/index/chr20.fa

**Screen output:**

```
[bwa_index] Pack FASTA... 0.49 sec
[bwa_index] Construct BWT for the packed sequence...
[BWTIncCreate] textLength=128888334, availableWord=21068624
     ...
[bwa_index] Construct SA from BWT and Occ... 12.06 sec
```

**Blastmapper**:

**Command to type:**

    $ makeblastdb -parse_seqids -dbtype nucl -title chr20.blastmapper -out chr20.blast -in /home/ubuntu/blastmapper/index/chr20.fa

Blastmapper will automatically create unique identifiers for the sequences in the reference so that another (incorrect) reference cannot later be accidentally used. However, this can cause problems down the line. The argument --parse-seqids prevents renaming. 

**Screen output:**

```
Building a new DB, current time: 08/05/2015 13:45:56
New DB name:   /home/ubuntu/genome/chr20.blast
New DB title:  chr20
Sequence type: Nucleotide
Keep Linkouts: T
Keep MBits: T
Maximum file size: 1000000000B
Adding sequences from FASTA; added 1 sequences in 1.06579 seconds.
```

**Hisat**:
    
**Command to type:**

    $ hisat-build /home/ubuntu/index/chr20.fa chr20.hisat

**Screen output:**

```
Settings:
  Output files: "chr20.hisat.*.bt2"
  Line rate: 6 (line is 64 bytes)
     ...
Total time for backward call to driver() for mirror index: 00:00:40
```

**STAR**: 

**Command to type:**

    $ STAR --runMode genomeGenerate --runThreadN 16 --genomeDir /home/ubuntu/index/ --genomeFastaFiles /home/ubuntu/index/chr20.fa

**Screen output:**

```
Aug 04 21:07:48 ..... Started STAR run
Aug 04 21:07:48 ... Starting to generate Genome files
Aug 04 21:07:49 ... starting to sort  Suffix Array. This may take a long time...
Aug 04 21:07:50 ... sorting Suffix Array chunks and saving them to disk...
Aug 04 21:07:57 ... loading chunks from disk, packing SA...
Aug 04 21:07:59 ... writing Suffix Array to disk ...
Aug 04 21:07:59 ... Finished generating suffix array
Aug 04 21:07:59 ... starting to generate Suffix Array index...
Aug 04 21:08:17 ... writing SAindex to disk
Aug 04 21:08:18 ..... Finished successfully
```

##The results 

The directory should now contain the following files for each aligner:

**BWA:**

Resulting files:
    
    chr20.fa	chr20.fa.amb	chr20.fa.ann	chr20.fa.bwt	chr20.fa.pac	chr20.fa.sa

**Blastmapper:**

    chr20.fa  chr20.nhr  chr20.nin  chr20.nsq

**Hisat:**

    chr20.fa	chr20.hisat.1.bt2	chr20.hisat.2.bt2	chr20.hisat.3.bt2	chr20.hisat.4.bt2	chr20.hisat.5.bt2	chr20.hisat.6.bt2	chr20.hisat.rev.1.bt2	chr20.hisat.rev.2.bt2	chr20.hisat.rev.5.bt2	chr20.hisat.rev.6.bt2

**STAR:**

    chr20.fa  chrNameLength.txt  chrStart.txt  genomeParameters.txt  SAchr  Length.txt  chrName.txt  Genome  Log.out  SAindex



