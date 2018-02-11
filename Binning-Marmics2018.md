During the assembly session we have produced a mapping file with all reads aligned to our assembly. We also have created a file that contains our coverage statistics.

To visualize the assembly we have created in a coverage-GC plot, we will use [gblite](https://kbseah.github.io/gbtlite/).



assign marker genes
perl /home/ansorge/programs/Phyla_AMPHORA-master/Scripts/MarkerScanner.pl -Phylum 3 -DNA ../scaffolds.fasta