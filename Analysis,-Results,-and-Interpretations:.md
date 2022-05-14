Welcome to the Maya-paper1 wiki!
**Genome Analysis**
### **Paper 1**
###1.	Genome assembly:
Canu (software) 
Input Data: DNA reads
Output Data: Assembled genome 
2.	Assembly Evaluation:
Quast (software)
Input Data: Assembled genome
Output Data: result
3.	Structural and functional annotation:
Prockka (software) 
Input Data: Assembled genome(context)
Output Data: Structural and functional information about the gene
4.	Synteny comparison (Homology search)
Blastn (BLAST)
Input Data: Assembled genome/reference genome
Output Data: How similar they are, and we can visualize (Artemis Comparison Tool (ACT))
5.	 Reads preprocessing (Illumina): trimming and quality control (before and after to check the difference)
(Illumina) Trimmomatic
Fast QC (before and after to check the differences)
Input Data: 1-QC: not assembled DNA
                    2-trimming: unassembled DNA
                    3-QC: trimmed
Output Data: 1-HTML file with quality
                        2-trimmed DNA
                        3- HTML file with quality
6.	RNA-Seq reads (mapping)
Mapping BWA (map to the genome that we assembled) (Software)
Input Data: RNA sequence / the genome that we assembled
Output Data: Alignment result
7.	Differential expression
Htseq+ Deseq2(R) (software)
Input Data: Alignment result with mapped RNA
Output Data: The RNA counts
8.	Visualization of the genomes
R
Input Data: Differential expression table in R
Output Data: Plot in R



