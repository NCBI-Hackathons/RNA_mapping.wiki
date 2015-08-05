The final step is to transform the SAM file into a BAM file. A BAM file contains the exact same information as a SAM but it is in a binary format, which is more quickly readable by computers. You will be able to upload this file to your BAM viewer of choice. 

**Command to type:**

    $samtools view -bS blastmapper.sam > blastmapper.bam

In order to view the BAM file it must be sorted by chromosome.

**Command to type:** 

    $samtools sort blastmapper.bam > sorted_blastmapper.bam

Finally, the BAM file must be indexed for the same reason the reference files must be indexed.

**Command to type:**

    $samtools index sorted_blastmapper.bam

You are now ready to view the BAM file in a view.

Screenshot showing how exon boundaries differ between BWA / HISAT / STAR / Blastmapper

Options:

- [Variation Viewer](http://www.ncbi.nlm.nih.gov/variation/view/)
- [UCSC Genome Browser](https://genome.ucsc.edu)
- [IGV](https://www.broadinstitute.org/igv/)