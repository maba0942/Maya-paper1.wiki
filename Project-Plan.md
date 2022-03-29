Welcome to the Maya-paper1 wiki!

|     |	|Software|	|Time|	|Input|	|output|
|-----| |--------|      |----|  |-----| |------|
|1- Genome assembly|	|Canu|	|4.5 h|	|DNA reads|	|Assembled genome|
|2- Assembly evaluation|	|Quast/MUMmerplot|	|15 min|	|Assembled genome| 	|result|
|3- Structural and functional annotation| |Prockka|	|5 min|	|Assembled genome(context)|	|Structural and functional information about the gene|
|4- Synteny comparison (Homology search)||Blastn(BLAST)|	|Few minutes|	|Assembled genome/reference||How similar they are, and we can visualize (Artemis Comparison Tool (ACT))|
|5- Reads preprocessing (Illumina): trimming and quality control (before and after to check the difference)|	|(Illumina) Trimmomatic
Fast QC (before and after to check the differences)| |50 min 15 min|	|1-QC: not assembled DNA
2-trimming: unassembled DNA
3-QC: trimmed|
	|1-result
2-trimmed DNA
3-result|
|6- RNA-Seq reads (mapping)|	|Mapping BWA (map to the genome that we assembled)|	|(paired-end reads): ~ 30 min (1 core)
 (single reads): < 15 min (1 core)|	|RNA sequence / the genome that we assembled|	|Alignment result|
|7- Differential expression|	|Htseq|	|2-7 h (1 core)|	|RNA seq data|	|     |
|8- Visualization of the genomes|	|Deseq2(R)|	|Few min|	|data|	|Plot in R|
