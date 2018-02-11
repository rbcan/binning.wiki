During the assembly session we have produced a mapping file with all reads aligned to our assembly. We also have created a file that contains our coverage statistics.

## Visualization of your assembly

Visualization of your assembly helps you to understand how complex your community is and to get an overview of the basic parameters that might help you to tease apart your genomes of interest

**1. Coverage-GC plot** 

To visualize the assembly we have created in a coverage-GC plot, we will use [gblite](https://kbseah.github.io/gbtlite/).
--> you need the coverage statistics file that you have produced `909_A.covstats.txt`

**2. Contig connectivity**

Visualize assembly in [Bandage](https://rrwick.github.io/Bandage/) to see which contigs are connected to each other. Read pair information is used to connect two contigs to each other.
Open program Bandage and import file `assembly-graph.fastg` and `draw graph`. This is automatically produced by the spades assembler 
Example for library `909_A`:
![assembly graph library 909_A](https://github.com/rbcan/binning/blob/master/909_A.assemblygraph.png)

Use [MetaBat](https://bitbucket.org/berkeleylab/metabat) for automated minning

**1. create depth file:**

`jgi_summarize_bam_contig_depths --outputDepth 909_A.depth.txt 909_A.sort.bam`

`--outputDepth` specifies the output file with coverage information needed for running metabat in step 2


**2. run metabat:**

`metabat2 -i ../909_A.119322/scaffolds.fasta -a 909_A.depth.txt -o 909_A.metabat -t 10 -m 1500 --unbinned`

`-i` your input assembly file

`-o` your output identifier

`-t` number of CPUs

`-m` minimum contig length


**3. extract contig names from created bin for visualization with gbtools**

`grep ">" 909_A.metabat.1.fa | sed 's/>//g' > 909_A.metabat.1.contigNames`


**OPTIONAL manual binning and visualization with gbtools**

assign marker genes
perl /home/ansorge/programs/Phyla_AMPHORA-master/Scripts/MarkerScanner.pl -Phylum 3 -DNA ../scaffolds.fasta
perl /home/ansorge/programs/Phyla_AMPHORA-master/Scripts/MarkerAlignTrim.pl -OutputFormat phylip -WithReference
perl /home/ansorge/programs/Phyla_AMPHORA-master/Scripts/Phylotyping.pl -CPUs 20 > phylotype.result
perl ~/programs/genome-bin-tools-master/parse_phylotype_result.pl -p phylotype.result > phylotype.result.parsed

perl ~/programs/genome-bin-tools-master/get_ssu_for_genome_bin_tools.pl -d /opt/extern/bremen/symbiosis/tools_HGV/phyloFlash/132/SILVA_SSU.noLSU.masked.trimmed.NR99.fixed.fasta -c 20 -a ../scaffolds.fasta -o rRNA_909_A
